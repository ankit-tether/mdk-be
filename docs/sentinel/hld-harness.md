# Sentinel Brain Agent Harness (HLD)

> **Version:** 0.6.1  |  **Date:** 2026-12-03  |  **Status:** Draft
>
> Requirement IDs refer to [requirements.md](./requirements.md).

**Related HLDs.** This document covers only the harness. What it consumes is designed elsewhere and
is not repeated here:

| HLD                                                     | Owns                                                        | Referred to here as |
| ------------------------------------------------------- | ----------------------------------------------------------- | ------------------- |
| [Detector engine](./hld-detector-engine.md)             | Rules, findings, the findings log, evidence, `replay`       | Detector HLD        |
| [Site topology graph](./hld-site-topology-graph.md)     | Devices, declared assets, their relationships, map checks, revision history, the change log, the `topology_*` tools | Topology HLD |
| [Hardware docs library](./hld-hardware-docs.md)         | Manuals and playbooks, the `docs_*` tools                   | Docs HLD            |

## 1. Why

The detector engine turns telemetry into findings, and the topology graph says how devices relate.
Neither tells a technician what is wrong and what to check, and neither learns from what was done
about it. The Brain Agent Harness does both. A finding triggers it; it gathers the context around
that finding, runs the Brain Agent on it, and produces:

- **Reports**: one per issue, saying what seems wrong, the likely cause and what to check first
- **Closures**: when a report is closed, a record of what it was, what was done and whether it
  worked (§7.2). This is what the next run learns from
- **Rule requests**: a note that the current detectors missed something (§7.3)

### 1.1 Principles

1. **The harness reads findings and never writes them** (D-1). It writes its own records: runs,
   reports, closures, notes and rule requests.
2. **Code gathers the facts; the model explains them.** The harness assembles the context in code.
   Every number and device ID in a report must come from that context (A-1).
3. **Outputs are proposals.** A report recommends actions and sends no command (S-1). The agent
   drafts a closure; a person confirms it (A-2).
4. **Local and bounded.** A run fits a small local model and has fixed limits on steps, tokens and
   time (A-3, A-4).

### 1.2 What the agent needs to know

A small model does not know how this site works. The harness gives it four kinds of knowledge, each
with one source, so nothing is copied and nothing is maintained by hand twice.

| Kind       | What it is                                                              | Source                                                   |
| ---------- | ----------------------------------------------------------------------- | -------------------------------------------------------- |
| Facts      | What is connected to what, what each machine is, what it reports now    | Topology graph, Kernel, findings and their evidence      |
| Intent     | What the site optimises, what it avoids, its limits, who approves what  | The intent page (§5.4)                                   |
| Experience | What happened before on this equipment and what fixed it                | Closures (§7.2), operator notes and recent changes (§5.4) |
| Reference  | Vendor limits, error codes, procedures                                  | Hardware docs library, contract troubleshooting (§5.2, §5.3) |

**How we know it works**

- Every report closes with its outcome (§7.2)
- We can measure how often the context already held the fix (§9)
- Operators see what the agent sees: the same content is readable per node, as a card (§5.6)

## 2. Terms: harness, agent, subagent, skill

| Term         | What it is                                                                                      | Who controls the flow        | Use it when                                                                                   |
| ------------ | ----------------------------------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------- |
| **Harness**  | The code around the model: triggers, context assembly, tools, limits, output checks and storage | Code, written by us          | A step must happen every time, in the same way, and be testable without a model               |
| **Agent**    | A model in a loop: it reads context, calls tools, reads the results and decides the next step   | The model, inside the harness's limits | The steps can't be known in advance, such as which devices to look at next          |
| **Subagent** | A second agent started by the first for one task, with its own fresh context; it returns only its result | The parent agent decides when; the harness runs it | A side task would fill the parent's context, or needs different tools or instructions |
| **Skill**    | A packaged set of instructions, and optionally scripts, that an agent loads only when a task needs it | Nobody: it is knowledge, not a process | The same know-how is reused across runs, and is too long to keep in every prompt   |

The four fit together: the harness runs an agent, the agent may start subagents, and any of them may
load a skill.

**How to choose**

