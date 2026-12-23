# Konnaxion – Technical Architecture & Services

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The profile governance.decision.execute/1.0.0 remains the adopted IK contract. An acceptance receipt is not the business result; retain the owner distinction from Orgo’s operational work. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Product ownership, context infrastructure and operational boundary

| Domain | Owns | Does not own |
|---|---|---|
| ethiKos/Korum | Topics, arguments, stances, impact votes, moderation and visibility | EkoH ratings or Smart Vote lens calculations |
| Konsensus | ethiKos decision presentation; administration in KonTrol | A separate decision-state or EkoH owner |
| Konsultations | Consultation/intake and source decision events | Automatic Orgo Tasks |
| EkoH | Domain expertise, evidence, scores, consent and access | Ballot source state or global reputation |
| Smart Vote | Derived contextual readings | Original source ballot or automatic binding decision |
| Konnaxion Worlds (sibling) | Universe/World/WorldRelease lifecycle, isolation and relations | Product-domain records |
| Orgo (external) | Operational work and workflow authority | Civic source state |

The main repository owns host integration of Worlds, not a second implementation or pack store. Foreign systems exchange admitted requests and results; they do not mutate product tables. Managed capsule qualification is separate: December 1–2 evidence reports a verified/imported capsule, `recovery_required` on update, and no qualified runtime activation, migrations, persistence or restore rehearsal. Do not treat a successful image/package operation as a product deployment. See [Implementation Alignment](Implementation-Alignment).

**Source basis (7 December snapshot):** `Konnaxion/docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`; `Konnaxion/docs/Technical-Reference/QUALIFICATION_STATUS.md`. Source inspection only; no fresh test run.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). EkoH source shapes; no assumption of a deployed common runtime or granted access.

**Snapshot references:** `backend/konnaxion/ekoh/services/ga_experience_0_2.schema.json`, `backend/konnaxion/ekoh/services/ga_excerpt_0_1.schema.json`.


## 1. System identity

Konnaxion is a shared full-stack ecosystem system/platform.

Current implementation stack:

- Next.js + React + TypeScript frontend;
- Django + Django REST Framework backend;
- PostgreSQL;
- Celery + Redis for asynchronous execution;
- OpenAPI/drf-spectacular for API description.

## 2. Responsibility map

```text
Konnaxion
│
├── shared platform
│   ├── users/auth
│   ├── moderation/audit
│   ├── navigation/search
│   └── shared frontend/runtime infrastructure
│
├── ethiKos civic domain
│   ├── Korum
│   └── Konsultations
│
├── contextual intelligence
│   ├── EkoH
│   └── Smart Vote
│
├── keenKonnect
├── KonnectED
├── Kreative
├── TeamBuilder
├── Kontrol
├── Konsensus UI
└── Reports / Insights
```

Logical responsibility does not require a separate Django app for every named product area.

## 3. Global invariants

1. One authoritative owner per state.
2. No direct cross-domain database write as an integration mechanism.
3. Source facts and derived readings remain distinct.
4. EkoH context does not become a civic vote.
5. Smart Vote does not silently replace the baseline.
6. UI/reporting does not acquire ownership of the data it presents.
7. External ecosystem systems integrate through explicit contracts.

## 4. ethiKos / Korum

Canonical backend package:

```text
backend/konnaxion/ethikos/
```

Implemented source objects include:

- `EthikosCategory`;
- `EthikosTopic`;
- `EthikosStance`;
- `EthikosArgument`;
- `ArgumentSource`;
- `ArgumentImpactVote`;
- `ArgumentSuggestion`;
- `DiscussionParticipantRole`;
- `DiscussionVisibilitySetting`.

Korum is the logical structured-deliberation capability over these ethiKos-owned records.

## 5. EkoH

Canonical backend package:

```text
backend/konnaxion/ekoh/
```

Implemented state includes:

- `ExpertiseCategory`;
- `UserExpertiseScore`;
- `UserEthicsScore`;
- `ScoreConfiguration`;
- `ScoreHistory`;
- `ConfidentialitySetting`;
- `RatingVisibilitySetting`;
- `RatingAccessScope`;
- `RatingScopeSubject`;
- `RatingAccessGrant`;
- `ContextAnalysisLog`.

