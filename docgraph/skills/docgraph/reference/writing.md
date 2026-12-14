# Long-form writing: a story, a book, a world

Read this when the vault holds a novel, a script, a series, a game world or
any long work made of many pages that are one thing. The software-project
template is the wrong example for it; this page is the right one.

Everything here uses features the other reference files define. What changes
is the vocabulary and the questions the vault must answer: "where does she
appear?", "what does this scene rely on?", "what did the reader already know
by chapter 9?".

## A vocabulary to propose

Nothing below is built in except `person`, `place`, `organisation`, `concept`
and `source`. Propose the rest in one message and wait for a yes
(`ontology.md`); use the writer's own words when they have them ("beat",
"episode", "act").

| Type | Extends | Usually has | For |
|---|---|---|---|
| `character` | `person` | `role`, `status`, `aliases`, `first-appears` | a page per character; requires `person`, the `@name` |
| `place` | (built in) | `aliases` | a page per location; requires `place` |
| `faction` | `organisation` | `aliases` | a house, a temple, an army |
| `chapter` | | `status`, `pov`, `story-date`, `target-words` | one page of the manuscript |
| `scene` | | `status`, `pov`, `place`, `story-date` | a unit inside or below a chapter |
| `thread` | | `status` | a plot line, a mystery, a promise to the reader |
| `idea` | | `status` | something not yet placed in the story |
| `fact` | `source` | `url`, `confidence` | research the story is built on |

- Status choices for `chapter` and `scene`, for example: `idea`, `outlined`,
  `drafted`, `revised`, `final`. Declare them as `choices` on the type.
- `pov` and `first-appears` are typed keys: `pov` with range `person`,
  `first-appears` with range `type:chapter`. A typed key becomes a graph
  edge, so "every chapter from her point of view" is a query, not a search.
- `story-date` is when it happens **in the story**. The page's own `date` is
  when it was written. Keep the two apart.
- A date is ISO (`YYYY-MM-DD`). A story set before year 1, or in an invented
  calendar, cannot use one: keep a number key instead (`story-order`: 10, 20,
  30…) and sort by it, with the story's own date as text.

Relations:

| You want to say | Use |
|---|---|
| This scene is part of that chapter; this chapter of that part | `parent`, written on the piece |
| This scene only works if that one happened first (a setup, a reveal, a death) | `depends-on` |
| This draft replaces that one | `supersedes` |
| This scene is built on that research note | `source` |
| These two pages disagree (a continuity error you have not fixed yet) | `contradicts`; it is then listed in Problems |
| This scene pays off that thread | a relation the vault adds, e.g. `resolves` ↔ `resolved-by`; until accepted, `related` |

`depends-on` chains, so "what breaks if I cut this scene?" is one graph
query over `required-by`.

## Names: mention every time it matters

- A character, place or faction is an `@name`, one token, spelled one way
  (`@mara`, `@harbour`, `@night-watch`). Mention it the first time it
  appears in a scene and on every line that decides something about it.
- Give each name that is not a person its kind in `.docgraph/entities.json`
  (`place`, `organisation`, or a kind the vault added).
- A name that matters gets a page: `type` `character` with `"person":
  "mara"`. Everything mentioning the name collects there.
- Other names for the same one (a title, a nickname, a disguise) are
  `aliases` on that page, never a second `@name`.

## Facts about the world: statements (HTML)

A fact that outlives the scene it is told in is a statement on that line,
not prose only (`properties.md`):

```html
<p data-docgraph-p-subject="mara" data-docgraph-p-rules="veldt"
   data-docgraph-p-since="2031-03-01" data-docgraph-p-source="Research/Succession.html">@mara takes the throne of @veldt.</p>
```

`rules` here is a relation the vault declared. Use statements for who rules,
who serves whom, who knows a secret, where someone lives. `since` and `until`
are what let you ask what was true at a point in the story. When you assert
a fact the writer did not state, add `stated-by` with the value `ai`.

## Chapter order

A book is a folder; its chapters are the pages in it, in the tree's order.

- Number the file names so the default order is the reading order:
  `Manuscript/01 The river.html`, `Manuscript/02 The oath.html`. Leave gaps
  or use two digits; a chapter moved later keeps its links only when it is
  renamed through DocGraph.
- Open: `get_tree_order` reads a folder's order and `set_tree_order` sets it
  (`names`, top to bottom, exact file names) when the writer does not want
  numbers in the names.
- Each chapter links `parent` to the book's hub page. The hub then lists its
  chapters with a graph query (`{"direction":"in","rel":["parent"]}`) or,
  with columns, a `pages` query sorted by title.
- There is no whole-book view, word total or one-file compile. Do not
  promise them. A single read-through page can embed the chapters one after
  another (`links-and-mentions.md`, Embeds); it is read-only and one level
  deep.

