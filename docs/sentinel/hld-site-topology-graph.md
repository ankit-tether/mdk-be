# Site Topology Graph — Authoring and GraphRAG Context (HLD)

> **Version:** 0.6.1  |  **Date:** 2026-12-03  |  **Status:** Draft

---

## 1. Why

The Operator Agent knows each device *type* from its `mdk-contract.json` and can read live telemetry. It does not know how devices relate: which power meter measures which devices, which cooling unit serves which container, what loses power when a breaker opens. So it can't answer correlation questions.

This HLD adds a site topology graph. Operators describe how real devices relate, in one of three authoring modes: a **visual editor** (React Flow), a **CSV file import**, or an **uploaded drawing or sheet** that an agent turns into a draft for a person to review. The result is written to a graph database, and agents query that graph as GraphRAG context. It is the "Site State Model" vision from Gio.

A site also has equipment that no Worker reports: cooling loops, pumps, valves, feeders, racks. Faults often run through exactly that equipment, so the graph holds it too, as **declared assets** next to the devices (§3.2).

**Ground rules**

1. **One source of truth.** The graph database holds every relationship. No other store keeps

   relationship data.
2. **Two kinds of node.** A **Device** is a device from the Kernel's device list; no authoring

   mode creates devices. An **Asset** is equipment or a place that no Worker reports, declared by a
   person (§3.2).
3. **Every authoring mode outputs the same two lists:** declared nodes, and `source|type|target`

   edges. Nothing else is persisted, whichever mode produced it.
4. **Agents read the published graph only**, through fixed tools, and never edit. The drafting

   agent of Mode C writes a draft for a person to review, never the graph (§5.3).
5. **Every node says where it comes from and who answers for it:** an `origin` (observed or

   declared) and an `owner` (§3.3).
6. **Every published revision is kept** (§10), so the map can be read as it was on any past day.

---

## 2. Architecture

Operators write the graph through the Gateway, using any authoring mode. All modes produce the
same edge set and go through the same publish path (§6). The Operator Agent reads the graph over
MCP as GraphRAG context.

```mermaid
flowchart LR
  ED["Mode A: Visual editor<br/>React Flow"] -->|"HTTP"| GW["Gateway"]
  CSV["Mode B: CSV import<br/>source,type,target"] -->|"HTTP"| GW
  DR["Mode C: Drawing or sheet<br/>agent drafts, person reviews"] -->|"HTTP"| GW
  GW -->|"publish<br/>source#124;type#124;target"| DB[("Graph database")]
  AG["Operator Agent"] -->|"MCP"| MS["MCP tools"]
  MS -->|"GraphRAG"| DB

  style ED fill:#fff3e0,stroke:#ff9800,color:#000
  style CSV fill:#fff3e0,stroke:#ff9800,color:#000
  style DR fill:#fff3e0,stroke:#ff9800,color:#000
  style DB fill:#fff3e0,stroke:#ff9800,color:#000
```

---

## 3. Nodes

### 3.1 Devices — the real device list

The device list comes from a real-time `GET /devices` call through the Gateway. The Kernel owns
which devices exist; authoring only relates them. The visual editor uses the list to fill its node
dropdown; CSV import uses it to validate every `source` and `target`.

| Field      | Content                                                                        | Example                                                                                            |
| ---------- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `id`       | Kernel device name, `family/brand/worker/device`                               | `miner/whatsminer/whatsminer-a/wm041`                                                              |
| `metadata` | Descriptive data about the device: family, device type, brand, container, etc. | `{ "family": "miner", "deviceType": "whatsminer-m56s", "brand": "whatsminer", "container": "c2" }` |

- The node ID is the name RBAC already uses for devices, so `resourceNames` scope the graph with no
new vocabulary.
- **Metadata is read-only in the graph.** It always comes from the Kernel's device list. The visual
editor only lets the user pick a device ID, never edit its metadata, so CSV import doesn't take
metadata either. To change metadata, change the device in the Kernel.

### 3.2 Assets — declared equipment

An asset is anything on the site that matters to a fault but has no Worker: a cooling loop, a pump, a valve, a strainer, a feeder, a switch, a rack, a position. A person declares it, from what the site already has (the device list, the legacy MOS data, drawings).

| Field   | Content                                               | Example             |
| ------- | ----------------------------------------------------- | ------------------- |
| `id`    | `asset/<class>/<name>`, unique on the site            | `asset/loop/l1`     |
| `class` | One of the asset classes in app config                | `loop`              |
| `name`  | The name operators use                                | `L1`                |
| `owner` | The person or role who keeps this node correct (§3.3) | `site-cooling-lead` |

