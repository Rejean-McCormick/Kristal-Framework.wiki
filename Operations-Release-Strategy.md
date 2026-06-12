# Operations: Release Strategy

A Kristal release strategy controls how artifacts, Runtime Packs, authority registries, reader policies, and activation pointers move through environments.

---

## Release units

A release may include:

- Exchange;
- Runtime Pack;
- Validation Reports;
- Authority Recognition artifacts;
- Authority Registry updates;
- Federation Manifest;
- Shard Manifests;
- Reader Policies;
- Revocation updates.

---

## Release stages

Common stages:

1. build;
2. validate;
3. recognize if applicable;
4. publish;
5. distribute;
6. verify;
7. activate;
8. monitor;
9. rollback if needed.

---

## Activation strategy

Activation should be scoped by:

- tenant;
- environment;
- region;
- service;
- authority channel;
- reader policy;
- Runtime Pack version.

---

## Canary strategy

Canary releases should validate:

- hash/signature verification;
- query behavior;
- reader policy enforcement;
- label preservation;
- latency and error rates;
- rollback readiness.

---

## Rollback readiness

A release is not operationally safe unless the prior known-good activation target is still available and verifies under current policy.

---

## Related pages

- [[Workflow-Publish-and-Distribute]]
- [[Workflow-Activate-Rollback-Downgrade]]
- [[Operations-Compatibility]]
