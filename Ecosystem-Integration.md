# Ecosystem Integration

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Strict v11 uses namespace-scoped KQ/KP/KA/KS identities, separate lexical dictionaries and versioned external Wikidata Q/P crosswalks. Keep prior v6–v10 contracts and their original qualification evidence distinct. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Reader contract pin observation — V11

The supplied Konstellation upstream v5 reader-policy, runtime-pack-manifest and structured-epistemic-state schemas and v6 kristal-state schema match the Framework copies byte for byte (4/4). These historical contract copies do not imply current v11 qualification or migration; the separately verified Integration Pack draft.4 pin retains its own scope.

> **December 7, 2026 update:** Framework 11.0.0-draft.4 remains a draft. Branch 02 records pinned source compatibility with Kit and diK, not final standard ratification. See [V11 Owner Interop and Pins](V11-Owner-Interop-and-Pins). Dated evidence below retains its original scope.

> **v9 note:** V9 preserves ecosystem authority boundaries while adding pinned state/artifact composition. See [[Federation-and-Coverage-v9]].


Kristal v8 participates in larger systems without absorbing their authority.

## General pattern

```text
source system / acquisition
        ↓
canonical evidence / state
        ↓
Kristal v6 / Kristall v7
        ↓
optional v8 Language + Query layers
        ↓
consumer / AI / interaction layer
        ↓
owner admission / execution contract
```

## AI integration

AI clients should preferably use:

```text
approximate discovery
   ↓
semantic identity resolution
   ↓
exact KQP query
   ↓
AI Context Compiler
```

rather than treating rendered prose or vector similarity as semantic authority.

## Operational owners

Interaction kernels, workflow systems, Orgo/Konnaxion-like services or other owners remain responsible for admission and execution. Kristal can describe actionability and supply context; it does not acquire execution permission.

## External KOS

Wikidata, UNESCO, MeSH, GBIF, GeoNames and similar systems can be mapped through anti-corruption/KOS adapters. Their identifiers do not replace Kristall semantic identity merely because a mapping exists.

## Projection is not canon

Consumer indexes, UI summaries, query caches, lexicalized views and AI context bundles are rebuildable projections.
