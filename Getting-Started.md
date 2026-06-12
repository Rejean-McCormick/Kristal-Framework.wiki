# Getting Started

Kristal v5 is a deterministic, portable epistemic artifact system. You build artifacts from structured epistemic work, validate and recognize them under scoped policies, distribute them with integrity metadata, and query or render them under reader policy.

---

## What you can do with Kristal

- Compile Structured Epistemic States into Working Artifacts.
- Preserve provenance, evidence, status, certainty, validation, authority, and scope labels.
- Validate assertions or artifacts under explicit policy.
- Recognize artifacts or assertions through authority channels.
- Publish Reference Artifacts for declared scopes.
- Build Runtime Packs for offline query.
- Federate shards from multiple authorities without erasing disagreement.
- Control visibility through reader policies.

---

## Core building blocks

- **Structured Epistemic State** — normative input unit.
- **Exchange** — compiled artifact, either working or reference.
- **Validation Report** — scoped validation findings and status.
- **Authority Registry** — authority channels, trust roots, and rules.
- **Shard Manifest** — scoped shard metadata.
- **Federation Manifest** — deterministic composition of shards.
- **Runtime Pack** — offline/query-optimized artifact.
- **Reader Policy** — visibility and selection rules.

---

## Typical workflow

1. **Represent**
   - Create or ingest a Structured Epistemic State.
   - Preserve provenance, evidence, scope, certainty, and assertion status.

2. **Compile**
   - Produce a Working Exchange.
   - Record build metadata and technical canonicalization/hash policy.

3. **Validate**
   - Run schema, profile, policy, or domain validation.
   - Produce Validation Reports.

4. **Recognize**
   - Record authority recognition where applicable.
   - Keep recognition scoped.

5. **Publish & distribute**
   - Publish working or reference artifacts.
   - Include integrity and signature metadata where required.

6. **Package & activate**
   - Build Runtime Packs.
   - Activate only when local policy allows.

7. **Query or render**
   - Apply reader policy.
   - Preserve labels for status, certainty, validation, authority, scope, and lineage.

---

## If you are new

Read these pages first:

- [[What-is-Kristal]]
- [[Concepts-and-Mental-Model]]
- [[Artifacts]]
- [[Workflow-Build-and-Validate]]
- [[Query-Basics]]
- [[FAQ]]

---

## Technical details

Use the main repository technical docs:

- `kristal-docs-v5/00-overview/`
- `kristal-docs-v5/01-core-spec/`
- `kristal-docs-v5/02-schemas/`
- `kristal-docs-v5/10-examples/`
