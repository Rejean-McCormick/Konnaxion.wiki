# Konservation — Kreative Preservation and Archives

Konservation is the cultural-preservation/archive capability inside **Kreative**. It is a product capability, not a separate ecosystem system.

Canonical backend:

```text
backend/konnaxion/kreative/
```

## Current preservation/creative models

- `KreativeArtwork`;
- `Gallery`;
- `CollabSession`;
- `TraditionEntry`;
- `VirtualExhibition`;
- `DigitalArchive`;
- `ArchiveDocument`;
- `AICatalogueEntry`;
- `CulturalPartner`;
- `Tag`.

## Physical data model — snapshot reference

`backend/konnaxion/kreative/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `TraditionEntry` | `title` (CharField), `description` (TextField), `region` (CharField), `media_file` (FileField), `submitted_by` (ForeignKey), `submitted_at` (DateTimeField), `approved` (BooleanField), `approved_by` (ForeignKey), `approved_at` (DateTimeField) | 191 |
| `VirtualExhibition` | `name` (CharField), `description` (TextField), `created_at` (DateTimeField) | 228 |
| `DigitalArchive` | `title` (CharField), `description` (TextField), `url` (URLField), `created_at` (DateTimeField) | 244 |
| `ArchiveDocument` | `archive` (ForeignKey), `document_type` (CharField), `url` (URLField), `metadata` (JSONField) | 261 |
| `AICatalogueEntry` | `archive_document` (ForeignKey), `tags` (JSONField), `classification` (CharField) | 279 |
| `CulturalPartner` | `name` (CharField), `type` (CharField), `contact_info` (JSONField) | 296 |

## Current UI

Relevant surfaces include:

```text
/kreative/traditions-archive
/kreative/community-showcases/*
/kreative/creative-hub/*
/kreative/collaborative-spaces/*
```

## Ownership

Archive/catalogue/presentation metadata remains Kreative-owned. AI catalogue assistance or external storage does not silently become the source authority for the cultural object.
