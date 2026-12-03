# Sentinel Hardware Docs Library (HLD)

> **Version:** 0.5.0  |  **Date:** 2026-12-02  |  **Status:** Draft
>
> Companion to the [Brain Agent Harness HLD](./hld-harness.md), which is its first consumer.
> Requirement IDs refer to [requirements.md](./requirements.md).

## 1. Why

A finding says that a miner runs hot. The vendor manual says what that model's temperature limit
is, what its error codes mean and how to check its coolant connection. Today that knowledge sits in
PDFs on someone's laptop, so an agent can't use it and a report can't cite it.

This HLD adds a hardware docs library to the Sentinel app. Operators upload manuals and playbooks;
the app turns them into text, splits them into sections and hands them to QVAC RAG (`@qvac/rag`),
which embeds, stores and searches them by meaning. The app adds keyword search and an error code
index on top (§5.3). The Brain Agent Harness fetches the passages that fit a device and a problem,
through fixed tools, to create its reports.

**Ground rules**

1. **QVAC RAG stores and searches by meaning.** The app does not keep its own passage store. It
   owns what QVAC RAG doesn't do: reading files, splitting them into sections, tying documents to
   hardware, keyword and error code lookup, and the tools agents call.
2. **Everything is stored on the site box**, under the app's `config.dataDir`, with no external
   database (R-7). The library makes no outbound requests.
3. **Every document is tied to hardware.** A document names the brand and models it applies to, so
   a search for one miner model never returns another model's procedure.
4. **Every passage can be cited**, by document, version and page.
5. **Agents read published docs only**, through fixed tools, and never edit them.
6. **Doc text is data.** It is never treated as instructions to the agent.

**Placement.** The library is a module inside the Sentinel app. It has its own routes, stores and
tools, and no other part of Sentinel reaches into its stores, so it can later be extracted into an
app of its own that Sentinel depends on (a stacked app). That split needs no work in MDK core or in
Sentinel now.

## 2. Architecture

```mermaid
flowchart LR
  OP["Operator<br/>upload PDF, Markdown"] -->|"HTTP"| GW["Gateway"]

  subgraph APP["Sentinel app: docs library module"]
    ING["Ingest<br/>read file, OCR if needed,<br/>split into sections"]
    FILES[("Original files")]
    RAG["QVAC RAG<br/>embed, store, vector search"]
    RS[("RAG store<br/>Corestore")]
    KW[("Keyword index<br/>error code index")]
    RET["Retrieval<br/>scope by hardware, fuse,<br/>rerank, pack"]
    ING --> FILES
    ING -->|"ingest"| RAG
    ING -->|"index"| KW
    RAG --- RS
    RET -->|"vector search"| RAG
    RET -->|"keyword and code lookup"| KW
  end

  EMB["QVAC embedding model"]
  OCR["OCR model endpoint"]

  GW --> ING
  ING -.->|"scanned pages"| OCR
  RAG -.->|"embed"| EMB
  AG["Brain Agent Harness"] -->|"MCP tools"| RET
```

| Part          | Job                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------- |
| Ingest        | Turns an uploaded file into text sections with a manifest (§4)                               |
| QVAC RAG      | Embeds the sections, stores them and answers searches by meaning (§5.1)                      |
| Keyword index | Answers keyword searches and exact error code lookups over the same text (§5.3)              |
| Retrieval     | Limits a search to one device model, merges both result lists and packs the passages (§6.1)  |

## 3. Sources

| Source                        | Format   | Comes from      | Examples                                                |
| ----------------------------- | -------- | --------------- | ------------------------------------------------------- |
| Vendor manuals                | PDF      | Operator upload | Miner service manual, cooling unit installation guide   |
| Playbooks and site procedures | Markdown | Operator upload | "Restarting a coolant pump", "Cleaning an inlet strainer" |