- **The** `asset/` **prefix is reserved**, so an asset ID can never collide with a Kernel device name.
- **Asset classes are app config**, like edge types (§4): the app ships `loop`, `pump`, `valve`,
`feeder`, `switch`, `rack` and `position`; a site adds its own in `mdk.yaml`.
- **An asset has no readings.** What is known about its state comes from the devices connected to
it (§7).
- **An asset joins the graph through edges like any node.** Its place is a `CONTAINS` edge from its
parent; there is no separate parent field.
- **Assets are for people and agents, not for detector rules.** The detector engine keys and reads
Device nodes only (detector HLD §7). A walk through the graph passes through assets to reach the
next device.

### 3.3 Origin and owner

Every node, of either kind, carries two fields that say how far it can be trusted.

| Field    | Device                                               | Asset                           |
| -------- | ---------------------------------------------------- | ------------------------------- |
| `origin` | `observed`: the Kernel reports it                    | `declared`: a person entered it |
| `owner`  | The site's default owner, unless one is set per node | Required when it is declared    |

- **The owner receives the fix-the-map tasks** for that node (§9).
- **Observed facts are generated, declared facts are checked.** Nobody types a device's model or
container; they come from the Kernel. What people declare is compared with the data (§9).

---

## 4. Edge types — configurable

Edge types are app config. The app ships a default set in `mdk-app.yaml`; the operator adds new
types or replaces defaults in `mdk.yaml`, so each site can model itself the way it works. Each type
has only a `description` and `rules`, both written for the agent.

```yaml
# mdk-app.yaml — defaults shipped with the app
config:
  edgeTypes:
    CONTAINS:
      description: B is physically inside A.
      rules:
        - Anything that applies to A applies to everything it contains.
    FEEDS_POWER:
      description: Power flows from A to B.
      rules:
        - If A loses power, B and everything B contains lose power.
    MEASURES:
      description: A's readings describe B.
      rules:
        - Use A's readings to confirm or rule out a problem on B.
    CONTROLS:
      description: A's commands change B's state, e.g. a breaker.
      rules:
        - Check the impact on B before sending any command to A.
    COOLS:
      description: A removes heat from B.
      rules:
        - If most devices cooled by one unit run hot, the cooling unit is the likely cause.
        - If one device is hot while its peers are normal, check that device's fans.
```

- **Overridable in** `mdk.yaml`**.** The operator can override `edgeTypes` under the app's `config` in
`mdk.yaml`: the same name replaces a default, a new name adds a type. The merged set is the only set any authoring mode accepts.
- **No structural constraints.** Any node, device or asset, can connect to any node with any type. No mode
restricts family pairs, direction or cycles; the site decides.
- **Rules reach the agent as-is.** The rules of every type crossed during retrieval go into the
agent's context (§7).

---

## 5. Authoring modes

There are three ways to author the graph. They differ only in how the operator produces the edge
set; validation, publish, storage and agent access (§6–§8) are identical. A site can use any
mode, or all of them, since they read and write the same graph.

### 5.1 Mode A — Visual editor (React Flow)

Built with React Flow 12 (`@xyflow/react`, MIT) and MDK React Components, in the app's `ui/`.

1. **Add a node.** The user adds a node to the canvas and picks its ID from a dropdown. The dropdown

   lists the devices from the Kernel (`GET /devices`, §3.1) and the assets already declared. To
    declare a new asset, the user gives its class, name and owner (§3.2); it is drawn differently
    from a device, so declared equipment is visible at a glance.
2. **Connect.** The user drags an edge from one device to another and assigns it a type. The type

   dropdown comes from `GET /edge-types`, which returns the merged edge types from §4.
3. **Publish.** The editor sends the declared nodes and the edges as `source|type|target` strings

   (§6.1). Work in progress
    autosaves in the browser until then.

The React Flow edge `id` is the `source|type|target` string itself, so duplicate edges can't exist
on the canvas.

### 5.2 Mode B — CSV file import

For sites with many devices, or relationships that already live in a spreadsheet or asset
register, the operator uploads a CSV file instead of drawing the graph.

**File format.** One edge per row, with a required header row:

```csv
source,type,target
powermeter/schneider/schneider-a/pm009,MEASURES,miner/whatsminer/whatsminer-a/wm041
powermeter/schneider/schneider-a/pm009,CONTROLS,miner/whatsminer/whatsminer-a/wm041
cooling/acme/cdu-a/cdu-c2a,COOLS,container/acme/container-a/c2
container/acme/container-a/c2,CONTAINS,miner/whatsminer/whatsminer-a/wm041
```

