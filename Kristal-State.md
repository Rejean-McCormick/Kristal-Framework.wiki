# Kristal State

> **v9 compatibility note:** This page documents the retained v6 portable-state semantics. V9 preserves the contract as a frozen substrate and may wrap/project it through Logical Artifacts without redefining it. See [[Version-Stack-v6-v7-v8-v9]].

`kristal_state` is the primary canonical structured artifact in Kristal v6.

It is a container for atomic assertions plus the context required to interpret them safely.

## Experimental operational snapshot read (0.1)

> Source: `docs/EXPERIMENTAL_OPERATIONAL_READ_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

This additive reader is a private snapshot reader, not an authorization boundary or production service. It exposes the complete selected V11 graph or an exact scoped assertion only after the Manager qualifies the graph against the frozen active identity/lexical index and the pinned Kit/Framework. Existing V11 schema and tools are unchanged. A graph snapshot is not a live query or a claim of factual validity. A blocked workspace has no graph payload; its index metadata remains available explicitly. `active-only` refuses all non-active layer requests. `private-review` permits prior unified-reader envelopes with original status, native data and provenance unchanged; it does not promote them or infer any new status. These application-level guards do not replace OS access controls, domain reader policies or production integration. V11 graphs do not declare native epistemic status, so the assertion reader returns NOT_DECLARED_BY_V11_GRAPH. The graph digest and trusted report SHA bind the returned snapshot. Previous generations remain required.

## Typical state-level concerns

A state normally carries:

- `schema_version`;
- `artifact_type: kristal_state`;
- deterministic identity/content hash;
- artifact lifecycle status;
- state-level applicability/context;
- source references;
- assertions;
- provenance;
- validation/recognition references;
- reader-policy references where applicable;
- lineage / build metadata / warnings where applicable.

## Assertion-level concerns

An assertion may carry:

- statement: subject → predicate → object;
- `assertion_status`;
- `valuations[]`;
- `coordinates`;
- `applicability`;
- `record_role`;
- `actionability`;
- evidence/provenance references;
- validation/recognition references;
- conflict/succession/lineage relationships.

## Atomicity

The point of atomic assertions is not minimal JSON size. It is independent addressability.

If two claims have different evidence, applicability, valuation or authority, they should be independently representable even when they appear together in prose.

## Rich payloads

An assertion object can still carry domain-specific structured payloads. Kristal does not forbid rich JSON; it wraps it in a stable envelope so the payload can be identified, contextualized, sourced, validated and superseded.

## State is not a mutable application database

A Kristal State may record a snapshot of operational state, but source applications retain ownership of their mutable records. New observations or decisions produce new traceable state rather than silently rewriting history.
