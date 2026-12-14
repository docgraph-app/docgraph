# Adopting a repository's existing documentation

Most projects already have documentation in their own shape: a README, a
`docs/` folder, ADRs in MADR or Nygard form, a CHANGELOG, a roadmap, design
notes. DocGraph can read all of it as it is. Adopting means **adding the
sidecar that tells DocGraph what the documents are and how they connect,
without rewriting any of them.**

## Rules

1. **Nothing of theirs changes.** No existing file is renamed, moved or
   edited. Front matter stays. New things: `.docgraph/`, the session log
   (SKILL.md §4; in their `sessions/` folder if one exists, else create
   `Sessions/`), a `Home.html` only if the user wants one, and later the
   documents the user asks for. One exception, because their conventions
   win: when their rules keep an index of documents (a `STATUS.md` table,
   a README list) and you add a document, append its row.
2. **Their words win.** If they call decisions "RFCs", the type is `rfc`
   (extending `decision`); if their statuses are `Proposed / Accepted /
   Deprecated`, those are the choices. Do not rename their vocabulary into
   the template's.
3. **Everything inferred is marked** with `"adopted": true` in the page's
   properties, so one query lists what came from you and the user can review
   or remove it.
4. **Unsure means ask**, in one message with every open question, before
   writing the sidecar. Do not guess a status. A status you can READ is not
   a guess: the first status word on the status line ("Accepted —
   implemented" → `accepted`); a line that is a milestone sentence ("M1–M4
   shipped") sets no `status`. Make `status` optional, never required, on
   an adopted type: the documents were not written to the rule.

## Steps

1. **Survey.** List the folders and read the README and anything named like
   an index, ADR, decision, roadmap, changelog, guide, spec, design,
   runbook, retro, meeting. Note the conventions: how a decision records its
   status and date (front matter `status:` / `date:`, a `Status:` line, a
   `## Status` section, the file name `0007-…`), how documents refer to each
   other (relative links, wikilinks, "see ADR 12"), who is named and how.
2. **Vocabulary → `.docgraph/ontology.json`.** Only additions: a type per
   kind of document they have that you can tell from its folder, name or
   first lines — `adr` extends `decision`; `rfc`, `runbook`, `retro`,
   `design`, `spec`, `guide`, `plan`, `review` as needed — with `choices`
   for the status words they use, and `session` for your logs (declaring
   these is part of adopt, not "inventing silently"). Leave the long tail
   untyped (reports, ledgers, glossaries, backlogs, vision pieces) and say
   so; the user can type them in the Properties panel. Any relation their
   text uses that the built-ins lack goes in as a proposal in the report,
   not into the file. `required: []` is valid. Reference: `ontology.md`,
   shapes in `file-shapes.md`.
3. **Pages → `.docgraph/properties.json`.** For every document you could
   classify: `type`, and what the document itself states — `status`, `date`
   (from front matter, a line, or the file name), `owner` when it names one,
   and the relations the text states as **page properties holding the other
   page's path** (`properties.md`), since you may not edit the text to add
   a typed link: "Supersedes ADR 3" / "Superseded by 0012" → `supersedes`
   on the newer page; "Builds on", "Depends on", "Extends" → `depends-on`;
   "Amends", "Amended by" → `amends` on the amending page; "Relates to",
   "See also" → `related`; "Context: ADR 11" → nothing.
   Only a whole document counts ("the X section of ADR 48" is prose). A
   target that no longer exists is listed in the report, not written.
   Duplicate numbers are typed as they are and listed. Plus
   `"adopted": true`. A document you cannot classify gets nothing.
4. **Names → `.docgraph/entities.json`** for the non-person names
   (services, teams, vendors) the documents write as `@mentions`. Documents
   that use no mentions get no file. The owner's `@name` for the pages YOU
   write comes from `CLAUDE.md`, a people page, or the git author; if none
   says, ask.
5. **A way in.** Offer a `Home.html` (not required): decisions with their
   status from the `pages` source, open work, follow-ups, what the checks
   found — queries only, nothing typed out. Shape: `template/software-project/Home.html`.
6. **Check.** `docgraph lint <folder> --json` before and after. Errors in
   documents you may not edit (their broken links) are theirs: report the
   count, do not fix them, and compare the two runs so your own work added
   none. Every page you typed shows no `missing_required`; every path in
   `properties.json` exists. `git` is not needed; without a repository the
   `code` key and the drift insight simply do nothing.
7. **Report**: the connect report (SKILL.md §5) with three extra lines —
   documents recognised per type, what was left untyped and why, the
   questions still open — and the one line for the repository's
   `CLAUDE.md`:

   ```markdown
   ## Project documentation
   The documentation in `docs/` is a DocGraph vault; use the `docgraph` skill
   to read, write, review and track it.
   ```

## What adopt does not do

- It does not convert Markdown to HTML, split files, or add links to prose.
- It does not type a document it cannot recognise; the user can type it later
  in the Properties panel.
- It does not touch git-ignored or generated folders (`node_modules`, build
  output, `target`).
