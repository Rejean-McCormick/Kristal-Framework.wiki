**v11 note:** the active *proposed* standard is [[Kristal-v11]] (`11.0.0-draft.4`). This document retains the foundational v9/v10 workflow; for a new strict KQ/KP graph use [[Authoring-Kit-v11]] and [[Dictionary-Management-v11]]. For older text-identified graphs use [[Legacy-Migration-v11]], never a global word replacement.

---

# Getting Started

**For a new hosted-network deployment (v10 `10.0.0-draft.3.2`):** first identify or preserve the exact v9 semantic state below; then add a node manifest, host binding(s) and capabilities. The GitHub host profile is optional. Use [[Migration-v9-to-v10]], [[GitHub-Reference-Profile-v10]] and [[Workflow-GitHub-v10]] for the operational path.

The steps below remain the **v9 semantic authoring foundation**, not the full v10 host setup.

Kristal v9 does **not** require rewriting valid v6/v7/v8 material. Adoption starts by identifying what is already canonical and what is derived.

## 1. Identify the native canon

Ask:

- What data structure actually owns the domain meaning?
- Which files are portable projections?
- Which are read indexes/caches?
- Which external systems retain authority?

Do not choose a storage codec first.

## 2. Preserve inherited contracts

Keep existing `kristal_state/6.0`, KQ/KP/KA/KS and v8 query/language artifacts valid under their original rules.

## 3. Define Logical Artifact boundaries

Choose domain units with coherent schema, identity, authority and lifecycle.

A tiny v6 state can remain one Logical Artifact. A complex research system may have several native artifacts.

## 4. Define commitments

For every native contract, define:

- ordered vs set-like collections;
- logical fields;
- default/null/absent semantics;
- excluded physical metadata;
- commitment profile.

## 5. Create an immutable State Snapshot

Pin exact owned artifact commitments and any external state/artifact dependencies.

## 6. Declare Derivations where reproducibility matters

Separate build provenance from epistemic provenance.

## 7. Materialize only as needed

- small artifact → inline;
- huge homogeneous relation → factorized/segmented;
- graph/DAG/AST → keep native if appropriate;
- query/search indexes → Runtime/Derived.

## 8. Preserve v8 language/query layers

Lexical Kristals, KQP and AI context compilation remain valid read-side capabilities around the v9 state.

## 9. Publish then activate

```text
BUILD → VALIDATE → PUBLISH IMMUTABLE SNAPSHOT → ACTIVATE
```

## 10. Claim only implemented conformance profiles

See [[Conformance-v9]] and [[KristalDiag-v9]].

## Référence propriétaire — snapshot du 7 décembre 2026

Current v11 normative entry point; older commands depend on version.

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
