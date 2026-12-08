# Referents & Domain-Neutral Model

> **v9 compatibility note:** This page documents the retained v6 portable-state semantics. V9 preserves the contract as a frozen substrate and may wrap/project it through Logical Artifacts without redefining it. See [[Version-Stack-v6-v7-v8-v9]].

Kristal keeps **identity of what an assertion is about** separate from the assertion itself.

A referent may represent a person, collective, place, work, document, concept, process, object, system or another stable domain entity.

## v11 structural identities and literals

> Source: `spec/v11/01-core-spec/kristal-v11-core-spec.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Normative principle

**SEMANTIC IDENTITY != LEXICAL LABEL != EXTERNAL IDENTIFIER**

A conforming new canonical *v11 semantic graph* MUST use a namespace-scoped opaque `KQ` item/entity, `KP` property, `KA` assertion and `KS` source identifiers in their structural roles. A label, natural-language predicate, legacy URN, Wikidata `Q` or `P`, or a generated English/French slug MUST NOT be an identity in a v11 canonical graph. A string-valued, typed **literal datum** is permitted as the *object value* of a property, but MUST NOT serve as a subject, predicate, source or identity key.

The profile introduces additive artifacts:

- `kristal_identity_registry`: issued identities, scoped by `namespace_id`, without canonical labels;
- `kristal_semantic_graph`: language-neutral canonical edges, provenance and typed literal values;
- `kristal_lexical_dictionary`: `KQ`/`KP` → language-specific labels and aliases;
- `kristal_external_crosswalk`: evidence-backed `KQ`↔Wikidata `Q`, `KP`↔Wikidata `P` records;
- `kristal_legacy_resolution_requests`: explicit requests for non-destructive legacy interpretation.
- `kristal_dictionary_catalog`, `kristal_wikidata_lexical_record` and `kristal_curated_dictionary`: versioned lexical source and human-reviewed layers, with scoped KQ/KP references, per-locale precedence, snapshot provenance and file digests. These are not a second canonical graph.

- `kristal_external_lexical_record` (JSONL) supplies source-stamped, reviewed third-party dictionary entries; `kristal_dik_coverage_report` and `kristal_dik_conversion_plan` supply interoperable, non-executable application outputs.

All new artifacts MUST validate their schema **and** the v11 semantic integrity rules, including referential integrity, ID uniqueness and crosswalk collision checks. JSON Schema alone is insufficient. Duplicated names MAY refer to distinct concepts; identical labels MUST NOT imply equivalence.

## Domain neutrality

The core should remain shallow enough that consumers can build different navigation lenses without redefining referent identity.

A botanical reader might navigate family → genus → species. An automotive reader might navigate manufacturer → platform → model → year. A historical reader might organize by technology → manifestation → occurrence.

These are domain projections over stable identities.

## External identifiers

Wikidata, VIAF, provider IDs and similar identifiers are external anchors. They can aid matching and provenance; they do not replace the internal referent identity or establish the truth of assertions about it.

## Taxon concept vs taxon name

The same principle becomes especially important in domains with changing classification: the referent concept should not be confused with one current label or external identifier.
