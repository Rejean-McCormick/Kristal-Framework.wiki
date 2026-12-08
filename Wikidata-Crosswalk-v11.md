# Wikidata compatibility through a persistent crosswalk

Kristal **does not imitate Wikidata's Q-number sequence**. Internal KQ/KP identities remain stable and have their own namespace; Wikidata's Q/P identifiers are external records in `kristal_external_crosswalk`.

## Accepted mapping and supersession

> Source: `spec/v11/Identity-and-Wikidata.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Independent crosswalk

`kristal_external_crosswalk` is separate from the graph. A mapping records local namespaced identity, exact external system and id, mapping relation, status and, when accepted, evidence-backed review. `exactMatch`, `closeMatch`, `broadMatch`, `narrowMatch`, `relatedMatch` are **not interchangeable**. Wikidata Q maps only to KQ and Wikidata P maps only to KP. `candidate`, `rejected`, `superseded` entries MUST NOT be used as exact substitutes.

An accepted exact mapping MUST have an explicit decision id, method and `KS` evidence reference; validators MUST reject multiple accepted `exactMatch` records for the same KQ/KP *or* Wikidata Q/P **within the same namespace and crosswalk view** unless a reconciliation decision explicitly supersedes old records and the active view is unique. The supplied validator requires simple uniqueness in a single document.

### Future Wikidata alignment

On a later Wikidata dump:

1. discover possible corresponding Q/P using multilingual lexicon, type and structured context;
2. record each as candidate rather than exact;
3. verify scope and meaning; accept/reject with provenance;
4. publish a new crosswalk version/record, keeping historical mapping decisions auditable;
5. leave the internal KQ/KP, graph and existing commitment unchanged.

External redirects, splits, merges and Wikidata reuse of labels MUST NOT trigger local silent merges. When external meaning changes, record a superseding decision. A failed or offline mirror does not affect the internal graph.

## Rules

- Internal **KQ↔Wikidata Q** and **KP↔Wikidata P**; wrong combinations are invalid.
- Mappings use a typed relation: `exactMatch`, `closeMatch`, `broadMatch`, `narrowMatch`, `relatedMatch`.
- Statuses include `candidate`, `accepted`, `rejected`, `superseded`.
- An accepted exact match requires a review decision and `KS` evidence. A shared word or AI score is never proof of identity.
- A single active crosswalk view must not contain conflicting accepted exact matches; superseded decisions remain traceable.

## Existing KQ, later external Q

```text
Today:   KQ85001 → internal canonical graph
          no exact Wikidata mapping yet

Later:   Wikidata creates Q…
          candidate → context/evidence review → accepted exactMatch

Result:  KQ85001 remains unchanged
          a new versioned mapping is added externally
```

Likewise, Wikidata redirects, merges or splits do not silently merge local KQ identities. Reconciliation can supersede an old external decision but must preserve history and existing logical commitments.

## Import strategy

A local Wikidata mirror is a **candidate retrieval and lexical source**. Once a source Q/P is connected by `accepted + exactMatch`, an offline importer can extract its labels and aliases into language-specific imported dictionary layers. A candidate/closeMatch is not an accepted exact import route. Neither absence of an external Q nor a missing translation deletes the internal referent.

**See also:** [[Semantic-Identity-v11]] · [[Dictionary-Management-v11]] · [[diK-Integration-v11]].
