# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Draft v11 and separate private profile; local descriptors do not change exact owner pins or prove cross-owner adoption.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](diK-Authoring-Exchange-v11) · [Home](Home)

## `schemas/v11/kristal-dik-conversion-plan.schema.json`

SHA-256: `9e6b70ad076da002208e2cd17d7a686b61981ceec20b3a60550d9f5822659475`

- `title`: `"Kristal v11 diK non-executable conversion plan (draft.3)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="11.0" |
| `artifact_type` | yes | const="kristal_dik_conversion_plan" |
| `plan_id` | yes | type="string"; minLength=1 |
| `namespace_id` | yes | type="string"; minLength=1 |
| `source` | yes | type="object"; additionalProperties=false |
| `catalog_id` | yes | type="string"; minLength=1 |
| `crosswalk_id` | yes | type="string"; minLength=1 |
| `operations` | yes | type="array"; items: $ref="#/$defs/operation" |

Named definitions: `operation`.

## `schemas/v11/kristal-dik-coverage-report.schema.json`

SHA-256: `9eef3af61beaa8d74f821429fe685fe9532a1ac3e58cc4d59bfb71e50161f586`

- `title`: `"Kristal v11 diK coverage report (draft.3)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="11.0" |
| `artifact_type` | yes | const="kristal_dik_coverage_report" |
| `report_id` | yes | type="string"; minLength=1 |
| `namespace_id` | yes | type="string"; minLength=1 |
| `graph_id` | yes | type="string"; minLength=1 |
| `graph_sha256` | yes | $ref="#/$defs/sha256" |
| `catalog_id` | yes | type="string"; minLength=1 |
| `catalog_sha256` | yes | $ref="#/$defs/sha256" |
| `semantic_reference_count` | yes | $ref="#/$defs/denominator" |
| `locales` | yes | type="array"; minItems=1; items: $ref="#/$defs/locale" |
| `all_locales` | yes | type="object"; additionalProperties=false |

Named definitions: `sha256`, `denominator`, `count`, `locale`.

## `schemas/v11/kristal-curated-dictionary.schema.json`

SHA-256: `783b668fcd0399c4ebeaa2507bcf8761493d41b768c16a0064759a8ba455a6e2`

- `title`: `"Kristal v11 reviewed curated dictionary layer"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="11.0" |
| `artifact_type` | yes | const="kristal_curated_dictionary" |
| `namespace_id` | yes | type="string"; minLength=1 |
| `language` | yes | type="string"; pattern="^[A-Za-z]{2,8}(?:-[A-Za-z0-9]{1,8})*$" |
| `entries` | yes | type="array"; items: type="object" |

## `profiles/spek/private-editorial-handoff.schema.json`

SHA-256: `bed1b16855aed839a02779651a7cfa8af6f2a7f55c731a17c04d5fdf50750d1e`

- `$id`: `"urn:kristal-framework:interop:spek:private-editorial-handoff:1.0"`
- `title`: `"Non-normative private Spek editorial handoff (not a Kristal state format)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="spek.private-editorial-handoff/1.0" |
| `status` | yes | const="PRIVATE_UNQUALIFIED_NOT_PUBLISHABLE" |
| `instance_id` | yes | type="string"; minLength=1 |
| `instance_sha256` | yes | $ref="#/$defs/digest" |
| `language` | yes | enum=["fr","en","it"] |
| `source` | yes | type="object"; additionalProperties=false; allOf (see source) |
| `template_locks` | yes | type="array"; minItems=1; items: type="object" |
| `fields` | yes | type="array"; minItems=1; items: type="object" |
| `selected_assertion_count` | yes | type="integer"; minimum=1 |
| `relations_declared_unverified` | yes | type="array"; items: type="object" |
| `qualification` | yes | type="object"; additionalProperties=false |

Named definitions: `digest`.