- If plain code can do the step, put it in the harness. It is cheaper, deterministic and replayable.
- Use an agent only where the next step depends on what the last one found.
- Start a subagent only when the task is separable and its working detail isn't needed afterwards.
  Each subagent costs a full model run and sees only what it is handed.
- Write a skill when the gap is knowledge, such as how to diagnose a coolant loop. A skill adds no
  new process and no new context window.

**In Sentinel**

| Term     | In this design                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------ |
| Harness  | This HLD: trigger, grouping, context pack, tool set, budgets, output checks, stores              |
| Agent    | The Brain Agent: diagnoses one issue from the context pack and writes the report                 |
| Subagent | None in the first version. The rule proposer (§7.3) is planned for the second                    |
| Skill    | Diagnosis playbooks per fault domain (cooling, power, hashboard), the report format              |

## 3. Architecture

The harness runs inside the Sentinel app, `io.tether.sentinel`, next to the detector engine, as a
consumer of the findings log.

```mermaid
flowchart LR
  F["One finding<br/>finding.opened"] -->|triggers| H

  subgraph CTX["Context sources"]
    PF["Past findings and closures<br/>findings log, report store"]
    GR["GraphRAG correlation<br/>topology graph"]
    RE["Raw events<br/>evidence readings"]
    HD["Hardware docs<br/>docs library"]
    CT["Contract troubleshooting<br/>Kernel"]
    AR["Active reports<br/>report store"]
    IN["Intent, notes, recent changes"]
    GR --> RE
  end

  subgraph H["Brain Agent Harness"]
    TR["Trigger and grouping"]
    CP["Context pack"]
    AG["Brain Agent<br/>LLM loop, read-only tools"]
    CK["Output checks"]
    TR --> CP --> AG --> CK
  end

  PF --> CP
  RE --> CP
  HD --> CP
  CT --> CP
  AR --> CP
  IN --> CP

  CK -->|generates| R[("Reports")]
  CK -->|generates| RR[("Rule requests")]
  R -->|"closed by a person"| CL[("Closures")]
  CL -.->|"next run"| PF
```

| Part                 | Job                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------- |
| Trigger and grouping | Subscribes to the findings log and decides which findings belong to one run (§4)      |
| Context pack         | Gathers the context sources within a token budget (§5)                                |
| Brain Agent          | Diagnoses the issue and drafts the report, using read-only tools for more detail (§6) |
| Output checks        | Verifies the draft against the context, then writes the report (§7)                   |

## 4. Trigger

The harness subscribes to the findings log (detector HLD §8.3) and reacts to two events:

| Event            | Reaction                                                                    |
| ---------------- | --------------------------------------------------------------------------- |
| `finding.opened` | Queue the finding for a run                                                 |
| `finding.closed` | Update the report that covers it; if all its findings are closed, mark the report as cleared |

`rule.error` and `data.*` events do not start a run.

**Grouping.** One fault often opens many findings, for example 100 hot miners on one coolant loop.
One run per finding would produce 100 reports to merge, so the harness groups first:

