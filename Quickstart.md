# Quickstart — v8

v8 adoption is additive. A minimal deployment can keep an existing v6/v7 artifact unchanged and add language/query companions around it.

## Minimal architecture

```text
canonical Kristal/Kristall
        │
        ├── lexical stack (optional)
        └── query index (derived)
                 ↓
              KQP query
                 ↓
          AI context bundle
```

## Example: semantic identity + language

Canonical semantic material can use stable IDs:

```text
KQ847291 -- KP31 --> KQ42
```

A French lexical companion can resolve only the human-facing representation. It does not alter the relation.

If no French term is available, the resolver returns the semantic ID plus an explicit missing lexical status instead of guessing.

## Example: AI query

A KQP request can ask for a bounded semantic slice:

```json
{
  "mode": "semantic_slice",
  "roots": ["KQ847291"],
  "traversal": {
    "direction": "out",
    "max_depth": 2
  },
  "budget": {
    "max_nodes": 120,
    "max_bytes": 131072
  }
}
```

The result must say whether it is complete or partial and why anything was omitted. The AI Context Compiler can then convert the result into semantic atoms and optional `symbol_table_v1` compact encoding.

## Next steps

- [[Version-Stack-v6-v7-v8]]
- [[Language-Layer]]
- [[AI-Query-Layer]]
- [[Core-Invariants-v8]]
- [[Reference-Runtime-v8]]
