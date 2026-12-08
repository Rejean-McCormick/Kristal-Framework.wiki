# AI Query Layer

**Version boundary.** This is an inherited v8 query/AI profile, not a new v11 canonical graph contract. V11 strict identities are namespace-scoped; lexical resolution and external Wikidata mappings remain distinct. The local operational reader exposes a frozen qualified V11 graph or exact scoped assertion; it is not a general live query endpoint. See [Reference Runtime v8](Reference-Runtime-v8) and [Kristal v11](Kristal-v11).

The AI Query Layer lets an AI retrieve compact, exact semantic context without loading an entire Kristal or relying only on prose/chunk retrieval.

## Preferred flow

```text
natural-language request
    ↓ approximate discovery (optional)
candidate semantic IDs
    ↓ deterministic identity resolution
exact graph / assertion / evidence query
    ↓ typed KQP plan
semantic result / continuation
    ↓ context compiler
bounded AI context bundle
```

Approximate discovery can use lexical search, embeddings or ranking. Discovery remains distinguishable from exact semantic query.

## Standard query families

- `identity_lookup`
- `neighborhood`
- `semantic_traversal`
- `evidence_closure`
- `authority_resolution`
- `temporal`
- `diff`
- `capability`
- `constraints`
- `cross_kristal`
- `lexical`
- `unknowns`
- `semantic_slice`

Implementations may add namespaced custom modes but must expose their normalized plan and capability support.

## Progressive disclosure

Large evidence/source payloads should use a claim-check style: return semantic/evidence references, digests and compact metadata first, then expand only when needed.

## Exactness boundary

After identity resolution, traversal uses declared semantic IDs and canonical source references. Similarity scores, embedding distance and model confidence are never factual assertions.

## Planner boundary

An AI model may propose a KQP request. The query engine validates and normalizes it deterministically. The model does not gain authority by requesting a wider scope, more budget, privileged shards or mutation rights.

See [[Query-Algebra-and-Planning]], [[AI-Context-Compiler]] and [[Security-and-Trust-Boundaries]].