1. A queued finding waits for a short debounce window (default 60 s).
2. Findings in the window that share a topology ancestor (`topology_traverse` upstream along the
   site's edge types) or that already belong to one active report form one group. The ancestor can
   be a device or a declared asset, such as a loop (topology HLD §3.2).
3. Each group starts one run. A `fault` finding leads its group; the symptoms it reads as inputs
   join it.

**Map gap.** When three or more findings of the same rule open in one window and share no ancestor,
either the faults are unrelated or the map is missing something they share. The runs go ahead, and
the harness raises a fix-the-map task, listed with the topology map checks (topology HLD §9).

**Order.** Groups run by severity, P1 first. On the local model, one run executes at a time; the
rest wait in the queue.

**Idempotency.** A run ID is a hash of the sorted finding IDs in the group. Finding IDs are stable
(detector HLD §3.4), so a restart cannot run the same group twice.

## 5. Context assembly

The harness builds one context pack per run, in code, before the model sees anything.

| Source                   | Read from                                                              | Selected by                                                                                  |
| ------------------------ | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Past findings and closures | Findings log views (by key, by rule); closures in the report store (§7.2) | Same key, same rule, or a topology neighbour, within a lookback window; each with its closure where one exists (L-3, L-4) |
| Raw events               | Evidence copied into the findings log; live readings through the Kernel | The finding's own devices, plus the devices GraphRAG correlation selects (§5.1)             |
| Hardware docs            | The hardware docs library, through its tools (docs HLD §6.2)           | Device model, the rule's description and the error codes in the readings (§5.2)              |
| Contract troubleshooting | Each Worker's `mdk-contract.json`, read through the Kernel             | The device types in the group (§5.3)                                                         |
| Active reports           | The harness's report store (§8)                                        | Open reports whose devices or topology ancestors overlap the group's                         |
| Intent                   | The intent page (§5.4)                                                 | The rules that apply to the families and classes of the nodes in the group                   |
| Operator notes           | The notes store (§5.4)                                                 | Notes attached to the group's nodes and their ancestors                                      |
| Recent changes           | The topology change log (topology HLD §10.2)                           | Changes on the group's nodes and their ancestors, within a lookback window                   |

### 5.1 GraphRAG correlation

Raw events are only useful for the right devices. The topology graph picks them:

1. **Ask the graph.** The harness calls `topology_context` (topology HLD §7) with the finding's
   `key` and the edge types that fit the rule's domain: cooling and containment edges for a thermal
   finding, power and measurement edges for a power finding. The mapping from rule domain to edge
   types is harness config, because edge types differ per site.
2. **Fetch.** For the devices returned, the harness reads the finding's evidence (detector HLD
   §8.3).
3. **Reduce.** Readings become statistics in code: the latest value, the window mean and extremes.
   The model receives no raw series.

The `topology_context` result goes into the pack unchanged, next to these statistics.

- **What is happening now is the open findings.** The pack lists the open findings on the
  correlated nodes, read from the findings views. The harness writes no summary of live state of its
  own: what counts as wrong is decided by the detector, in code (D-1)
- **Blind is not healthy.** Every node in the `topology_context` result carries its `origin` and
  `visibility` (topology HLD §7). The pack keeps those marks, and the agent's instructions say that
  a `blind` node is unknown, and that a `declared` node may be wrong

### 5.2 Hardware docs

The harness only reads the hardware docs library; what it holds and how search works are in the
docs HLD. The harness reads it at three points:

| When                                  | What the harness asks                                                                                  | Tool          |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------- |
| Context assembly, every run           | Troubleshooting and procedure passages for the device models in the group, and for the shared upstream device that GraphRAG correlation found | `docs_search` |
| Context assembly, every run           | Every passage that mentions each error code in the group's evidence readings                            | `docs_error_code` |
| Agent loop, when the agent chooses    | A procedure or a vendor limit for a cause it is considering and the pack doesn't cover                  | `docs_search`, `docs_error_code`, `docs_excerpt` |

**How the first search is built.** The harness builds it in code, with no model call:

- `deviceId`: one device per distinct model in the group, at most three models, the leading
  finding's first
- `query`: the rule's description in plain words, with the names of the metrics it reads. The
  library searches by meaning and by keyword, so the query describes the problem and carries no
  filters

**The shared upstream device matters most.** When 100 miners on one loop run hot, the useful
procedure is the cooling unit's, not the miner's. The search for the upstream device's model is
made first and its passages are placed first in the pack.

**Pre-packed, and still open.** The pack carries the passages every run needs. The agent keeps the
search tools, so it can look up a different cause than the one the findings suggest.

**How the passages are used**

- Each step in a report's `checks` that comes from a document cites its passage: document, version
  and page. The citation and a copy of the passage's text are stored in the report's `sources`,
  because the library keeps only the current version of a document searchable
- Numbers in a passage, such as a vendor limit, are part of the verified set, so the report may
  quote them (§7.1)

**When docs are not used**

- A `finding.closed` update and the report status changes that follow it
- The library has nothing for the model: the pack says so, and the report is still written, from
  the readings and the topology rules. The report states that no vendor procedure was available

The template report of a failed run (§6.2) still includes the passage citations, because the pack
is built before the model runs.

### 5.3 Contract troubleshooting

Each Worker's `mdk-contract.json` carries `troubleshooting` rules for its device type. They are
structured and already readable, so they are not embedded in the docs library.

