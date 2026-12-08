# Smart Vote — Contextual Readings

Smart Vote owns **declared derived readings**, lens semantics and related aggregation. It does not own the source facts it interprets.

Canonical backend:

```text
backend/konnaxion/smart_vote/
```

## Keep three ownership layers separate

A ballot/stance/argument impact recorded by a civic domain is a source fact under that domain's rules. A baseline aggregation reflects those facts without rewriting them. A Smart Vote reading interprets them using explicit lens and relevance/EkoH context; it is advisory unless a separately governed decision protocol makes a binding decision. A Konsensus presentation can display all three without acquiring their state ownership.

The platform's administrative configuration of Konsensus belongs to KonTrol; the user-facing decision experience belongs to ethiKos. EkoH is the owner of expertise and disclosure, not of ballots. Orgo may receive an explicit admitted operational request; the advisory output or consultation event is not by itself a Task. The local release and managed capsule gates remain separate from any claimed legitimacy of a decision.

**Source basis (7 December snapshot):** `Konnaxion/docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`; `Konnaxion/docs/Technical-Reference/QUALIFICATION_STATUS.md`. Source inspection only; no fresh test run.

## Core rule

```text
source participation
≠ baseline
≠ contextual reading
```

For ethiKos:

```text
EthikosTopic + EthikosStance
        ↓ source facts
baseline aggregation
        ↓
SourceConsultationBinding
ConsultationRelevance
EkoH context
        ↓
Smart Vote advisory reading
```

## Current API

```text
POST /api/v1/smart-vote/cast/
GET  /api/v1/smart-vote/readings/ethikos-topic/<topic_id>/
```

The reading endpoint exposes a baseline and a separate `ekoh_weighted_v1` reading when a binding exists.

## Current reading metadata

The reading service produces, among other fields:

- `reading_key`;
- `lens_hash`;
- `snapshot_ref`;
- `computed_at`;
- result payload;
- participant-level trace/detail when allowed by rating-access policy.

## Contextual weight

A Smart Vote weight is specific to the declared consultation/lens/context. It is **not a permanent global voting power attached to the user**.

## Advisory exclusions

A declared advisory exclusion can set a participant's reading weight to zero while leaving the source stance in the baseline. This preserves source history and makes the advisory transformation explicit.

## Reproducibility

The current service hashes the EkoH input snapshot used for a reading. If a reading is treated as durable/published/replayable, the corresponding inputs must also be recoverable; a hash alone identifies data but does not store it.

## Implementation alignment

The older ballot path still contains `Vote.weighted_value` and `VoteResult.sum_weighted_value`. These should not become the architecture model for source participation. See [[Implementation Alignment|Implementation-Alignment]].
