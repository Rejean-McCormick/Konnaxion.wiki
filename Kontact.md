# Kontact — Networking and Opportunities Surface

> **December 7, 2026 update:** FakePlant 900 has guarded fixture import and collision handling in source. It is not evidence that Neon, SSO or a common runtime is deployed. See [FakePlant Synthetic Persona Boundary](FakePlant-Synthetic-Persona-Boundary). Dated evidence below retains its original scope.

Kontact is a **Konnaxion application/interface capability**, not a separate ecosystem system.

The current snapshot contains a frontend module under:

```text
frontend/modules/kontact/
```

with profile/opportunity UI including:

- `ProfileCard`;
- `OpportunityList`;
- `ConnectCenter`;
- `PublicProfile`;
- profile/opportunity hooks.

## Architecture rule

Kontact is a presentation/interaction surface. It must use the authoritative Konnaxion owner for profile, opportunity, project or EkoH data rather than creating a parallel backend truth simply because the UI groups those concepts.

If a dedicated backend capability is added later, its ownership must be declared explicitly rather than inferred from the frontend module name.
