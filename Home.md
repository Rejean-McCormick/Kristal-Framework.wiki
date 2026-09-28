# Kristal Framework — Wiki

Kristal v5 is a deterministic, portable epistemic artifact system.

It compiles **Structured Epistemic States** into immutable, verifiable, queryable artifacts while keeping validation scoped, authority plural, certainty explicit, reader policy selectable, and disagreement preserved.

This wiki is product and usage oriented. Normative requirements, JSON Schemas, examples, and conformance rules live in the technical docs under:

```text
C:\mycode\Kristal\kristal-framework\docs\Technical-Reference\kristal-docs-v5
```

---

## Start here

- **Quickstart:** [[Quickstart]]
- **What is Kristal:** [[What-is-Kristal]]
- **Mental model:** [[Concepts-and-Mental-Model]]
- **Glossary:** [[Glossary]]

---

## What Kristal v5 does

Kristal v5 lets teams:

- compile structured epistemic work into portable artifacts;
- preserve provenance, evidence, scope, certainty, validation, and authority metadata;
- distribute artifacts that can be verified offline;
- query or render selected material under explicit reader policy;
- federate multiple authority channels without erasing disagreement;
- operate rollouts, rollback, and compatibility checks safely.

---

## Core distinction

Kristal v5 keeps these concepts separate:

```text
artifact existence
≠ artifact integrity
≠ assertion status
≠ certainty level
≠ validation status
≠ authority recognition
≠ reader visibility
≠ runtime activation
```

An artifact can be signed, content-addressed, reproducible, and queryable while still containing assertions that are hypothetical, disputed, fictional, mythological, low-certainty, rejected by one authority channel, recognized by another, or hidden by a reader policy.

---

## Core artifacts

- [[Artifact-Exchange]] — compiled working or reference artifact
- [[Artifact-Runtime-Pack]] — offline/query-optimized runtime artifact
- [[Artifact-Validation-Report]] — scoped validation results and findings
- [[Artifact-Shard-Manifest]] — scoped shard pointer with authority and validation metadata
- [[Artifact-Federation-Manifest]] — composition across shards and authority channels
- [[Artifact-Authority-Registry]] — scoped authority channels, trust roots, and rules

---

## Core workflows

- [[Workflow-Build-and-Validate]]
- [[Workflow-Publish-and-Distribute]]
- [[Workflow-Activate-Rollback-Downgrade]]
- [[Workflow-Subsets-Recipes]]
- [[Workflow-Federation-and-Curation]]

---

## Technical docs

For exact fields, schemas, conformance requirements, test vectors, and examples, use:

- `kristal-docs-v5/00-overview/`
- `kristal-docs-v5/01-core-spec/`
- `kristal-docs-v5/02-schemas/`
- `kristal-docs-v5/09-test-vectors/`
- `kristal-docs-v5/10-examples/`

## New in rc.3

- [Referents & Domain-Neutral Model](Referents-and-Domain-Neutral-Model) — stable referents, shallow kinds, external-ID boundary and consumer-view neutrality.
