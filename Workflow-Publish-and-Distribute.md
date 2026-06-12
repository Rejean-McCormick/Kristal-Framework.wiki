# Workflow: Publish & Distribute

Publishing makes Kristal artifacts available. Distribution moves them across stores, mirrors, clients, or platforms.

Publishing does not by itself make every assertion validated, recognized, or visible.

---

## What can be published

A publisher may publish:

- Working Exchanges;
- Reference Exchanges;
- Validation Reports;
- Authority Recognition artifacts;
- Authority Registries;
- Shard Manifests;
- Federation Manifests;
- Runtime Packs;
- Reader Policies;
- Revocation lists;
- test vectors and examples.

---

## Publication metadata

Published artifacts should preserve:

- artifact status;
- content hashes;
- signatures where applicable;
- validation references;
- authority recognition references;
- reader policy references;
- scope;
- lineage;
- revocation references.

---

## Working vs reference publication

A Working Artifact may be published for review, research, staging, or collaboration.

A Reference Artifact should indicate the authority channel, recognition status, scope, validation policy, and certainty metadata that support its reference use.

---

## Distribution checks

Consumers should enforce required verification when declared:

- hash checks;
- signature checks;
- trust root checks;
- revocation checks;
- compatibility checks;
- downgrade/rollback rules;
- reader policy constraints.

---

## Konnaxion role

Konnaxion distribution flows may manage:

- artifact retrieval;
- manifest resolution;
- signature verification;
- activation pointers;
- runtime pack delivery;
- cache and rollback state;
- reader-policy-selected access.

---

## Related pages

- [[Workflow-Activate-Rollback-Downgrade]]
- [[Artifact-Runtime-Pack]]
- [[Artifact-Federation-Manifest]]
- [[Operations-Release-Strategy]]
