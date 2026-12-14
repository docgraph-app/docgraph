# Boards over MCP: ERDs, architecture and flow diagrams

Use this when the user wants a whiteboard drawn or changed and DocGraph is
open (`mcp__docgraph__*` tools answer). With the app closed, a small board can
be written by hand (`file-shapes.md`); an ERD cannot.

Two different paths appear in these requests. A **project path** ("to this
path /Users/me/proj", "for my database") is the code to read the schema from;
it is NOT where the board goes. The **board path** is vault-relative and must
end in `.wb`. If the user gave no board path, use `Boards/<project>-erd.wb`
(or `-architecture.wb`, `-flow.wb`) and say so.

- **ERD of "my database" / "this project" / a path** → derive the schema from
  source (below), then draw.
- **ERD from a description** ("users, orders, order_items…") → draw directly.
- **Architecture / system / infra diagram** → read the codebase (services,
  datastores, queues, external APIs, deploy config) and draw with `infra`
  nodes, each linked to its service page where one exists (`link`).
- **Flowchart / process** → `shape` nodes (`diamond` for decisions,
  `round-rectangle` for steps, `cylinder` for storage), labeled edges.
- **Extend / change an existing board** → `read_board` first, then
  `edit_board` ops (`add_node`, `connect`, `relabel`, `recolor`, `remove_node`,
  `disconnect`, `add_frame`). Untouched nodes keep their positions; pass
  `relayout: true` only if asked to tidy up.

## Deriving a schema from a project

Search the project path (default: the current working directory) in this
order and use the first rich source; merge if several exist:

| Source | Files to read |
|---|---|
| SQL | `*.sql`, `schema.sql`, `structure.sql`, `migrations/**`, `db/migrate/**` |
| Prisma | `schema.prisma` |
| Drizzle | `**/schema.ts`, `drizzle/**` |
| TypeORM / MikroORM / Sequelize | `@Entity` / `@Table` classes, `models/**` |
| Django | `**/models.py` |
| Rails | `db/schema.rb` |
| SQLAlchemy | `Base` subclasses, `alembic/versions/**` |
| Laravel | `database/migrations/**`, `app/Models/**` |
| Go / Rust | `gorm` structs, `sqlx`/`diesel` `schema.rs`, `migrations/**` |
| Supabase | `supabase/migrations/**` |

For each table collect: name, columns with a short type string (`uuid`,
`varchar(255)`, `int`, `timestamptz`, `bool`, `jsonb`, …), the primary key,
and every foreign key with its target table and column. Migrations must be
replayed in order (later `ALTER TABLE` wins). Skip framework bookkeeping tables
(`schema_migrations`, `_prisma_migrations`, `django_migrations`, sessions,
cache) unless asked. Cap at 60 columns per table; if the schema has more than
~40 tables, ask whether to draw all of it or a named subset, or frame it by
domain.

If nothing is found, say what you looked for and ask the user to point at the
schema or describe it.

## Drawing the board

Call `mcp__docgraph__create_board` once with:

- `path`: vault-relative, ending in `.wb`.
- `nodes`: one `{ "id", "type": "table", "label": "<table name>", "columns": [...] }`
  per table. Each column is `{ "name", "type", "key" }` where `key` is `"pk"`,
  `"fk"`, or omitted. Keep column order as in the source.
- `edges`: one per foreign key, `{ "source": "<child table id>",
  "target": "<parent table id>", "sourceColumn": "<fk column>",
  "targetColumn": "<pk column>", "sourceCard": "many", "targetCard": "one" }`.
  Use `zero-or-one` / `one-or-many` / `zero-or-many` when the source makes the
  nullability or uniqueness explicit (a unique FK is one-to-one). Add a short
  `label` only when the relationship name is not obvious from the column.
- `frames`: optional `{ "label", "around": [ids] }` to group tables by domain
  or schema when there are more than ~8 tables.

Never send coordinates; layout is automatic. Node ids must be unique; using
the table name as the id is fine.

For non-ERD boards the same shape applies with `type: "shape"` (`shape`:
`rectangle`, `round-rectangle`, `diamond`, `circle`, `cylinder`, `hexagon`,
`arrow-rectangle`, `plus`, `triangle`) or `type: "infra"` (`kind`: `server`,
`service`, `container`, `function`, `worker`, `database`, `cache`, `store`,
`warehouse`, `search`, `lb`, `gateway`, `cdn`, `firewall`, `dns`, `proxy`,
`boundary`, `queue`, `topic`, `eventbus`, `stream`, `auth`, `idp`, `secrets`,
`user`, `users`, `mobile`, `webclient`, `external`, `task`, `milestone`,
`approval`, `timer`, `document`, `report`, `email`, `presentation`, `payment`,
`budget`, `growth`, `target`, `order`, `campaign`, `idea`), plus `text`,
`label`, and `noteLink` (`link`: a vault path). Freehand ink cannot be
authored.

## Report

After the write is approved, tell the user the board path, the table and
relationship counts, and anything you skipped or guessed (an FK inferred from
a `_id` naming convention, a table left out). Offer to embed the board in a
note: `append_to_file` on a note with a link to the `.wb` path.
## If no DocGraph tool answers

If no `mcp__docgraph__*` tool is available, stop and tell the user, in three
lines:

1. Open DocGraph and turn the MCP server on in **Settings → Connections →
   Agents & MCP** (the app writes the token to `~/.docgraph/mcp-token`).
2. Run `/mcp` in Claude Code and reconnect `docgraph`: the plugin reads the
   token file on every connect, so nothing needs exporting.
3. On Windows, or without the plugin, register the server directly:
   `claude mcp add --scope user --transport http docgraph http://127.0.0.1:8765/ --header "Authorization: Bearer <token>"`

If a call fails with "No vault is open", ask the user to open a vault in
DocGraph and retry. Every write pops a confirmation modal inside DocGraph; tell
the user to approve it there (it times out after 120 s).

