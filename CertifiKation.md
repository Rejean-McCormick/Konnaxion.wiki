# CertifiKation — KonnectED Certification Capability

CertifiKation is the certification/credential capability inside **KonnectED**. It is not a separate ecosystem system.

Canonical backend:

```text
backend/konnaxion/konnected/
```

## Current model families

- `CertificationPath`;
- `Evaluation`;
- `PeerValidation`;
- `Portfolio`;
- `InteropMapping`.

## Responsibilities

- define certification/learning paths;
- record evaluation attempts/results;
- support peer validation;
- maintain user portfolio evidence;
- map internal certification concepts to external systems when required.

## Physical data model — snapshot reference

`backend/konnaxion/konnected/models.py` was parsed statically. The table lists direct field declarations, not the full database schema, migration state, authorization rules, or live API serialization. It intentionally omits values and user records.

| Model | Directly declared fields (field types) | Source line |
|---|---|---|
| `CertificationPath` | `name` (CharField), `description` (TextField) | 19 |
| `Evaluation` | `user` (ForeignKey), `path` (ForeignKey), `raw_score` (FloatField), `metadata` (JSONField) | 27 |
| `PeerValidation` | `evaluation` (ForeignKey), `peer` (ForeignKey), `decision` (CharField) | 37 |
| `Portfolio` | `user` (ForeignKey), `title` (CharField), `description` (TextField), `items` (ManyToManyField) | 50 |
| `InteropMapping` | `local_certification` (ForeignKey), `external_system` (CharField), `external_id` (CharField) | 64 |

## Current UI

Certification surfaces live under:

```text
/konnected/certifications/*
```

including programs, exam preparation/registration and result dashboards.

## Ownership

Certification state remains KonnectED-owned. An external attestation or interoperability mapping can be referenced without becoming a second source of certification truth.
