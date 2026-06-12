# Artifacts

Kristal v5 produces a small set of standard artifacts that can be verified, distributed, queried, composed, and interpreted under reader policy.

This page is a map of what exists, what it is for, and when you see it.

> This wiki stays high-level. For exact fields and schemas, use `kristal-docs-v5/02-schemas/` and the examples in `kristal-docs-v5/10-examples/`.

---

## Core artifacts

### Structured Epistemic State

**What it is:** the normative v5 input unit. It represents assertions with scope, status, certainty, provenance, evidence, validation, and authority metadata.

**When you get it:** before compilation, after extraction/resolution, or as an explicit submitted state.

### Exchange

**What it is:** a compiled working or reference artifact.

**When you get it:** after compiling a Structured Epistemic State or equivalent accepted input.

See: [[Artifact-Exchange]]

### Validation Report

**What it is:** scoped validation findings for an assertion, artifact, shard, dataset, runtime pack, reader policy, federation, or authority surface.

See: [[Artifact-Validation-Report]]

### Runtime Pack

**What it is:** an offline/query-optimized package derived from an Exchange or shard set.

See: [[Artifact-Runtime-Pack]]

---

## Federation artifacts

### Shard Manifest

**What it is:** a manifest for a scoped shard, including scope, integrity, validation, and authority-channel metadata.

See: [[Artifact-Shard-Manifest]]

### Federation Manifest

**What it is:** a deterministic composition of shards, authority channels, validation policies, reader policies, and disagreement-preserving composition rules.

See: [[Artifact-Federation-Manifest]]

### Authority Registry

**What it is:** the artifact that defines authority channels, trust roots, recognition policies, validation policies, revocation rules, and scope rules.

See: [[Artifact-Authority-Registry]]

---

## Supporting artifact families

Kristal v5 also uses or may reference:

- Authority Recognition artifacts
- Reader Policies
- Revocations
- Review bundles
- Transparency log entries
- Query contracts
- Runtime pack manifests
- Test vectors

---

## Conceptual dependency graph

```text
Structured Epistemic State -> Exchange
Exchange -> Runtime Pack
Exchange / Shard / Assertion -> Validation Report
Authority Channel -> Authority Recognition
Shard Manifest -> Exchange or shard payload
Federation Manifest -> Shard Manifests + authority registry + reader policies
Reader Policy -> visible/queryable/renderable subset
```

---

## How to choose what you need

- If you want to compile structured work: **Structured Epistemic State + Exchange**
- If you want to evaluate status: **Validation Report**
- If you want offline query: **Runtime Pack**
- If you want multi-authority composition: **Shard Manifest + Federation Manifest + Authority Registry**
- If you want controlled visibility: **Reader Policy**
