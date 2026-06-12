# Operations: Observability & Troubleshooting

This page describes what to monitor and how to diagnose Kristal v5 build, validation, distribution, activation, federation, reader policy, and query failures.

---

## What to observe

### Build pipeline

- success/failure rate;
- duration;
- queue depth;
- retries and timeouts;
- compiler version and config hash;
- reproducibility mismatches.

### Validation

- validation status counts;
- validation policy failures;
- evidence missing;
- schema failures;
- profile failures;
- rejected or disputed assertions.

### Authority and trust

- signature verification failures;
- trust root mismatch;
- unrecognized authority channel;
- revoked key or authority;
- recognition status changes.

### Distribution and activation

- publish failures;
- missing artifact references;
- hash mismatch events;
- activation failures;
- rollback events;
- downgrade blocks;
- stale pack rejection.

### Query and reader policy

- query latency;
- pagination errors;
- capability mismatch;
- reader policy denial;
- missing labels;
- unexpected visibility.

---

## Recommended log fields

Use structured logs with:

- `tenant_id`
- `environment`
- `build_id`
- `artifact_id`
- `runtime_pack_id`
- `authority_channel_id`
- `reader_policy_id`
- `validation_policy_id`
- `scope.domain`
- `scope.subdomain`
- `stage`
- `event`
- `duration_ms`
- `error_code`
- `correlation_id`

---

## Common troubleshooting paths

### Artifact verifies but content is hidden

Check reader policy, authority channel filters, validation status filters, certainty level filters, and scope filters.

### Artifact exists but cannot activate

Check activation policy, revocation state, compatibility, tenant/environment scope, and Runtime Pack source artifact status.

### Federation shows conflicting claims

This may be expected. Check whether the composition policy is `preserve_disagreement` and whether reader policy includes disputed positions.

### Query result missing labels

Check Runtime Pack materialization and query contract. The pack may not have preserved labels required by the reader policy.

---

## Related pages

- [[Operations]]
- [[Operations-Release-Strategy]]
- [[Query-Pagination-and-Capabilities]]
- [[Workflow-Activate-Rollback-Downgrade]]
