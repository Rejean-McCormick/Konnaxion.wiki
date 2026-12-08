# EkoH Expertise Taxonomy — ISCED-F 2013

EkoH uses **UNESCO ISCED-F 2013 / CITE-F 2013** as its external backbone for classifying expertise domains. ISCED-F is a classification of **fields of education and training**; EkoH reuses its field hierarchy as stable domain identifiers.

An ISCED-F code is **not** by itself a credential, an expertise score, a merit score or a voting weight.

## EkoH profile

The full ISCED-F 2013 classification has **11 broad fields**, **29 narrow fields** and about **80 detailed fields**. EkoH deliberately uses the expertise-bearing subset below:

| Level | EkoH profile | Code shape |
|---|---:|---|
| Broad | **10** (`01`–`10`) | 2 digits |
| Narrow | **26** substantive fields | 3 digits |
| Detailed | **77** substantive fields | 4 digits |
| **Total** | **113 categories** | — |

The default EkoH profile excludes `00` (*Generic programmes and qualifications*) plus field-unknown and special not-further-defined/interdisciplinary/not-elsewhere-classified coding buckets from expertise scoring.

## Hierarchy

```text
07  Engineering, manufacturing and construction
└── 071  Engineering and engineering trades
    └── 0714  Electronics and automation
```

In `ExpertiseCategory`, broad/narrow/detailed categories map to `depth = 0/1/2` and are connected by `parent` plus a PostgreSQL `ltree` path.

## Rules

- Official ISCED-F codes and labels remain unchanged.
- Any Konnaxion-specific finer-grained extension must be explicitly namespaced or mapped; it must not look like an official ISCED-F code.
- Expertise remains domain-bounded.
- Smart Vote may reference relevant EkoH categories, but there is no universal personal Smart Vote weight.
- Konnaxion is version-pinned to **ISCED-F 2013** until an explicit migration/crosswalk is approved.

## Implementation

```text
backend/konnaxion/ekoh/models/taxonomy.py
backend/konnaxion/ekoh/fixtures/isced_f_2013.json
backend/konnaxion/ekoh/management/commands/load_isced.py
```

Synchronization:

```text
python manage.py load_isced
```

The target profile invariant is **10 / 26 / 77 = 113 categories**.

## See also

- [[EkoH]]
- [[Smart Vote|Smart-Vote]]
- [[Implementation Alignment|Implementation-Alignment]]

External reference: UNESCO Institute for Statistics, ISCED-F 2013 and the current ISCED revision process.

## Référence propriétaire — snapshot du 7 décembre 2026

Implementation plan; not automatic expertise certification.

### EkoH — catalogue ESCO et Kristal EkoH

Statut : conception candidate et prévol des sources implémenté. Ce document complète les contrats EkoH et Smart Vote ; il ne les remplace pas. Les fonctionnalités de profils, d'admission, de recherche et de partage ci-dessous ne sont pas encore livrées.

### Responsabilités et limites

- `konnaxion.ekoh` possède l'import du catalogue officiel et ses projections applicatives ; CITE-F et les scores historiques gardent leurs responsabilités. Aucune déclaration ESCO ne modifie le poids Smart Vote.
- Arketype PRF-24 `kristal-ekoh` décrit un portfolio personnel candidat `arketype.kristal-ekoh.candidate/0.1`. Le brouillon Savoir-Faire n'est pas un second format adopté. Le Framework reste propriétaire de l'admission native ; la frontière Konnaxion demeure v7 `7.0.0-draft.3.1`. Un workspace v11 n'est pas automatiquement lisible ou admis par Konnaxion.
- Konnaxion Worlds possède la résolution de release et le routage. Les données personnelles et décisions de partage restent dans leur contexte. Un catalogue de référence partagé, immutable par version et explicitement routé, est la cible à qualifier sur PostgreSQL. Ne pas introduire de repli de requêtes personnelles vers `public` et ne pas changer l'empreinte fixture CITE-F.
- Wikidata, Skope, diK et Kristalizer peuvent contribuer aux alignements revus, mais ne sont pas des dépendances d'exploitation du catalogue ESCO. Aucun identifiant KQ n'est inventé.

Source du dépôt : `docs/Technical-Reference/EkoH Smart Vote/EkoH - ESCO and Kristal EkoH - Implementation Plan.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
