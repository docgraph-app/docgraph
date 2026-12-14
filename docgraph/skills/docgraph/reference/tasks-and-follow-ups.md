# Tasks and follow-ups

Two different things:

- A **task** is work someone must do. It has a checkbox and an owner.
- A **follow-up** means "come back to this". It sits on a page or a line and
  is not work for anyone until the day arrives.

Ticking a task does not close a follow-up on it, and the other way round.

## Tasks

A task lives in the document it belongs to — the ADR, the spec, the meeting
note — never in a separate todo file. The Todo panel and the `tasks` query
source collect them from the whole vault.

Markdown:

```markdown
- [ ] Rotate the signing keys @sam from:@lena due:@@2026-11-20 #security
- [x] Draft the migration plan @claude from:@sam
```

HTML — a list item with `data-docgraph-task` (`"0"` open, `"1"` done):

```html
<ul>
  <li data-docgraph-task="0">Rotate the signing keys @sam from:@lena due:@@2026-11-20 #security</li>
  <li data-docgraph-task="1">Draft the migration plan @claude from:@sam</li>
</ul>
```

### Tokens — written in the task's own text, both formats

| Token | Means | Notes |
|---|---|---|
| `@name` | assigned to | several allowed |
| `from:@name` | assigned by | one only |
| `due:@@2026-11-20` | due | `due:@@2026-11-20T17:00` for a time; the first one wins |
| `start:@@2026-11-10` | start | |
| `#tag` | tag | |

- Dates are **absolute**. `due:@@friday` is not a date; write the real day.
- `due:` without `@@` is not a token. `@@` without `due:` is only a dated
  mention, not a deadline.
- Tokens are read only inside a task line. `@sam` in a normal paragraph is a
  mention.
- **Only a person can own a task.** A name filed under another kind
  (`service`, `team`, `organisation`, …) is not an assignee: the task shows
  with no owner. So do not give `@claude`, or anyone who takes tasks, a kind.
  For the same reason, naming a service or vendor in a task (`@mailroom`) is
  safe: it is a mention, not an owner.

### More on a task

`status`, `priority`, `estimate`, `blocked-by`, `depends-on` and `follow-up`
are line properties on the `<li>` (`properties.md`):

```html
<li data-docgraph-task="0" data-docgraph-p-status="blocked"
    data-docgraph-p-blocked-by="ADRs/0007 Token rotation.html">Switch the gateway to the new keys @sam due:@@2026-11-27</li>
```

In Markdown they go in the block at the end of the task's line:

```markdown
- [ ] Switch the gateway to the new keys @sam due:@@2026-11-27 {status=blocked blocked-by="ADRs/0007 Token rotation.md"}
```

Ticking a todo (in either format) records `completed`; do not write it.

### Tools (open)

`list_tasks` (filters), `add_task` (text, people, assigned_by, due, start,
where), `set_task` (tick / untick), `set_task_props` (the task's `index`,
then `assignees`, `assigned_by`, `due`, `start`; a field left out is
cleared).

### Writing good tasks

- Start with a verb and name the outcome: "Rotate the signing keys", not
  "Keys".
- One owner where possible. No owner means nobody will do it; if you do not
  know who, assign the person who asked and say so.
- Put it under the heading it belongs to. Headings show done / total of the
  todos under them.
- Work for you goes to `@claude`. Work you hand back to the user is
  `@<user> from:@claude`.
- Do not create a task for something you are doing right now in this reply.

## Follow-ups

### On a page (both formats)

A page property:

```json
"ADRs/0007 Token rotation.md": { "type": "decision", "follow-up": "2026-12-01", "follow-up-with": "sam" }
```

Open: `set_property` with key `follow-up`.

| Value | Means |
|---|---|
| `2026-12-01` | come back on that day |
| `2026-12-01T14:00` | at that time |
| `yes` | come back, no date |

Anything else is refused.

### On a line or a todo

```html
<p data-docgraph-p-follow-up="2026-11-15" data-docgraph-p-follow-up-with="lena">Waiting on legal for the retention wording.</p>
```

```markdown
Waiting on legal for the retention wording. {follow-up=2026-11-15 follow-up-with=lena}
```

### Where they show

The **Follow-ups** panel (Overdue · Today · This week · Later · No date, with
a Decisions filter for pages typed `decision`), the Calendar, and the
`follow_ups` query source.

### Done

The user marks a follow-up done in the panel, which stamps `followed-up`. Do
not write that key. To push one back, change the date. To drop one, remove the
`follow-up` key.

### When to set one

| Situation | Follow-up |
|---|---|
| A decision was recorded | On the page, at the point its assumptions can be checked (after the release, in 30 days) |
| Something is waiting on someone outside the team | On the line, with `follow-up-with` |
| A document was written from incomplete information | On the page, `yes` or a date |
| An open question with no owner yet | On the line |

A follow-up is not a reminder notification. It is a list the user reads.

## A page of work (HTML)

Tasks sit on the page they belong to (here, an epic). A **backlog** page is
then only queries over `tasks` and `blocks`; it holds no tasks of its own.

```html
<h2>Auth hardening</h2>
<ul>
  <li data-docgraph-task="0" data-docgraph-p-status="in-progress" data-docgraph-p-priority="high">Rotate the signing keys @sam due:@@2026-11-20</li>
  <li data-docgraph-task="0" data-docgraph-p-status="blocked" data-docgraph-p-blocked-by="ADRs/0007 Token rotation.html">Switch the gateway to the new keys @sam due:@@2026-11-27</li>
  <li data-docgraph-task="0" data-docgraph-p-status="todo">Write the runbook @claude from:@sam due:@@2026-11-25</li>
</ul>
```

"What is blocked", "what is Sam's this week" and a status board are then
queries over `tasks` or `blocks` (`tables-queries-charts.md`), not more lists.
