# EkoH — Expertise, Ethics and Rating Access

EkoH is a Konnaxion **domain/service boundary**, not a global reputation authority and not a voting engine.

Canonical backend:

```text
backend/konnaxion/ekoh/
```

## December 6 catalogue and portfolio boundary

The owner boundary records an ESCO reference catalogue and vocabulary search in lot 02, with disposable PostgreSQL import/search reported as passed. Real World qualification is pending; personal admissions and discovery are not claimed implemented by that lot. Arketype PRF-24 describes a candidate portfolio, not automatic local admission. Framework identity and issuer evidence remain independently owned.

The source tree separates catalogue (`ekoh/catalog/`), models (`ekoh/models/`) and services (`ekoh/services/`). The catalogue's `esco_source.py`, `occupation_context.py`, `projection.py` and `storage.py` are distinct from `experience_input.py`, `experience_consent.py`, `competence_input.py`, `rating_access.py` and `expertise_reading.py` under services. Their presence is not evidence that the entire admission/discovery journey is qualified. The domain must distinguish an external vocabulary reference, a declared personal experience, consent for use and a governed score/read projection.

A lack of expertise is not negative merit; ratings remain domain-bound and disclosure is resolved deterministically. Contextual AI analysis is non-authoritative absent governed evidence updating score state.

**Source basis (7 December snapshot):** `Konnaxion/docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`; `Konnaxion/backend/konnaxion/ekoh/catalog/esco_source.py`; `Konnaxion/backend/konnaxion/ekoh/catalog/occupation_context.py`; `Konnaxion/backend/konnaxion/ekoh/catalog/projection.py`; `Konnaxion/backend/konnaxion/ekoh/catalog/storage.py`; `Konnaxion/backend/konnaxion/ekoh/services/experience_input.py`; `Konnaxion/backend/konnaxion/ekoh/services/experience_consent.py`; `Konnaxion/backend/konnaxion/ekoh/services/competence_input.py`; `Konnaxion/backend/konnaxion/ekoh/services/rating_access.py`; `Konnaxion/backend/konnaxion/ekoh/services/expertise_reading.py`. Source inspection only; no fresh test run.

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

## Canonical expertise taxonomy

EkoH uses **UNESCO ISCED-F 2013 / CITE-F 2013** as its external domain hierarchy. The full classification contains 11 broad / 29 narrow / about 80 detailed fields; the default EkoH expertise-bearing profile contains **10 broad (`01`–`10`) / 26 substantive narrow / 77 substantive detailed = 113 categories**.

The taxonomy is hierarchical (`code`, `parent`, `depth`, `path`) and version-pinned. An ISCED-F category identifies a domain; it does not by itself prove expertise or create voting influence. See [[EkoH Expertise Taxonomy|EkoH-Expertise-Taxonomy]].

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

## Captures d’écran — RenderOps (17 décembre 2026)

Captures réelles de la campagne locale de décembre 2026 (World de démonstration Cuba). Les états vides et données affichées correspondent au contexte de test. Les vues v17 précèdent le dernier ajustement de l’en-tête.

### Expertise et confiance

![EkoH — Expertise et confiance](images/renderops/2026-12-17/ekoh/ekoh_dashboard--1440--facetLight--fr--v17.png)

*1440×900 · facetLight · FR · RenderOps v17 — Tableau de bord et état sans profil canonique disponible.*
