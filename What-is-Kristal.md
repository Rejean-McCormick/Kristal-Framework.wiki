# What is Kristal?

Kristal is a portable architecture for structured knowledge, epistemic state and reproducible knowledge artifacts. It is not one database format, an ontology imposed on every domain, an application authorization service or a claim that a statement is true.

## Current contract and version stack

The latest **proposed** semantic contract in the supplied checkout is `11.0.0-draft.4` (`kristal.semantic-identity/11.0`). It is additive, not a replacement for earlier state and hosting contracts.

| Generation | Responsibility |
|---|---|
| v6 | Portable epistemic state and independent source/projection boundaries |
| v7 | Semantic identifiers and reference spines |
| v8 | Language and query layers |
| v9 | Logical artifacts, commitments, reproducible derivations and state snapshots |
| v10 | Hosted-network publication and discovery over retained v9 state |
| v11 draft.4 | Namespace-scoped canonical identity, typed graph and external lexical dictionaries/crosswalks |

See [[Version-Stack-v6-v7-v8-v9-v10-v11]] and [[Kristal-v11]]. Existing v6–v10 commitments remain valid under their own contracts; no silent migration follows from the existence of v11.

## Semantic identity is not a label

Canonical v11 structural references are scoped by namespace: KQ (entity), KP (property), KA (assertion), KS (source). A human-language label, legacy URN or external Wikidata Q/P is not a canonical structural identifier. A typed string literal can be an object value. The identity registry, semantic graph, lexical dictionaries and evidenced external crosswalk remain independently versioned artifacts. An accepted exact mapping requires a distinct review decision; matching words alone never establish identity. See [[Semantic-Identity-v11]], [[Dictionary-Management-v11]] and [[Wikidata-Crosswalk-v11]].

## What the inherited model preserves

A logical artifact has identity and commitments independent of a particular materialization. State snapshots reference immutable revisions; derivations express reproducible transformations. Publication, activation and operational decisions remain distinct. The Framework defines contracts and validation, not domain truth, source custody, application access control or publication approval.

## Which path to choose

- For an existing committed Kristal, use its own version and preserve the original bytes. See [[Legacy-Migration-v11]] for explicit, reviewed resolution.
- For a new canonical v11 graph, use [[Authoring-Kit-v11]] with a verified Framework pin and [[Conformance-and-Ecosystem-v11]]. Schema validity alone is insufficient.
- For private review of native data or a candidate graph, use only the explicit experimental companion reader contract appropriate to the selected data. This is not canonical adoption or permission to activate or publish. See [[Query]] and [[Security-and-Trust-Boundaries]].

## Source and qualification

Normative draft: `spec/v11/01-core-spec/kristal-v11-core-spec.md`. Local consumer interoperability: `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. Experimental reader scope: `docs/EXPERIMENTAL_UNIFIED_READ_0_1.md`. These are source facts, not newly executed tests or ratification of v11.
