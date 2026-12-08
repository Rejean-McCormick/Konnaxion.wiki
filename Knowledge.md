# Knowledge — KonnectED Learning Resources

Knowledge is a **capability inside KonnectED**, not an independent ecosystem system.

Canonical backend:

```text
backend/konnaxion/konnected/
```

## Current models

- `KnowledgeResource`;
- `KnowledgeRecommendation`;
- `LearningProgress`;
- `OfflinePackage`.

KonnectED also contains certification, portfolio, mentorship, co-creation and forum capabilities.

## Physical data model — snapshot reference

`backend/konnaxion/konnected/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `KnowledgeResource` | `title` (CharField), `type` (CharField), `url` (URLField), `author` (ForeignKey) | 76 |
| `KnowledgeRecommendation` | `user` (ForeignKey), `resource` (ForeignKey), `recommended_at` (DateTimeField) | 96 |
| `LearningProgress` | `user` (ForeignKey), `resource` (ForeignKey), `progress_percent` (DecimalField) | 105 |
| `OfflinePackage` | `name` (CharField), `description` (TextField), `status` (CharField), `item_count` (PositiveIntegerField), `total_size_mb` (DecimalField), `last_built_at` (DateTimeField), `bundle_path` (CharField), `target_device_type` (CharField), `auto_sync` (BooleanField), `build_progress_percent` (DecimalField), `last_error_message` (TextField), `max_size_mb` (DecimalField), `include_types` (JSONField), `subject_filter` (CharField), `level_filter` (CharField), `language_filter` (CharField), `resources` (ManyToManyField), `created_by` (ForeignKey) | 120 |

## Current UI

Current route families include:

```text
/konnected/knowledge/contribute
/konnected/learning-library/*
/konnected/learning-paths/*
```

## Offline packages

A KonnectED `OfflinePackage` is a Konnaxion learning/content package. It must not be called a Kristal Runtime Pack unless an explicit Kristal integration contract adopts that semantics.

## Ownership

KonnectED owns the learning-resource/progress state. Search or recommendation surfaces are projections/capabilities over that state, not alternate sources of truth.
