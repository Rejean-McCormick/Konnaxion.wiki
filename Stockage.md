# Stockage — keenKonnect Knowledge and Project Resources

Stockage is the project/document repository capability inside **keenKonnect**. It is not a separate system or database owner.

Current physical owner:

```text
backend/konnaxion/keenkonnect/
```

## Current core objects

- `ProjectResource` — resource/document reference attached to a project;
- `Project` — project/workspace context;
- `ProjectTeam` — membership/role context;
- `Tag` — classification.

## Physical data model — snapshot reference

`backend/konnaxion/keenkonnect/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `ProjectResource` | `project` (ForeignKey), `title` (CharField), `description` (TextField), `file` (FileField), `external_url` (URLField), `file_type` (CharField), `uploaded_by` (ForeignKey), `uploaded_at` (DateTimeField), `version` (PositiveSmallIntegerField), `converted_path` (FileField) | 43 |
| `Project` | `title` (CharField), `description` (TextField), `category` (CharField), `creator` (ForeignKey), `status` (CharField), `created_at` (DateTimeField), `updated_at` (DateTimeField), `tags` (ManyToManyField) | 8 |
| `ProjectTeam` | `project` (ForeignKey), `user` (ForeignKey), `role` (CharField), `joined_at` (DateTimeField) | 93 |
| `Tag` | `name` (CharField) | 118 |

## Current UI

The current product exposes knowledge/document surfaces under:

```text
/keenkonnect/knowledge/browse-repository
/keenkonnect/knowledge/document-management
/keenkonnect/knowledge/search-filter-documents
/keenkonnect/knowledge/upload-new-document
```

## Ownership

A search index, preview, cache or document browser remains a projection over the resource owner. It does not become a second source of project/document truth.

Do not invent versioning/ACL persistence tables unless they exist in the code/schema being updated.
