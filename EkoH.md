# EkoH — Expertise, Ethics and Rating Access

EkoH is a Konnaxion **domain/service boundary**, not a global reputation authority and not a voting engine.

Canonical backend:

```text
backend/konnaxion/ekoh/
```

## Current data model

- `ExpertiseCategory` — hierarchical expertise taxonomy;
- `UserExpertiseScore` — user/domain expertise score;
- `UserEthicsScore` — governed ethics/reliability context;
- `ScoreConfiguration` — scoring configuration;
- `ScoreHistory` — score-change trace;
- `ConfidentialitySetting` — identity privacy;
- `RatingVisibilitySetting` — rating visibility policy;
- `RatingAccessScope` — hierarchical disclosure scope;
- `RatingScopeSubject` — subject membership in a scope;
- `RatingAccessGrant` — viewer grant;
- `ContextAnalysisLog` — contextual analysis record.

## Expertise semantics

Expertise is **domain-bounded**. A high score in one category is not universal authority in another category.

The multidimensional scoring path normalizes evidence axes and stores bounded domain scores. Lack of expertise is neutral rather than negative merit.

## Context analysis

The current contextual-analysis path is deliberately **non-authoritative**: analysis can be recorded without silently modifying `UserExpertiseScore`.

## Privacy and disclosure

Rating visibility is decided server-side. The current access resolver applies a deterministic order including self, staff, scoped grants, public policy and deny behavior.

Identity confidentiality and rating visibility are separate policies.

## Smart Vote relationship

```text
EkoH context
    ↓
explicit consultation/lens context
    ↓
Smart Vote reading
```

EkoH may influence a declared advisory reading. It does not own the source vote/stance and does not assign a universal personal voting power.

## K-Port

K-Port is an **EkoH evidence application/gateway**. It can normalize/qualify evidence entering the EkoH boundary; it is not a peer system of Konnaxion and does not own EkoH scores.
