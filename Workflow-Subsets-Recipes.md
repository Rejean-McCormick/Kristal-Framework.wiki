# Workflow: Subsets & Recipes

Subsets and recipes let builders produce scoped artifacts from larger inputs without losing determinism, provenance, or reader-policy-relevant labels.

---

## What a subset is

A subset is a selected portion of source material, such as:

- a domain;
- a subdomain;
- an authority channel;
- a tenant;
- a language;
- a time window;
- a reader-policy-selected view;
- a research or review slice.

---

## What a recipe is

A recipe records how the subset was selected.

It should be stable, explicit, and reproducible.

---

## What must be preserved

Subset generation must preserve:

- source identity;
- assertion IDs where possible;
- assertion status;
- certainty level;
- validation status;
- `validated_as`;
- authority channel;
- recognition status;
- scope;
- provenance;
- evidence;
- lineage.

---

## Where subsets appear

Subsets may produce:

- Structured Epistemic States;
- Working Exchanges;
- Reference Exchanges;
- Shards;
- Runtime Packs;
- query result bundles;
- export artifacts.

---

## Related pages

- [[Identity-and-Determinism]]
- [[Artifact-Shard-Manifest]]
- [[Artifact-Runtime-Pack]]
- [[Query-Basics]]
