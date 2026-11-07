# DocGraph for Claude Code

One plugin: the `docgraph` skill and the DocGraph MCP connection.

Tell Claude that your project's documentation is a DocGraph vault — one line
in the repository's `CLAUDE.md` is enough:

```markdown
## Project documentation
The documentation in `docs/` is a DocGraph vault; use the `docgraph` skill
to read, write, review and track it.
```

From then on there is nothing to type or run. Claude:

- **adopts** a repository's existing docs (README, ADRs in any format, a
  CHANGELOG, a roadmap) by adding only the `.docgraph/` sidecar — nothing of
  yours is rewritten — or **starts** a vault in an empty folder from a small
  example project;
- **writes** typed, linked pages: page properties, typed links, `@mentions`,
  tasks with owners and due dates, follow-ups, live queries and charts;
- **reads and reviews** from the vault's own vocabulary (`.docgraph/AGENTS.md`,
  written by the app) and the `pages`, `tasks`, `follow_ups` and `insights`
  data;
- **tracks** work as a participant: its own tasks, decisions with follow-up
  dates, a session log;
- **draws** ERDs, architecture and flow boards over MCP when the app is open;
- **checks** every change: `validate_page` and the insights with the app
  open, the app's headless `lint` and `query` with it closed.

## Install

1. In DocGraph: **Settings → AI → MCP**, enable the server, **Copy** the token.
2. Put the token in your shell profile:
   ```bash
   export DOCGRAPH_MCP_TOKEN="<paste>"
   ```
3. In Claude Code:
   ```
   /plugin marketplace add docgraph-app/docgraph
   /plugin install docgraph@docgraph
   ```
   Restart Claude Code so it picks up the environment variable.

Every write the agent makes is confirmed inside DocGraph before it lands.

## Checking a vault from the shell

The app binary doubles as a headless checker (ADR 0228 D7). It builds a
temporary index of the folder you name, prints, and exits; it never touches a
running app or writes into the vault.

```bash
alias docgraph=/Applications/DocGraph.app/Contents/MacOS/DocGraph
docgraph lint docs/                 # problems with file and line; exit 1 on an error
docgraph lint docs/ --json
docgraph query "SELECT Title, status FROM pages WHERE type = 'epic'" docs/
docgraph schema adr docs/           # JSON Schema of an adr page's properties
```

Lint reports broken links and embeds, sidecar JSON that does not parse or
points at nothing (`properties.json`, tables, queries, charts), markers and
Markdown fences that name a missing table or query, undeclared types, missing
required keys, bad choice values, and board links to missing notes. Orphans
and duplicate titles are warnings.

To have Claude's edits checked as they land, add a `PostToolUse` hook to the
project's `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "/Applications/DocGraph.app/Contents/MacOS/DocGraph lint docs/ || true" }
        ]
      }
    ]
  }
}
```

## Layout

```
integrations/claude-code/
  .claude-plugin/marketplace.json ← the marketplace (one plugin: docgraph)
  docgraph/
    .claude-plugin/plugin.json    ← plugin manifest
    .mcp.json                     ← DocGraph MCP server (token from $DOCGRAPH_MCP_TOKEN)
    skills/docgraph/
      SKILL.md                    ← the one skill: adopt, start, write, read, track, check
      reference/*.md              ← syntax, file shapes, boards over MCP (loaded on demand)
      template/adopt.md           ← adopting a repository's existing docs
      template/start.md           ← starting a vault in an empty folder
      template/software-project/  ← the example project Claude imitates (the app bundles it too)
```

`desktop/scripts/check-authoring-skill.mjs` (in `pnpm test:all` and CI) fails
when the authoring skill names a marker, tool, query source or file key the
app no longer has.

The source of truth is `integrations/claude-code/` in the app repo; it is
copied to the public `docgraph-app/docgraph` repo on release. The node/edge
vocabulary in SKILL.md mirrors `ai/tools/board.rs` — update both together.
