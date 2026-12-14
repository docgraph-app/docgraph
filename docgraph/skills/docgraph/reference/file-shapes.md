# File shapes

Read this when you write files with the app **closed**, or need the exact
shape of something. With the app open, the tools write the `.docgraph/` files
for you; do not edit them by hand then.

```
<vault>/
  Home.html, ADRs/…, Product/…           notes (.html, .md), boards (.wb)
  .docgraph/
    properties.json        page properties
    ontology.json          types, relations, kinds, typed keys (optional)
    entities.json          the kind of each non-person @name (optional)
    tables/<id>.json       data tables
    queries/<id>.json      saved queries
    charts/<id>.json       reusable charts
    AGENTS.md              the vault described for agents, when present
```

Leave every other file under `.docgraph/` alone. All JSON is UTF-8, and a
file that does not parse is ignored as a whole, so validate before you save.

## An HTML page

A full document with **explicit `<head>` and `<body>`**. Without them, tables,
queries, charts and diagrams on the page do not render.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Token rotation</title>
    <meta name="keywords" content="security, auth" />
    <meta name="docgraph:aliases" content="Key rotation" />
  </head>
  <body>
    <h1>Token rotation</h1>
    <p>Owned by @sam. Part of <a href="../Roadmap/Auth%20hardening.html" rel="parent">Auth hardening</a>.</p>

    <h2>Work</h2>
    <ul>
      <li data-docgraph-task="0" data-docgraph-p-status="todo">Rotate the signing keys @sam due:@@2026-11-20</li>
    </ul>

    <h2>Decisions</h2>
    <div data-docgraph-graph-query='{"direction":"in","rel":["parent","depends-on"],"title":"Linked here"}'></div>
  </body>
</html>
```

- Headings `<h1>`–`<h6>` drive the outline, collapsible sections and search
  chunks. One `<h1>`.
- Plain semantic HTML. Your own `<style>` is allowed and kept. `<script>` is
  off by default and must not be needed for the page to read well.
- No property values in the page: they go in `properties.json`.

## A Markdown note

```markdown
---
tags: [security, auth]
aliases: [Key rotation]
supersedes: [[0003 Session storage]]
---

# 0007 Token rotation

Decided on @@2026-11-06 with @sam and @lena. Depends on
[[Auth service]]{rel=depends-on}.

- [ ] Rotate the signing keys @sam from:@lena due:@@2026-11-20 #security