- The header must be exactly `source,type,target`. Values are trimmed; blank lines are skipped.
An optional `# revision:` line may come before the header (§5.4).
- `source` and `target` are Kernel device IDs (§3.1) or asset IDs (§3.2); `type` is a merged edge
type (§4).
- Duplicate rows collapse into one edge.
- **No metadata columns.** Device metadata comes from the Kernel (§3.1); a file with any other
column is rejected.
- **Assets come in a second file.** When edges name assets, the upload carries a nodes file next to
the edges file, one declared node per row. A row for a device ID sets only its `owner`.
  ```csv
  id,class,name,owner
  asset/loop/l1,loop,L1,site-cooling-lead
  asset/pump/p3,pump,P3,site-cooling-lead
  ```
- **The files are the complete set**, the same as an editor publish: edges and assets in the graph
but not in the files are deleted.

**Flow.**

1. **Start from the current graph.** The operator exports the current edges to CSV (§5.4), edits

   the file, and re-uploads it. The export's revision becomes the import's `baseRevision`. For a
    first load on an empty graph, the operator writes the file from scratch.
2. **Dry run.** The upload goes to `POST /import?dryRun=true`. The app turns each row into a

   `source|type|target` string and runs the same validation as publish (§6.3). The response lists
    errors by row number, plus the diff: edges added, removed and unchanged. Nothing is written.
3. **Confirm.** The operator reviews the diff and re-submits without `dryRun`. The app publishes

   through the same transaction as the editor (§6.3); a stale `baseRevision` gets `409`.

The whole file is rejected if any row fails validation; there is no partial import.

### 5.3 Mode C — Upload a drawing or sheet, agent drafts

For sites whose relationships already live in a single-line diagram, a piping drawing or a
spreadsheet that is not in the Mode B format. The operator uploads the file as it is. An agent
reads it and drafts the nodes and edges. A person reviews the draft and publishes it; the agent
never publishes.

**Accepted files.**

| File                    | Examples                                      | How it is read                                                                                                                                                                                        |
| ----------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sheet (CSV, XLSX)       | Asset register, breaker schedule, rack layout | The agent reads the header and a sample of rows and proposes a column mapping: which columns name the two ends, and which edge type a row means. The app applies the mapping to every row itself, so no row is written by the model. |
| Drawing (PDF, PNG, JPG) | Single-line diagram, P&ID, container layout   | The agent reads each page and lists the equipment and the connections it sees, with the page each one came from.                                                                                      |

**What a draft holds.**

- **Proposed edges**, each a `source|type|target` string with the place it came from (file, and
page or row).
- **Proposed assets**, each with a class and a name. The owner is left for the person to fill in.
- **Unmatched names:** names in the file that match no Kernel device and that the agent did not
class as an asset.

**Rules.**

- **Additions only.** A drawing usually covers part of a site, so a draft never removes anything.  
It is laid over the current graph, and edges already published are marked as unchanged. If needed, purge existing graph and re-upload. 
- **The file stays on the site box.** The model that reads it runs locally. The file and the draft
are kept until the draft is published or discarded, then deleted; the graph keeps only nodes and
edges, as in the other modes.

**Flow.**

1. **Upload.** The file goes to `POST /drafts`, which returns a draft ID. Drafting runs in the

   background; `GET /drafts/:id` returns its status and, when done, its content.
2. **Review.** The draft opens on the Mode A canvas, over the current graph. Proposed nodes and

   edges are drawn as pending, each showing where in the file it came from. The person accepts,
    changes or rejects each one, resolves the unmatched names and gives each new asset an owner.
    The draft can also be downloaded as CSV in the Mode B format, to finish in a sheet.
3. **Publish.** The accepted items are published from the editor through the same transaction as

   Mode A (§6.3), with the same validation and revision check. Nothing reaches the graph before
    this step.

### 5.4 Export to CSV

The published graph can be exported to CSV from any mode: an **Export CSV** button in the
visual editor, and the download step of the import flow. Both call `GET /export?format=csv`.

```csv
# revision: 9f2c1e
source,type,target
container/acme/container-a/c2,CONTAINS,miner/whatsminer/whatsminer-a/wm041
cooling/acme/cdu-a/cdu-c2a,COOLS,container/acme/container-a/c2
powermeter/schneider/schneider-a/pm009,CONTROLS,miner/whatsminer/whatsminer-a/wm041
powermeter/schneider/schneider-a/pm009,MEASURES,miner/whatsminer/whatsminer-a/wm041
```

