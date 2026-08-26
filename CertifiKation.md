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

## Current UI

Certification surfaces live under:

```text
/konnected/certifications/*
```

including programs, exam preparation/registration and result dashboards.

## Ownership

Certification state remains KonnectED-owned. An external attestation or interoperability mapping can be referenced without becoming a second source of certification truth.