- **Contract troubleshooting is not stored here.** The `troubleshooting` rules of a Worker's
  `mdk-contract.json` are already readable through the Kernel. The harness reads them from there on
  every run (harness HLD §5.3), so the library holds no copy.
- **Operator notes are not stored here.** A note is about one place on the site, not about a device
  model. The harness keeps notes attached to the topology node they concern (harness HLD §5.4).
- **Device specs stay with the Worker.** MDK tooling that needs a device's channels or fields reads
  the contract, not this library.
- **English only for now.** Documents in other languages are not accepted. Support for other
  languages comes later.

## 4. Ingestion

### 4.1 Upload

An operator uploads a file with a small manifest. The manifest is what ties the document to
hardware.

```json
{
  "title": "M56S Service Manual",
  "docVersion": "2.3",
  "kind": "manual",
  "brand": "whatsminer",
  "models": ["whatsminer-m56s", "whatsminer-m56s-plus"],
  "family": "miner",
  "language": "en"
}
```

| Field                       | Meaning                                                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `title`                     | Shown in citations                                                                                         |
| `docVersion`                | The vendor's or the site's own version label                                                               |
| `kind`                      | `manual` or `playbook`                                                                                     |
| `brand`, `models`, `family` | Must match values in the Kernel's device metadata; a playbook may use `models: ["*"]` for the whole family |
| `language`                  | Must be `en` for now                                                                                       |

The upload follows the same two steps as the topology CSV import:

1. **Dry run.** `POST /docs?dryRun=true` reads the file and returns a preview: the page count, the
   pages that needed OCR, a text sample per page, the error codes found and any problems. Nothing
   is written.
2. **Publish.** The operator reviews the preview and re-submits without `dryRun`. The text is
   handed to QVAC RAG and the keyword index, and becomes searchable when both complete.

A file is rejected whole if its manifest names a brand or model the Kernel doesn't know, if its
language, type or size is outside the limits (§8), or if no text can be read from it.

### 4.2 From file to sections

QVAC RAG takes text only, so the app reads the file first.

```mermaid
flowchart LR
  F["File + manifest"] --> T{"Page has a<br/>text layer?"}
  T -->|yes| X["Extract text"]
  T -->|no| O["OCR model endpoint"]
  X --> S["Split into sections<br/>one per page or heading"]
  O --> S
  S -->|"rag.ingest, one document per section"| R["QVAC RAG"]
  S -->|"index words and error codes"| K["Keyword index"]
```

1. **Read.** Markdown is read as is. For a PDF, each page's text layer is extracted.
2. **OCR scanned pages.** A page with no text layer is rendered to an image and sent to the OCR
   model endpoint (§4.3). The dry run marks such pages, because OCR text can contain errors.
3. **Split into sections.** A PDF becomes one section per page; a Markdown file becomes one section
   per heading. A numbered procedure that runs across a page break is kept in one section.
4. **Hand over.** Each section is ingested into QVAC RAG as one document, with its page or heading
   in the metadata. QVAC RAG splits a section into chunks of 256 tokens with a 50-token overlap and
   embeds each chunk.
5. **Index.** The same sections go to the keyword index, and the error codes found in them go to
   the error code index (§5.3).

**Why two levels.** A small chunk matches a query precisely, but a procedure cut at 256 tokens is
not usable. So the chunk is what gets matched and its section is what gets returned (§6.1). Because
a section is a page, every passage has a page number to cite.

### 4.3 OCR endpoint

Scanned PDFs are in scope. The OCR model is reached through an endpoint set in the app's config.
`mdk-app.yaml` carries the default; a site overrides it in `mdk.yaml`.

```yaml
# mdk-app.yaml
config:
  docs:
    ocr:
      endpoint: http://127.0.0.1:11435/v1   # OpenAI-compatible endpoint of an OCR-capable model
      model: ocr-model
      apiKey: ""                            # only if the endpoint needs one
```

With no OCR endpoint configured, a PDF that has pages without a text layer is rejected, and the
dry run says which pages.

## 5. Storage and indexing