- **Read through the Kernel, in code.** For each device type in the group, the harness reads the
  contract from the Kernel's published capabilities and takes the troubleshooting rules that match
  the group's error codes and the metrics its rules read
- **Read on every run, never stored.** The only copy is the one inside the stored pack of the run
- **Part of the verified set**, like a docs passage, and cited in the report as the device's
  contract

### 5.4 Intent, notes and recent changes

**Intent page.** One short structured file that the site team owns. It says what the site
optimises, what it avoids, its limits and who approves what. It is the only place this is written
down.

```yaml
# intent.yaml (illustrative)
priorities: [safety, equipment, hashrate]
limits:
  - applies: { class: loop }
    rule: Outlet water temperature must stay below the limit
    hard: true
  - applies: { family: miner }
    rule: Protect the equipment before the hashrate
approvals:
  - action: Change a container's power budget
    by: site-manager
```

The harness puts in the pack only the entries that apply to the families and classes of the nodes
in the group, plus the priorities.

**Operator notes.** A note is a short text an operator writes about one place on the site, for
example "hot row on c2 usually means the inlet strainer is clogged".

- **Attached to a topology node**, a device or an asset, not to a device model. A note about c2 is
  shown for c2 and what it contains, not for every miner of that model on the site
- **Confirmed by a person.** A note enters the store when an operator confirms it, on a closure or
  on the node in the console (N-5)
- **Counted against closures.** Each note carries the closures that agree with it ("2 of 2"), so
  the agent and the operator see how much to trust it
- **Text only.** Voice notes are not in the first version

**Recent changes.** The topology change log (topology HLD §10.2) holds power budget, firmware and
maintenance changes per node. The harness adds the changes on the group's nodes and their
ancestors, so a fault can be read next to what changed before it.

### 5.5 The pack

| Section                    | Content                                                                   | Budget (tokens) |
| -------------------------- | ------------------------------------------------------------------------- | --------------- |
| Findings in the group      | Rule ID and description, key, severity, role, times, params               | 700             |
| Correlated readings        | The §5.1 output, with open findings, `origin` and `visibility` per node   | 1,300           |
| Past findings and closures | Up to 10, most similar first: what it was, what was done, whether it worked | 900           |
| Hardware docs              | Up to 5 passages (§5.2)                                                   | 1,200           |
| Contract troubleshooting   | The matching rules of the device types in the group (§5.3)                | 300             |
| Active reports             | Up to 3 candidates to merge into: title, devices, suspected cause         | 600             |
| Intent                     | Priorities and the entries that apply (§5.4)                              | 300             |
| Operator notes             | Notes on the group's nodes, with their confirmation counts (§5.4)         | 300             |
| Recent changes             | Changes on the group's nodes in the lookback window (§5.4)                | 200             |

The total stays under 6k tokens, leaving room for skills, tool calls and the answer inside a 16k
context. The pack is stored with the run, so a run can be replayed against the same input. The
`topology_context` result inside it carries the topology revision, so the map is replayed as it
was.

### 5.6 Cards

A card is the same assembly, run for one node instead of one group of findings. It is how an
operator sees what the agent sees.

```text
Container c2 · loop L1 · feeder F3 · 48 miners   ← topology graph
Now        2 miners hot (open findings)          ← findings views
Intent     outlet water limit (hard);            ← intent page
           equipment before hashrate
Experience 3 closures in 90 days: low flow ×2    ← closures
           (strainer cleaned, worked), sensor ×1
Note       "hot row = inlet strainer" (2 of 2)   ← operator notes
Reference  manual p. 84; SOP strainer            ← docs library
```

- **Built by code on every request, with no model.** Nobody writes or edits a card. To fix a line,
  fix its source
- **Every node has one**, devices and assets alike, because it is computed, not stored
- **Peers are collapsed into counts and statistics.** A container's card does not carry 48 miner
  cards
- **Served to the console** as a route, `GET /cards/:nodeId`. The agent has no card tool: the pack
  already holds this content for the nodes of its group

The console's live "now" view and a shift handover are separate console features and are not part
of the harness.

## 6. Run

