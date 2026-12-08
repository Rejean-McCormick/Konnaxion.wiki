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

## Physical data model — snapshot reference

`backend/konnaxion/keenkonnect/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `Project` | `title` (CharField), `description` (TextField), `category` (CharField), `creator` (ForeignKey), `status` (CharField), `created_at` (DateTimeField), `updated_at` (DateTimeField), `tags` (ManyToManyField) | 8 |
| `ProjectResource` | `project` (ForeignKey), `title` (CharField), `description` (TextField), `file` (FileField), `external_url` (URLField), `file_type` (CharField), `uploaded_by` (ForeignKey), `uploaded_at` (DateTimeField), `version` (PositiveSmallIntegerField), `converted_path` (FileField) | 43 |
| `ProjectMessage` | `project` (ForeignKey), `author` (ForeignKey), `content` (TextField), `created_at` (DateTimeField) | 64 |
| `ProjectTask` | `project` (ForeignKey), `title` (CharField), `description` (TextField), `status` (CharField), `assignee` (ForeignKey), `created_at` (DateTimeField), `due_date` (DateField), `order` (PositiveIntegerField) | 74 |
| `ProjectTeam` | `project` (ForeignKey), `user` (ForeignKey), `role` (CharField), `joined_at` (DateTimeField) | 93 |
| `ProjectRating` | `project` (ForeignKey), `user` (ForeignKey), `value` (SmallIntegerField), `created_at` (DateTimeField) | 108 |
| `Tag` | `name` (CharField) | 118 |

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