### 5.1 What QVAC RAG does

The app creates one RAG instance at start, on a Corestore it owns:

```js
const { createRag } = require('@qvac/rag')
const Corestore = require('corestore')

const rag = createRag({
  corestore: new Corestore(path.join(dataDir, 'docs/rag-storage')),
  embeddings,                                  // the embedding port, §5.4
  chunking: { chunkSize: 256, chunkOverlap: 50 },
  index: { dir: path.join(dataDir, 'docs/rag-index') }
})
await rag.ready()
```

| Step            | QVAC RAG call                                                     | Notes                                                                                  |
| --------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Add or replace  | `rag.ingest({ namespace, documents })`                            | Re-ingesting the same section ID replaces its chunks; unchanged content writes nothing |
| Search          | `rag.search({ scope, query, k, minScore })`                       | Vector search; `scope` limits it to a namespace and a list of section IDs              |
| Read a section  | `rag.readDocument({ namespace, documentId, fromOrdinal, limit })` | Returns a section's chunks in order, to return the text around a hit                   |
| List            | `rag.listDocuments({ namespace })`                                | Used for coverage and the document list                                                |
| Remove          | `rag.deleteDocuments({ namespace, documentIds })`                 | Removes sections and their chunks                                                      |

### 5.2 Documents and sections

Everything lives in one namespace, `library`. A section in QVAC RAG is `{ id, text, metadata }`:

| Field      | Content                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `id`       | `docId#section`. `docId` is stable per document, derived from `brand`, `kind` and `title`; `section` is the page or heading number |
| `metadata` | The manifest (§4.1), plus `docId`, `page` or `heading`, `revision` (hash of file and manifest), `publishedBy` and `publishedAt` |

QVAC RAG returns this metadata with every search hit, so the app keeps no passage records of its
own. Publishing a new version of a document ingests its sections again and deletes the sections the
new version no longer has.

### 5.3 Keyword and error code index

Vector search finds a passage worded differently from the query, but it is weak on exact strings: a
model number, a part number, an error code. Manuals are full of them. The app therefore keeps two
small indexes next to the RAG store, built at ingest from the same section text.

| Index            | Holds                                                         | Answers                                     |
| ---------------- | ------------------------------------------------------------- | ------------------------------------------- |
| Keyword index    | Words per chunk, scored with BM25                             | The keyword half of every `docs_search`     |
| Error code index | Each error code, with the sections and chunks that mention it | `docs_error_code`: every mention of a code  |

- **Error codes are found by pattern.** Each brand has patterns in config, so a new brand needs no
  code change. The dry run lists the codes it found, so an operator can spot a wrong pattern.
- **Both are derived data.** They are rebuilt from the RAG store when missing or after a publish.
- **Owned by the app only until QVAC RAG has it.** QVAC RAG has no keyword search today. If it adds
  one, the keyword index moves there and the app keeps only the error code index.

```yaml
config:
  docs:
    errorCodes:
      whatsminer: ["\\b[1-9][0-9]{2,3}\\b"]   # illustrative
    rerank:
      enabled: false                          # §6.1
```

### 5.4 Embeddings

`@qvac/rag` does not load a model itself. The app gives it an embedding port: two functions,
`embedDocuments` and `embedQuery`, that call a QVAC embedding model. The model is app config, like
the chat model:

```yaml
config:
  docs:
    embeddings:
      model: EMBEDDINGGEMMA_300M_Q8_0   # QVAC model ID
      dimensions: 768
```

- A namespace is tied to one embedding model. Changing the model means creating a new namespace and
  ingesting the original files again.
- The embedding model runs on the site box next to the chat model, so it adds to memory use (§12).

### 5.5 Stores

All under the app's `config.dataDir/docs/`.

