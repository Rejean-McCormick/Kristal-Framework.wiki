# Kristal Framework — Wiki

**Current working standard baseline: Kristal `9.0.0-draft.1`.**

Kristal v9 is the **Semantic State Architecture** release. It preserves the frozen v6 portable epistemic state, v7 semantic identity/Kristall layer and v8 language/query capabilities, then adds a representation-independent state architecture around them.

The central rule is:

```text
KNOWLEDGE
    !=
BUILD
    !=
MATERIALIZATION
    !=
READ MODEL
```

A Kristal is no longer assumed to have one universal physical shape. A domain may keep a relation, graph, DAG, AST, hierarchy, corpus, event ledger or other native structure as its canon while still participating in the same rules for identity, integrity, derivation, publication and interoperability.

```text
v6 portable epistemic state
            +
v7 KQ/KP/KA/KS + Kristall
            +
v8 language + exact query/read models
            │
            ▼
      Kristal v9 state architecture
      ├── Logical Artifacts
      ├── immutable State Snapshots
      ├── Logical Commitments
      ├── Derivations
      ├── Materializations
      ├── Exchange / Runtime
      └── Build → Publish → Activate
```

V9 is **additive**. A valid v6/v7/v8 artifact does not become invalid because it does not use v9 features.

---

## Start here

- [[Kristal-v9]] — what changed in v9 and why
- [[Status-v9]] — draft/qualification status
- [[Version-Stack-v6-v7-v8-v9]] — how the generations fit together
- [[What-is-Kristal]] — system-level mental model
- [[Getting-Started]] — adoption path
- [[Quickstart]] — minimal v9 implementation path
- [[Core-Invariants-v9]] — non-negotiable architectural boundaries
- [[Architecture-v9]] — logical state, derivation, materialization and runtime

### State architecture

- [[Logical-Artifacts]]
- [[State-Snapshots-v9]]
- [[Identity-and-Commitments-v9]]
- [[Derivations-and-Reproducibility-v9]]
- [[Materialization-v9]]
- [[Exchange-and-Runtime-v9]]
- [[Build-Publish-Activate-v9]]
- [[Federation-and-Coverage-v9]]

### Compatibility and qualification

- [[Compatibility-v6-v7-v8-v9]]
- [[Contract-Evolution-v9]]
- [[Migration-v8-to-v9]]
- [[Conformance-v9]]
- [[KristalDiag-v9]]
- [[Reference-Runtime-v9]]

### Security and trust

- [[Authority-Provenance-and-Trust-v9]]
- [[Security-and-Confidentiality-v9]]
- [[Trust-Authority-and-Signatures]]
- [[Semantic-Fingerprints-and-Integrity]]

### Preserved v8 capability layers

- [[Language-Layer]]
- [[Semantic-Universe-and-Lexical-Kristals]]
- [[Lexical-Resolution]]
- [[AI-Query-Layer]]
- [[Query]]
- [[AI-Context-Compiler]]

---

## The v9 shift

### The native shape is allowed to remain native

V6 portable assertions remain valid and important, but v9 no longer assumes that every domain-native canon must be physically or conceptually flattened into assertion objects.

Examples:

```text
Pokémon       → large homogeneous relations
Recipes       → procedure DAG
VehicleDiag   → conditional multiplex graph
MathKristal   → formula AST + proof/theory/representation graphs
UCKK          → federated hierarchy of child Kristals
HospitalOps   → security-separated authority planes
Pi Theory     → small layered epistemic corpus
```

The common v9 layer is the **Logical Artifact** contract around the native structure, not a universal payload model.

### Logical identity is not storage identity

V9 distinguishes:

```text
SEMANTIC ID
    !=
LOGICAL COMMITMENT
    !=
BLOB DIGEST
```

A repack, recompression, resegmentation or index rebuild may change physical bytes without changing the logical state.

### State is immutable composition

A v9 State Snapshot binds exact Logical Artifact commitments and pinned external references. Mutable selectors such as `HEAD`, `current` or `latest` may be used during discovery, but published state membership is immutable.

### Build, publication and activation are separate

```text
BUILD != PUBLISH != ACTIVATE
```

A successful build does not automatically become published knowledge. A published state does not automatically become the active production state.

---

## Core v9 invariants

```text
LOGICAL STATE != PHYSICAL MATERIALIZATION
KNOWLEDGE != ASSERTION LIST
DOMAIN-NATIVE SHAPE != PORTABLE PROJECTION
SEMANTIC IDENTITY != CONTENT IDENTITY
LOGICAL COMMITMENT != BLOB DIGEST
REPACK != LOGICAL REVISION
INDEX != SOURCE OF TRUTH
RUNTIME PACK != CANONICAL STATE
SHARD != SEGMENT
STATE COMPOSITION != AUTHORITY MERGE
REFERENCE != OWNERSHIP TRANSFER
EPISTEMIC PROVENANCE != BUILD PROVENANCE
PARTIAL AVAILABILITY != NEGATION
OPTIMIZATION MUST NOT SILENTLY CHANGE SEMANTICS
SMALL KRISTAL MUST STAY SMALL
```

See [[Core-Invariants-v9]].

---

## Status of v9

`9.0.0-draft.1` is implemented and testable, but it is intentionally not labeled final yet. The state architecture, schemas, TCK and reference implementation exist; the remaining work before finalization is qualification/freeze discipline rather than a redesign of the model.

KristalDiag v9 independently recomputes the v9 commitment profiles in Python rather than reusing the Framework JavaScript implementation. See [[KristalDiag-v9]].

The inherited v6/v7/v8 pages remain part of this wiki because v9 explicitly depends on those frozen contracts.