- **Same format as import.** The exported file can be re-imported unchanged, so export → edit →
import is a lossless round trip.
- **Revision on the first line.** A `# revision:` comment line carries the revision the export was
taken at. On import, the app reads it as `baseRevision` unless the caller passes one explicitly.
It is the only comment line the importer accepts.
- **Sorted** by `source`, then `type`, then `target`, so two exports of the same graph are
byte-identical and diff cleanly in version control.
- **Published graph only.** Unpublished canvas work isn't exported, and neither is device metadata
(§3.1).
- **Nodes file.** `GET /export?format=csv&file=nodes` returns the declared nodes in the import  
format of §5.2.

---

## 6. Output and storage

### 6.1 Published output

All modes publish the declared nodes and the complete edge set as `source|type|target` strings,
plus the revision they were based on. The editor sends this JSON directly; CSV import builds it
from the files' rows; a Mode C draft is published from the editor once reviewed. Node positions, viewport and styling are not part of the output.

```json
{
  "baseRevision": "9f2c1e",
  "nodes": [
    { "id": "asset/loop/l1", "class": "loop", "name": "L1", "owner": "site-cooling-lead" }
  ],
  "edges": [
    "cooling/acme/cdu-a/cdu-c2a|COOLS|asset/loop/l1",
    "asset/loop/l1|COOLS|container/acme/container-a/c2",
    "powermeter/schneider/schneider-a/pm009|MEASURES|miner/whatsminer/whatsminer-a/wm041",
    "powermeter/schneider/schneider-a/pm009|CONTROLS|miner/whatsminer/whatsminer-a/wm041",
    "container/acme/container-a/c2|CONTAINS|miner/whatsminer/whatsminer-a/wm041"
  ]
}
```

- Each string splits on `|` into exactly three parts. Device IDs never contain `|`; validation
rejects anything that doesn't split cleanly.
- The string is also the edge's identity everywhere: in the diff, in the database's uniqueness rule
and in exports.
- `nodes` lists every asset, and any device whose `owner` differs from the site default.
- Devices that aren't part of any edge aren't sent; a `Device` node exists in the graph only once
it has a relationship. Such a device is reported as unplaced (§9).
- `revision` is a hash of the sorted nodes and edge set, computed by the app. Each published
revision is kept in the revision log (§10.1).

### 6.2 Graph model

Three things only: device nodes, asset nodes and typed relationships between them.

| Element           | Fields                                                    | Rules                                                               |
| ----------------- | --------------------------------------------------------- | ------------------------------------------------------------------- |
| **Node** `Device` | `id`, `metadata` (§3.1), `origin: observed`, `owner`      | `id` unique; text-searchable on `id` and `metadata`                 |
| **Node** `Asset`  | `id`, `class`, `name`, `origin: declared`, `owner` (§3.2) | `id` unique; text-searchable on `id`, `class` and `name`            |
| **Relationship**  | `type` (one of §4), `updatedBy`, `updatedAt`              | Directed from `source` to `target`; unique per `source|type|target` |

Mapping from edge output to storage:

| Edge string part         | Stored as                                                         |
| ------------------------ | ----------------------------------------------------------------- |
| `source`                 | Start node, matched by node `id`                                  |
| `type`                   | Relationship type                                                 |
| `target`                 | End node, matched by node `id`                                    |
| Publishing user and time | `updatedBy`, `updatedAt` on relationships created in that publish |

### 6.3 Publish

The same transaction serves every mode:

1. **Check the revision.** Hash the current edge set; if it doesn't match `baseRevision`, someone

   published first and the caller gets `409`.
2. **Validate.** Every endpoint is a device returned by `GET /devices` or an asset in `nodes`; the

   type is in the merged edge-type config (§4); no self-loops. Every asset has a known class, an
    owner and at least one edge.
3. **Apply the diff.** Upsert endpoint `Device` nodes with their `id` and `metadata`, and `Asset`

   nodes with their fields. Compare the submitted strings with the stored ones; delete relationships
   and assets that are gone and create new ones with `updatedBy` and `updatedAt`. Unchanged
   relationships aren't touched.
4. **Record.** Append the published nodes and edges to the revision log (§10.1).
5. **Respond** with the new revision and the diff. The app rebuilds the agent outline (§7) in

   memory and runs the map checks (§9).

**Authoring routes** (under `/apps/topology/`):

