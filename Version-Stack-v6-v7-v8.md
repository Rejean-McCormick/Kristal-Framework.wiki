# Version Stack: v6 → v7 → v8

Kristal v8 is easiest to understand as a stack, not as a replacement of previous generations.

## v6 — portable knowledge/state

v6 keeps the portable canonical state model:

```text
referents + atomic assertions
        ├── valuations
        ├── coordinates / applicability
        ├── record roles / actionability
        ├── provenance / evidence
        ├── validation / recognition
        └── conflict / succession / lineage
```

The canonical artifact remains `kristal_state/6.0` where that contract is used.

## v7 — semantic identity and Kristall

v7 adds the meta-orchestration / semantic identity layer:

- `KQ…` — entities/items;
- `KP…` — properties/relations;
- `KA…` — assertions;
- `KS…` — sources;
- Kristall registries, Mesh, KOS mappings, axes and projections.

Its key rule is:

```text
IDENTITY != LABEL
EXTERNAL_ID != KRISTALL_ID
```

See [[Semantic-Identity-and-Registries]].

## v8 — language and AI access

v8 adds optional capabilities around the existing substrate:

```text
v6/v7 canonical semantic material
        ├── external lexical Kristals
        └── rebuildable query indexes
                    ↓
              exact KQP query
                    ↓
             context compiler
                    ↓
           human / AI projection
```

## Compatibility rule

A valid v6 or v7 artifact can participate in a v8 deployment **without being rewritten**. Adapters and read models may be constructed around it, but capability adoption does not authorize canonical mutation.

See [[Adapters-v6-v7]] and [[Compatibility-v6-v7-v8]].
