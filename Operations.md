# Operations

Kristal operations cover release, distribution, activation, rollback, compatibility, observability, and troubleshooting.

The operational model preserves the v5 separations:

```text
artifact existence
≠ artifact integrity
≠ validation status
≠ authority recognition
≠ reader visibility
≠ runtime activation
```

---

## Main operations pages

- [[Operations-Release-Strategy]]
- [[Operations-Observability-and-Troubleshooting]]
- [[Operations-Compatibility]]

---

## Operational responsibilities

Operators should ensure:

- artifacts are published with stable identity;
- required hashes and signatures verify;
- revocations are applied;
- activation is atomic;
- rollback is available;
- reader policy is enforced;
- authority and scope labels are preserved;
- Runtime Packs preserve validation and certainty labels;
- monitoring surfaces integrity, validation, activation, and query failures separately.

---

## What operations must not do

Operations should not:

- treat working artifacts as reference artifacts without recognition;
- hide validation scope;
- flatten authority channels;
- strip certainty labels;
- expose rejected or revoked material when policy blocks it;
- present scoped validation as universal truth.