| Route                           | Used by | Purpose                                                                                           |
| ------------------------------- | ------- | ------------------------------------------------------------------------------------------------- |
| `GET /edge-types`               | All     | Merged edge types (§4)                                                                            |
| `GET /graph`                    | All     | Declared nodes, edge strings and revision; `?revision=` returns a past one (§10.1)                |
| `GET /revisions`                | All     | The list of published revisions, with user and time                                               |
| `GET /checks`                   | All     | Open fix-the-map tasks (§9)                                                                       |
| `GET /changes`, `POST /changes` | Console | The change log (§10.2)                                                                            |
| `POST /validate`                | Mode A  | Validate an edge set without writing                                                              |
| `POST /publish`                 | Mode A, C | Publish an edge set (JSON, §6.1)                                                                |
| `POST /import`                  | Mode B  | Upload the edges CSV and, with assets, the nodes CSV; `baseRevision` and `dryRun` as query params |
| `POST /drafts`                  | Mode C  | Upload a drawing or sheet; returns a draft ID (§5.3)                                              |
| `GET /drafts/:id`               | Mode C  | Draft status and content: proposed edges, proposed assets, unmatched names; `?format=csv` to download |
| `DELETE /drafts/:id`            | Mode C  | Discard a draft and its file                                                                      |
| `GET /export`                   | All     | Published edges as JSON, or as CSV with `?format=csv` (§5.4)                                      |

---

## 7. GraphRAG — the graph as agent context

The graph is authored, not extracted by an LLM, so traversals over it give exact, complete answers.
The agent gets it in two layers:

- **Outline**, always in the prompt as a cached prefix: edge types with their rules, device counts
by family, asset counts by class, top-level structure and the revision, in ≤ 2k tokens. The app rebuilds it after each
publish and on start, and holds it in memory.
- **Subgraph context**, per question through `topology_context`, built in four steps:

1. **Link** names, handles and fuzzy matches ("container two", "loop L1") to node IDs with text

   search on device and asset nodes. The LLM never guesses an ID.
2. **Expand** along the edge types the agent picks from the outline, with hop and node caps. A heat

   question about one device follows `COOLS` and `CONTAINS`:
   - walk up `CONTAINS` (0–3 hops), then back along `COOLS` to find the device's coolers;
   - from each cooler, walk forward along `COOLS` and down `CONTAINS` (0–3 hops) to find up to 200
   peers of the same family.
3. **Enrich** the returned devices with their relevant metrics from the Kernel, fetched at call

   time and never stored in the graph, plus contract hints and the `rules` of every type crossed.
    Every node also gets its `origin` and a `visibility` (below).
4. **Pack**: rank by distance and anomaly, collapse peers into statistics, stop at the token budget,

   stamp the revision, and use short handles with a name map at the end. Nodes that are not
    `observed` are always listed, never collapsed away.

**Visibility.** A node with no readings is not a healthy node. Each node in a result says how its
state is known:

| `visibility` | Meaning                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `observed`   | A device whose last reading is recent, within a few of its poll intervals                                                         |
| `inferred`   | An asset, or a silent device, with at least one observed device directly connected to it; its state is read from those neighbours |
| `blind`      | No readings of its own and no observed neighbour. Its state is unknown                                                            |

The agent is told to treat `blind` as unknown, never as normal.

Example, *"Why is wm041 running hot?"* (~150 tokens):

```text
topology rev 9f2c1e · types COOLS, CONTAINS · linked: wm041
wm041 (miner, observed) in c2 · cooled by cdu-c2a (via l1, c2) · measured and controlled by pm009
  temperature_out 91 °C (limit 85) HIGH · temperature_in 44 °C · fans normal
cdu-c2a (cooling, observed) supply_temp 31 °C (normal ≤ 27) HIGH · cools c2 (104 devices)
l1 (loop, declared, inferred) between cdu-c2a and c2 · no readings of its own
peers under cdu-c2a (103): temperature_in median 43 °C, 97 above 40 °C
rule [COOLS]: most devices cooled by one unit run hot → the cooling unit is the likely cause
names: wm041=miner/whatsminer/whatsminer-a/wm041 · cdu-c2a=cooling/acme/cdu-a/cdu-c2a · l1=asset/loop/l1 · ...
```

---

## 8. MCP tools

The MCP server generates one tool per context route in `mdk-plugin.json`, namespaced by app ID
([hld-app-node-plugins.md](./hld-app-node-plugins.md) §8). Each tool runs a fixed, parameterised
traversal; there is no raw-query tool, so agents, including small local models, never write queries.

