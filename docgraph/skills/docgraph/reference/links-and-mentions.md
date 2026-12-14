# Links, embeds, mentions, tags, dates

Everything here is plain text in the file, so it survives outside DocGraph
and is found by search.

## Links

| | Markdown | HTML |
|---|---|---|
| To a page | `[[Auth service]]` or `[label](Engineering/Auth%20service.md)` | `<a href="../Engineering/Auth%20service.html">the auth service</a>` |
| With a label | `[[Auth service\|auth]]` | link text |
| To a heading | `[[Auth service#Token rotation]]`, `[[#Heading on this page]]` | `href="Auth%20service.html#token-rotation"` |
| To one block | `[[Auth service#^rot1]]` | `href="Auth%20service.html#rot1"` |

- **Wikilinks** resolve by file name across the whole vault, ignoring case,
  then by a declared alias. They work in `.md` only. A wikilink can point at
  an `.html` page: `[[Roadmap]]` finds `Roadmap.html`.
- A wikilink to a note whose name contains a dot (`[[Release 0.1.0]]`) does
  not resolve: the last part is read as an extension. Keep dots out of note
  file names (`Release 0-1-0.md`) and show the dotted name as the label:
  `[[Release 0-1-0|Release 0.1.0]]`.
- **HTML links** are relative to the linking file, or vault-absolute starting
  with `/`. Encode spaces as `%20`.
- A link to a page that does not exist is a **broken link** (Markdown: drawn
  dimmed, offered as "create"). Create the page, or list it as a wanted note.
- Block ids: Markdown ends the block with a space and `^id`
  (`…rotated weekly. ^rot1`); HTML uses `id="rot1"` on the element.
- External links are ordinary `https://` links.

## Typed links

The relation says **why** the link exists (`ontology.md` lists the relations
and how to choose).

Markdown — braces straight after the link, no space:

```markdown
This decision [[0003 Session storage]]{rel=supersedes} and
[[Auth service]]{rel=depends-on}. Background: [the RFC](specs/rfc-12.md){rel=source}.
Two at once: [[Notes]]{rel="source related"}.
```

Markdown front matter — for relations of the whole note. The value holds
wikilinks, a path to a file DocGraph opens (relative to the note, or
vault-absolute with a leading `/`), or a Markdown link. A bare word
(`depends-on: Auth`) is read as text, not a link:

```markdown
---
depends-on: [[Auth service]]
parent: ["[[Roadmap]]", "[[Q4 goals]]"]
related: [../adr/0008-layout.md, "/docs/setup.md"]
supersedes: "[ADR 1](0001-x.md)"
---
```

HTML:

```html
<a href="0003%20Session%20storage.html" rel="supersedes">ADR 0003</a>
<a href="../Roadmap/Q4.html" rel="parent">Q4 roadmap</a>
```

- Write the link on the page that depends, supersedes or belongs. Never both
  directions.
- `parent` builds the hierarchy: a feature's page links `parent` to its epic,
  an epic's to the roadmap. Hub pages then need no hand-kept list.
- Open: `set_link_rel` types existing links to a target (HTML pages only).

## Embeds

| | Markdown | HTML |
|---|---|---|
| A whole note | `![[Glossary]]` | `<div data-docgraph-embed="Product/Glossary.html"></div>` |
| One section | `![[Glossary#Tokens]]` | `<div data-docgraph-embed="Product/Glossary.html#Tokens"></div>` |
| One block | `![[Glossary#^def1]]` | `…#def1` |
| An image | `![[img/flow.png\|400]]` | `<img src="img/flow.png">` |
| A whiteboard | `![[Boards/Architecture.wb]]` | `<div data-docgraph-flow="Boards/Architecture.wb"></div>` |

HTML embed paths are **vault-relative** (no leading `../`). Embeds are one
level deep and read-only. Embed instead of copying a definition into three
documents.

Embedding one **section of an HTML page** needs an `id` on that heading, in
lowercase with hyphens (`<h2 id="tokens">Tokens</h2>`); without it the embed
shows "No "Tokens" in this note". Headings of a `.md` target get their ids
automatically.

## Mentions: `@name`

A mention says "this line involves this person or thing". It feeds the
Mentions panel, the name's own page, hover cards and the `people` and
`entities` query sources.

```markdown
@sam and @lena agreed to move @auth-service off @Ledgerline by Q1.
```

- A name is one token: no spaces. Join words with `-` or `_`. **Use whichever
  the vault already uses for that name**, character for character
  (case is ignored).
- Each name has a **kind**: `person` unless set otherwise. Kinds for other
  things (`organisation`, `place`, `project`, or ones the vault adds such as
  `service`, `team`, `vendor`) are stored in `.docgraph/entities.json`
  (`file-shapes.md`). Open, the user sets a kind in the Mentions panel.
- Not a mention: inside code, inside link text, in the middle of a word
  (`user@example.com`), or straight after a bracket or quote: `(@sam)` is
  not read. Put a space before the `@`. A name starts with a letter.
- In a task line, `@name` means **assigned to** (`tasks-and-follow-ups.md`).
  Elsewhere it is only a mention.
- A name that matters gets a page: a note whose `type` is the name's kind
  and which carries a property **named after the kind** holding the name:
  `"type": "person", "person": "sam"`, or for a kind the vault added,
  `"type": "service", "service": "crawler"`. Declare the kind as a note
  type too, so the page's type is part of the vocabulary. Everything mentioning the name then collects there, and
  the mention opens that page.
- At most 100 mentions **of one name** are indexed per page (2,000 in all);
  a name written after a frequent one is still indexed. A page past a limit
  gets an `index_limit` warning in Problems and `docgraph lint`, naming the
  counts. On a long register, a repeated "who" (the author of every row)
  reads better as a line property than as `@` on each row.
- Before introducing a name, check what exists: `list_people`, or search the
  vault for `@`. Two spellings of one person split their history.

When to mention: the first time a person, team, service or vendor appears in
a section, and on every line that assigns, decides or records something about
them. Not on every repetition in running prose.

## Tags: `#tag`

```markdown
Rotation moves to weekly. #security #auth/tokens
```

- Inline tags are text in the file. `#a/b` nests.
- A page can also declare tags without writing them in the text: Markdown
  front matter `tags: [security, auth]`; HTML
  `<meta name="keywords" content="security, auth">`; or a `tags` page
  property.
- Tags are for **themes that cut across types** (security, performance,
  onboarding). Do not tag what a type or a property already says: no
  `#adr`, no `#accepted`.
- Reuse existing tags (`list_tags`). A theme that deserves its own
  explanation becomes a `concept` page.

## Dates: `@@date`

```markdown
Agreed in the review on @@2026-11-06. Cut-over is @@2026-12-01T09:00.
```

- Always absolute, ISO form. Never `@@tomorrow`: resolve it yourself.
- A bare `@@date` **dates the text**. It shows on the Timeline and Calendar.
  It is not a deadline; a deadline is `due:@@date` in a task.

## Aliases

Other names a page answers to (so `[[Plan B]]` finds it):

- Markdown: `aliases: [Plan B, The Plan]` in front matter.
- HTML: `<meta name="docgraph:aliases" content="Plan B, The Plan">` in the
  head.

## What front matter does in Markdown

Only these keys are read: `tags`, `aliases`, `dir`, `lang`, `ai`, `sticky`,
and keys named after a relation (or its reverse name, such as
`superseded-by`) whose values hold wikilinks, paths or Markdown links.
**Anything else is ignored**: `type:`,
`status:` and `owner:` in front matter do nothing. Use page properties.
