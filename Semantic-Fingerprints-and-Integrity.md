# Semantic Fingerprints and Integrity

> **v9 note:** V8 semantic fingerprints remain valid under their profiles. They are not retroactively replaced by v9 Logical Commitments; see [[Identity-and-Commitments-v9]].


v8 separates **byte/content identity** from **semantic fingerprinting**.

```text
SEMANTIC FINGERPRINT != BYTE HASH
```

## Byte identity

Inherited v6/v7 content hashes continue to identify canonical bytes under their declared canonicalization boundaries. v8 does not change those rules.

## Semantic fingerprint

A semantic fingerprint is an optional derived digest over a versioned semantic projection. It is useful for caching, deduplication and query continuation when irrelevant presentation differences should not change the semantic key.

A fingerprint must declare a profile, for example:

```text
kristal.semantic-fingerprint/v1
```

The profile defines included semantic fields, excluded presentation/derived fields, canonical ordering, scalar encoding, hash algorithm and domain separator.

Processors cannot invent local exclusion lists while claiming the same profile.

## Language exclusion

Canonical semantic fingerprint profiles should normally exclude external lexical labels when those labels do not alter meaning. Lexical Kristals have their own content/fingerprint identities.

## Tamper evidence

A local hash chain or Merkle root is not independent proof if the same attacker can rewrite both data and chain head. High-assurance deployments should anchor release/snapshot roots in an independently governed system and define restore/fork reconciliation.

## Authority

A valid digest proves identity/integrity under its profile. It does not prove factual correctness or epistemic authority.

## Référence propriétaire — snapshot du 7 décembre 2026

v11 identity boundary, distinct from v8 fingerprints.

### Scope and allocation

Use the existing v7 identifiers: `KQ…` items, `KP…` properties, `KA…` assertions, `KS…` sources. Their scope is `(namespace_id, id)`; allocators MUST prevent reuse **within** their namespace, persist issuance and expose a collision check. A future allocation service may be distributed, but this draft supplies **no global allocator**. The examples are illustrative and do not reserve production KQ IDs.

Before minting a new KQ/KP an authoring implementation SHOULD consult its local identity registry and, when available, the local Wikidata mirror to find identity candidates. If an existing local identity represents the intended concept, reuse it. If no verified match exists, mint a **new KQ/KP**, never a synthetic `Q…`/`P…`. Candidate matches do not block local minting when justified, but MUST remain reviewable.

### Independent crosswalk

`kristal_external_crosswalk` is separate from the graph. A mapping records local namespaced identity, exact external system and id, mapping relation, status and, when accepted, evidence-backed review. `exactMatch`, `closeMatch`, `broadMatch`, `narrowMatch`, `relatedMatch` are **not interchangeable**. Wikidata Q maps only to KQ and Wikidata P maps only to KP. `candidate`, `rejected`, `superseded` entries MUST NOT be used as exact substitutes.

An accepted exact mapping MUST have an explicit decision id, method and `KS` evidence reference; validators MUST reject multiple accepted `exactMatch` records for the same KQ/KP *or* Wikidata Q/P **within the same namespace and crosswalk view** unless a reconciliation decision explicitly supersedes old records and the active view is unique. The supplied validator requires simple uniqueness in a single document.

Source du dépôt : `spec/v11/Identity-and-Wikidata.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
