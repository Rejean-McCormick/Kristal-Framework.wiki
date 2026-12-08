# Security and Trust Boundaries

> **v9 note:** These trust boundaries remain valid. V9 adds materialization, publication and confidentiality concerns in [[Security-and-Confidentiality-v9]].

## Experimental reader trust assumptions

> Source: `docs/EXPERIMENTAL_UNIFIED_READ_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

The response envelope is an additive, opt-in contract, not a replacement for V11. Five explicit read modes are available: active index metadata, V11 candidate, structured native occurrence, registered native artifact, registered native record. Each mode has its own status and scoped key. Every result denies new authority, activation authorization and production integration. The active mode does not retrieve full active graph content. A V11 candidate assertion returns both the projection and original assertion, not a merged assertion. Native structured values are read through the 0.1 companion validator with exact original digests and Decimal decoding. Artifact readers return JSON without semantic promotion; non-JSON content is never returned or executed. Exact source digest and pointer remain authoritative for representation, not truth. Native record lookups return the record plus its full document context. No automatic external matching or editorial approval.

A Reader session assumes frozen private generation files, with a trusted report SHA supplied by the caller and the SQLite digest verified at session open; do not run concurrent writers. Original bytes used for individual results are rechecked on read. This is not a security sandbox for malicious installed code, nor a reader for live production workspaces. Preserve the prior generation directories. Compatibility with historical V11 readers is maintained by leaving all existing files and published contracts untouched.

## Model is an untrusted planner

An AI can propose a typed query, projection or mutation request. It is not the final authority for privileged effects.

```text
model proposal
   ↓
schema validation
   ↓
semantic validation
   ↓
authorization / capability / budget gate
   ↓
deterministic executor
   ↓
receipt / result
```

## Prompt/context taint

Retrieved documents, web content, logs, emails, KOS text and tool outputs are data. Context items should retain provenance, trust class, tenant/scope where applicable, sensitivity classification where applicable, and retrieval reason.

Untrusted context cannot redefine system policy, tool authority or approval requirements.

## Schema valid is not enough

A valid JSON object can still reference nonexistent identities, violate semantic constraints, exceed authority scope or request unsupported operations. Implementations distinguish at least:

```text
schema reject
semantic reject
authorization / capability reject
state / admission reject
```

## Budgets and least capability

AI/federated query limits live outside the model. Child queries consume parent budget. Components should receive only the capabilities they need: a language resolver does not need canonical write authority; a context compiler does not need mutation authority.

## Logs and evidence

Operational logs help observability but are not canonical evidence unless explicitly admitted under an evidence contract.
