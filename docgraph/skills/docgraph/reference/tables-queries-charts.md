# Data tables, queries and charts

Use these whenever a page would otherwise hold a list or a number that goes
stale: an ADR index, a roadmap, "open work by owner", a release checklist.

On an **HTML page** each live block is an empty marker `<div>`; DocGraph
fills it when the page is shown.

```html
<div data-docgraph-table="budget"></div>
<div data-docgraph-query="open-decisions"></div>
<div data-docgraph-chart="roadmap-gantt"></div>
```

In a **Markdown page** the same three go in as fenced blocks (never raw
HTML, which is shown as text):

````markdown
```docgraph-query
open-decisions
```

```docgraph-query
SELECT Title, status, start, end FROM pages WHERE type = 'epic' ORDER BY start
```

```docgraph-chart
type: gantt
query: roadmap-epics
label: Title
start: start
end: end
color: status
```

```docgraph-table
budget
```
````

- `docgraph-query` holds a saved query id (`id: open-decisions` also works)
  or one `SELECT … FROM <table or source> [WHERE …] [GROUP BY …] [ORDER BY …]
  [LIMIT n]`, the query editor's SQL mode. It is compiled, never run as SQL,
  and nothing is written. The dialect, which also serves `docgraph query`:
  column and source names as they are shown (`FROM tasks`, `FROM pages`),
  `'single-quoted'` values, `=`, `<>`, `<`, `<=`, `>`, `>=`, `LIKE '%x%'`
  (= contains), `NOT LIKE`, `IS NULL`, `IS NOT NULL`; `AND`s or `OR`s but
  not both; `COUNT(*)`, `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX` with
  `AS label` and one `GROUP BY`; `@today` and `@today+7d` as values.
- `docgraph-chart` takes `type:` (`bar`, `line`, `area`, `pie`, `scatter`,
  `gantt`), one of `query:` / `table:`, `label:` (the column to label by),
  then as needed `y:`, `color:` (a series column), `start:` / `end:` (Gantt),
  `title:`, `stacked:`, `legend:`, `unit:`, `height:`.
- `docgraph-table` holds a table id.
- A fence that does not parse shows an error box in its place saying what is
  wrong; a SELECT that names an unknown column renders "unknown query" and
  says why in the app log.

The id names a file under `.docgraph/tables/`, `.docgraph/queries/` or
`.docgraph/charts/`. The same marker can sit on any number of pages.

## Which one

| You have | Use |
|---|---|
| Rows that exist nowhere else (budget lines, candidates, a risk register) | **Data table** |
| A list of pages, tasks, mentions or links the vault already contains | **Saved query** over a vault source |
| "Pages of type X whose property Y points at a page whose…" | **Pattern query** |
| Pages reached by following links from one page | **Graph query** marker |
| A count, a trend or a timeline | **Chart** over a table or a query |
| Pages matching a property filter, with property columns | **Properties view** marker |

Do not build a data table that mirrors pages (one row per ADR). The pages are
the data: query them (the `pages` source has a column per declared key).

## Data tables

A typed table the user can edit in place.

- Open: `create_table`, `add_column`, `insert_row`, `update_row`; read with
  `list_tables`, `get_table_schema`, `query_table`.
- Closed: write `.docgraph/tables/<id>.json` (`file-shapes.md`).

Column types: `text`, `number`, `boolean`, `date`, `select` (with `options`),
`relation` (a row of another table), `note` (a vault page — renders as a link
and can be joined), `mention` (a name, without `@`), and formula columns.

Use a `note` column to tie a row to its page (a roadmap row to its epic page)
and a `mention` column for a person. Rows then show on that page's Links panel
and that person's page.

## Saved queries

A filtered, sorted, optionally grouped view over **one source**: a table, or
the vault's own data.

- Open: `save_query` (then embed its id); `query_source` runs one ad hoc
  without saving, which is how you check a query before embedding it.
- Closed: write `.docgraph/queries/<id>.json` (`file-shapes.md`).

**The tools and the file spell three things differently.** This page shows
the file form.

| | In a query file | In `save_query` / `query_source` arguments |
|---|---|---|
| All or any | `"match_mode": "all"` | `"match": "all"` |
| Sort | `{ "column": "due", "descending": true }` | `{ "column": "due", "dir": "desc" }` |
| Empty checks | `"op": "empty"`, `"op": "not_empty"` | `is_empty` and `is_not_empty` are also accepted |

