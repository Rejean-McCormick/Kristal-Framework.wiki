# Query

Kristal query surfaces expose selected material from Exchanges, Runtime Packs, shards, or federations under declared query contracts and reader policies.

Query does not decide truth. It returns what the active artifact, query contract, and reader policy allow.

---

## Query sources

Queries may run over:

- Runtime Packs;
- Exchanges;
- shard sets;
- federation-derived views;
- reader-policy-selected subsets;
- exported indexes.

---

## What query results must preserve

Query results should preserve or expose:

- assertion ID;
- statement or payload reference;
- assertion status;
- validation status;
- certainty level;
- `validated_as`;
- authority channel;
- recognition status;
- scope;
- provenance and evidence references;
- lineage;
- reader policy used.

---

## Reader policy

Reader policy is part of the query surface.

A validated-only query should not expose unvalidated assertions.

A research query may expose disputed or low-certainty material if the active policy permits it and labels are preserved.

---

## Query contract

The query contract declares:

- supported operators;
- pagination behavior;
- ordering;
- limits;
- filters;
- continuation token semantics;
- capability reporting;
- error behavior.

---

## Related pages

- [[Query-Basics]]
- [[Query-Pagination-and-Capabilities]]
- [[Artifact-Runtime-Pack]]
