# Operations: Compatibility

This page explains how to operate Kristal v5 artifacts without breaking consumers.

Compatibility is about preserving artifact identity, query expectations, runtime behavior, reader policy semantics, and verification rules.

---

## Compatibility goals

A compatibility strategy should ensure:

- consumers can reject incompatible artifacts early;
- publishers can roll out changes gradually;
- rollback remains possible;
- reader policy behavior remains explicit;
- authority and validation labels remain interpretable;
- schema and profile changes are versioned.

---

## What should remain stable

Across compatible changes, keep stable:

- artifact identity expectations;
- technical canonicalization and hashing behavior;
- signature verification semantics;
- query contract semantics;
- reader policy interpretation;
- required labels for status, validation, certainty, authority, and scope.

---

## What may change with coordination

- additive optional fields;
- new profiles;
- new validation policies;
- new reader policy modes;
- new query capabilities;
- new Runtime Pack policies;
- new authority channels.

These should be explicitly declared and versioned.

---

## Breaking changes

Treat these as breaking unless explicitly version-gated:

- removing required fields;
- changing field meaning;
- changing technical canonicalization or hashing;
- changing signature semantics;
- changing reader policy semantics;
- changing federation composition behavior;
- changing Runtime Pack activation compatibility;
- changing authority recognition semantics.

---

## Upgrade playbook

1. Publish new artifacts without activation.
2. Validate schemas and profiles.
3. Run smoke queries under representative reader policies.
4. Verify rollback targets remain available.
5. Canary activation for a small scope.
6. Expand activation gradually.
7. Keep prior artifacts available for audit and rollback.
8. Deprecate old surfaces only after consumers have migrated.

---

## Related pages

- [[Workflow-Activate-Rollback-Downgrade]]
- [[Operations-Release-Strategy]]
- [[Operations-Observability-and-Troubleshooting]]
- [[Query-Pagination-and-Capabilities]]