A file with an operator it does not know fails to load as a whole.

### Vault sources

| Source | One row per | Columns worth knowing |
|---|---|---|
| `tasks` | task | `task`, `done`, `assignees`, `assigned_by`, `due`, `start`, `tags`, `status`, `priority`, `path`, `note` |
| `files` | note | `title`, `path`, `folder`, `modified` |
| `pages` | note | the `files` columns plus `type`, `types`, `page_date` and **one column per key the ontology declares** (`status`, `owner`, `start`, …): a page's properties side by side |
| `properties` | page property | `key`, `value`, `type`, `types`, `page_date`, `path`, `note` |
| `links` | link | `from`, `to`, `rel`, `kind` |
| `people` | `@mention` occurrence | `person` (resolved: group by this), `name` (as written), `kind`, `with`, `line`, `path` |
| `entities` | name | `name`, `kind`, `mentions`, `notes`, `page` (no `note` column) |
| `tags` | tag on a note | `tag`, `path` |
| `blocks` | line of an HTML page, per property | `text`, `key`, `value`, `type`, `section`, `path` |
| `follow_ups` | follow-up | `kind`, `text`, `when`, `bucket`, `with`, `path` |
| `timeline` | dated event | `day`, `kind`, `label` (the event), `title` |
| `vault_health` | problem found | `kind`, `path`, `detail`, `suggestion` |
| `insights` | thing worth a look | `kind`, `path`, `other`, `score`, `detail` |
| `statements` | fact | `subject`, `predicate`, `object`, `since`, `until` |

Every source except `entities` has `note`, a link back to the page. Filters
and sorts accept a column's id or its shown name, but `select` needs the
exact id and fails on anything else, so when unsure run `query_source` once
and read the header. A query returns at most 50 rows unless grouped.

### Filters

Each filter is a column, an operator and a value. Operators: `equals`,
`not_equals`, `contains`, `not_contains`, `starts_with`, `lt`, `lte`, `gt`,
`gte`, `empty`, `not_empty`. All filters are joined by **all** or by **any**,
never a mix.

Special values:

| Value | Becomes |
|---|---|
| `@today`, `@today+7d`, `@today-30d` | a date worked out each time the query runs |
| `@page.path`, `@page.folder`, `@page.title` | the page the query is embedded in |
| `@page:<key>` | that page's property, e.g. `@page:project` |

`@page:` values let **one** query serve many pages: "decisions for this
project" embedded on every project page. Such a query has an answer only on a
page: run ad hoc with `query_source` it reports "needs a page", which is not
a failure.

### The `properties` source is one row per page **and key**

To list pages of a type, filter on `key` and on `types` (a page's type and
every type it extends, written `|decision|adr|`):

```json
{ "source": "properties",
  "filters": [
    { "column": "key",   "op": "equals",   "value": "status" },
    { "column": "types", "op": "contains", "value": "|decision|" }
  ],
  "match_mode": "all",
  "select": ["note", "value", "page_date"],
  "sort": [{ "column": "page_date", "descending": true }] }
```

That gives each decision with its status and date. One query returns **one**
property per page. For several properties side by side use the `pages`
source, whose columns are the declared keys.

### Useful queries for project docs

| Question | Source and filters |
|---|---|
| Open tasks for one person | `tasks`: `done` equals false, `assignees` contains `sam` |
| Due this week | `tasks`: `done` equals false, `due` gte `@today`, `due` lte `@today+7d` |
| Decisions for this project page | `properties`: `key` equals `project`, `value` equals `@page.title`, `types` contains `\|decision\|` |
| Epics with their dates and status (a roadmap, a Gantt) | `pages`: `type` equals `epic`; select `title`, `status`, `start`, `end` |
| ADR index with status, date and owner | `pages`: `types` contains `\|decision\|`; select `title`, `status`, `page_date`, `owner` |
| Pages missing required keys | `vault_health`: `kind` equals `missing_required` |
| Follow-ups due | `follow_ups`: `bucket` not_equals `done` (`bucket` is one of `overdue`, `today`, `week`, `later`, `undated`, `done`) |
| Everything blocked | `blocks`: `key` equals `status`, `value` equals `blocked` |
| Blocked, and by what | `blocks`: `key` equals `blocked-by`; select `text`, `value`, `note` (the line, what blocks it, its page) |
| Work per owner (chart) | `tasks`, group by `assignees`, count. A task with two owners forms its own group ("sam, lena") |

