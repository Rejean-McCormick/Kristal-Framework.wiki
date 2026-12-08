# Concepts & Mental Model

Kristal v9 separates concerns that must not collapse into one artifact or authority.

## The five planes

1. **domain/epistemic knowledge** — v6/v7 or a v9 domain-native Logical Artifact;
2. **semantic identity/orchestration** — v7 KQ/KP/KA/KS, Mesh, KOS mappings and projections;
3. **language/query access** — v8 lexical Kristals, KQP and AI contexts;
4. **derivation/materialization** — v9 build lineage and physical representations;
5. **publication/activation** — immutable State Snapshots selected by operational channels.

## The three identities

```text
semantic ID      → which logical object?
logical commitment → which exact logical revision/content?
blob digest       → which exact bytes?
```

These are deliberately different.

## Native shape, common lifecycle

Kristal does not require every knowledge domain to share one data structure. The common architecture standardizes identity, integrity, provenance, composition and lifecycle while allowing the payload to remain domain-native.

## Accumulation

```text
source / observation / research
        ↓
domain-native canonical artifact(s)
        ↓
State Snapshot
        ↓
materializations + query/language/runtime projections
        ↓
human / AI use
        ↓
new candidate work
        ↓
validation / admission / publication boundary
```

The final boundary matters: model output, a query index or a runtime cache does not automatically mutate canonical state.

See [[Version-Stack-v6-v7-v8-v9]].

## Référence propriétaire — snapshot du 7 décembre 2026

Current v11 entry point, while older conceptual examples remain historical.

### Kristal v11 — Canonical Semantic Identity & Lexical Separation

**Status:** `11.0.0-draft.4` — proposed standard; **not** published as final conformance.

Kristal v11 *adds* a strict semantic identity profile to the frozen v6–v10 foundation. Its graphs carry only Kristal semantic identities for nodes, properties, assertions and sources. Language is resolved through lexical dictionaries; Wikidata is an external mapping, never an alternative master namespace.

```text
v6 epistemic state + v7 KQ/KP/KA/KS + v8 lexical/query + v9 commitments + v10 hosting + v11 strict semantic identity
```

- Core specification (`01-core-spec/kristal-v11-core-spec.md`)
- Identity and Wikidata crosswalk (`Identity-and-Wikidata.md`)
- Lexical boundaries (`Lexical-Boundary.md`)
- Dictionary management: 300+ languages, imported/curated layers (`Dictionary-Management.md`)
- Legacy resolution and migration (`Legacy-Resolution.md`)
- diK dictionary-app interoperability (`diK-Interoperability.md`)
- diK alpha.7 / Authoring Kit draft.3 exchange companion (`diK-Toolkit-Exchange.md`)
- Conformance (`Conformance.md`)

This draft **does not rewrite** frozen v7 registry schemas with `preferred_label`, existing v8 lexicons with compatibility identity spaces, v9 commitments, v10 host contracts, or old state commitments. Its `schemas/v11` contracts opt into a stricter profile; legacy formats remain readable under their own declared versions.

Source du dépôt : `spec/v11/Home.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
