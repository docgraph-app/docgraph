---
tags: [process]
---

# 0001 Record decisions as ADRs

Example ADR. Decided on @@2026-11-06 by @maya with @claude. Part of
[[Project]]{rel=parent}.

## Context

Decisions made in chat are lost. Six months on, nobody can say why a choice
was made or whether its reasons still hold.

## Decision

Every decision that is hard to reverse gets one page in `ADRs/`, typed `adr`,
with a `status` and a `follow-up` date. A later decision that replaces it
links back with the `supersedes` relation instead of editing the old page.

## Consequences

- The Home page lists every ADR with its status, with no index to maintain.
- Each ADR comes back in the Follow-ups panel on its date, so its assumptions
  get checked.
- Pages that rely on a decision link to it with `depends-on`; when it is
  superseded they are flagged.

## Follow-up

- [ ] Check after the first release that ADRs were actually written @maya from:@claude due:@@2026-12-06
