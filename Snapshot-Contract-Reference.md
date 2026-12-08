# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** EkoH source shapes; no assumption of a deployed common runtime or granted access.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Konnaxion-Technical-Architecture-&-Services) · [Home](Home)

## `backend/konnaxion/ekoh/services/ga_experience_0_2.schema.json`

SHA-256: `aee497c3df99eb81f54d8030f64ba2da6a2b94387ffd9b1bc501daf0e4057aab`

- `title`: `"Kristal EkoH — experience candidate (non-normative)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="arketype.kristal-ekoh.experience-candidate/0.2" |
| `state_ref` | yes | type="string"; pattern="^urn:kristal:state:[a-z0-9][a-z0-9-]*$" |
| `revision` | yes | type="integer"; minimum=1 |
| `subject_ref` | yes | $ref="#/$defs/reference" |
| `esco_release` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `synthetic` | yes | type="boolean" |
| `experiences` | yes | type="object"; additionalProperties={"$ref":"#/$defs/experience"} |

Named definitions: `text`, `reference`, `refs`, `esco_refs`, `context`, `task_ref`, `valuation`, `experience`.

## `backend/konnaxion/ekoh/services/ga_excerpt_0_1.schema.json`

SHA-256: `0868209e4bf30e89972ca23ca883e7b9d4e3d1eeb0575e3e89f8ad55ae6424e1`

- `title`: `"Kristal EkoH — non-authorizing excerpt preview"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `state_ref` | yes | type="string"; pattern="^urn:kristal:state:[a-z0-9][a-z0-9-]*$" |
| `revision` | yes | type="integer"; minimum=1 |
| `subject_ref` | yes | $ref="#/$defs/reference" |
| `esco_release` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `synthetic` | yes | type="boolean" |
| `format` | yes | const="arketype.kristal-ekoh.excerpt-preview/0.1" |
| `experiences` | yes | type="array"; uniqueItems=true; items: type="object" |

Named definitions: `reference`, `esco_refs`.
