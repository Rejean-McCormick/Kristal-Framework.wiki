# Artifacts

Kristal v9 distinguishes **logical authority** from **physical representation**.

## v11 semantic artifacts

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

## v9 core artifacts

### Logical Artifact

Domain-native logical knowledge governed by a named `logical_contract` and protected by a Logical Commitment.

See [[Logical-Artifacts]].

### State Snapshot

Immutable composition of owned Logical Artifacts and pinned external references.

See [[State-Snapshots-v9]].

### Derivation

Build-lineage record describing declared inputs, transform, parameters/toolchain and outputs.

See [[Derivations-and-Reproducibility-v9]].

### Materialization Manifest

Binds one exact source Logical Artifact commitment to physical blobs/segments under a named materialization profile.

See [[Materialization-v9]].

### Exchange

Portable/verifiable packaging of a State Snapshot and materializations.

See [[Exchange-and-Runtime-v9]].

### Activation record

Operational pointer transition selecting a published immutable State Snapshot. Activation is not part of the logical state itself.

See [[Build-Publish-Activate-v9]].

## Preserved v6/v7/v8 artifacts

### v6 Kristal State

`kristal_state/6.0` remains a valid portable epistemic artifact.

### v7 registries / Mesh

KQ/KP/KA/KS registries, Mesh/KOS mappings, axes and projections remain the semantic identity/orchestration substrate.

### v8 lexical/query companions

Lexical Kristals, lexicon stacks, query indexes/results and AI context bundles remain read/access-side artifacts.

## Derived/read artifacts

Examples:

- query/search/vector indexes;
- normalized query plans;
- semantic slices;
- AI context bundles;
- local dictionaries;
- adjacency/reverse indexes;
- rendered human views;
- runtime databases.

```text
READ MODEL != CANONICAL STATE
```

## Legacy packaging

V5 Exchange / Runtime Pack / shard / federation pages remain in the wiki because older deployments may still expose those contracts. Do not confuse the legacy artifact names with the v9 Logical Artifact / State Snapshot model.
