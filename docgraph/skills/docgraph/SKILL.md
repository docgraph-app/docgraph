---
name: docgraph
description: Use DocGraph for a project's documentation — read, write, review and track it as a DocGraph vault (ADRs, specs, roadmaps, guides, dashboards, whiteboards). Loads on its own whenever the working folder or its docs/ holds a `.docgraph/` directory, the repository's CLAUDE.md says its docs are a DocGraph vault, or the user mentions DocGraph, a vault, a whiteboard/ERD, backlinks, mentions, page properties, an ontology, a roadmap, a decision log, or asks to set up, organise, review or track project documentation.
---

# DocGraph

A DocGraph vault is a folder of plain `.html` and `.md` files plus a
`.docgraph/` folder of plain JSON. DocGraph reads them and builds backlinks, a
graph, people and topic pages, task and follow-up lists, tables, queries and
charts. **None of that appears unless the documents say what they are and how
they connect.** Your job is not only to write the text. It is to model it, and
to keep it connected while the project goes on.

There is nothing to type and nothing to run. Read what the user asks and do
the matching thing:

| The user asks | You do |
|---|---|
| "Use DocGraph for our docs", "set up / organise the documentation" | §1: adopt what is there, or start a vault in an empty folder |
| Write or change a document (an ADR, a spec, an epic, a guide, a release note…) | §2, then the connect pass (§5) |
| Write a story, a novel, a script, a world (chapters, scenes, characters) | `reference/writing.md` with §2, then the connect pass (§5) |
| "What is the status of…", "what did we decide about…", "review the docs" | §3 |
| "Track this", "remind me", "what is open", "what is due" | §4 |
| A whiteboard, an ERD, an architecture or flow diagram | `reference/boards.md` |
| "Check the docs", "anything broken?" | §5, on the whole vault |

Load a reference file only when you need its syntax:

| Need | Read |
|---|---|
| Types, relations, kinds, what the vault already declares | `reference/ontology.md` |
| Page properties, line properties, statements | `reference/properties.md` |
| Links, typed links, embeds, `@mentions`, `#tags`, `@@dates` | `reference/links-and-mentions.md` |
| Tasks, owners, due dates, follow-ups | `reference/tasks-and-follow-ups.md` |
| Data tables, saved queries, pattern queries, charts, Markdown fences | `reference/tables-queries-charts.md` |
| Mermaid, whiteboards, sketches | `reference/diagrams.md` |
| Drawing boards over MCP (ERD from code, architecture) | `reference/boards.md` |
| A story, a book, a world: characters, chapters, scene order, prose blocks | `reference/writing.md` |
| The HTML page skeleton and every `.docgraph/` file shape | `reference/file-shapes.md` |
| Starting a vault in an empty folder; example pages to imitate | `template/start.md`, `template/software-project/` |
| Adopting a repository's existing documentation | `template/adopt.md` |

## 0. Before anything

1. **Find the vault root**: the folder that holds `.docgraph/`, usually the
   repository's `docs/`. If none exists yet, §1 decides. All paths in links,
   properties and markers are relative to it.
2. **Read `.docgraph/AGENTS.md`** when it exists: DocGraph writes it and it
   is this vault's vocabulary — types, relations, the names in use, tables,
   queries. Reuse what it lists before inventing anything. Without it, read
   `.docgraph/ontology.json` (absent = the built-in set, `reference/ontology.md`)
   and list the folders.
3. **Open or closed.**
   - **Open**: a `mcp__docgraph__*` tool answers and this vault is the one
     open in DocGraph. Write notes as files or with `create_file` (`.html` or
     `.md`), `edit_file` and `append_to_file` (which takes a `heading`). Write
     **properties, tables, queries, charts and boards only through their
     tools** (`set_property`, `create_table`, `save_query`, `create_chart`,
     `create_board`): the app holds those files in memory and can overwrite a
     hand edit. Call `get_authoring_guide` once for HTML pages. Routine
     writes ask the user to approve each one unless **Settings → Connections
     → Agents & MCP → Auto-approve routine edits** is on; every `delete_*`,
     `rename_file`, `move_folder`, `rename_table`, `update_column` and
     `set_block_props` always asks. Say so once, before a batch.
   - **Closed**: no tool answers (a server that is configured but refuses
     the connection counts as closed: say so in one line). Write the files,
     including the JSON under `.docgraph/` (`reference/file-shapes.md`), and
     check your own work with the app's headless checker (§5). Say in your
     report what was and was not checked.
