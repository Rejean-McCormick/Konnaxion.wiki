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
