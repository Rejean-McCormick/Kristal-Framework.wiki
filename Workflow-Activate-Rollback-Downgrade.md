# Workflow: Activate, Roll Back, Downgrade

Activation normally selects which canonical source, lexicon stack, query index/profile and projection a consumer uses. It does not rewrite historical source state.

## Activation inputs

A decision can include:

- source state / content hash;
- v7 semantic snapshot;
- lifecycle/validation/recognition status;
- lexical stack and locale policy;
- query capability/profile;
- index/source fingerprint alignment;
- environment/tenant scope;
- AI context budget/encoding profile;
- operational owner policy.

## Rollback

Rollback selects a prior known-good source/read/lexical/profile target. Do not rewrite newer canonical state to pretend it never existed.

## Downgrade

Dropping from v8 capabilities to a v7/v6 consumer may lose lexical/query/context conveniences. The downgrade must not rewrite semantic assertions to compensate for that loss.

```text
DOWNGRADE LOSS != SEMANTIC REWRITE
```

## Legacy Runtime Packs

Old Runtime Pack consumers may remain as compatibility targets. Treat them as derived materializations tied to inherited canonical source state.