4. **Never write into `.docgraph/` while the app has the vault open**; with
   the app closed, never edit a file the user did not ask you to touch.

## 1. Starting: adopt what is there, or start fresh

- **The folder already holds documents** (a README, `docs/`, ADRs in any
  format, a CHANGELOG, a roadmap): follow `template/adopt.md`. Keep the
  repository's own structure, names and conventions; add only the sidecar
  that lets DocGraph read them. Nothing of theirs is rewritten.
- **The folder is empty**: follow `template/start.md`. The template is the
  example to imitate, not a mould: create what the project needs.
- Either way, end by telling the user to open the folder in DocGraph (Open
  vault) and where to start reading, and add one line to the repository's
  `CLAUDE.md` so later sessions know the docs are a DocGraph vault.

## 2. Writing: choose the feature that says what you mean

| You want to say | Use | Format |
|---|---|---|
| "This is a kind of thing" (an ADR, an epic, a persona) | Page property `type`, a type the ontology declares | both |
| "This thing has a state, an owner, a date" | Page properties (`status`, `owner`, `start`, `end`, `date`) | both |
| "This line has a state, an owner, an estimate" | Line property (`data-docgraph-p-status="blocked"`; Markdown: `{status=blocked}` at the line's end) | both |
| "A needs B" / "A replaces B" / "A is part of B" / "A is based on B" | Typed link: `depends-on`, `supersedes`, `parent`, `source` | both |
| "A and B belong together", no clearer word | Typed link `related`, or a plain link | both |
| "This involves a person, team, service, vendor" | `@mention`, spelled as the vault already spells it | both |
| "This is a fact about that person or thing, not about this page" | Statement line (`subject` + a declared relation or key) | both |
| "This happened on / is about a day" | `@@2026-11-20` in the text | both |
| "Come back to this" | `follow-up` on the page or on the line | both |
| "Someone must do this" | Task with `@owner`, `from:@`, `due:@@` | both |
| "Show everything like this" | Saved query, pattern query or chart — never a typed-out list | HTML marker or Markdown fence |
| "How the pieces fit together" | Whiteboard with nodes linked to their pages | both (embed) |
| "A flow, sequence or state inside one document" | Mermaid | both |
| "This idea recurs across documents" | `#tag`; promote to a `concept` page once it matters | both |
| "Another name for this page" | `aliases` | both |

Three habits that make a vault feel connected:

- **Type the link when you know why you are linking.** A plain link says
  "see also". `depends-on`, `supersedes`, `parent` and `source` are what make
  "what breaks if we change this?" answerable.
- **Mention, do not just name.** "Sam approved it" is prose. "@sam approved
  it" puts the line on Sam's page.
- **Query, do not copy.** A hand-written list of ADRs is wrong the day the
  next ADR lands. A query is never out of date.

**Reuse before inventing.** Use the types, relations, kinds, keys and names
the vault already has; match the existing spelling of every `@name` and
`#tag`. If nothing fits, propose the new word in your report and wait for a
yes. Do not add it to the ontology silently.

**HTML or Markdown.** DocGraph is HTML-first; Markdown works with less:

| | `.html` | `.md` |
|---|---|---|
| Links, typed links, mentions, tags, dates, tasks, Mermaid, embeds, callouts | yes | yes |
| Page properties, page follow-up | yes | yes |
| Data table, saved query, chart on the page | yes | yes, as a fence (`docgraph-query`, `docgraph-chart`, `docgraph-table`) |
| Line properties, line follow-ups, statements | yes | **no** |
| Graph query, properties view on the page | yes | **no** |
| Task `status`, `priority`, `estimate` (so: a status board) | yes | **no** |

Keep a repository's existing Markdown as Markdown. Use `.html` for the
dashboard, a backlog with statuses, anything that needs a status on a line, a
graph query or a properties view. An HTML page is a **full document** with
explicit `<head>` and `<body>` (`reference/file-shapes.md`). Never put raw HTML
in a `.md` file: it is shown as text.

## 3. Reading and reviewing

- Start from `AGENTS.md`, then the Home page, then the pages the question
  names. A page's properties are in `.docgraph/properties.json`, not in the
  page; a Markdown front matter `status:` means nothing to DocGraph.
- **Open**: `get_note_context` (properties, backlinks with their sentence,
  links out) before you read a page's body; `search_vault` for a phrase;
  `query_source` for the facts — `pages` (one row per page, a column per
  declared key: "every ADR with its status and date"), `tasks`, `follow_ups`,
  `vault_health`, `insights`; `run_graph_query` for "which decisions touch
  the auth service"; `list_backlinks`, `graph_neighbors`, `shortest_path`
  and `mentions_of` for how pages and names connect; `get_outline` before
  reading a long page.
- **Closed**: read the files; `docgraph query "SELECT … FROM pages …" <vault>`
  (§5) answers the same questions from a temporary index.
- A review answers, in the user's words: what is decided and current, what
  is superseded, what is open (tasks, follow-ups, wanted notes), and what the
  checks found. It ends with the connect report (§5).

## 4. Tracking: work as a participant

Treat the vault as the shared backlog, from the first session on:

- **Start of a session**: list the open tasks assigned to `@claude` and the
  follow-ups due (`list_tasks` and the Follow-ups data when open; the files
  when closed) and say what you will take.
- **Work for the user** is a task on the relevant page with `@owner`,
  `from:@claude` and a due date — not a sentence in your chat reply.
  Work for you is `@claude from:@<user>`.
- **A decision you record** gets a page `follow-up` date, so it is looked at
  again. Something waiting on a person outside the team gets a line
  follow-up with `follow-up-with`.
- **End of a session**: write `Sessions/<date> <topic>.md` — what changed,
  links to the pages touched, tasks opened and closed.

## 5. The connect pass — before you report

A document is **done** when all six hold:

1. It has a `type`, and every key that type requires.
2. It has at least one **typed** link to another page.
3. Every person, team, service or vendor it names is an `@mention`, in the
   vault's spelling.
4. Nothing it links to is missing — or the missing page is listed in your
   report as a wanted note.
5. A decision has a page `follow-up`. Work for someone is a task with an
   owner.
6. Lists of other documents are queries, not typed-out lists.

How to check:

- **Open**: `validate_page` on each page you wrote (`.html` or `.md`; it
  runs points 1–3 itself); `find_broken_links`; `find_orphans`; `query_source`
  over `vault_health` (`missing_required`) and `insights` (`new_unconnected`,
  `superseded_target`, `belongs_near` on your pages; `wanted_note` and
  `mention_no_page` appear once three and five notes point at the same gap).
  Fix what you can and run them again.
- **Closed**: run the app's headless checker yourself and fix what it
  reports, then apply the six points by reading your own files. The app
  binary is the checker (macOS: `/Applications/DocGraph.app/Contents/MacOS/DocGraph`,
  shortened to `docgraph` below). It reads the folder and writes nothing,
  except `convert`.
  `docgraph --help` prints the forms; **any other invocation starts
  the app**, so never run it bare or with a flag you are unsure of.
  Test for the checker with `docgraph --help`, never by version number: if
  it lists `lint`, `query` and `schema`, the checker is there; if it starts
  the app, it is not. Then skip these commands, apply the six points by
  reading your own files, and say so in the report. `docgraph --version`
  prints the version for the report. Query
  output prints columns in the source's order with their shown names, not
  the SELECT's order.
  - `docgraph lint <vault> [--json]` — broken links, bad or missing sidecar
    JSON, markers and fences naming nothing, undeclared types, missing
    required keys, bad choices, board links to nothing. Exit code 1 on an
    error; orphans and duplicate titles are warnings. A page reached only by
    a query (a session log) is an orphan unless its type says
    `"orphan_ok": true` in `ontology.json`: set that rather than ignore it. `CLAUDE.md`,
    `CLAUDE.local.md`, `AGENTS.md` and `GEMINI.md` are agent files, not
    notes: never orphans and not in `pages` or the graph, though their links
    still count as a way in.
  - `docgraph query "SELECT … FROM <table or source> …" <vault> [--json]`, or
    `docgraph query <saved-query-id> <vault>` — one query over a temporary
    index, so you see a dashboard query's rows before you put it on a page.
    It prints one page (20 rows unless the query sets a limit, at most 50)
    and says `50 of 83 rows` when the page cut it short; add `--all` for
    every row, as when you count. A `LIMIT` sets the page size, as in the
    app, so `--all` goes past it.
    The checker resolves names as the app does: in `people`, `person` is the
    resolved name (case folded, page `aliases`, your merges) and `kind` its
    kind, while `name` is the spelling as written. Count who is mentioned with
    `GROUP BY person`, never `name`. It has no insights (they come from the
    app's own pass): `insights` is empty.
  - `docgraph schema [type] <vault>` — the JSON Schema of a type's page
    properties.
  - `docgraph convert <file|folder> <vault> [--dry-run]` — Markdown notes to
    HTML pages, exactly as the app's Convert to HTML page…: links to them
    are rewritten, their page properties follow, each `.md` goes to the
    Trash. Run `--dry-run` first. It refuses while the app has the vault
    open; then use the `convert_to_html` tool.

End your reply with a short **connect report**:

```
Connect report
- Pages: 4 written, 2 changed
- Links added: 9 (6 typed)   Mentions: @sam, @auth-service, @claude
- Tasks: 3 opened (2 for @sam)   Follow-ups: 1 (ADR 0007, 2026-12-01)
- Left open: wanted note "Rate limiting"; proposed new relation `implements`
- Checked by: validate_page + insights   (or: docgraph lint, app closed)
```

## Changing what exists

- **A decision is replaced.** Write the new decision with a `supersedes` link
  to the old one. On the old page set `status` to the vault's word for
  superseded, remove its `follow-up`, and deal with its open tasks. Re-point
  `depends-on` links from other pages to the new decision.
- **Work is finished.** Tick its tasks and set the page `status` to the
  type's done value; `end` stays the planned date unless the user wants the
  actual one.
- **A line follow-up is answered.** Write the answer on the line and remove
  its `follow-up` and `follow-up-with` keys; nothing else records it.
- **Something is renamed, app closed.** Only when the user accepts a rename
  outside DocGraph. Change every one of: the file name; its key in
  `.docgraph/properties.json`; wikilinks and `href`s to it; `noteLink`s on
  boards; `blocked-by`, `depends-on` and embed paths; `note` cells in tables;
  `project` and other properties that hold its name. For an `@name`: every
  mention, and its entry in `.docgraph/entities.json`. Keep the old name as an
  alias of the page. Then search the vault for the old name once more.

## Rules that prevent damage

- Never invent an id that a tool should give you. Closed, pick short
  kebab-case ids and check no file with that id exists.
- Rename or move a note **through DocGraph** (`rename_file`, or ask the
  user) so links, table cells and properties follow it. A rename in the shell
  breaks them.
- Do not put a property value in the page text to "make it visible", and do
  not add front matter keys hoping they become properties. Properties live in
  the sidecar.
- Do not restyle or rewrite a page you were asked to extend. Read
  `get_note_context` first: other notes may quote its headings.
- A file that is not yours (code, config, someone's prose) is read, never
  edited, unless the user asked for that edit.
