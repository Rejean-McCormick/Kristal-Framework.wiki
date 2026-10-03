# Kristal Framework — Wiki

**Current standard baseline: Kristal 8.0.0.**

Kristal is a portable, deterministic knowledge-state standard. **v8 does not replace the v6/v7 semantic core**: it preserves the v6 portable state model and the v7 semantic identity/Kristall model, then adds two optional capability layers:

1. **Language Layer** — external, composable lexical Kristals instead of embedding every language in canonical semantic artifacts;
2. **AI Query Layer** — exact semantic query, typed traversal, bounded AI context compilation and compact AI-oriented projections.

```text
v6 portable state / assertions
            +
v7 KQ/KP/KA/KS + Kristall / Mesh / KOS
            │
            ▼
      Kristal v8 capabilities
      ├── Language Layer
      └── AI Query Layer
            │
            ▼
   derived human / AI views
```

The governing rule is:

```text
v6/v7 semantic truth + optional v8 capabilities = v8 deployment
```

Language artifacts, query indexes, query results, caches and AI context bundles are **derived/read-side material**. They do not become semantic authority merely because they are useful or fast.

---

## Start here

- [[Kristal-v8]] — what changed in v8 and why
- [[Version-Stack-v6-v7-v8]] — how v6, v7 and v8 fit together
- [[What-is-Kristal]] — the system-level mental model
- [[Quickstart]] — minimal v8 adoption path
- [[Core-Invariants-v8]] — the non-negotiable semantic boundaries
- [[Architecture-v8]] — canonical core, lexical companions, read models and context compilation

### Language

- [[Language-Layer]]
- [[Semantic-Universe-and-Lexical-Kristals]]
- [[Lexical-Resolution]]

### AI-native query

- [[AI-Query-Layer]]
- [[Query]]
- [[Query-Algebra-and-Planning]]
- [[Federation-Pagination-and-Continuations]]
- [[AI-Context-Compiler]]
- [[AI-Compact-Encoding]]

### Integrity, trust and compatibility

- [[Semantic-Identity-and-Registries]]
- [[Semantic-Fingerprints-and-Integrity]]
- [[Security-and-Trust-Boundaries]]
- [[Adapters-v6-v7]]
- [[Compatibility-v6-v7-v8]]
- [[Conformance-v8]]
- [[Reference-Runtime-v8]]

---

## The v8 shift

### Meaning is not language

A semantic identity such as `KQ…` or `KP…` does not derive its meaning from an English or French label. Human lexicalization lives in external lexical Kristals. A deployment can compose, for example:

```text
fr-core
+ fr-science
+ fr-chemistry
+ fr-college
+ fr-CA
+ project lexical delta
```

without embedding hundreds of languages in every semantic Kristal.

### AI context is not canonical state

An AI should not have to load an entire Kristal or rely only on prose/chunk retrieval. v8 separates approximate discovery from exact semantic query:

```text
natural-language request
        ↓
approximate discovery (optional)
        ↓
resolved semantic IDs
        ↓
exact KQP query
        ↓
semantic/evidence result
        ↓
AI Context Compiler
        ↓
bounded model context
```

A partial result remains explicitly partial. Missing data caused by a budget, unavailable shard or missing lexicon must never be silently interpreted as absence or negation.

---

## Core v8 invariants

```text
SEMANTICS != LANGUAGE
READ MODEL != CANONICAL STATE
MODEL OUTPUT != AUTHORITY
SCHEMA VALID != SEMANTICALLY VALID
SEMANTIC FINGERPRINT != BYTE HASH
PARTIAL RESULT != NEGATIVE RESULT
FUZZY DISCOVERY != SEMANTIC ANSWER
EXTENSION != CANONICAL MUTATION
```

See [[Core-Invariants-v8]] for the complete set.

---

## Portable core remains valid

The v6 pages in this wiki remain relevant because **`kristal_state/6.0` is still a valid portable truth artifact in v8**. v7 adds semantic identity and Kristall orchestration; v8 adds optional access/representation capabilities around that substrate.

For the portable state model, continue with:

- [[Kristal-State]]
- [[Valuations-and-Value-Semantics]]
- [[Coordinates-and-Applicability]]
- [[Record-Roles]]
- [[Actionability-and-Human-Boundaries]]
- [[Information-Layers-and-Operational-Boundaries]]
