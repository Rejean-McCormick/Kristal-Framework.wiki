# Operations

Operating Kristal v8 means protecting semantic meaning, compatibility and query completeness as carefully as byte integrity.

## Monitor

- content-hash / signature failures;
- unsupported schema/standard/capability versions;
- semantic identity resolution failures;
- valuation / value-state mismatches in v6 material;
- missing provenance/evidence;
- applicability drift;
- validation/recognition conflicts;
- lexical missing/conflict rates;
- query index/source fingerprint mismatch;
- partial/truncated query rates and causes;
- continuation invalidation;
- unavailable shards / federation fan-out;
- AI context omissions and budget exhaustion;
- accidental promotion of model/read output to authority.

## Operational invariants

```text
READ MODEL != CANONICAL STATE
PARTIAL RESULT != NEGATIVE RESULT
MODEL OUTPUT != AUTHORITY
CACHE != AUTHORITY
```

Consumers should fail closed or expose an explicit unsupported/partial state when required semantics cannot be interpreted safely.

## Do not centralize operational ownership

Kristal can represent state/actionability from applications, but applications retain ownership of mutable operational data unless an explicit admission/authority architecture says otherwise.
