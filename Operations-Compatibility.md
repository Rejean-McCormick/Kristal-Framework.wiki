# Operations: Compatibility

Kristal v9 is additive over v6/v7/v8. Operational compatibility must preserve inherited semantics while allowing v9 state/materialization capabilities to be adopted independently.

## Branch 02 consumer compatibility evidence

> Source: `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Verified local source interfaces

- The supplied Kit 4.0.0-draft.4 declares `kristal-integration-framework-pin/v11.0-draft.4` and hashes 13 Framework source files. Run `python tools/v11/check_consumer_pin.py --consumer-pin <kit>/contracts/v11-framework-pin.json` for a **read-only** independent check against this Framework checkout. A changed hash, unsupported version or missing file is rejected.
- diK alpha.7 includes vendored copies of **11 v11 JSON schemas** originating in the Framework draft.3 contract. The supplied draft.4 schemas are byte-identical to these 11 copies. **Schema parity does not prove runtime or version-wide interchangeability**. diK's own read-only checker can compare the selected sources.
- Authoring Kit's optional `scripts/check_branch02_interop.py` exercises a real pinned Kit/Framework *fixture* and records that the Framework reference and Kit coverage reports match, with no canonical changes.
- Arketype design metadata is not a namespace or identity authority. Its new external Kit option is explicitly selected, and leaves the 19 historical templates in place.
- Kristalizer's explicit Kit dependency can be inspected with `kit-status --framework PATH`, refusing unapproved versions and mismatched pin bytes.
- SenTient produces **unreviewed external Q/P candidates**, not Framework semantic identities or an `accepted exactMatch` decision.

## Stable expectations

Consumers should version-gate changes to:

- v6 canonicalization/hash boundaries and `kristal_state` semantics;
- v7 KQ/KP/KA/KS identity semantics;
- valuation/value-state meaning;
- record-role/actionability meaning;
- validation/recognition meaning;
- lexical stack resolution policy;
- KQP query/result contracts;
- semantic-fingerprint profiles;
- compact encoding profiles.

## Additive evolution

Deployments may add optional lexicons, query indexes, context compilers, encodings and specialized query modes when capability negotiation makes support explicit.

## Breaking evolution

Treat as breaking unless explicitly versioned:

- redefining an existing semantic ID or property;
- turning a label into semantic identity;
- changing inherited content-hash boundaries;
- silently promoting a derived read model to canonical truth;
- treating `partial` as negative/complete;
- changing lexical precedence without declaring stack/profile changes;
- changing semantic-fingerprint projection under the same profile ID.

## Upgrade principle

Prefer machine-readable capabilities, adapters and validation over heuristic compatibility. See [[Compatibility-v6-v7-v8]].