| Tool                | Input                                                | Returns                                                |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| `topology_outline`  | —                                                    | The outline for the current revision (§7)              |
| `topology_find`     | `query`, `family?`, `class?`                         | Matching devices and assets with IDs and metadata      |
| `topology_context`  | `deviceIds?` or `query?`, `types[]`, `budgetTokens?` | Packed subgraph context (§7)                           |
| `topology_traverse` | `deviceId`, `types[]`, `direction`, `depth?`         | Exact device set by hop, with counts beyond the cap    |
| `topology_impact`   | `deviceId`, `command`                                | Devices affected downstream, checked before any action |

- **Limits:** lists cap at 50 with totals; `budgetTokens` defaults to 1,500, max 4,000.
- **Freshness:** every result carries `topologyRevision`; the agent re-reads the outline when it changes.
- **Node IDs:** every `deviceId` input also accepts an asset ID. Results mark each node's `origin`
and `visibility` (§7).
- **Access:** agent roles get read access to these routes only. Results are filtered by the
caller's `devices` `resourceNames`; an asset is shown to any caller who can read the topology
routes. Labels are escaped as data, and rules come only from the edge-type config (§4).

---

## 9. Map checks

A declared map goes stale unless something checks it. The app compares the map with what the
Kernel and the Workers report, and turns every mismatch into a fix-the-map task for the node's
owner (§3.3). The checks run at start, after every publish and when the Kernel's device list
changes.

| Check                             | Mismatch                                                                                 | Found by                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Unplaced device                   | A Kernel device that is in no edge                                                       | Comparing `GET /devices` with the graph                           |
| Mapped, nobody reports            | A device node the Kernel no longer lists, or an asset whose `visibility` is `blind` (§7) | The graph, the device list and last reading times                 |
| Failing together, sharing nothing | Several devices show the same symptom at the same time and share no ancestor on the map  | The Brain Agent Harness, when it groups findings (harness HLD §4) |

- **A task names the node, the mismatch and the owner.** It closes by itself when a later publish
or a returning device removes the mismatch.
- **Tasks are listed** in the editor and through `GET /checks`. They never block a publish.
- **A check changes nothing in the graph.** Only a person's publish does.

---

## 10. Revision history and change log

### 10.1 Revision history

Every publish appends the full set of declared nodes and edges, with its revision, user and time,
to an append-only log (Hypercore) under the app's `config.dataDir`.

- **Read a past map.** `GET /graph?revision=<rev>` returns the map as it was. The MCP tools always
read the current revision.
- **Consumers store the revision they used.** A detector finding (detector HLD §7) and a harness
context pack both carry it, so each can be replayed against the map as it was.

### 10.2 Change log

The site changes in ways the map does not show: a power budget, a firmware update, maintenance on a
loop. Each such change is logged against the nodes it touched, so a later fault can be read next to
what changed before it.

| Field              | Content                                                                              |
| ------------------ | ------------------------------------------------------------------------------------ |
| `id`, `at`, `by`   | Identity, time and the user who logged it                                            |
| `kind`             | `power_budget`, `firmware`, `maintenance`, `swap`, `move` or `other`                 |
| `nodes`            | The device and asset IDs it applies to; a container or loop stands for what it holds |
| `description`      | One line in plain words                                                              |
| `topologyRevision` | The map revision at the time                                                         |

- **Who writes it.** An operator, in the console or through `POST /changes`. A report closed with a
swap or a move (harness HLD §7.2) adds an entry by itself, and opens a fix-the-map task so the
map follows the work.
- **Who reads it.** The console, and the Brain Agent Harness, which puts the recent changes on a
finding's nodes into its context pack (harness HLD §5.4).
- **Stored** in an append-only log (Hypercore) next to the revision history.

**Deferred: automatic before and after.** Measuring a change against machines it did not touch is
not in the first version. What the measurement needs is kept from the first version, so a change
made now can still be measured later:

- **The change**, in this log, with the nodes it touched and the time.
- **The map at that time**, in the revision history (§10.1). It gives the machines the change
touched and the comparable ones it did not.
- **The raw telemetry on both sides of the change.** Raw readings are kept for at least 90 days
(R-2). The deferral depends on this: without the raw readings there is nothing to measure.
- **Open: changes older than 90 days.** A change can be measured only while its raw readings
exist. Whether to keep raw readings longer, or to copy the readings around each logged change the
way evidence is copied for a finding (R-3), is not decided.

