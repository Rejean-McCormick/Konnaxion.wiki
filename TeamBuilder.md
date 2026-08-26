# TeamBuilder — Problem and Team Formation

TeamBuilder is a Konnaxion application/domain capability for problem framing, builder sessions and team formation.

Canonical backend:

```text
backend/konnaxion/teambuilder/
```

## Current core models

- `Problem`;
- `ProblemChangeEvent`;
- `BuilderSession`;
- `Team`;
- `TeamMember`.

## Current UI

```text
/teambuilder
/teambuilder/create
/teambuilder/problems/*
/teambuilder/[sessionId]
/teambuilder/humans/*
```

## Orgo boundary

A TeamBuilder `Problem`, `BuilderSession` or team is not an Orgo Case/Task by identity. A future integration may create Orgo-governed work through an explicit boundary, but the Konnaxion objects keep their own semantics.
