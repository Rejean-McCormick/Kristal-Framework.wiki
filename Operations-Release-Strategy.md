# Operations: Release Strategy

A v8 release strategy treats canonical source material and optional capability/read artifacts as different release concerns.

## Release units may include

- v6 `kristal_state` artifacts;
- v7 semantic registries / Mesh / KOS material;
- validation / recognition / trust material;
- lexical Kristals and lexicon stacks;
- query-index build profiles;
- KQP capability metadata;
- AI context/compact-encoding profiles;
- semantic-fingerprint profiles;
- compatibility adapters.

## Recommended stages

1. validate canonical v6/v7 source material under inherited contracts;
2. validate v8 companion schemas/capabilities;
3. publish content-addressed canonical artifacts;
4. publish lexical companions separately;
5. build/rebuild derived query indexes;
6. verify index/source fingerprint linkage;
7. canary KQP behavior, completeness and continuation;
8. validate AI context budgets/provenance/trust metadata;
9. activate consumer capability/profile versions;
10. monitor and retain rollback targets.

## Canary checks

Verify:

- inherited hash/signature behavior remains unchanged;
- semantic ID meaning did not drift;
- lexical fallback is deterministic;
- unsupported query modes fail explicitly;
- partial results are not treated as negatives;
- model output does not bypass authorization;
- rollback can restore previous read/capability versions without rewriting canonical history.

## Rollback

Rollback normally selects an older capability/read-model/lexicon version. It should not erase later canonical history or rewrite assertions to compensate for lost v8 features.