```mermaid
sequenceDiagram
  participant FL as Findings log
  participant H as Harness
  participant G as Topology graph (MCP)
  participant D as Hardware docs (MCP)
  participant K as Kernel
  participant A as Brain Agent (LLM)
  participant S as Report store

  FL->>H: finding.opened
  H->>H: debounce and group
  H->>G: topology_context for the group's keys
  H->>FL: past findings and evidence
  H->>D: docs_search and docs_error_code for the group's models and codes
  H->>K: contract troubleshooting for the group's device types
  H->>S: active reports, closures and notes that overlap
  H->>H: intent entries and recent changes
  H->>A: context pack + skill list
  loop until done or a limit is reached
    A->>H: tool call (read-only)
    H-->>A: result, added to the verified set
  end
  A-->>H: draft: diagnosis, report text, merge decision
  H->>H: output checks
  H->>S: create, merge or supersede the report
  opt symptoms left unexplained
    H->>S: rule request
  end
```

### 6.1 Tools

All tools are read-only. The agent gets two sets:

**Reused, defined in their own HLDs**

| Tools                                                    | Defined in       |
| -------------------------------------------------------- | ---------------- |
| `topology_context`, `topology_traverse`, `topology_find` | Topology HLD §8  |
| `docs_search`, `docs_error_code`, `docs_excerpt`         | Docs HLD §6.2    |

**New, owned by the harness**

| Tool             | Returns                                              |
| ---------------- | ---------------------------------------------------- |
| `findings_query` | Findings by key, rule or time range                  |
| `evidence_read`  | Reduced statistics for a device, metric and window   |
| `reports_read`   | An active or past report, with its closure           |

There is no command tool and no raw-query tool. `topology_impact` is left out, because the harness
sends no commands.

- **Similar past cases.** The pack already holds the most similar ones. `findings_query` and
  `reports_read` are for when the agent suspects a different fault than the findings suggest and
  wants the past cases of that one
- **Other metrics.** `evidence_read` lets the agent look at a metric the rule did not read, on any
  device of the group or its neighbours
- **Few tools on purpose.** A small model picks worse from a long list. Anything every run needs is
  packed in code, not fetched by a tool, and tool use is measured (§9) so that a tool the agent
  never picks is removed

### 6.2 Limits

| Limit              | Default                 | On reaching it                                        |
| ------------------ | ----------------------- | ----------------------------------------------------- |
| Tool-call steps    | 8                       | The agent must answer with what it has                |
| Output tokens      | 1,500                   | The run fails                                         |
| Wall time          | 3 min                   | The run fails                                         |
| Concurrent runs    | 1 on the local model    | Groups wait in the queue                              |

**A failed run still produces a report.** The harness writes a template report from the rule
descriptions and the correlated readings, marked as not diagnosed. An operator never loses sight
of a finding because the model failed.

### 6.3 Model

The agent talks to an OpenAI-compatible endpoint, as the Operator Agent does. The default is the
local QVAC model (Qwen3-4B, 16k context); a larger local or hosted model is a configuration change.
The budgets in §5.5 and §6.2 are sized for the default.

## 7. Outputs

### 7.1 Reports

One report per issue (X-7). The agent's draft carries a decision the harness then applies:

| Decision    | When                                                                         | Effect                                                 |
| ----------- | ---------------------------------------------------------------------------- | ------------------------------------------------------ |
| `create`    | No active report in the pack covers this group                               | A new report                                           |
| `merge`     | An active report has the same suspected cause                                | The group's findings and devices are added to it       |
| `supersede` | The new findings change the cause of an active report                        | A new report replaces the old one and links to it      |

The agent can pick only from the active reports in its pack, so it can't merge into a report that
doesn't exist. A report is never duplicated (X-8).

| Field               | Meaning                                                                          |
| ------------------- | -------------------------------------------------------------------------------- |
| `id`                | Hash of the first run ID that created it                                         |
| `status`            | `open`, `acknowledged`, `cleared`, `closed`, `superseded`                        |
| `findings`          | IDs of the findings it covers                                                    |
| `devices`           | Devices affected, and the shared upstream device if there is one (X-3)           |
| `cause`             | The likely fault, using the technicians' closure labels (X-1)                    |
| `causeKind`         | `matched_fault` when a `fault` finding backs it, otherwise `unconfirmed_pattern` (X-5) |
| `unexplained`       | Symptoms in the group that no fault explains (X-4)                               |
| `summary`, `checks` | Plain-language text: what seems wrong and what to check first (O-3)              |
| `safety`            | Set when a finding points to a safety risk (S-3)                                 |
| `sources`           | The passages cited in `checks`, each with a copy of its text: document, version and page, or the device's contract |
| `closure`           | Set when the report is closed (§7.2)                                             |
| `runs`              | The run IDs that wrote or changed it, each with its context pack and model       |