> [!WARNING]
> Old tokens stop working at cut-over.
```

Only `tags`, `aliases`, `dir`, `lang`, `ai`, `sticky` and relation keys whose
values hold wikilinks, paths or Markdown links are read from front matter. `type`, `status` and the rest go in
`properties.json`.

## `.docgraph/properties.json`

One object: vault-relative path → that page's properties.

<!-- shape: properties -->
```json
{
  "ADRs/0007 Token rotation.md": {
    "type": "decision",
    "status": "accepted",
    "date": "2026-11-06",
    "owner": "sam",
    "project": "Atlas",
    "follow-up": "2026-12-01"
  },
  "Roadmap/Auth hardening.html": {
    "type": "project",
    "status": "active",
    "owner": "sam",
    "start": "2026-11-01",
    "end": "2026-12-15"
  }
}
```

- Paths use `/`, are case-sensitive, have no leading slash, and include the
  extension.
- Merge into the existing object. Never drop entries you did not write, and
  never touch keys that start with `docgraph:` or entries ending in `/`
  (folders).
- Dates are strings (`YYYY-MM-DD`, or `YYYY-MM-DDTHH:MM`); lists are arrays of
  strings; people are names without `@`.

## `.docgraph/ontology.json`

Optional. When absent, the built-in vocabulary applies. When present, the
built-in entries are added back on open, so a file holding **only your
additions** is valid.

<!-- shape: ontology -->
```json
{
  "version": 1,
  "types": {
    "adr": { "extends": "decision", "required": ["status"], "optional": ["date", "owner"], "choices": { "status": ["proposed", "accepted", "superseded", "rejected"] }, "icon": "scale" },
    "epic": { "required": ["status"], "optional": ["start", "end", "owner"], "icon": "flag" }
  },
  "entities": {
    "service": { "aliases_rule": "aliases", "merge_threshold": 0.9 }
  },
  "relations": {
    "implements": { "inverse": "implemented-by", "weight": 1.0, "class": "link" }
  },
  "properties": {
    "end": { "type": "date" },
    "owner": { "type": "text", "range": "person" }
  },
  "rules": []
}
```

- `types.<name>`: `required` and `optional` key lists, `extends`, `icon`
  (a Lucide icon name), `template`, and `choices` — the allowed values of a
  key on that type, e.g. `"choices": { "status": ["proposed", "accepted"] }`.
  Declare them for any type whose `status` is not the task list. Built in:
  `document` (`draft`, `in-review`, `final`) — `"extends": "document"` gives a
  spec or guide that lifecycle — and `decision` (`proposed`, `accepted`,
  `rejected`, `superseded`).
  `"orphan_ok": true` marks a type whose pages are reached through a query,
  not a link (a session log listed on a hub): the orphan check skips them
  and every type that `extends` it.
- `relations.<name>`: `inverse`, `weight`, `class` (`"link"` for a relation
  written on links), optional `domain`, `range`, `max`.
- `properties.<key>`: `type` (`text`, `number`, `date`, `bool`, `list`), and
  `range` — `person`, another kind, or `type:<note type>`. An unknown `type`
  value makes the **whole file** fall back to the built-in set.
- `rules`: inference rules, each one to four `if` rows and one `then` row of
  *thing · relation · thing*; `?name` stands for anything. A rule never
  writes to a note: what it finds shows as an inferred fact.
- `status_roles`: what a `status` value means, which sets its colour and
  which notes count as unfinished. Five roles: `not-started`, `active`,
  `waiting`, `finished`, `dropped` (`none` = neutral). Built in: `todo`,
  `proposed` are not-started; `draft`, `in-progress`, `active` are active;
  `blocked`, `on-hold`, `in-review` are waiting; `done`, `final`, `accepted`,
  `published` are finished; `cancelled`, `rejected`, `superseded`,
  `deprecated`, `archived` are dropped. When a type's `choices` use other
  words, add them, lower-case: `"status_roles": { "reviewed": "waiting" }`.

  ```json
  { "name": "attends-means-works-on",
    "if": [["?m", "type", "meeting"], ["?m", "attendees", "?p"], ["?m", "project", "?proj"]],
    "then": ["?p", "works-on", "?proj"] }
  ```

  Every relation and key a rule names must be declared (`works-on` here is
  one the vault added); `type` and `kind` always work.
- Add vocabulary only with the user's agreement.

## `.docgraph/entities.json`

The kind of each name that is not a person. Names are lowercase.

<!-- shape: entities -->
```json
{
  "organisation": { "names": ["ledgerline"] },
  "service": { "names": ["auth-service", "billing-api"] }
}
```

Names are matched after lowercasing only, so a hyphen and an underscore make
two different names: copy the spelling used in the notes. Use a kind
that is built in (`organisation`, `place`, `project`) or declared under
`entities` in the ontology; an undeclared kind is accepted here but has no
page type or filter.

## `.docgraph/tables/<id>.json`

<!-- shape: table -->
```json
{
  "id": "roadmap",
  "name": "Roadmap",
  "columns": [
    { "col_id": "c1", "name": "Epic", "type": "note", "position": 0 },
    { "col_id": "c2", "name": "Start", "type": "date", "position": 1 },
    { "col_id": "c3", "name": "End", "type": "date", "position": 2 },
    { "col_id": "c4", "name": "Status", "type": "select", "position": 3, "options": ["Planned", "In progress", "Done"] },
    { "col_id": "c5", "name": "Owner", "type": "mention", "position": 4 }
  ],
  "rows": [
    {
      "id": "r1",
      "position": 0,
      "data": { "c1": "Roadmap/Auth hardening.html", "c2": "2026-11-01", "c3": "2026-12-15", "c4": "In progress", "c5": "sam" },
      "created_at_ms": 1793577600000,
      "updated_at_ms": 1793577600000
    }
  ],
  "created_at_ms": 1793577600000,
  "updated_at_ms": 1793577600000
}
```

- `id` equals the file name and is what `data-docgraph-table="roadmap"`
  names. Lowercase letters, digits and hyphens.
- `col_id`s are stable handles (`c1`, `c2`, …); row `data` is keyed by them.
  Never renumber existing columns.
- A `note` cell holds a vault path. A `mention` cell holds a name without
  `@`. A `select` cell holds one of `options`.
- Timestamps are milliseconds since 1970.

## `.docgraph/queries/<id>.json`

Over a vault source:

<!-- shape: query -->
```json
{
  "id": "due-this-week",
  "name": "Due this week",
  "table": "",
  "source": "tasks",
  "filters": [
    { "column": "done", "op": "equals", "value": false },
    { "column": "due", "op": "gte", "value": "@today" },
    { "column": "due", "op": "lte", "value": "@today+7d" }
  ],
  "match_mode": "all",
  "sort": [{ "column": "due", "descending": false }],
  "select": ["task", "due", "note"],
  "limit": 20,
  "joins": [],
  "group_by": null,
  "aggregates": [],
  "created_at_ms": 1793577600000,
  "updated_at_ms": 1793577600000
}
```

Over a table, `"table"` is the table id, there is no `"source"`, and columns
are named by `col_id`:

<!-- shape: query -->
```json
{
  "id": "roadmap-open",
  "name": "Roadmap: not done",
  "table": "roadmap",
  "filters": [{ "column": "c4", "op": "not_equals", "value": "Done" }],
  "match_mode": "all",
  "sort": [{ "column": "c2", "descending": false }],
  "select": ["c1", "c2", "c3", "c4"],
  "limit": null,
  "joins": [],
  "group_by": null,
  "aggregates": [],
  "created_at_ms": 1793577600000,
  "updated_at_ms": 1793577600000
}
```

Grouped, for a chart:

<!-- shape: query -->
```json
{
  "id": "work-per-owner",
  "name": "Open work by owner",
  "table": "",
  "source": "tasks",
  "filters": [{ "column": "done", "op": "equals", "value": false }],
  "match_mode": "all",
  "sort": [{ "column": "Tasks", "descending": true }],
  "select": [],
  "limit": null,
  "joins": [],
  "group_by": "assignees",
  "aggregates": [{ "func": "count", "column": null, "label": "Tasks" }],
  "created_at_ms": 1793577600000,
  "updated_at_ms": 1793577600000
}
```

A pattern query: `"source": "graph"` plus a `graph` block:

<!-- shape: query -->
```json
{
  "id": "decisions-active-projects",
  "name": "Decisions on active projects",
  "table": "",
  "source": "graph",
  "filters": [],
  "match_mode": "all",
  "sort": [],
  "select": ["decision_note", "project_note", "owner_note"],
  "limit": 50,
  "joins": [],
  "group_by": null,
  "aggregates": [],
  "created_at_ms": 1793577600000,
  "updated_at_ms": 1793577600000,
  "graph": {
    "match": [
      ["?decision", "type", "decision"],
      ["?decision", "project", "?project"],
      ["?project", "owner", "?owner"]
    ],
    "where": [["?project", "status", "=", "active"]],
    "return": ["?decision", "?project", "?owner"]
  }
}
```

`match_mode` is `"all"` or `"any"`. Aggregate `func`: `count`, `sum`, `avg`,
`min`, `max`. `op` is one of `equals`, `not_equals`, `contains`,
`not_contains`, `starts_with`, `lt`, `lte`, `gt`, `gte`, `empty`,
`not_empty` — any other spelling makes the whole file fail to load. `select`
takes exact column ids. Special values are in `tables-queries-charts.md`.

## `.docgraph/charts/<id>.json`

<!-- shape: chart -->
```json
{
  "id": "work-per-owner-chart",
  "title": "Open work by owner",
  "kind": "bar",
  "source": { "type": "query", "id": "work-per-owner" },
  "encoding": { "x": "Assignees", "y": "Tasks" },
  "display": { "legend": false }
}
```

A Gantt names the label column as `x`, two date columns as `start` and `end`,
and optionally a column to colour by as `series`. Here over a `pages` query
(`type` equals `epic`, select `title`, `status`, `start`, `end`):

<!-- shape: chart -->
```json
{
  "id": "roadmap-gantt",
  "title": "Roadmap",
  "kind": "gantt",
  "source": { "type": "query", "id": "roadmap-epics" },
  "encoding": { "x": "Title", "start": "start", "end": "end", "series": "status" },
  "display": { "legend": true }
}
```

`kind`: `bar`, `line`, `area`, `pie`, `scatter`, `gantt`. `source.type`:
`table` or `query`. `encoding` names result columns **by their shown name**
(a table column's `name`, an aggregate's `label`; a `pages` key column is
named by its key).

## A whiteboard (`.wb`)

Prefer `create_board` (it lays the board out). By hand, only small boards:

<!-- shape: board -->
```json
{
  "type": "docgraph.flow",
  "version": 1,
  "nodes": [
    { "id": "gateway", "type": "infra", "position": { "x": 0, "y": 0 }, "data": { "label": "Gateway", "kind": "gateway", "style": "tile" } },
    { "id": "auth", "type": "infra", "position": { "x": 260, "y": 0 }, "data": { "label": "Auth service", "kind": "service", "style": "tile" } },
    { "id": "auth-page", "type": "noteLink", "position": { "x": 260, "y": 180 }, "data": { "label": "Auth service", "link": "Engineering/Auth service.html" } },
    { "id": "adr7", "type": "noteLink", "position": { "x": 520, "y": 180 }, "data": { "label": "ADR 0007", "link": "ADRs/0007 Token rotation.md" } }
  ],
  "edges": [
    { "id": "e1", "source": "gateway", "target": "auth", "sourceHandle": "r", "targetHandle": "l", "type": "smoothstep", "markerEnd": { "type": "arrowclosed" }, "label": "verify" }
  ],
  "viewport": { "x": 100, "y": 60, "zoom": 1 }
}
```

- Keep the `viewport` offset shown above: at `0, 0` the first node sits
  under the board's tool panel.
- Node ids are unique within the board. Space nodes about 260 apart
  horizontally and 180 vertically.
- Give every edge a `sourceHandle` and `targetHandle` — `t`, `b`, `l` or `r`,
  the side of the node it leaves and enters (`r` → `l` for left-to-right).
  Without them the line loops around the nodes.
- A `noteLink`'s `link` is a vault-relative path. It is what makes the board
  show up in that page's backlinks.
- ERD `table` nodes and their column-anchored edges are intricate: use
  `create_board` for those.

## Ids and names

- Table, query and chart ids: lowercase, digits, hyphens; unique within their
  folder; the file is `<id>.json`.
- File names may contain spaces. In HTML `href`s encode them as `%20`; in
  wikilinks, property keys, markers and `noteLink`s write them as they are.
- Never rename a table id or a note by editing files: every marker, query,
  chart and cell that names it would have to change too. Ask the user to do
  it in DocGraph.
