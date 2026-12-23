# Konnaxion — Implementation Alignment

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** New decisions with complete provenance use decision:v2 keys for the source World/release/decision/revision and target organization/World. Existing keys, envelopes, status and owner identifiers are retained; an ambiguous or divergent replay requires owner reconciliation, never forced renaming. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** FakePlant 900 has guarded fixture import and collision handling in source. It is not evidence that Neon, SSO or a common runtime is deployed. See [FakePlant Synthetic Persona Boundary](FakePlant-Synthetic-Persona-Boundary). Dated evidence below retains its original scope.

## October 27, 2026 — source-verified update

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**The active v0.8.0 release line is undergoing RC closure; repository/API/identity code exists, but higher-level release qualification is separate.**


This page lists the current code areas that should change so implementation and architecture use the same ownership model. It is a technical reference, not a project-management log.

## 1. EkoH expertise taxonomy

`EthikosTopic.expertise_category` currently references a compatibility taxonomy under `kollective_intelligence`. New canonical references should use `ekoh.ExpertiseCategory`, with the required data/schema migration.

The EkoH-owned taxonomy is **UNESCO ISCED-F 2013 / CITE-F 2013**, with a default domain-bearing profile of **10 broad / 26 substantive narrow / 77 substantive detailed = 113 categories**. Do not recreate the old flat “26 ISO-based domains” list. See [[EkoH Expertise Taxonomy|EkoH-Expertise-Taxonomy]].

## 2. `kollective_intelligence` compatibility paths

The codebase still contains the `konnaxion.kollective_intelligence` package and compatibility vote APIs. New EkoH and Smart Vote functionality should use:

```text
konnaxion.ekoh
konnaxion.smart_vote
```

rather than creating new canonical state in the compatibility package.

## 3. Konsensus vote API

Current Konsensus frontend code still uses the compatibility `kollective/votes/` route and can submit `weighted_value`.

Target rule:

```text
source ballot
≠ derived reading weight
```

The client should submit source participation only. Smart Vote should calculate a contextual reading separately.

## 4. Smart Vote persisted weighted values

The current Smart Vote ballot path persists `Vote.weighted_value` and aggregates `VoteResult.sum_weighted_value`.

This path must be reconciled with the reading architecture so the source ballot and the derived contextual interpretation are not one authoritative object.

## 5. Preserve the ethiKos reading path

`smart_vote/services/reading_service.py` already follows the correct direction:

- reads ethiKos source stances;
- uses explicit `SourceConsultationBinding`;
- keeps baseline separate;
- hashes the lens;
- hashes EkoH contextual inputs;
- supports advisory-only exclusions without deleting source participation;
- filters participant detail through EkoH rating access.

Do not collapse this behavior back into ballot-level weighted state.

## 6. Durable reading snapshots

The current `snapshot_ref` identifies the EkoH inputs used for an on-demand reading. If a reading is treated as durable/published/replayable, add recoverable snapshot/materialized-reading storage so those exact inputs can be retrieved.

## 7. Consultation relevance validation

Validate the full `ConsultationRelevance` vector according to the lens policy: non-negative values plus the declared normalization/sum rule.

## 8. Remove global voting-power UI semantics

The current EkoH UI contains a `current-voting-weight` page that presents a person's global Smart Vote influence. Replace this with domain expertise or consultation-specific reading context. There is no universal personal Smart Vote weight in the aligned model.

## 9. Analytics/Pulse source typing

Do not mix ethiKos stances, Smart Vote source ballots and Smart Vote derived readings into one untyped participation source. Analytics should declare which source/event type it is counting.

## 10. External ecosystem adapters

The direct Konnaxion–Orgo Interaction Kernel adapter is present in the supplied source. Its documented local September 21 qualification covers decision execution and durable impact publication, with identical replay and divergent replay conflict cases. It does not establish a production deployment or qualification for unrelated Kristal or Architect adapters. Do not import external persistence models into Konnaxion. The earlier blanket absence statement is superseded for this explicit boundary.