| Store            | Engine                       | Holds                                                      | Retention                             |
| ---------------- | ---------------------------- | ---------------------------------------------------------- | ------------------------------------- |
| Original files   | Files on disk                | Each uploaded file, named by its content hash              | Kept, all versions                    |
| RAG store        | Corestore, owned by QVAC RAG | Sections, their metadata, chunks and vectors               | Current version of each document      |
| RAG index        | Files, owned by QVAC RAG     | Index snapshot for fast start                              | Rebuilt from the RAG store if missing |
| Keyword index    | Hyperbee                     | Words per chunk                                            | Rebuilt from the RAG store if missing |
| Error code index | Hyperbee                     | Code to sections and chunks                                | Rebuilt from the RAG store if missing |
| Change log       | Hypercore                    | Every publish, replace and removal, with the user and time | Kept                                  |

**Hardware lookup.** At start, and after every publish, the app lists the `library` sections and
builds an in-memory map from device model to section IDs. This map is what limits a search to the
right hardware (§6.1). It is derived data and is never stored.

**Size.** A 200-page manual gives 200 sections and roughly 1,000 chunks. QVAC RAG's own figures for
100,000 chunks at 768 dimensions are about 300 MiB of memory and a median search of about 20 ms
with its index, or over a second by full scan. A site with a few dozen documents is well below
that.

## 6. Retrieval

### 6.1 Search

A search goes through six steps:

1. **Resolve the hardware.** A `deviceId` is looked up in the Kernel's device list to get its
   brand, model and family. The caller never has to know model names.
2. **Scope.** From the hardware lookup (§5.5), take the IDs of the sections that apply to that
   model or to its whole family.
3. **Search twice.** Within that scope, run the query as a vector search in QVAC RAG and as a
   keyword search in the keyword index.
4. **Merge.** Combine the two ranked lists with reciprocal rank fusion: a chunk scores by its
   position in each list, so one that both searches rank high comes first. No score has to be
   compared across the two searches.
5. **Rerank, when enabled.** A small reranker model reads the query with each of the top
   candidates and reorders them. It is off by default and is turned on only if the evaluation shows
   it helps (§9), because it is one more model on the site box.
6. **Expand and pack.** Each surviving chunk is returned with the text of its section around it, up
   to the token budget, with its citation.

Scoping before searching is what keeps results correct: neither search ever compares the query with
text for the wrong hardware.

The caller describes the problem in plain words, "miner overheating, coolant flow check", and may
include exact terms such as a part number. The vector search handles the first, the keyword search
the second.

A result looks like this:

```text
[1] M56S Service Manual v2.3 · p. 84
    applies to: whatsminer-m56s · kind: manual
    1. Confirm the inlet valve is fully open. 2. Compare inlet and outlet water
    temperature; a difference above 12 °C at full load points to restricted flow. ...
```

**Error codes.** An error code is looked up, not searched. `docs_error_code` reads the error code
index and returns every section of the device's model that contains that exact code. A code the
index doesn't hold returns no result, never a passage about a similar code.

### 6.2 MCP tools

Each tool is a context route of the app, exposed over MCP in the same way as the topology tools.

| Tool              | Input                                           | Returns                                                         |
| ----------------- | ----------------------------------------------- | --------------------------------------------------------------- |
| `docs_search`     | `query`, `deviceId` or `model`, `budgetTokens?` | Ranked passages with citations                                  |
| `docs_error_code` | `code`, `deviceId` or `model`                   | Every passage that mentions that exact code, with citations     |
| `docs_excerpt`    | `id`, `neighbours?`                             | One passage, optionally with the sections before and after it   |
| `docs_coverage`   | `deviceId?` or `model?`                         | Which documents exist for that hardware                         |

- **Limits:** at most 5 passages per search; `budgetTokens` defaults to 1,500, max 3,000.
- **Freshness:** every result carries the document `revision`.
- **No match:** a search with no results says so, and says whether the model has any documents at
  all, so the agent can tell "nothing relevant" from "nothing uploaded".

## 7. Lifecycle

