# Getting Started

Kristal v8 does **not** require rewriting your existing v6/v7 material. Start with the semantic source you already have, then add only the capabilities you need.

## 1. Preserve the canonical substrate

For v6, keep `kristal_state/6.0` semantics intact. For v7, keep KQ/KP/KA/KS registries, Mesh/KOS/axes and source boundaries intact.

## 2. Make semantic identity explicit

Give stable identities to concepts, entities, relations, assertions and sources. Do not use a label as identity.

See [[Semantic-Identity-and-Registries]].

## 3. Preserve provenance, scope and epistemic distinctions

The existing v6 concerns still matter: valuations, applicability, record roles, evidence/provenance, validation/recognition, conflict/succession and actionability.

## 4. Add language externally

If human rendering is needed, create/select lexical Kristals instead of adding every language to canonical semantic artifacts.

Example stack:

```text
fr-core + fr-science + fr-chemistry + fr-CA + project-delta
```

See [[Language-Layer]] and [[Lexical-Resolution]].

## 5. Build read-side indexes

Indexes are rebuildable accelerators, never source truth.

```text
READ MODEL != CANONICAL STATE
```

## 6. Query through KQP

Resolve semantic identities, validate typed scope/traversal/budgets, then execute exact graph/assertion/evidence queries.

See [[Query]] and [[Query-Algebra-and-Planning]].

## 7. Compile bounded AI context

Generate semantic atoms with provenance, completeness and omissions. Apply lexical rendering only after semantic selection.

See [[AI-Context-Compiler]].

## 8. Claim only implemented capabilities

A deployment can implement only V8-Reader, or Reader + Language, or Reader + Query, etc. See [[Conformance-v8]].
