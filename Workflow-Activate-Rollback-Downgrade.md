# Workflow: Activate, Rollback & Downgrade

Activation selects which artifact or Runtime Pack is active for a tenant, environment, region, service, reader policy, or authority channel.

Activation is separate from artifact existence and validation.

---

## Activation

Before activation, a client or platform should check:

- artifact identity;
- required hashes;
- required signatures;
- trust roots;
- revocation status;
- compatibility constraints;
- source artifact status;
- reader policy constraints;
- environment and tenant scope.

---

## Runtime Packs

Runtime Packs are common activation targets because they are optimized for query and offline use.

A Runtime Pack must preserve the source artifact status and reader-policy-relevant labels.

---

## Rollback

Rollback returns activation to a previous known-good artifact or pack.

Rollback should be:

- atomic;
- auditable;
- tied to explicit artifact IDs;
- subject to the same verification and policy checks as normal activation.

---

## Downgrade

Downgrade means selecting an older artifact or runtime surface.

It should be policy-gated because older artifacts may be:

- revoked;
- superseded;
- incompatible;
- missing required labels;
- signed by deprecated keys;
- outside an active reader policy.

---

## What activation does not mean

Activation does not mean:

- every assertion is universally true;
- every assertion is validated;
- all authority channels agree;
- all readers can see all material.

Reader policy still applies.

---

## Related pages

- [[Operations-Release-Strategy]]
- [[Operations-Compatibility]]
- [[Artifact-Runtime-Pack]]
- [[Trust-Authority-and-Signatures]]
