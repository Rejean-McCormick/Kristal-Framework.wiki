# Query — Kristal Query Protocol (KQP)

**Protocol:** `kristal-query/1.0`

KQP is the v8 machine contract for AI-oriented **read query**. It retrieves and projects canonical semantic material; it does not decide truth and does not create authority.

## Experimental private read envelope (0.1)

> Source: `docs/EXPERIMENTAL_UNIFIED_READ_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

The response envelope is an additive, opt-in contract, not a replacement for V11. Five explicit read modes are available: active index metadata, V11 candidate, structured native occurrence, registered native artifact, registered native record. Each mode has its own status and scoped key. Every result denies new authority, activation authorization and production integration. The active mode does not retrieve full active graph content. A V11 candidate assertion returns both the projection and original assertion, not a merged assertion. Native structured values are read through the 0.1 companion validator with exact original digests and Decimal decoding. Artifact readers return JSON without semantic promotion; non-JSON content is never returned or executed. Exact source digest and pointer remain authoritative for representation, not truth. Native record lookups return the record plus its full document context. No automatic external matching or editorial approval.

A Reader session assumes frozen private generation files, with a trusted report SHA supplied by the caller and the SQLite digest verified at session open; do not run concurrent writers. Original bytes used for individual results are rechecked on read. This is not a security sandbox for malicious installed code, nor a reader for live production workspaces. Preserve the prior generation directories. Compatibility with historical V11 readers is maintained by leaving all existing files and published contracts untouched.

## Request

A request can declare:

- `query_id` and query mode;
- semantic roots;
- optional discovery method;
- namespace/Kristal/shard/source scope;
- typed traversal direction and property constraints;
- semantic/status/source filters;
- evidence policy;
- pagination/continuation cursor;
- hard resource budget;
- optional lexical rendering request;
- output encoding preference.

Free-form intent may guide ranking but cannot override typed constraints.

## Budget

Portable hard limits include:

- `deadline_ms`;
- `max_items`;
- `max_nodes` / `max_edges` where relevant;
- `max_bytes`;
- optional `max_tokens` only with a declared `tokenizer_id`.

Child/federated queries consume the parent budget; they do not receive a fresh independent budget.

## Result

A result declares:

- normalized execution plan;
- source-state fingerprints;
- resolved roots / discovery candidates;
- returned semantic material;
- conflicts / unresolved items;
- `status: complete|partial|error`;
- semantic/evidence/source completeness;
- truncation reasons;
- continuation cursor;
- explicit omissions.

`partial` means useful but incomplete. It must never be interpreted as a negative answer about omitted material.

## Derived status

KQP results, indexes and plans are read models:

```text
QUERY INDEX != SOURCE OF TRUTH
QUERY PLAN != ASSERTION
PARTIAL RESULT != NEGATIVE RESULT
```

See [[Query-Basics]], [[Query-Algebra-and-Planning]] and [[Federation-Pagination-and-Continuations]].
