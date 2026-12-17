# Kontrol — Administration and Moderation

Kontrol is Konnaxion's administrative application surface.

Canonical backend:

```text
backend/konnaxion/kontrol/
```

## Current state

- `AuditLog`;
- `ModerationTicket`;
- `KonsensusConfig`.

The backend also exposes administration/reporting views for usage, performance and Smart Vote reporting.

## Physical data model — snapshot reference

`backend/konnaxion/kontrol/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `AuditLog` | `actor` (ForeignKey), `actor_name` (CharField), `role` (CharField), `action` (CharField), `module` (CharField), `target` (CharField), `ip_address` (GenericIPAddressField), `status` (CharField), `details` (JSONField) | 8 |
| `ModerationTicket` | `content_snippet` (TextField), `full_content` (TextField), `target_id` (CharField), `target_type` (CharField), `author` (ForeignKey), `author_reputation_score` (IntegerField), `report_reason` (CharField), `report_count` (PositiveIntegerField), `severity` (CharField), `status` (CharField), `resolved_by` (ForeignKey), `resolution_note` (TextField) | 79 |
| `KonsensusConfig` | `allow_anonymous_voting` (BooleanField), `auto_close_votes` (BooleanField), `quorum_percentage` (DecimalField), `passing_threshold` (DecimalField), `default_voting_duration_days` (PositiveIntegerField), `extra_settings` (JSONField) | 165 |

## Current UI

```text
/kontrol/dashboard
/kontrol/audit-log
/kontrol/moderation/*
/kontrol/users/all
/kontrol/roles
/kontrol/konsensus
```

## Ownership rule

Kontrol may present and administrate multiple Konnaxion domains, but the existence of an admin screen does not transfer the underlying domain ownership to Kontrol.

## Captures d’écran — RenderOps (17 décembre 2026)

Captures réelles de la campagne locale de décembre 2026 (World de démonstration Cuba). Les états vides et données affichées correspondent au contexte de test. Les vues v17 précèdent le dernier ajustement de l’en-tête.

### Gouvernance et modération

![Kontrol — Gouvernance et modération](images/renderops/2026-12-17/kontrol/kontrol_dashboard--1440--facetLight--fr--v17_1.png)

*1440×900 · facetLight · FR · RenderOps v17.1 — Vue de plateforme et modération .*

![Kontrol — Mobile, Facet Dark](images/renderops/2026-12-17/kontrol/kontrol_dashboard--390--facetDark--fr--v17_1.png)

*390×900 · facetDark · FR · RenderOps v17.1 — Vue de gouvernance en thème sombre.*
