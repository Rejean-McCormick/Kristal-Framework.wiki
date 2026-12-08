# Workflows — from semantic intent to authorized activation

The current Framework development profile is v11 draft.4. The v9 state lifecycle and v10 hosting contracts remain the foundations of exchange, publication and activation; v11 adds strict identities and lexical separation without rewriting those historical commitments.

| Stage | Input → output | Authority and gate |
|---|---|---|
| Research / mapping | Observations, source evidence → candidate assertions or identity proposals | Upstream source owners; no automatic admission |
| v11 semantic authoring | Reviewed registry + graph + crosswalk + selected catalog → validated semantic candidate | Authorized Kit workspace; pin exact Framework files; KQ/KP/KA/KS identities, separate lexical layer |
| Canonical state construction | Logical artifacts + exact dependencies → state snapshot | Declared domain/semantic owner; preserve v9 commitments |
| Physical build | State → materialization, exchange or runtime pack | Derived, reproducible artifacts; no semantic ownership transfer |
| Reader projection | Selected state → bounded read surface / native view | Reader/Manager; respect scope, availability and confidentiality |
| Immutable publication | Validated publication record + exact bytes | Explicit publishing authority; distinct from sync |
| Activation | Published immutable state → active channel pointer | Explicit host/operational authority; rollback is pointer selection, not historical mutation |

## Version-specific choices

- **v8 query/lexical:** exact identity resolution before semantic traversal. Approximate discovery is not evidence.
- **v9 state:** logical commitment, materialization and physical digest are distinct. Build → validate → publish → activate remains the state lifecycle.
- **v10 hosted network:** Sync is mutable reader-surface transport; Publication and Activation are separate and require their own evidence.
- **v11 strict profile:** do not auto-mint identity from a word or QID; external mapping and lexical coverage are checked independently. A reviewed conversion plan is not an executor. The draft.4 interop check does not approve a consumer or alter frozen schemas.

## Operator path

1. [Quickstart](Quickstart): verify local Framework inputs and select the actual pinned profile.
2. [Workflow: Build and Validate](Workflow-Build-and-Validate): run the profile-specific gates; retain failures and unresolved references.
3. [Workflow: Publish and Distribute](Workflow-Publish-and-Distribute) and [Workflow GitHub v10](Workflow-GitHub-v10): separate read-side sync and immutable publication.
4. [Workflow: Activate, Rollback and Downgrade](Workflow-Activate-Rollback-Downgrade): make explicit authorized channel changes only; preserve history.

Sources: `README.md`, `docs/12_BUILD_PUBLISH_ACTIVATE.md`, `spec/v11/01-core-spec/kristal-v11-core-spec.md`, `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. This is a workflow synthesis, not evidence of a deployed end-to-end integration.
