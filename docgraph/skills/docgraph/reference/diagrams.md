# Diagrams: Mermaid, whiteboards, sketches

| Tool | For | Who writes it | Lives in |
|---|---|---|---|
| **Mermaid** | a flow, sequence, state machine or small ER diagram **inside one document** | you, as text | the document |
| **Whiteboard** (`.wb`) | a **system-level** view: architecture, ERD, roadmap map, dependency map, org chart | you, through `create_board` | its own file, embedded where needed |
| **Sketch** (`.excalidraw`) | freehand thinking, rough UX, workshop boards | the user | its own file |

Rule: Mermaid by default. A whiteboard when the diagram is about more than one
document or will be edited by hand later. Never a sketch unless the user asks.

## Mermaid

Markdown — a fenced block:

````markdown
```mermaid
sequenceDiagram
  Client->>Gateway: request + token
  Gateway->>Auth: verify
  Auth-->>Gateway: claims
```
````

HTML — a `<pre>` with the marker attribute; the text between the tags is the
whole definition:

```html
<pre data-docgraph-mermaid>flowchart LR
  Client[Client] --> Gateway[Gateway]
  Gateway --> Auth[Auth service]</pre>
```

- It renders read-only. No click handlers, no scripts, no network.
- In HTML, a raw `<` in the source (class diagram `<|--`) must be escaped as
  `&lt;`. If a diagram needs many, write that document in Markdown.
- Keep one idea per diagram and under about fifteen nodes. Past that, it is a
  whiteboard.
- Mermaid nodes are not links. Name the pages in the sentence before or after
  the diagram, as links, so the diagram's subject is connected.
- A flowchart or ER diagram can become an editable whiteboard: ⌘K → **Mermaid
  diagram → whiteboard** writes the note's first such diagram as
  `Boards/<note>.wb` (nodes, labels, arrows, ER columns and cardinalities;
  other diagram types are refused). Ask the user to run it; then link the
  board's nodes to their pages.
- Mermaid has its own `gantt`. Use it only for a static illustration. A
  roadmap that should track real dates is a Gantt **chart** over a table
  (`tables-queries-charts.md`).

## Whiteboards

An `infra` node's `kind` is one of: server, service, container, function,
worker, database, cache, store, warehouse, search, lb, gateway, cdn,
firewall, dns, proxy, boundary, queue, topic, eventbus, stream, auth, idp,
secrets, user, users, mobile, webclient, external, task, milestone,
approval, timer, document, report, email, presentation, payment, budget,
growth, target, order, campaign, idea.

Any node can carry a `link` to a note — a service tile, a box, an ER table,
not only a `noteLink` node. `create_board` / `edit_board` take `link` on any
node; by hand it is `data.link` (vault-relative). A linked node shows an open
button and counts as a link from the board to that page, so "which boards
mention the auth service" works through the page's backlinks.

A board is a canvas of nodes and edges, saved as a `.wb` file (JSON). Node
types:

| Type | For |
|---|---|
| `infra` | a system part with an icon: `service`, `database`, `queue`, `gateway`, `cache`, `external`, `users`, … |
| `table` | an ERD table with columns, primary and foreign keys |
| `shape` | flowchart shapes: `rectangle`, `round-rectangle`, `diamond`, `cylinder`, … |
| `noteLink` | **a card that links to a vault page** |
| `text`, `label` | captions |

Frames group nodes (by domain, by team, by quarter).

**`noteLink` is what connects a board to the vault.** The board then appears
in that page's backlinks and in the graph, and a rename keeps the link. An
architecture board should carry a `noteLink` to the page of each service it
shows and to the ADRs that shaped it. A board with no `noteLink` is a picture;
with them it is part of the knowledge.

### Writing a board

- **Open**: `create_board` (nodes, edges, frames; **layout is automatic, never
  send coordinates**), `read_board`, `edit_board` (`add_node`, `remove_node`,
  `relabel`, `recolor`, `connect`, `disconnect`, `add_frame`; untouched nodes
  keep their positions). The `docgraph` skill in this plugin has the complete
  procedure, including deriving an ERD from a codebase.
- **Closed**: a `.wb` file needs a position for every node and there is no
  layout step. Write a Mermaid diagram in the document instead, and list
  "board to create" in the connect report. Only write a `.wb` by hand for a
  small board (under ten nodes) on a simple grid (`file-shapes.md`).

### Embedding a board in a document

| Markdown | HTML |
|---|---|
| `![[Boards/Architecture.wb]]` | `<div data-docgraph-flow="Boards/Architecture.wb"></div>` |

The page shows a snapshot; clicking opens the editor. The snapshot is made
when the board is saved in DocGraph's editor, and is dropped whenever the
`.wb` file changes — so after `create_board`, `edit_board` or a hand edit the
page shows a placeholder until the user opens the board once. Say so in the
report.

### What to draw for a software project

| Board | Nodes | Link to |
|---|---|---|
| System context | `infra`: users, the product, external systems | the vision page, vendor pages |
| Architecture | `infra` per service, store and queue; frames per domain | each service page, the ADRs behind each choice |
| ERD | `table` per entity, edges per foreign key | the data spec |
| Roadmap map | `noteLink` per epic, frames per quarter, edges for dependencies | the epic pages themselves |
| Dependency map | `noteLink` per component | the component pages |

Regenerate ERD and architecture boards from the code when it changes, with
`edit_board`, so hand-made positions survive.

## Sketches

Excalidraw files the user draws. You do not author them. You can reference
one: `![[Sketches/Onboarding flow.excalidraw]]` in Markdown. If the user asks
for a rough visual, offer Mermaid or a whiteboard.
