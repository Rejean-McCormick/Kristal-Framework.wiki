# Query: Pagination & Capabilities

Kristal query runtimes declare their capabilities so clients can adapt, fail early, or select a different reader policy or runtime pack.

---

## Capabilities

A runtime may declare support for:

- pagination;
- cardinality estimates;
- subject/predicate/object filters;
- authority channel filters;
- validation status filters;
- certainty level filters;
- `validated_as` filters;
- scope filters;
- disagreement views;
- reader policy filters.

---

## Pagination

Pagination must be deterministic for the declared ordering and query contract.

Continuation tokens should preserve enough state to avoid skipped or duplicated rows under the same artifact identity and query contract.

---

## Capability mismatch

A client should not assume unsupported filters exist.

If a reader policy requires a filter that the runtime cannot enforce, the runtime should return an explicit capability error or require a different materialized view.

---

## Label preservation

Pagination and capabilities must not strip labels required by reader policy.

At minimum, returned results should preserve labels needed to understand:

- validation;
- certainty;
- authority;
- scope;
- status;
- lineage.

---

## Related pages

- [[Query]]
- [[Query-Basics]]
- [[Operations-Observability-and-Troubleshooting]]
