# Kristal v11 — Canonical Semantic Identity & Lexical Separation

**Draft:** `11.0.0-draft.4` · profile `kristal.semantic-identity/11.0` · **additive** to v6–v10.

A conforming **new v11 canonical semantic graph** uses only namespace-scoped semantic IDs for its *structural identities*. Meaning is stable independently of language and external authority systems. Labels are stored in separately versioned dictionaries, and Wikidata Q/P entries are joined through an independent crosswalk.

## New v11 artifacts

| Type (machine) | Responsibility |
|---|---|
| `kristal_identity_registry` | Issued KQ/KP/KA/KS identities, scoped by `namespace_id` |
| `kristal_semantic_graph` | KQ subjects/objects, KP predicates, KA assertions, KS sources and typed literal values |
| `kristal_lexical_dictionary` | Basic per-language KQ/KP labels and synonyms |
| `kristal_dictionary_catalog` | Per-locale file layers, priorities, explicit fallback, SHA-256 |
| `kristal_wikidata_lexical_record` | Immutable-per-snapshot imported Q/P labels/aliases/descriptions |
| `kristal_curated_dictionary` | Reviewed human changes, separate from imported files |
| `kristal_external_lexical_record` | Reviewed third-party terms with source, snapshot and rights |
| `kristal_external_crosswalk` | Versioned Q/P↔KQ/KP mapping decisions |
| `kristal_dik_coverage_report` | Deterministic KQ/KP-by-language report |
| `kristal_dik_conversion_plan` | Proposed, non-executable identity-field migration |
| `kristal_legacy_resolution_requests` | Explicit requests to resolve historical word-based identifiers |

## Boundary rules

- `SEMANTIC IDENTITY != LEXICAL LABEL != EXTERNAL ID`.
- Names are not IDs; duplicate names can point to different entities.
- A new internal ID is `KQ…`/`KP…`, never an invented Wikidata `Q…`/`P…`.
- A source string or paragraph is permitted as a **typed literal** but not a subject, predicate or opaque identity.
- `candidate` or `closeMatch` never substitutes for accepted, reviewed `exactMatch`.
- Historical v6–v10 states, their hashes, contracts and signatures are **not silently changed**.

**Read more:** [[Core-Invariants-v11]] · [[Semantic-Identity-v11]] · [[Dictionary-Management-v11]] · [[Conformance-v11]].


**Draft.4 scope:** new Framework read-only diK/Authoring Kit preflight and wiki update; semantic v11 schema/TCK bytes are unchanged from draft.3. See [[diK-Authoring-Exchange-v11]] and [[Conformance-and-Ecosystem-v11]].

## Référence propriétaire — snapshot du 7 décembre 2026

Normative v11 specification; preserve version-specific semantics.

### Kristal v11 Core Specification

Version `11.0.0-draft.4` (normative rules unchanged from draft.3). Draft profile `kristal.semantic-identity/11.0`.

### Boundaries

- A local Wikidata dump MAY assist candidate retrieval; network access to Wikidata MUST NOT be required to read or verify a Kristal graph.
- `exactMatch` requires an accepted, evidenced decision; resemblance or string equality is never sufficient.
- Reconciliation NEVER renumbers the stable local KQ/KP. A later Wikidata entry only adds an external correspondence revision.
- No AI output, lexical match, or graph similarity alone gives identity authority.
- v11 semantic conformance is not a blanket claim that all historical Kristals are migrated.

Source du dépôt : `spec/v11/01-core-spec/kristal-v11-core-spec.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