## Pattern queries

Find every way a set of facts holds at once. Rows of *thing · relation ·
thing*; the same `?name` in two rows joins them. Up to six rows.

```json
"graph": {
  "match": [
    ["?decision", "type", "decision"],
    ["?decision", "project", "?project"],
    ["?project", "owner", "?owner"]
  ],
  "where": [["?project", "status", "=", "active"]],
  "return": ["?decision", "?project", "?owner"]
}
```

"Decisions on active projects, with each project's owner." A thing is `?name`
(anything), a page (file name or path), an `@name`, a type or a kind. The
relation is `type`, a link relation, or a property key. Returned things become
columns that link to their notes.

- Open: run one with `query_source` (`pattern`) or `run_graph_query`; save
  it with `save_query` and a `graph` argument holding the same `match` /
  `where` / `return` block, then embed the id it returns.
- Closed: a saved query whose `source` is `graph` with the block above
  (`file-shapes.md`).
- At most six rows and four returned things.

## Graph query marker (no file, inline)

Pages connected to a page by links, recomputed on every view:

```html
<div data-docgraph-graph-query='{"direction":"in","title":"Pages that link here"}'></div>
<div data-docgraph-graph-query='{"seed":"Roadmap/Q4.html","direction":"in","rel":["parent"],"depth":2,"title":"Everything under Q4"}'></div>
<div data-docgraph-graph-query='{"tags":["security"],"title":"All pages tagged #security"}'></div>
```

Fields, all optional: `seed` (omit for "this page"), `direction` (`in`, `out`,
`both`), `depth` (1–3), `rel` (relations to follow), `where` (property
filter), `tags`, `render` (`"graph"` draws a small graph instead of a list),
`title`.

This is the cheapest way to make a hub page: an epic page showing its
features is `{"direction":"in","rel":["parent"]}`.

## Properties view marker (no file, inline)

A table of pages matching a property filter, with property columns:

```html
<div data-docgraph-properties='{"where":{"type":"decision"},"columns":["status","date","owner"],"title":"Decisions"}'></div>
```

`where` conditions must all match, and each is an **exact** match on the
stored value: `{"type":"decision"}` does not list pages typed `adr` even when
`adr` extends `decision`. Name the type the pages really carry, or use the
`properties` query with `types contains |decision|`, which does follow
subtypes. Read-only, at most 200 rows. For one type this is the simplest
index.

## Charts

Bar, line, area, pie, scatter, or **Gantt** over a table or a saved query.
Grouped query results chart directly: the group is the x axis, the aggregate
the y axis.

- Open: `create_chart` (`title`, `kind`, `source_type` of `table` or `query`,
  `source` id, `x`, and `y` — or `start` and `end` for a Gantt); it returns
  the id to embed.
- Closed: write `.docgraph/charts/<id>.json` (`file-shapes.md`), or configure
  the chart inline on its marker:

```html
<div data-docgraph-chart data-source="query" data-source-id="work-per-owner"
     data-kind="bar" data-x="Assignees" data-y="Tasks" data-title="Open work by owner"></div>
```

Inline attributes: `data-source` (`table` or `query`), `data-source-id`,
`data-kind`, `data-x`, `data-y`, `data-series`, `data-start`, `data-end`
(Gantt), `data-title`, `data-stacked`, `data-legend`, `data-unit`. A marker
missing a required one is rejected, not drawn.

A **Gantt** needs a label and two dates in one row: a saved query over the
`pages` source gives exactly that (`type` equals `epic`, select `title`,
`start`, `end`, `status`). Chart it with `x` = `Title`, `start` = `start`,
`end` = `end`, `series` = `status` (`file-shapes.md` has the file). The epics'
own page properties drive it, so nothing is kept twice. Open, `create_chart`
over the saved query; closed, write the query file and the chart file.

## A dashboard page

```html
<h1>Project home</h1>

<h2>Roadmap</h2>
<div data-docgraph-chart="roadmap-gantt"></div>

<h2>Decisions</h2>
<div data-docgraph-properties='{"where":{"type":"decision"},"columns":["status","date","owner"]}'></div>

<h2>Due this week</h2>
<div data-docgraph-query="due-this-week"></div>

<h2>Needs attention</h2>
<div data-docgraph-query="missing-required"></div>
```

Check every query returns rows before you embed it (`query_source`), and that
every id you embed exists.
