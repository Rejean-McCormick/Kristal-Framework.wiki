# Kristal v8

**Standard version:** `8.0.0`

Kristal v8 is a compatibility-preserving capability release. It keeps the v6 portable interchange/state model and the v7 semantic identity/Kristall model intact while standardizing two optional layers:

1. **Language Layer** — external lexical Kristals and deterministic lexical resolution;
2. **AI Query Layer** — rebuildable read indexes, typed exact query, semantic/evidence traversal and bounded AI context compilation.

```text
v6 portable truth + v7 semantic identity + optional v8 language/query capabilities
```

## Why v8 exists

v7 established opaque semantic identity (`KQ`, `KP`, `KA`, `KS`), external KOS mappings, Mesh traversal, projections and sharding. v8 completes two boundaries that should not be embedded in that semantic core:

- **human language is a representation of meaning, not the meaning itself**;
- **AI retrieval context is a bounded read model, not canonical state**.

v8 therefore optimizes access and rendering without mutating truth.

## What v8 does not do

v8 does not:

- rewrite valid v6/v7 artifacts;
- make labels semantic identity;
- make an AI model authoritative;
- make query indexes canonical;
- make approximate similarity a factual relation;
- force a graph database, vector database or particular storage engine;
- require all deployments to implement every optional v8 capability.

## Main pages

- [[Core-Invariants-v8]]
- [[Architecture-v8]]
- [[Language-Layer]]
- [[AI-Query-Layer]]
- [[Semantic-Fingerprints-and-Integrity]]
- [[Security-and-Trust-Boundaries]]
- [[Compatibility-v6-v7-v8]]
- [[Conformance-v8]]