## Scenes as lines, or scenes as pages

| The scene | Model it as |
|---|---|
| is still a line in an outline | a line of the chapter page — a paragraph, or an item of an outline list — with line properties (`status`, `depends-on`, `owner`) |
| has its own text, its own point of view or its own setups | its own page, `type` `scene`, `parent` → its chapter |

An outline of lines is where a **line** `depends-on` does its work (HTML
below; in Markdown each item ends in `{scene-status=drafted}` and takes a
`^oath` block id instead of `id`):

```html
<h2>Act one</h2>
<ul>
  <li id="oath" data-docgraph-p-scene-status="drafted">@mara swears the oath at the @harbour.</li>
  <li data-docgraph-p-scene-status="outlined"
      data-docgraph-p-depends-on="Manuscript/02 The oath.html">The captain reminds her of it. @mara @night-watch
    <ul><li>a beat inside the scene, no property: part of its line</li></ul>
  </li>
</ul>
```

Each line is a `<p>` or an `<li>` of a top-level list whose own tag carries
the property; nested items are lines of their own only when they carry one
too. A list inside a quote or a `<div>` is not read. A line `status` takes only the task values (`todo`, `in-progress`,
`blocked`, `done`, `cancelled`); a writer's own stages go in a key of their
own, such as `scene-status`.

`depends-on` and `blocked-by` on a line take a vault path to a **page**.
Give the line an `id` when another page should link straight to it
(`href="Outline.html#oath"`).

## Prose blocks (HTML)

All are plain elements with a class. No script, nothing to configure.

```html
<p class="docgraph-lead">An opening paragraph set larger than the body.</p>

<p class="docgraph-callout docgraph-callout-note">A note to yourself, beside the text.</p>

<p class="docgraph-factbox">A boxed fact: a date, a measure, a name.</p>

<blockquote class="docgraph-quote">A quotation set apart from the prose.</blockquote>

<p>The bridge was finished by her son.<sup data-docgraph-fn>The plaque names them both.</sup></p>
```

- Callout kinds in HTML: `note`, `tip`, `warning`, `info`, `danger`. In
  Markdown a callout is `> [!NOTE]` and takes more kinds.
- A footnote is written where it is cited; DocGraph numbers it and builds
  the list at the foot of the page.
- Keep the manuscript text clean: planning notes, questions and research go
  in callouts, tasks and follow-ups, not in brackets inside a sentence.

## Open questions, promises, continuity

- A question about the story ("does she know by now?") is a line or page
  `follow-up`, not a task: nobody has to do anything until it is answered.
- Rewriting, checking a date, cutting a scene is a task with an owner and,
  when it has one, a due date.
- A promise made to the reader is a `thread` page. Scenes that set it up
  and pay it off link to it; a thread with setups and no pay-off is then
  one query.
- A continuity conflict you notice and cannot fix now: link the two pages
  `contradicts` and say which line on each. Do not silently pick one.

## Reading the story back (open)

Before writing a scene, read what the vault already says. These answer the
questions a writer asks:

| Question | Tool |
|---|---|
| Where does this character appear? | `mentions_of` (the mention, not the string) |
| What links to this scene, and why? | `list_backlinks`, or `get_note_context` for the sentence around each link |
| What is near this page in the story? | `graph_neighbors` |
| How are these two scenes or people connected? | `shortest_path` |
| What depends on this scene, at any distance? | `run_graph_query` over `required-by` |
| What is in this long chapter? | `get_outline`, then read one section |
| Which chapters are from her point of view? | `query_source` over `pages`, `pov` equals her name |
| What is unanswered? | `query_source` over `follow_ups` |
| Which page did the writer mean? | `find_notes` |

Closed, the same answers come from reading the files and from
`docgraph query` over `pages`, `links`, `people` and `follow_ups`.

## Pages a story vault usually wants

- **A hub** (`Home.html`): chapters with status and point of view (a `pages`
  query), open threads, follow-ups, what the checks found. Queries only.
- **A timeline**: scenes by `story-date`, as a `pages` query sorted by that
  key, or a Gantt when scenes have a start and an end.
- **A cast page**: a properties view of `character` pages with `role` and
  `first-appears`.
- **Templates**: one file per type in the vault's Templates folder
  (`{{title}}` and `{{date}}` are filled in). Open, `list_templates` then
  `create_from_template`; a type that names its template gives new notes
  that `type`.
- **The session log** (SKILL.md §4) still applies: what was written, which
  threads moved, what is open.

## When an existing story folder is adopted

Follow `template/adopt.md`: the writer's Markdown stays as it is, typed and
connected through page properties. New chapters, the outline and the hub are
HTML, because line properties, statements and graph queries need it. Do not
convert their notes to HTML unless they ask.
