# Semantic Identity and Registries

v7 introduced opaque, namespace-scoped semantic identities that remain the semantic substrate used by v8:

```text
KQ…  entity / item
KP…  property / relation
KA…  assertion
KS…  source
```

External Wikidata, UNESCO, MeSH, GBIF, GeoNames, Orgo or other IDs are **mappings**, not Kristall master IDs unless separately represented under the Kristall identity rules.

Core identity rules include:

```text
IDENTITY != LABEL
EXTERNAL_ID != KRISTALL_ID
SIMILARITY != EQUIVALENCE
ENTITY RESOLUTION != AUTHORITY
```

A label such as `oxygen`, `oxygène` or `oxígeno` therefore does not define the semantic identity. v8 moves lexical forms into external lexical Kristals while keeping the KQ/KP/KA/KS substrate stable.

## v11 namespace and review

> Source: `spec/v11/Identity-and-Wikidata.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Scope and allocation

Use the existing v7 identifiers: `KQ…` items, `KP…` properties, `KA…` assertions, `KS…` sources. Their scope is `(namespace_id, id)`; allocators MUST prevent reuse **within** their namespace, persist issuance and expose a collision check. A future allocation service may be distributed, but this draft supplies **no global allocator**. The examples are illustrative and do not reserve production KQ IDs.

Before minting a new KQ/KP an authoring implementation SHOULD consult its local identity registry and, when available, the local Wikidata mirror to find identity candidates. If an existing local identity represents the intended concept, reuse it. If no verified match exists, mint a **new KQ/KP**, never a synthetic `Q…`/`P…`. Candidate matches do not block local minting when justified, but MUST remain reviewable.

### Independent crosswalk

`kristal_external_crosswalk` is separate from the graph. A mapping records local namespaced identity, exact external system and id, mapping relation, status and, when accepted, evidence-backed review. `exactMatch`, `closeMatch`, `broadMatch`, `narrowMatch`, `relatedMatch` are **not interchangeable**. Wikidata Q maps only to KQ and Wikidata P maps only to KP. `candidate`, `rejected`, `superseded` entries MUST NOT be used as exact substitutes.

An accepted exact mapping MUST have an explicit decision id, method and `KS` evidence reference; validators MUST reject multiple accepted `exactMatch` records for the same KQ/KP *or* Wikidata Q/P **within the same namespace and crosswalk view** unless a reconciliation decision explicitly supersedes old records and the active view is unique. The supplied validator requires simple uniqueness in a single document.

## Kristal vs Kristall

**Kristal** is a portable state/projection. **Kristall** is the encyclopedic knowledge space spanning many Kristals. Kristall preserves source boundaries and can generate oriented projections without flattening incompatible assertions into one truth document.

Large Kristall deployments should be shardable; the logical knowledge space does not require one giant file.

See [[Semantic-Universe-and-Lexical-Kristals]] and [[Version-Stack-v6-v7-v8]].
