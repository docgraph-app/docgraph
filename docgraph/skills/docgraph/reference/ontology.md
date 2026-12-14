# Ontology: the vault's vocabulary

The ontology says which kinds of note exist, which keys each kind carries,
which relations a link can have and what a name can be. It is what turns
"files with links" into "decisions that depend on services owned by people".

- Stored in `.docgraph/ontology.json`. **If the file is absent, the built-in
  set below applies** and nothing else is declared.
- Open: read it with `get_ontology`. It can only be changed by the user in
  **Settings → Organize → Ontology**; there is no tool that edits it.
- Closed: you may add entries to the file (shape in `file-shapes.md`), but
  only after the user agreed to the new vocabulary.

## Built in (always present, cannot be removed or renamed)

**Note types**

| Type | Requires | Usually has |
|---|---|---|
| `project` | | `status` (`proposed`, `active`, `on-hold`, `done`, `cancelled`), `owner`, `health`, `sponsor`, `team`, `client`, `start`, `target-date`, `priority` |
| `decision` | | `status`, `follow-up` |
| `meeting` | | `date`, `attendees` |
| `person` | `person` | `aliases` |
| `organisation` | `organisation` | `aliases` |
| `place` | `place` | `aliases` |
| `daily` | | `date` |
| `concept` | | `concept` (the tag it stands for), `aliases`, `same-as` |
| `source` (a book, article, talk, paper) | | `author`, `url`, `published` |
| `area` (an ongoing responsibility) | | `owner` |
| `clip`, `email`, `transcript`, `agent-memory` | | |

**Link relations** (the `rel` of a link)

| Relation | Reverse | Meaning | Special |
|---|---|---|---|
| `parent` | `child` | this page is part of / belongs under that one | chains: part of a part is part of the whole |
| `depends-on` | `required-by` | this needs that | chains |
| `blocks` | `blocked-by` | this holds that up (it cannot move until this is done) | chains; a to-do waiting on an open one shows "blocked by …" |
| `next` | `previous` | that is the step right after this one | does not chain; a loop is listed in Problems; a sequence numbers its steps |
| `supersedes` | `superseded-by` | this replaces that | pages still linking to the old one are flagged |
| `source` | `cited-by` | this is based on / cites that | |
| `amends` | `amended-by` | this changes part of that, which stays in force | does not chain; with `supersedes`, a pair it links is never reported as a contradiction |
| `related` | `related` | see also | both ways |
| `contradicts` | `contradicts` | these disagree | both ways; listed in Problems |
| `broader` | `narrower` | between `concept` pages only | chains |

**Lines, not only notes.** Any relation can point at one line of a note
(`notes/plan.md#^ship`, `plan.html#ship`) and can be stated BY a line: a
to-do's or a line's property (`{blocked-by=spec.md#^api}`,
`data-docgraph-p-next="plan.html#deploy"`), or a typed link inside a to-do,
list item or heading. A typed link in a plain paragraph is the note's. Two
lines of one note can relate (a runbook's steps); that never makes the note
relate to itself. A relation value may list several targets:
`blocked-by: a.md#^x, b.md`. Give the line an id first — ` ^id` at the end
of a Markdown line, `id="…"` on the HTML element (DocGraph does it when a
person picks a line); never invent a `#@…` address. `relates-to` is read as
`related`, `prev` as `previous`; write the real names.

`about` (this page is about that concept) is **not** a link relation and is
refused as a `rel`. It is inferred: once a tag has a `concept` page, every
page carrying that tag is about the concept. So to say "about", tag the page.

A vault may list more "usually has" keys per type than the table above (its
own `ontology.json` wins). Any page can carry any key; the lists only drive
hints.

**Entity kinds** (what an `@mention` can be): `person`, `project`,
`organisation`, `place` (plus `tag` and `date`, which are not mentions). The
user can add kinds such as `team`, `service`, `vendor`, `client`.

**Typed keys** (a property whose value points at something):
`person`, `owner`, `attendees` → a person; `project` → a page typed `project`;
`author` → a person; `follow-up` → a date.

## What the ontology gives you for free

- **Inferred facts.** `A parent B` also reads `B child A`. `A depends-on B`
  and `B depends-on C` gives `A depends-on C`. A page typed `one-on-one` that
  `extends` `meeting` is also a meeting. You state one direction once.
- **Checks.** A typed page missing a required key is a `missing_required` row
  in `vault_health` and a hint in the Properties panel. It never blocks a
  save.
- **Typed keys become graph edges.** `owner: sam` links the page to Sam.
- **Pattern queries** join these facts (`tables-queries-charts.md`).

## Choosing a type

1. Use an existing type if one fits. An ADR **is** a `decision`. A product or
   workstream **is** a `project`.
2. If the vault declares a subtype (`adr` extending `decision`), use it.
3. A page with no natural type can stay untyped only if it is an index or
   hub; anything describing a real thing gets one.
4. New type needed? Propose: name (lowercase, hyphens), what it `extends`,
   required keys, usual keys. Wait for a yes.

## Choosing a relation

Ask "if the other page changed, what would happen to this one?"

| Answer | Relation |
|---|---|
| This one may be wrong without it | `depends-on` |
| This one cannot move until it is done | `blocked-by` (or `blocks`, written on the other one) |
| It is the step right after this one | `next` |
| This one took its place | `supersedes` |
| This one changes part of it, the rest still stands | `amends` |
| This one is a piece of it | `parent` (written on the piece, pointing at the whole) |
| This one quotes or builds on it | `source` |
| They say opposite things | `contradicts` |
| Nothing, they are just near each other | `related`, or a plain link |

Direction matters: write the link **on the page that depends, supersedes or
belongs**, pointing at the other. Never write both directions; the reverse is
inferred. When the page's text cannot be edited (adopted documentation), the
same relation goes in as a page property holding the other page's path
(`properties.md`).

## Proposing new vocabulary

Put it in the connect report, one line each:

```
Proposed type: `epic` (requires `status`; usually `start`, `end`, `quarter`)
Proposed relation: `implements` ↔ `implemented-by` (a feature implements an epic)
Proposed kind: `service` (for @auth-service, @billing-api)
```

Until it is accepted, use the nearest built-in (`parent` for "implements" is
acceptable; a plain link is not).
