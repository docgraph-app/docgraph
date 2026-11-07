# Starting a vault in an empty folder

`software-project/` beside this file is a complete, small DocGraph vault to
imitate:
folders, a vocabulary, templates, a Home dashboard and six finished example
pages. Use it to start the documentation of a new project, and read its
example pages whenever you need to see what a well-connected page looks like.

## Steps

1. **Target.** The folder the user named, else `docs/` in the repository
   root. If it already holds documents, this is not the procedure: follow
   `adopt.md`. If it already holds a `.docgraph/` folder it is a vault:
   add only what is missing. Never overwrite.
2. **Copy** without replacing anything that exists:

   ```bash
   mkdir -p "<target>" && cp -Rn "<this folder>/software-project/." "<target>/"
   ```

3. **Make it theirs.** The vault is not open in DocGraph yet, so editing its
   files, including `.docgraph/properties.json`, is safe at this point.
   - Ask once for the project's name and the owner's `@name` (one word,
     lowercase, hyphens), unless the conversation already gave them.
   - In `Project.html` set the `<title>` and `<h1>` to the project's name and
     write the opening paragraph. **Keep the file name `Project.html`**:
     every example links to it and carries `"project": "Project"`.
   - Rename `People/Maya.md` to the owner's name and replace the example owner
     `maya` (and `Maya`) with it in every `.md`, `.html` and `.json` file of
     the vault. File names hold spaces, so use a null-separated form:
     `find "<target>" -type f \( -name '*.md' -o -name '*.html' -o -name '*.json' \) -print0 | xargs -0 sed -i '' 's/maya/<owner>/g; s/Maya/<Owner>/g'`. Remove `"example": true` from
     that person page: it is now a real one.
   - If the user also wants a different name for you than `@claude`, replace
     it the same way.
4. **Tell future sessions.** Append to the repository's `CLAUDE.md` (create
   it if absent; skip if the lines are already there):

   ```markdown
   ## Project documentation
   The documentation in `<target>/` is a DocGraph vault; use the `docgraph`
   skill to read, write, review and track it.
   ```

5. **When your own pages exist, remove the examples**: the pages with
   `"example": true` and their `properties.json` entries, the example nodes on `Boards/Architecture.wb`,
   `health-api` in `.docgraph/entities.json`, the "Example pages" section of
   `Home.html` and the `example-pages` query.
6. **Report**: what was created, that the user opens `<target>` in DocGraph
   with **Open vault** and starts at `Home.html`, and that the pages listed
   under "Example pages" on Home are there to be imitated and then deleted.

## What the template declares

| | |
|---|---|
| Types | `adr` (extends `decision`), `epic`, `feature`, `spec`, `persona`, `release`, `session`, `prototype`, `service`, `vendor`; the project itself is the built-in `project` |
| Relations | `implements` ↔ `implemented-by`, `released-in` ↔ `includes`, plus the built-ins |
| Kinds | `team`, `service`, `vendor`. `@claude` stays a person: only a person can own a task |
| Keys | `quarter`, `version`, `example` |
| Templates | one per type in `Templates/` |

Expected after lint: one `orphan` warning for each session log (only Home's
`latest-sessions` query reaches them; a query is not a link). It is not an
error.

## The examples, and what each one shows

| Page | Shows |
|---|---|
| `ADRs/0001 Record decisions as ADRs.md` | a typed decision with a page follow-up and a `parent` link |
| `Roadmap/First release.html` | an epic: tasks with status and priority, a blocked line with a follow-up, a hub built from a graph query |
| `Engineering/Health endpoint.md` | a spec: `implements`, `released-in` and `depends-on` links, Mermaid, tasks |
| `Product/Solo maintainer.md` | a persona with an alias |
| `Roadmap/Release 0-1-0.md` | a release whose contents are the pages linking to it |
| `Sessions/2026-11-06 Project docs set up.md` | a session log |
| `Home.html` | a dashboard of live blocks only |
| `Boards/Architecture.wb` | a board whose nodes link to their pages |

Every example carries `"example": true`, so one query lists them.
