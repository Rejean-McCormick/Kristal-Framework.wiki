# Operations

The operational lifecycle below is inherited from the frozen v9 semantic-state and v10 hosting profiles. The current proposed v11 draft adds strict semantic identity, approved lexical layers and external crosswalks; it does not rewrite historical commitments or transfer publication/activation authority. Apply the checks appropriate to the declared profile, and keep local candidate reads distinct from admission.

## Monitor

- blob-digest failures;
- Logical Commitment mismatches;
- stale Runtime Packs/indexes against source State commitment;
- unsupported contract/profile versions;
- semantic identity resolution failures;
- mutable/unpinned references in publication candidates;
- derivation inputs that are not pinned;
- missing provenance/evidence;
- applicability/value-state drift;
- lexical missing/conflict rates;
- query partial/truncated rates and causes;
- unavailable shards/segments;
- activation compare-and-swap conflicts;
- rollback/revocation policy violations;
- accidental promotion of read/model output to authority.

## Additional v11 checks before any candidate handoff

- Validate registry identity roles and graph references against the exact v11 contract, including namespace and collision checks.
- Keep crosswalk proposals distinct from reviewed mappings; do not substitute Wikidata Q/P IDs for native semantic identities.
- Measure direct, explicit-fallback, missing and conflicted lexical coverage separately. A successful read is not evidence of complete realization.
- Validate the intended owner/tool pins; the Branch 02 Kit draft.4 pin is not a general certification of every older consumer.
- Record the input state, derived view and validation evidence separately. A private view or sidecar never becomes a new canonical artifact by being rendered.

See [v11 conformance](Conformance-v11), [owner interop and pins](V11-Owner-Interop-and-Pins), and [security boundaries](Security-and-Trust-Boundaries).

## Operational invariants

```text
STATE SNAPSHOT != HEAD
BUILD != PUBLISH != ACTIVATE
READ MODEL != CANONICAL STATE
PARTIAL RESULT != NEGATIVE RESULT
STORE WRITE != PUBLISH AUTHORITY != ACTIVATE AUTHORITY
```

## Release shape

Prefer:

```text
candidate blobs
→ verified materializations
→ immutable State Snapshot
→ publication
→ atomic activation
```

The active pointer moves last.

See [[Build-Publish-Activate-v9]], [[Operations-Release-Strategy]] and [[Operations-Observability-and-Troubleshooting]].
