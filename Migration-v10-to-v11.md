# Migrating to v11 without destroying historical state

**v11 is additive:** preserving valid v9 logical state and v10 hosting remains the default. A v10 hosted node does **not** need its v9 state or published bytes rewritten merely because v11 exists.

## Explicit legacy resolution preflight

> Source: `spec/v11/Legacy-Resolution.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

Use the input request contract `kristal_legacy_resolution_requests` to list **specific source paths whose values serve as semantic identifiers**. Do not blindly scan and rewrite all strings in a committed Kristal. The v11 proof-of-concept tool:

```sh
python tools/v11/resolve_legacy.py \
  --requests examples/v11/legacy-resolution-requests.example.json \
  --lexicon examples/v11/lexicon-fr.example.json \
  --lexicon examples/v11/lexicon-en.example.json \
  --crosswalk examples/v11/external-crosswalk.example.json
```

It emits a report: `resolved` means a **unique deterministic dictionary/exact accepted crosswalk candidate**, not independently proven semantic equivalence to the original text; `ambiguous` lists all candidates, and `unresolved` creates no identity. Proposals require a separate admitted migration decision before modifying source files. Unreviewed lexical resolution MUST NOT be taken as a canonical rewrite approval.

A migration pipeline SHALL:

1. inventory identities and predicates in legacy graphs while excluding natural-language values, citations and source text;
2. reconcile known registry IDs, then external IDs via **accepted exact** crosswalk records, then search the lexical candidates;
3. review ambiguities, version decisions and provenance, and mint any justified missing KQ/KP in a namespace registry;
4. emit a new v11 graph revision and a report of unresolved references;
5. preserve original bytes, v9 commitments, source paths and reversal/audit history.

A missing Wikidata dump changes candidate coverage, not the validity of an existing local identity. This version does not implement automatic Wikidata dump ingestion or cross-repository migration. Those belong in the Authoring Kit's producer tooling and require integration tests.

## Choosing a path

**Path A — Existing legacy Kristal:** leave its historic contract intact. Inventory source identity strings and older labels; use [[Legacy-Migration-v11]] only when adopting a strict v11 semantic graph is explicitly desired. Build new logical artifacts/revisions, never mutate the old committed ones.

**Path B — New strict-v11 Kristal:** allocate namespace-scoped KQ/KP/KA/KS with the internal authority; create a graph, dictionaries and Wikidata crosswalk, register artifacts in Authoring Kit 4 and enable v11 checks. `Q…` never replaces `KQ…` in the graph itself.

**Path C — Arketype design scaffold:** `create --authoring v11` yields an empty Kit 4 workspace and readiness guide, not a compliant graph. Finish authoring and register real artifacts before opting into strict conformance.

## Source audit and migration gates

1. Pin original source hashes, commitments and the old schema/version.
2. Distinguish legacy semantic identifiers from textual/literal content.
3. Generate candidate KQ/KP resolution proposals; review ambiguity and provenance.
4. Publish reviewed crosswalk and dictionary layers as separate immutable versions.
5. Only after approval produce a **new** canonical graph and Logical Artifact commitments.
6. Run the Framework TCK and Kit-specific tests; preserve original snapshots and explicit rollback route.

An absent Wikidata Q or a missing translation does not invalidate an existing internal KQ. The same graph can be rendered in many languages as dictionaries evolve without creating new semantic identities.

**See also:** [[Compatibility-v9-v10]] · [[Conformance-v11]] · [[Wikidata-Crosswalk-v11]].
