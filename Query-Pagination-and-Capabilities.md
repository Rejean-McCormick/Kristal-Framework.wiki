# Query: Pagination & Capabilities

v8 processors advertise only the capabilities they actually implement. A consumer must not assume every engine supports every KQP mode, encoding, index or federation feature.

## Private operational read companion (0.1)

> Source: `docs/EXPERIMENTAL_OPERATIONAL_READ_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

This additive reader is a private snapshot reader, not an authorization boundary or production service. It exposes the complete selected V11 graph or an exact scoped assertion only after the Manager qualifies the graph against the frozen active identity/lexical index and the pinned Kit/Framework. Existing V11 schema and tools are unchanged. A graph snapshot is not a live query or a claim of factual validity. A blocked workspace has no graph payload; its index metadata remains available explicitly. `active-only` refuses all non-active layer requests. `private-review` permits prior unified-reader envelopes with original status, native data and provenance unchanged; it does not promote them or infer any new status. These application-level guards do not replace OS access controls, domain reader policies or production integration. V11 graphs do not declare native epistemic status, so the assertion reader returns NOT_DECLARED_BY_V11_GRAPH. The graph digest and trusted report SHA bind the returned snapshot. Previous generations remain required.

## Capability examples

- exact identity lookup;
- typed neighborhood/traversal;
- evidence closure;
- temporal/diff operations;
- lexical resolution;
- AI context compilation;
- `expanded_json` / `symbol_table_v1` output;
- local or remote federation;
- v6/v7 adapters.

Unsupported operations should fail explicitly rather than be guessed.

## Pagination

Pagination must preserve a stable semantic ordering. An opaque cursor should bind to:

- normalized query fingerprint;
- source snapshot/fingerprint set;
- ordering profile;
- last emitted position;
- expiry/validity policy where applicable.

If source state is incompatible with the continuation contract, resume must fail rather than silently continue against a different snapshot.

## Completeness

Every bounded/federated result should make clear whether its semantic/evidence/source coverage is complete, partial, not requested or unknown.

See [[Federation-Pagination-and-Continuations]].
