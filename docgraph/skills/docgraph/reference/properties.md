# Properties: page, line, statement

Three levels. Pick the lowest one that is true.

| Level | Says something about | Where it is stored | Format |
|---|---|---|---|
| Page property | the whole page | `.docgraph/properties.json` | both |
| Line property | one paragraph, heading, list item or todo | on that element in the page | HTML only |
| Statement | a person or thing named on a line | on that line, with `subject` | HTML only |

## Page properties

**They are not front matter and not in the document.** They live in one
sidecar file that maps each page's vault path to its properties. A value in a
property never appears in the page text or in full-text search.

- Open: `set_property` (path, key, value), `delete_property`,
  `query_properties` (pages by key/value). `get_note_context` shows a page's
  properties.
- Closed: edit `.docgraph/properties.json` (shape in `file-shapes.md`).

```json
{
  "ADRs/0007 Token rotation.md": {
    "type": "decision",
    "status": "accepted",
    "date": "2026-11-06",
    "owner": "sam",
    "project": "Atlas",
    "follow-up": "2026-12-01"
  }
}
```

Value types: text, number, boolean, date (`YYYY-MM-DD`), date and time
(`YYYY-MM-DDTHH:MM`), list (a JSON array of strings).

Keys to know:

| Key | Meaning |
|---|---|
| `type` | the note type (see `ontology.md`). The single most useful property |
| `status` | one of the choices its type declares (`choices` in the ontology). A type that declares none is held to the line list — `todo`, `in-progress`, `blocked`, `done`, `cancelled` — and anything else is reported in Problems |
| `owner`, `person`, `attendees` | people, written without `@` (`"sam"`, `["sam","lena"]`) |
| `project` | the title or file name of a page typed `project` |
| `date`, `start`, `end` | dates |
| `follow-up` | a date, a date and time, or `yes` for "no date" (`tasks-and-follow-ups.md`) |
| `follow-up-with` | who you are waiting on |
| `tags` | a list; counts as the page's tags |
| `aliases` | on person, organisation, place and concept pages |
| `supersedes`, `depends-on`, `parent`, … (any declared relation) | **a typed link written as a property**: the value is the other page's path (`decisions/0003-x.md`), title or file name. It counts as that relation in the graph, backlinks, the `links` source and the inferred facts. Use it when you may not edit a page's text to add a link (adopted documentation); in a page you write, prefer the link in the text |
| `code` | a list of paths **relative to the git root** the page documents (`["src/auth/", "migrations/0007.sql"]`). Plain text: never a vault path, never opened. When a listed path has a git commit newer than the page's last edit, the page shows up in Insights as **Code moved on** |

Rules:

- A key starting with `docgraph:` is the app's own (icons, colours). Never
  write or remove one.
- A folder's entry is keyed with a trailing slash (`"Roadmap/"`). Leave
  folder entries alone.
- Keys are case-sensitive and the vault's existing spelling wins. Check before
  adding `Status` next to `status`.
- When a page is renamed or moved inside DocGraph its entry follows. Renamed
  in the shell, the entry is orphaned: fix the key yourself.

## Line properties (HTML only)

A property on one element, written as `data-docgraph-p-<key>="value"`:

```html
<p data-docgraph-p-status="blocked" data-docgraph-p-owner="paige">Keep the old wiki read-only, or switch it off?</p>

<li data-docgraph-task="0" data-docgraph-p-priority="high" data-docgraph-p-estimate="2"
    data-docgraph-p-depends-on="Engineering/Auth service.html">Rotate the signing keys @sam due:@@2026-11-20</li>
```

Built-in keys:

| Key | Values |
|---|---|
| `status` | `todo`, `in-progress`, `blocked`, `done`, `cancelled` |
| `priority` | `low`, `medium`, `high`, `urgent` |
| `owner`, `assignee`, `assigned-by` | a name, no `@` |
| `due`, `start` | a date |
| `follow-up` | a date, or `yes` |
| `follow-up-with` | a name |
| `estimate` | a number |
| `blocked-by`, `depends-on` | a vault path to a note |
| `source` | a web address or a vault path |

- Use them on paragraphs, headings, quotes, list items and todos. Do not put
  them on table, chart, query, board or embed markers.
- One value per key per line.
- On a todo, the owner and dates are **tokens in the text** (`@name`,
  `from:@name`, `due:@@`, `start:@@`): `assignee`, `assigned-by`, `due` and
  `start` as line properties are refused there (`tasks-and-follow-ups.md`).
  On any other line they are fine.
- Open: `set_block_props` writes them and always asks the user to confirm.
  For a batch, write the HTML yourself instead.
- `completed`, `followed-up` and `created` are written by DocGraph. Do not
  write them.
- A status board or a "blocked items" list is a query over the `blocks`
  source (`tables-queries-charts.md`).

**Markdown has no line properties.** If a document needs them, make it an
HTML page.

## Statements (HTML only)

A typed link or page property is a fact about **its page**. A statement is a
fact about **someone or something else**, on one line:

```html
<p data-docgraph-p-subject="omar" data-docgraph-p-leads="Atlas">@omar now leads @Atlas.</p>

<p data-docgraph-p-subject="owen" data-docgraph-p-works-at="Ledgerline"
   data-docgraph-p-since="2021-03-01" data-docgraph-p-until="2024-05-31"
   data-docgraph-p-confidence="high">@owen worked at @Ledgerline for three years.</p>
```

- `leads` and `works-at` above are examples: they work only in a vault whose
  ontology declares them. Check first; the built-in set has neither.
- `subject` names who or what the line is about. It must sit beside a
  relation or typed key **the ontology declares** (`leads`, `works-at`,
  `owner`). Beside an undeclared key it is ignored and reported.
- Both ends should be written on the line as mentions or links, so a reader
  sees what the data says.
- Qualifiers, once per line: `since`, `until` (dates), `source` (address or
  note), `confidence` (`low`, `medium`, `high`), `stated-by` (`ai` when you,
  not the user, are asserting it; leave it out otherwise).
- A fact that held twice is two lines.
- Use statements for facts that outlive the document: who owns a service, who
  leads a project, which vendor a system uses. Do not use them for ordinary
  prose.

In Markdown, state facts about the page with page properties and `{rel=…}`
links; facts about other things need an HTML page.

## Which level?

| Situation | Level |
|---|---|
| "This ADR is accepted" | page `status` |
| "Step 3 of this plan is blocked" | line `status` |
| "The auth service is owned by Sam" on the auth service's own page | page `owner` |
| "The auth service is owned by Sam", said in a meeting note | statement on that line |
| "Sam must do this by Friday" | a task, not a property |