**Output checks.** Before a report is written:

1. **Grounding.** Every number and device ID in the text must appear in the verified set: the
   context pack plus the tool results of the run. A draft that fails is sent back once, then
   replaced by the template report (A-1).
2. **Cause.** `causeKind` is set by the harness from the findings' `role`, not by the model.
3. **Names.** Device IDs are swapped for operator-facing names, and rule IDs are removed from the
   text.

### 7.2 Closure

A report is closed by a person, with three picks. This is the record the system learns from.

| Pick     | Question          | Values                                                                                     |
| -------- | ----------------- | ------------------------------------------------------------------------------------------ |
| `was`    | What was it?      | A fault from the fault catalogue, named by its closure label (X-1) and, when a `fault` rule exists for it, that rule's ID; or `no fault found`; or `other` with a line of text |
| `did`    | What did we do?   | One of a short list: cleaned, replaced, swapped, moved, restarted, changed a setting, nothing, other |
| `worked` | Did it work?      | `yes`, `partly` or `no`                                                                    |

- **The agent drafts, a person confirms.** When a report's findings have cleared, the harness
  drafts the three picks from the report and what happened since. Nothing is closed until an
  operator confirms or corrects them (A-2). The operator may add a note (§5.4)
- **Picks, not prose.** Three fixed fields can be counted; free text cannot
- **`other` stays in the first pick.** The repair lab's reports will include faults that no rule
  and no catalogue entry covers yet. `other` takes one line of text, so such a repair is still
  closed, counted and kept as a real fault. Each one files a rule request (§7.3), and an `other`
  that keeps coming back is a fault to add to the catalogue
- **While Sentinel runs in shadow**, the team enters closures from the repair records (L-1)

What a closure feeds:

| Consumer                 | Use                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------- |
| The next run             | "What worked before for this fault" in the past findings and closures section (§5.5)      |
| Finding labels           | `was` labels the report's findings as real or not, for the detector's backtests (L-3, L-4; detector HLD §9.1) |
| Operator notes           | A closure that matches a note raises its confirmation count (§5.4)                        |
| The map                  | A `did` of swapped or moved adds a change log entry and a fix-the-map task (topology HLD §10.2) |
| Evaluation               | The answer a stored run is scored against (§9)                                            |
| Rule requests            | A closure whose `was` has no `fault` rule files one (§7.3)                                |

### 7.3 New rules

A resolved failure that the detectors did not catch must end as a detector, not only as a line in a
playbook. The first version files the need; the second drafts the rule.

**First version: rule requests.** The harness files a rule request in two cases:

- **A run ends with unexplained symptoms**, or with an `unconfirmed_pattern` cause (N-1)
- **A report is closed with a `was` that no `fault` rule covers**, `other` included, or with a repair that an earlier
  or more specific rule could have caught (N-2)

A rule request holds the report, its closure, the unexplained symptoms and the saved evidence. An
engineer writes the rule from it, through the detector's rule lifecycle (detector HLD §6.2). The
harness never adds a rule to the running set.

**Second version: the rule proposer.** A subagent takes a rule request, the evidence statistics,
the vendor limits for the metrics involved (§5.2) and a rule-writing skill, and returns one draft
`rule()`. The harness then does the rest in code:

1. **Validate** the draft with the detector's load checks (detector HLD §4.4).
2. **Backtest** it with `replay` (detector HLD §9.1) over the saved evidence of this report and of
   past related ones, and over a recent range to count the new findings it would open.
3. **File** a proposal with the draft, the backtest report and the reports it came from.

Whether a 4B local model can write a valid `rule()`, or should fill in rule templates instead, is
decided before this is built.

## 8. Storage

