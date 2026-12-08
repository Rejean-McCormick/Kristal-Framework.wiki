# Identity & Determinism

Kristal v9 preserves inherited deterministic identity and v8 semantic fingerprints while adding separate artifact/state Logical Commitments.

## v11 compatibility and immutable history

> Source: `spec/v11/01-core-spec/kristal-v11-core-spec.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Compatibility

v11 SHALL preserve v6–v10 byte commitments and all historic locks. Existing `kristal_v6` referents and text properties remain legitimate **inside legacy artifacts**. They are not promoted into the v11 graph without an explicit, reviewable resolution record. Identity migrations create new logical revisions under existing v9 rules, not silent mutation of committed history.

The identity registry's `namespace_id` is part of identity scope. `KQ1001` in two namespaces is **not** automatically the same entity; identity comparisons MUST include namespace. A Wikidata `Q1001` is always distinct from either. No local minting algorithm may issue real Wikidata QIDs or PIDs.

## Three different identities

Do not collapse:

1. **semantic identity** — stable KQ/KP/KA/KS or v6 referent identity;
2. **byte/content identity** — inherited canonical bytes/hash under the source contract;
3. **semantic fingerprint** — optional v8 derived digest over a declared semantic projection.

```text
IDENTITY != LABEL
SEMANTIC FINGERPRINT != BYTE HASH
HASH IDENTITY != FACTUAL AUTHORITY
```

## Canonicalization

The v6 canonicalization profile and inherited v7 content/hash boundaries remain unchanged. Enabling v8 must not recalculate old identities merely because a language/query capability was added.

## Deterministic projections

Derived indexes, lexical resolutions, query plans and AI bundles should declare source state/fingerprints and their transformation/profile inputs so reproducible outputs can be rebuilt where promised.

## Semantic fingerprint

A semantic fingerprint can ignore non-semantic presentation fields under a versioned profile, but it never replaces source byte identity. See [[Semantic-Fingerprints-and-Integrity]].

## Identity is not authority

A reproducible digest proves identity/integrity under its profile. It does not prove factual correctness, validation or authority recognition.
