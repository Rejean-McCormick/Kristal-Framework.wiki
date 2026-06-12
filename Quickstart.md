# Quickstart

This quickstart gives the operational shape of a Kristal v5 flow. It is conceptual; exact commands depend on your compiler, storage, and runtime tooling.

---

## 1. Start with structured epistemic input

The v5 input model starts from a **Structured Epistemic State**.

It should preserve:

- assertions;
- assertion status;
- certainty level;
- scope;
- provenance;
- evidence;
- validation metadata where available;
- authority references where available;
- lineage.

`Claim-IR` may be used by extractors, but it is not the universal required input boundary.

---

## 2. Compile a Working Exchange

Compile the state into a Working Exchange.

The Working Exchange is:

- immutable;
- content-addressed;
- queryable;
- portable;
- reproducible within its declared build surface;
- explicit about its artifact status.

Working does not mean false. It means not necessarily recognized as a reference artifact.

---

## 3. Validate under declared policy

Run validation appropriate to the target:

- schema validation;
- profile validation;
- evidence checks;
- authority checks;
- domain-specific validation;
- reader-policy validation.

Produce Validation Reports.

---

## 4. Apply authority recognition if needed

If the artifact or assertions should become reference material for a scope, record Authority Recognition.

Recognition must identify:

- authority channel;
- scope;
- recognition status;
- validation policy;
- certainty level;
- `validated_as` classification.

---

## 5. Publish and distribute

Publish the Exchange, Validation Reports, Authority Recognition artifacts, and supporting files.

Distributors should preserve integrity metadata, signatures, revocation references, and lineage.

---

## 6. Build a Runtime Pack

Build a Runtime Pack when you need offline or optimized query.

The Runtime Pack must preserve labels needed by reader policy:

- assertion status;
- validation status;
- certainty level;
- `validated_as`;
- authority channel;
- scope;
- provenance;
- lineage.

---

## 7. Query with reader policy

Select a reader policy before presenting results.

Common modes:

- `reference_only`
- `validated_only`
- `high_certainty_only`
- `research`
- `creative`
- `all_with_labels`
- `custom`

Reader policy determines visibility, not artifact existence.

---

## Next pages

- [[What-is-Kristal]]
- [[Artifacts]]
- [[Workflow-Build-and-Validate]]
- [[Workflow-Publish-and-Distribute]]
- [[Query-Basics]]
