# State Snapshots — v9 historical normative reference

A v9 **State Snapshot** is an immutable logical composition.

```text
STATE SNAPSHOT IS IMMUTABLE
```

A logical mutation creates a new snapshot; an existing published snapshot is never edited in place.

## Members and references

A snapshot can contain:

```text
owned logical members
+
pinned external references
```

Owned membership does not require all members to share the same payload shape.

Pinned references allow federation without copying child canon. `members[]` pins owned logical artifact commitments; `references[]` pins external artifact or state commitments without transferring ownership or authority.

## No mutable membership

Selectors such as:

```text
HEAD
main
current
latest
```

may be used during discovery/build, but a published snapshot must resolve them to exact immutable commitments.

## Parent lineage

Parent references record history/lineage. In the baseline v9 content-commitment profile, operational lineage is separate from logical content identity.

Two independently produced snapshots may therefore have the same logical content commitment while retaining different histories.

## State identity and commitment

`state_ref` is semantic identity, separate from and excluded from the baseline state-content commitment, as is `parents[]` lineage. Physical segment layout, compression, encryption envelopes, indexes, timestamps and signatures do not contribute to that commitment. Use the normative algorithm in [[Identity-and-Commitments-v9]], not a physical file hash.

## Membership removal is not erasure

If artifact `A` is present in snapshot `S1` and absent in `S2`, v9 does not imply that `A` never existed, was physically deleted, or was epistemically retracted. Those are separate domain/lifecycle operations.

See [[Build-Publish-Activate-v9]] and [[Federation-and-Coverage-v9]].

The v9 contract is retained for compatibility; it is not a v11 contract. Source: `spec/v9/State-Snapshots.md`, `schemas/v9/kristal-state-snapshot.schema.json`.
