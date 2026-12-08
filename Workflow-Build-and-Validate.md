# Workflow: Build & Validate

## v11 pin and fixture gates

> Source: `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Implementation and acceptance requirements

1. Pin an exact Framework version *and* the 13 corresponding source file digests before authoring/reading v11 graph data.
2. Require independent producer/consumer fixtures for graph, registry, crosswalk, dictionary catalog and literal handling; include invalid namespace, unapproved Q/P match, missing/fallback lexical coverage and changed digest cases.
3. Treat every import plan, candidate lexical catalog and structure template as noncanonical until the authorized Kit workspace accepts it by a distinct reviewed transaction.
4. Do not promote the draft.3-to-draft.4 byte parity result to full v11 TCK, actual dictionary import verification or permission to publish a Kristal.
5. Future Framework revisions require a separately approved compatibility decision; do not edit frozen v11 schemas/TCK to satisfy application tests.

**Proof command for this snapshot:**

```bash
python tools/v11/check_consumer_pin.py --consumer-pin ../Authoring-Kit/contracts/v11-framework-pin.json
python tools/validate_all.py
```

A local source-tree path must be adapted to the actual user's checkouts; the commands do not contact GitHub. See the accompanying Branch02 `HANDOFF.md` for consumed schemas, proof limits and open owner decisions.

## 1. Identify canonical meaning first

A build may begin from observations, source documents, extracted claims, domain-native models, organizational rules, prior Kristals or machine-generated candidates.

Preserve the domain's true native structure. Do not flatten a DAG/AST/graph merely because a generic assertion representation exists.

## 2. Preserve inherited semantics

For v6, preserve referents, assertions, valuations, applicability, roles, provenance/evidence and actionability.

For v7, preserve KQ/KP/KA/KS identity, Mesh/KOS mappings and unresolved/conflicting states.

For v8, preserve language/query boundaries and completeness semantics.

## 3. Normalize under the Logical Contract

The domain contract determines collection semantics, defaults and logical projection before the v9 Logical Commitment is calculated.

## 4. Validate in layers

```text
schema validation
        ↓
domain semantic validation
        ↓
epistemic/referential validation
        ↓
authority/admission policy where applicable
        ↓
Logical Commitment verification
```

Schema validity alone is not semantic validity or authority.

## 5. Record the Derivation

Declare exact source commitments, transform identity/version, parameters and toolchain/policy inputs that affect the result.

```text
EPISTEMIC PROVENANCE != BUILD PROVENANCE
```

## 6. Build derived capabilities separately

After logical artifacts are valid:

- build v6 portable projections where needed;
- build v8 lexical/query companions;
- build v9 materializations/runtime packs;
- verify every derived output binds to the correct source commitment.

## Checklist

- [ ] Is the native canon explicit?
- [ ] Are semantic IDs stable and not label-derived?
- [ ] Are ordered/set-like collections defined before hashing?
- [ ] Is epistemic provenance separate from build lineage?
- [ ] Are derived indexes rebuildable?
- [ ] Does the declared Logical Commitment recompute exactly?
- [ ] Are external dependencies pinned rather than mutable?
- [ ] Does model output still pass deterministic admission gates?
