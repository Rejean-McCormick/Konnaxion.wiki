# Konsultations — Consultation and Formal Participation

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Ordinary Koali opening does not authorize migration: explicit -PrepareKonnaxion and a separately identified target are required. An unavailable database is not permission to initialize one. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


Konsultations is Konnaxion's logical consultation/intake/formal-participation boundary.

The current snapshot contains a dedicated frontend `konsultations` module and ethiKos demo-import structures for consultations and consultation votes. The architecture rule is more important than physical placement: **formal source participation must remain distinct from Smart Vote derived readings and from Korum topic stances.**

## Responsibilities

Konsultations covers product capabilities such as:

- consultation intake and listing;
- consultation detail;
- suggestions;
- formal participation/vote capture where the protocol calls for it;
- result presentation;
- impact/accountability timeline.

## Source ownership

A formal consultation ballot is a source fact of its consultation protocol.

```text
consultation ballot
≠ EthikosStance
≠ Smart Vote reading
≠ Orgo Task
```

## Smart Vote relationship

A consultation can be bound to Smart Vote through an explicit source/consultation mapping. Smart Vote may calculate a contextual reading, but the reading does not overwrite the source ballot.

## Orgo relationship

Konnaxion now documents product-owned `DecisionRecord`, durable `InteractionEmission`, `governance.decision.execute/1.0.0` construction and authenticated `accountability.impact.publish/1.0.0` ingress. The existence of this IK implementation does not establish a consultation-specific adopted workflow, or end-to-end qualification against the current Orgo runtime. Orgo Case/Task remain external workflow objects, not aliases for consultations. See `docs/Technical-Reference/INTERACTION_KERNEL_INTEGRATION.md` and `docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`.