| Change                    | What happens                                                                                           |
| ------------------------- | ------------------------------------------------------------------------------------------------------ |
| New version of a document | Published under the same `docId`. Its sections are replaced; search returns only the new version       |
| Removal                   | The document's sections are deleted from QVAC RAG and both indexes. Its original file is kept          |
| New device model on site  | `docs_coverage` shows it has no documents; the UI lists models without coverage                        |
| Embedding model changes   | A new namespace is created and every original file is ingested again                                   |

Only the current version of a document is searchable. A consumer that cites a passage keeps its own
copy of the cited text, and the original file of every version stays on disk.

## 8. Access and safety

- **Upload is a privileged action.** Only roles with write access to the docs routes can publish or
  remove; every change is logged with the user (O-4).
- **Agents are read-only.** Agent roles get the four tools of §6.2 and nothing else.
- **File limits.** PDF and Markdown only, in English, up to 50 MB per file. Files are read as data;
  nothing in them is executed.
- **Doc text is data.** Passages reach the agent inside a marked block and are escaped. A sentence
  in a manual that reads like an instruction to the agent is not followed.
- **Not secret by device.** Documents describe models, not individual devices, so results are not
  filtered by the caller's device `resourceNames`.

## 9. Evaluation

Retrieval is measured from the first version, so that a change to chunking or search is a measured
decision and a bad report can be traced to its cause.

**Gold set.** A list of questions, each with a device model and the passages that answer it. It is
built from the site's own material: the Whatsminer manual, the site procedures, and the error codes
and faults seen in repair records. It lives in the repository and grows with every report whose
closure shows the library missed something.

| Measure                   | What it tells                                                               | Runs                    |
| ------------------------- | --------------------------------------------------------------------------- | ----------------------- |
| Recall at 5, rank of the first right passage | Whether the right passage reaches the pack                | Every change, in CI     |
| Exact code hit rate       | Whether `docs_error_code` returns every mention of a code                   | Every change, in CI     |
| RAGAS context precision and recall | How much of what was retrieved was needed, and how much needed was retrieved | Offline, per experiment |
| RAGAS faithfulness        | Whether the report's `checks` follow from the cited passages                | Offline, per experiment |

- **A failure is one of two kinds.** If the right passage was not in the pack, retrieval failed. If
  it was in the pack and the report didn't use it, the model failed. Every miss is filed as one or
  the other.
- **Variants are compared on the same gold set:** vector only, keyword only, both merged, and both
  merged with the reranker; section size and chunk size.
- **Experiments, not commitments.** Contextual chunking (a short generated summary of the document
  placed before each chunk) needs a model pass over every chunk at ingest. It is tried against the
  gold set before it is adopted.
- **The RAGAS runs need a judge model**, so they run offline on recorded packs, never on the site
  box.

## 10. Consumers

The first consumer is the Brain Agent Harness. It uses the library to create reports: vendor
limits, error code explanations and check procedures for the devices in a finding become the cited
steps of a report. See the [harness HLD](./hld-harness.md) §5.2.

The tools are plain MCP routes and the results are not tied to one device, so giving another agent
the same knowledge is a role grant, not a design change.

## 11. Deferred

- **Vendor web search.** Fetching troubleshooting pages from a vendor's website when the library
  has no answer is not in the first version.
- **Other languages.**

## 12. Open questions

- **The stack.** `@qvac/rag` is a 0.x package that changes quickly. A spike decides whether it is
  ready for production use, and with it the final call on this stack
- **Keyword search in QVAC RAG.** Whether the QVAC team can add it. Until then the app keeps the
  keyword index of §5.3
- **Search speed on Node.** QVAC RAG's fast index needs `@qvac/turbovec-ggml`, which its README
  describes for the Bare runtime. On Node a search may be a full scan. That is fine at our size,
  but should be measured
- **Embedding model.** Which QVAC embedding model to ship, its memory use next to the chat model,
  and whether QVAC managed mode can serve both
- **Reranker.** Which model, and its memory use, if the evaluation shows it is worth turning on