All stores live under the app's `config.dataDir`, next to the findings log (R-7).

| Store          | Engine    | Holds                                                              | Retention            |
| -------------- | --------- | ------------------------------------------------------------------ | -------------------- |
| Run log        | Hypercore | Every run: group, context pack, tool calls, draft, checks, model   | Kept                 |
| Reports        | Hypercore | Every report event: created, merged, superseded, status changes, closure | Kept           |
| Report views   | Hyperbee  | Active reports by device and by topology node; closures by fault and by node | Rebuilt from the log |
| Notes          | Hypercore | Every operator note: text, node, who confirmed it, the closures that agree | Kept         |
| Rule requests  | Hypercore | Requests, and in the second version drafts, backtest reports and approval decisions | Kept |
| Queue          | Hyperbee  | Findings waiting for a run                                         | Latest only          |

The intent page is a file in the app's configuration, versioned with it.

## 9. Evaluation

The loop this design depends on is: a run produces a report, a person closes it, and the next run
is better. Each part is measured.

| Measure                    | How                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------- |
| The context held the fix   | For each closed report, replay its stored pack and check whether the confirmed `was` and `did` appear in it: in a passage, a note, a past closure or a contract rule |
| The report named the fault | The report's `cause` against the closure's `was`                                          |
| Retrieval                  | The docs library's own measures on its gold set (docs HLD §9)                             |
| Tool use                   | Per run: which tools were called, which never are, and how many steps were spent          |
| Closure rate               | The share of reports closed with all three picks                                          |
| Catalogue coverage         | The share of closures whose `was` is `other`; a rising share means the fault catalogue is behind the repair lab |

- **A miss is one of two kinds.** The fix was not in the pack: context assembly or retrieval
  failed. The fix was in the pack and the report missed it: the model failed
- **Replay needs no live site.** A stored run holds its pack, tool results and model, so a change
  to context assembly or to the model is run again over the same closed reports and compared

## 10. Access and safety

- **Own grant.** The harness reads with the Sentinel app's service account; every read is checked
  by the site's RBAC (S-2).
- **Read-only.** No tool sends a command or writes to the findings log or the topology graph.
- **Nothing leaves the site box.** No tool reaches the internet.
- **Retrieved text is data.** Anything a tool returns is escaped and never treated as
  instructions.
- **Auditable.** Every report links to the runs that produced it, and each run stores its input.

## 11. Dependencies

| Need                                   | Status                                                     |
| -------------------------------------- | ---------------------------------------------------------- |
| Findings log events and views          | Designed in the detector HLD §8.3                          |
| Evidence copied into the findings log  | Designed in the detector HLD §8.3                          |
| `replay` for backtests                 | In the detector proof of concept                           |
| Topology MCP tools                     | Designed in the topology HLD §8                            |
| Declared assets, `origin`, `visibility` | Designed in the topology HLD §3, §7                       |
| Map checks, revision history, change log | Designed in the topology HLD §9, §10                     |
| Hardware docs library and its tools    | Designed in the docs HLD                                   |
| Worker contracts through the Kernel    | Available: the Kernel's published capabilities             |
| Repair outcomes and finding labels     | Designed here as the closure (§7.2); the daily intake of repair records (L-1, L-2) is not designed yet |

## 12. Open questions

- **Trigger scope.** Every `finding.opened`, as assumed here, or only faults and unexplained
  symptoms?
- **Debounce window.** 60 s delays a P1 report by a minute. Should P1 findings skip the window?
- **Hardware docs coverage.** Which documents exist for the site's hardware, and who keeps them
  current? The harness works without them, but its `checks` are then generic
- **Similar past findings.** Same key, rule and topology neighbours may be enough; otherwise this
  needs an embedding index. The evaluation of §9 decides
- **Live values in `evidence_read`.** Whether it should also return current readings, beyond the
  evidence saved with a finding
- **Tool count.** Nine tools may be too many for a 4B model. The tool use measure of §9 decides
  which to cut
- **Pack budget.** Nine sections share 6k tokens. Whether that holds, or the pack needs a larger
  context, is settled on real runs
- **Report lifecycle owner.** This HLD keeps reports in the harness. A separate case engine, if one
  is built, would own them instead
