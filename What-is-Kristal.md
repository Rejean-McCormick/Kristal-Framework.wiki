# What is Kristal?

Kristal is a portable, deterministic architecture for structured knowledge, epistemic state and reproducible knowledge artifacts.

It is not one database format or one ontology model.

## Four accumulated generations

- **v6** defines portable epistemic state and independently addressable assertions;
- **v7** adds stable semantic identity, registries, factorization and orchestration;
- **v8** externalizes language and adds exact semantic query/read models;
- **v9** separates logical state from build, physical materialization and runtime access.

## The v9 mental model

```text
what knowledge means
        ↓
Logical Artifact(s)
        ↓
immutable State Snapshot
        ↓
Derivations + Materializations
        ↓
Exchange / Runtime / Query / AI views
```

## What Kristal tries to preserve

- identity without label coupling;
- provenance and evidence;
- applicability and value-state distinctions;
- explicit disagreement and unknowns;
- authority boundaries;
- reproducible build lineage;
- representation independence;
- explicit completeness/partial-result semantics;
- deterministic publication and rollback.

## What it deliberately avoids

Kristal does not require all knowledge to be triples, rows, graph edges or documents. It standardizes the envelope and lifecycle around domain-native structures.

The most compact v9 principle is:

```text
KNOWLEDGE != BUILD != MATERIALIZATION != READ MODEL
```
