---
tags: [api]
---

# Health endpoint

Example spec. Implements [[First release]]{rel=implements}, ships in
[[Release 0-1-0|Release 0.1.0]]{rel=released-in} and follows
[[0001 Record decisions as ADRs]]{rel=depends-on}. Written for the
[[Solo maintainer]]{rel=related}. Owner: @maya.

## Behaviour

@health-api answers `GET /health` with `200` and a small JSON body once its
dependencies respond, and `503` otherwise.

```mermaid
sequenceDiagram
  participant U as User
  participant H as health-api
  participant D as Database
  U->>H: GET /health
  H->>D: ping
  D-->>H: ok
  H-->>U: 200 {"status":"ok"}
```

## Acceptance

- [ ] Returns 200 within 200 ms when the database answers @maya due:@@2026-11-17
- [ ] Returns 503 with the failing dependency named @maya due:@@2026-11-17
- [ ] Documented in the user guide @claude from:@maya due:@@2026-11-20 #docs

## Out of scope

Metrics and readiness probes. They get their own spec.
