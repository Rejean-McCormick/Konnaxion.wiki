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
