# Compatibility: v6, v7 and v8

v8 is additive. Compatibility is a first-class invariant.

## Required behavior

A v8 processor must preserve valid v6 and v7 artifacts without rewriting them merely to enable new capabilities.

```text
v6 artifact ─┐
             ├── adapters / derived read models ──> v8 capabilities
v7 artifact ─┘
```

## What remains stable

- v6 portable state semantics and inherited canonicalization/hash boundaries;
- v7 KQ/KP/KA/KS identity semantics;
- source/provenance/authority boundaries;
- disagreement, unresolved identity and scope;
- valid legacy surfaces claimed by the implementation.

## What v8 adds

- external lexical Kristals;
- deterministic lexical stack resolution;
- rebuildable query indexes;
- typed KQP requests/results;
- bounded AI context bundles;
- optional compact AI encoding;
- optional semantic fingerprint profiles.

These do not become canonical source truth.

## Downgrade

A downgrade may lose v8-only conveniences/capabilities, but it must not rewrite semantic assertions to compensate for the loss.

See [[Migration-v7-to-v8]] and [[Adapters-v6-v7]].
