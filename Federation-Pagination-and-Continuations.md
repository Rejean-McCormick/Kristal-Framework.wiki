# Federation, Pagination and Continuations

**Version boundary.** This is an inherited v8 query/AI profile, not a new v11 canonical graph contract. V11 strict identities are namespace-scoped; lexical resolution and external Wikidata mappings remain distinct. The V8 reference runtime can query multiple local sources but does not claim remote federation transport conformance. See [Reference Runtime v8](Reference-Runtime-v8) and [Kristal v11](Kristal-v11).

## Federation

A logical Kristall may span many shards/operators. Federated query must preserve:

- semantic identity namespace;
- source/shard provenance;
- snapshot/source fingerprints;
- unresolved or missing shard state;
- parent budget accounting.

A timeout or unavailable shard yields `partial` unless policy explicitly requires fail-closed behavior.

## Pagination

Every paginated operation must declare or derive a stable ordering key. Cursor state is opaque to clients and should bind to the normalized query and source state.

## Continuation safety

A continuation should fail rather than silently resume against incompatible source state when snapshot consistency is required.

## Streaming

Streaming transport is optional. Every emitted page/atom still belongs to the same query/source state, and early termination must remain explicit when the transport supports it.

## Unknown outcome

If a federated subquery's completion state is unknown, the coordinator records that uncertainty instead of inferring success or absence.
