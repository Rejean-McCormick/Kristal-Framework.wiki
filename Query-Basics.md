# Query Basics

Kristal v5 query is label-preserving.

A query result should not lose the labels that tell a reader what kind of assertion they are seeing, who recognizes it, how certain it is, and which policy made it visible.

---

## Basic query flow

1. Select a source artifact or Runtime Pack.
2. Verify integrity if required.
3. Select or resolve a reader policy.
4. Execute the declared query contract.
5. Return results with labels and provenance references.

---

## Common filters

- subject / predicate / object;
- domain or scope;
- authority channel;
- assertion status;
- validation status;
- certainty level;
- `validated_as`;
- recognition status;
- reader policy;
- time window or tenant.

---

## Result labels

Results should keep visible:

- `assertion_status`;
- `validation_status`;
- `certainty_level`;
- `validated_as`;
- `authority_channel`;
- `recognition_status`;
- `scope`;
- evidence/provenance references when available.

---

## Reader policy examples

- `reference_only`: show recognized reference material.
- `validated_only`: show material validated under allowed policies and authority channels.
- `research`: show broader material with labels.
- `creative`: show fictional, mythological, or symbolic corpora when allowed.
- `all_with_labels`: show all allowed material with explicit status labels.

---

## Related pages

- [[Query]]
- [[Query-Pagination-and-Capabilities]]
- [[Artifact-Runtime-Pack]]
