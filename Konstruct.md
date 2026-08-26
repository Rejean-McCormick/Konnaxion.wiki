# Konstruct — keenKonnect Project Collaboration

Konstruct is the project-collaboration capability implemented in **keenKonnect**. It is a product capability, not a separate backend owner.

Canonical backend:

```text
backend/konnaxion/keenkonnect/
```

## Current core models

- `Project`;
- `ProjectResource`;
- `ProjectMessage`;
- `ProjectTask`;
- `ProjectTeam`;
- `ProjectRating`;
- `Tag`.

## Current UI

Project/workspace surfaces include:

```text
/keenkonnect/projects/*
/keenkonnect/workspaces/*
/keenkonnect/ai-team-matching/*
```

## Task terminology

`ProjectTask` is a keenKonnect/Konnaxion project object. It is **not an Orgo Task** unless a future explicit integration contract maps a particular workflow use case.

## EkoH relationship

keenKonnect can display or consume declared EkoH context, but EkoH does not become the project owner.
