# v10 Status & Compatibility Baseline

| Area | Status in the supplied snapshots |
| --- | --- |
| Framework proposed standard | `10.0.0-draft.3` — Hosted Kristal Network Architecture |
| Semantic foundation | v9 State Snapshots and commitments unchanged |
| Inherited capability layers | v6 + v7 + v8 + v9 |
| GitHub reference host | `kristal.host/github/1.0` (optional profile) |
| Local/Authoring Kit | `3.2.4` |
| Kristal Manager | `0.1.0-alpha.11` |
| GitHub Bootstrap/Setup | `1.1.0-alpha.10` |
| KristalDiag snapshot | v10 examiner; its README **targets `10.0.0-draft.2`**, not confirmed qualified for Framework draft.3 |

## What changed since v9

- **Draft.1/v10:** node manifests, host bindings, publications and directories around unchanged v9 state.
- **Draft.2:** tightened validation, verifiable publication bundles, managed GitHub workflow controls and commitment implementation hardening without redefining v9 commitments.
- **Draft.3:** GitHub AI/read-surface verification and collection indexes for scalable collection traversal, while preserving v9 semantics.

The Framework version, the diagnostic examiner's pinned target, and each tool version are **different version dimensions**. A successful check against one snapshot is not proof of full qualification against every later draft.

## Status interpretation

Draft is not the same as final. Capability claims should identify actual supported profiles and verification evidence; a validator's PASS is not epistemic authority.

See [[Conformance-v10]], [[Compatibility-v9-v10]], [[Toolchain-v10]] and [[Status-v9]] (historical v9 status).

*Sources: Framework `docs/00_STATUS.md`, `spec/v10/Conformance.md`; tool repositories' `VERSION` and `README.md` files in the supplied snapshots.*