EkoH expertise is domain-bounded. Its contextual-analysis service records non-authoritative analysis rather than silently mutating expertise scores. Rating disclosure is resolved server-side by the EkoH rating-access service.

The canonical expertise taxonomy is **UNESCO ISCED-F 2013 / CITE-F 2013**. EkoH uses a version-pinned domain-bearing profile of **10 broad / 26 narrow / 77 detailed = 113 categories**; see [[EkoH Expertise Taxonomy|EkoH-Expertise-Taxonomy]].

## 6. Smart Vote

Canonical backend package:

```text
backend/konnaxion/smart_vote/
```

Important current objects:

- `Consultation`;
- `ConsultationRelevance`;
- `SourceConsultationBinding`;
- `VoteModality`;
- `Vote`;
- `VoteResult`;
- `VoteLedger`.

Current API entry points:

```text
POST /api/v1/smart-vote/cast/
GET  /api/v1/smart-vote/readings/ethikos-topic/<topic_id>/
```

The ethiKos reading path is the canonical architecture pattern to preserve:

```text
EthikosTopic / EthikosStance
        ↓ read only
SourceConsultationBinding
        ↓
ConsultationRelevance + EkoH context
        ↓
Smart Vote reading
        ↓
baseline + advisory reading
```

## 7. keenKonnect

Canonical backend package:

```text
backend/konnaxion/keenkonnect/
```

Current model families:

- `Project`;
- `ProjectResource`;
- `ProjectMessage`;
- `ProjectTask`;
- `ProjectTeam`;
- `ProjectRating`;
- `Tag`.

## 8. KonnectED

Canonical backend package:

```text
backend/konnaxion/konnected/
```

Current model families include certification paths/evaluations, peer validation, portfolio/interoperability, knowledge resources/recommendations, learning progress, offline packages, mentorship, co-creation and forums.

## 9. Kreative

Canonical backend package:

```text
backend/konnaxion/kreative/
```

Current model families include artworks, galleries, collaboration sessions, traditions, virtual exhibitions, digital archives/documents, AI catalogue entries and cultural partners.

## 10. TeamBuilder

Canonical backend package:

```text
backend/konnaxion/teambuilder/
```

Current core state:

- `Problem`;
- `ProblemChangeEvent`;
- `BuilderSession`;
- `Team`;
- `TeamMember`.

## 11. Kontrol

Canonical backend package:

```text
backend/konnaxion/kontrol/
```

Current state includes `AuditLog`, `ModerationTicket` and `KonsensusConfig`, plus administrative/reporting views.

## 12. Frontend route families

Current App Router families include:

```text
/ethikos/*
/ekoh/*
/keenkonnect/*
/konnected/*
/kreative/*
/konsensus/*
/kontrol/*
/reports/*
/teambuilder/*
/search
```

A route is a presentation surface, not an ownership declaration.

## 13. External boundaries

### Orgo

No active adapter is present in the current snapshot. Future integration must use command/query/event/artifact/receipt semantics. `Orgo Case ≠ EthikosTopic` and `Orgo Task ≠ Konnaxion consultation`.

### Kristal

No active adapter is present. If Konnaxion consumes Kristal artifacts, it must preserve Kristal epistemic semantics and must not take ownership of kOA-Linux local Runtime Pack activation.

### SemantiK Architect

No active adapter is present. A future integration is a generation/presentation boundary; Architect does not own Konnaxion source state.

### kOA-Linux

When Konnaxion is deployed under kOA-Linux, kOA-Linux owns host/platform responsibilities while Konnaxion retains domain authority.

## Presentation ownership — Facet 0.9.4.2

Konnaxion retains its ThemeContext and original eight personal profiles. `facetLight` and `facetDark` are additive options. `frontend/src/theme/profile.ts` delegates the two Facet profiles to the shared adapter, while mapping the existing personal palettes to Ant Design, Tailwind and Facet surface roles for the other profiles. Shared geometry and permanent brand remain centrally owned; personal status/interaction colors are not system companion assignments. Validate all ten choices, persisted IDs, reload, world navigation and light/dark transitions in the actual host; the central Facet test result alone is insufficient.
