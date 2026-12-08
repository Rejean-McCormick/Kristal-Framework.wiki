# Logical Artifacts

A **Logical Artifact** is the fundamental polymorphic boundary in Kristal v9.

It associates a stable logical identity and contract with a domain-native payload without forcing the payload into a universal structure.

Conceptually:

```json
{
  "artifact_id": "urn:recipe:variant:carbonara:42",
  "logical_contract": {
    "id": "recipes.procedure-graph",
    "version": "3.0"
  },
  "payload": {},
  "logical_commitment": {
    "profile": "kristal.logical/jcs-sha256-v1",
    "digest": "sha256:..."
  }
}
```

## Additive v11 artifact families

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

## Native shapes

A Logical Artifact may naturally be:

- a relation;
- a graph or cyclic graph;
- a DAG;
- an AST;
- a hierarchy;
- a matrix;
- an event ledger;
- a document/research corpus;
- a domain-specific composite object.

The v9 core does **not** define universal fields such as `nodes`, `edges`, `rows`, `events` or `assertions`.

## Logical contract responsibility

The named `logical_contract` defines:

- schema/shape;
- validation rules;
- internal stable identities;
- collection semantics;
- logical normalization;
- projection behavior;
- allowed commitment profiles.

## Assertions remain valid

V6 assertions are not deprecated. They remain the right logical unit when independently addressable claims are the natural model. V9 only removes the assumption that every domain-native canon must be an expanded assertion list.

## Epistemic overlay

A domain-native artifact may receive provenance, valuation or applicability through an explicit epistemic overlay instead of embedding v6-shaped envelopes at every internal node.

```text
DOMAIN ARTIFACT + EPISTEMIC OVERLAY
```

This preserves both native structure and Kristal's epistemic distinctions.
