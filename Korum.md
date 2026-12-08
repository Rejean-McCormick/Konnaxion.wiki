# Korum — Structured Deliberation

Korum is the logical structured-deliberation capability inside the ethiKos domain. It is implemented primarily in `konnaxion.ethikos`; it is not a separate source-of-truth database.

## Current source state

- `EthikosTopic` — deliberation topic;
- `EthikosStance` — user's topic-level stance;
- `EthikosArgument` — argument/reply node;
- `ArgumentSource` — evidence/source material attached to an argument;
- `ArgumentImpactVote` — argument-level impact evaluation;
- `ArgumentSuggestion` — proposed contribution/change;
- `DiscussionParticipantRole` — participant role;
- `DiscussionVisibilitySetting` — visibility policy.

## Physical data model — snapshot reference

`backend/konnaxion/ethikos/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `EthikosTopic` | `title` (CharField), `description` (TextField), `status` (CharField), `total_votes` (PositiveIntegerField), `last_activity` (DateTimeField), `created_at` (DateTimeField), `category` (ForeignKey), `created_by` (ForeignKey), `expertise_category` (ForeignKey) | 112 |
| `EthikosStance` | `value` (SmallIntegerField), `timestamp` (DateTimeField), `user` (ForeignKey), `topic` (ForeignKey) | 75 |
| `EthikosArgument` | `content` (TextField), `side` (CharField), `is_hidden` (BooleanField), `created_at` (DateTimeField), `updated_at` (DateTimeField), `parent` (ForeignKey), `user` (ForeignKey), `topic` (ForeignKey) | 25 |
| `ArgumentSource` | `argument` (ForeignKey), `url` (URLField), `title` (CharField), `excerpt` (TextField), `source_type` (CharField), `citation_text` (TextField), `quote` (TextField), `note` (TextField), `is_removed` (BooleanField), `created_by` (ForeignKey), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 158 |
| `ArgumentImpactVote` | `argument` (ForeignKey), `user` (ForeignKey), `value` (PositiveSmallIntegerField), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 210 |
| `ArgumentSuggestion` | `topic` (ForeignKey), `parent` (ForeignKey), `accepted_argument` (ForeignKey), `side` (CharField), `content` (TextField), `status` (CharField), `created_by` (ForeignKey), `reviewed_by` (ForeignKey), `reviewed_at` (DateTimeField), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 252 |
| `DiscussionParticipantRole` | `topic` (ForeignKey), `user` (ForeignKey), `role` (CharField), `assigned_by` (ForeignKey), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 339 |
| `DiscussionVisibilitySetting` | `topic` (OneToOneField), `participation_type` (CharField), `author_visibility` (CharField), `vote_visibility` (CharField), `changed_by` (ForeignKey), `created_at` (DateTimeField), `updated_at` (DateTimeField) | 399 |

## Important separations

```text
ArgumentImpactVote ≠ EthikosStance
EthikosStance ≠ Smart Vote reading
EthikosArgument ≠ Orgo Task
EthikosTopic ≠ Orgo Case
```

Topic stance and argument impact represent different participation semantics.

## API ownership

The current API is under the ethiKos boundary (`/api/ethikos/*`) with compatibility UI-facing aliases under `/api/deliberate/*` where present. Those aliases do not create another owner.

## UI

The main current deliberation surface is under:

```text
/ethikos/deliberate/*
```

including topic views, guidelines and elite/read-only variants.

## Smart Vote relationship

Korum source state can be an input to a Smart Vote reading. Smart Vote reads the source and returns a separate reading; it does not rewrite `EthikosStance` or the argument graph.
