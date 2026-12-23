# Konnaxion

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The current source adds guarded v2 decision replay and an explicit Koali preparation boundary.
>
> **Version/scope: ** Owner governance/identity/World boundary; local development evidence. See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** FakePlant 900 has guarded fixture import and collision handling in source. It is not evidence that Neon, SSO or a common runtime is deployed.

- [FakePlant Synthetic Persona Boundary](FakePlant-Synthetic-Persona-Boundary)
- [Architecture multilingue cible](Architecture-multilingue-cible)

**Historical source-verified baseline (October 27, 2026):** The active v0.8.0 release line is undergoing RC closure; repository/API/identity code exists, but higher-level release qualification is separate. See [Source-verified code status — October 27, 2026](Code-Status-2026-10-27) for source evidence and limitations.


Konnaxion is an **ecosystem system** in the **kOA Digital Ecosystem** and a **platform** in its own product scope. It coordinates civic deliberation, consultation, contextual expertise, learning, collaboration, creative work, administration and related application surfaces.

Konnaxion keeps authority over its own domain state even when it is deployed as a subsystem under kOA-Linux.

## Architecture reading path

[Technical architecture](Konnaxion-Technical-Architecture-&-Services) · [EkoH](EkoH) · [Smart Vote](Smart-Vote)

## Core architecture rule

> **Single Truth, Multiple Readings.**

A source fact remains owned by the domain that captured it. A derived reading can interpret that source under an explicit lens, but it does not rewrite the source.

```text
source fact
    ↓
baseline
    ↓
optional lens + contextual snapshot
    ↓
derived reading
```

## Main Konnaxion areas

### Civic / ethiKos

- **Korum** — structured deliberation: topics, stances, arguments, evidence, argument impact, participation roles and visibility.
- **Konsultations** — consultation/intake/formal decision source boundary.
- **Smart Vote** — derived readings and contextual aggregation.
- **EkoH** — expertise, ethics/reliability context, privacy and rating access.

### Learning and credentials

- **Knowledge** — knowledge resources and learning-library capabilities in KonnectED.
- **CertifiKation** — certification paths, evaluations, peer validation, portfolios and interoperability in KonnectED.

### Collaboration and creation

- **Konstruct** — project collaboration capabilities implemented in keenKonnect.
- **Stockage** — project/document repository capabilities implemented in keenKonnect.
- **Kontact** — networking/opportunity UI surface.
- **Konservation** — creative/cultural archive and preservation capabilities implemented in Kreative.
- **TeamBuilder** — problem/team formation and builder sessions.

### Administration

- **Kontrol** — Konnaxion administration, moderation, users/roles, audit and configuration views.

## Architecture pages

- [Konnaxion – Technical Architecture & Services](Konnaxion-Technical-Architecture-%26-Services)
- [[Glossary]]
- [[Implementation Alignment|Implementation-Alignment]]

## Civic pages

- [[Korum]]
- [[Konsultations]]
- [[EkoH]]
- [[EkoH Expertise Taxonomy|EkoH-Expertise-Taxonomy]]
- [[Smart Vote|Smart-Vote]]

## Learning/collaboration pages

- [[Knowledge]]
- [[CertifiKation]]
- [[Konstruct]]
- [[Stockage]]
- [[Kontact]]
- [[Konservation]]
- [[TeamBuilder]]
- [[Kontrol]]

## External ecosystem systems

Orgo, Kristal, SemantiK Architect and kOA-Linux are **separate ecosystem systems**, not Konnaxion modules.

No active Orgo, Kristal or SemantiK Architect adapter is present in the supplied Konnaxion code snapshot. Future integration must use explicit contracts rather than shared internal tables.

## Contrôle des intégrations (27 octobre 2026)

Voir [[Integration-Verification-2026-10-27]] pour les versions et frontières des dépôts satellites, avec preuves et limites.

- [Contract shapes in the snapshot](Snapshot-Contract-Reference)

## Captures des applications — décembre 2026

- [Galerie des applications Konnaxion — RenderOps](RenderOps-Captures-2026-12-17)
