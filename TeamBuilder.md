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

## Physical data model — snapshot reference

`backend/konnaxion/teambuilder/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `Problem` | `id` (UUIDField), `name` (CharField), `description` (TextField), `status` (CharField), `risk_level` (CharField), `min_team_size` (PositiveIntegerField), `max_team_size` (PositiveIntegerField), `unesco_codes` (JSONField), `categories` (JSONField), `recommended_modes` (JSONField), `facilitator_notes` (TextField), `created_by` (ForeignKey), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 9 |
| `ProblemChangeEvent` | `id` (UUIDField), `problem` (ForeignKey), `type` (CharField), `title` (CharField), `description` (TextField), `timestamp` (DateTimeField), `changed_by` (ForeignKey) | 96 |
| `BuilderSession` | `id` (UUIDField), `name` (CharField), `description` (TextField), `problem` (ForeignKey), `created_by` (ForeignKey), `candidates` (ManyToManyField), `algorithm_config` (JSONField), `status` (CharField), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 138 |
| `Team` | `id` (UUIDField), `session` (ForeignKey), `name` (CharField), `metrics` (JSONField), `created_at` (DateTimeField) | 194 |
| `TeamMember` | `team` (ForeignKey), `user` (ForeignKey), `suggested_role` (CharField), `match_reason` (TextField) | 217 |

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
