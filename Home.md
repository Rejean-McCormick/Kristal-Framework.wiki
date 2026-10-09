# Kristal Framework — Wiki

**Current Framework proposed-standard baseline: `10.0.0-draft.3` (8 October 2026 snapshot).**

Kristal v10 is the **Hosted Kristal Network Architecture**. It adds nodes, host bindings, immutable publication records and mutable discovery directories around the **unchanged v9 Semantic State Architecture**. The inherited v6/v7/v8 layers remain valid.

```text
v6 portable epistemic state
    + v7 semantic identity / Kristall
    + v8 language, exact query and read models
    + v9 polymorphic logical state / commitments / materialization
    + v10 hosting / publication / discovery
```

## Start here

- [[Kristal-v10]] — scope, contract names and new boundaries
- [[Status-v10]] — exact draft and supplied tool baselines
- [[Version-Stack-v6-v7-v8-v9-v10]] — the additive architectural stack
- [[Architecture-v10]] — semantic versus hosted-network planes
- [[Core-Invariants-v10]] — required boundaries
- [[Getting-Started]] and [[Quickstart]] — adoption path
- [[Glossary]] — terms shared across generations

## V10 — Hosted network

- [[Nodes-and-Collections-v10]] — a node is not a repository, a collection can hold many Kristals
- [[Host-Bindings-v10]] — portable hosting without semantic mutation
- [[Publication-and-Discovery-v10]] — verifiable Releases and mutable discovery
- [[Directories-and-Federation-v10]] — discovery is not federation membership
- [[GitHub-Reference-Profile-v10]] — optional GitHub host
- [[GitHub-Read-Surfaces-v10]] — draft.3 AI reader projections and collection indexes
- [[Security-and-Confidentiality-v10]] — privacy, host execution and trust

## Build and operations

- [[Toolchain-v10]] — Local Kit, Manager, Bootstrap, KristalDiag and optional Kompiler
- [[Workflow-GitHub-v10]] — local build, reader Sync, immutable Publish, optional Activate
- [[Conformance-v10]] — qualification profiles and evidence
- [[Migration-v9-to-v10]] and [[Compatibility-v9-v10]] — additive migration

## The decisive invariants

```text
SEMANTIC STATE != HOSTING != PUBLICATION LOCATION != DISCOVERY DIRECTORY
LOGICAL STATE != PHYSICAL MATERIALIZATION
HOST LOCATION != SEMANTIC IDENTITY
READ SURFACE != SEMANTIC STATE
COLLECTION INDEX != AUTHORITY
SYNC != PUBLICATION != ACTIVATION
```

A valid v9 State Snapshot does not need rewriting merely because its repository, host, read projection, directory entry or published bytes change. Exact external state federation remains pinned by the v9 State Snapshot, not declared by a mutable directory.

## Preserved semantic foundation

- [[Kristal-v9]], [[Architecture-v9]], [[Logical-Artifacts]], [[State-Snapshots-v9]]
- [[Identity-and-Commitments-v9]], [[Materialization-v9]], [[Build-Publish-Activate-v9]]
- [[Version-Stack-v6-v7-v8-v9]], [[Language-Layer]], [[AI-Query-Layer]]
- [[Conformance-v9]], [[KristalDiag-v9]], [[Migration-v8-to-v9]]

All existing v6/v7/v8/v9 pages remain available as **versioned technical references**, not as the current v10 homepage.

## Source of truth

This wiki is an explanatory guide derived from the supplied snapshots. **The normative Framework specification, JSON schemas, locks and TCK take precedence over wiki prose.** Draft status, tool pinning and profile coverage must be checked independently; a qualification PASS does not confer authority over the knowledge itself.
