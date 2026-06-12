# Workflow: Build & Validate

This workflow turns structured epistemic input into a compiled artifact and records validation findings without confusing validation with compilation.

---

## Inputs

Typical inputs include:

- Structured Epistemic State;
- extractor outputs projected into Structured Epistemic State;
- datasets;
- institutional records;
- research submissions;
- local notes;
- mythology or fiction corpora;
- previous artifacts or shard inputs.

---

## Build

The build step compiles input into a Working Exchange.

It should record:

- source references;
- build ID;
- compiler name and version;
- configuration hash;
- technical canonicalization profile;
- hash target policy;
- reproducibility-affecting policies;
- lineage.

---

## Validate

Validation may target:

- assertions;
- Structured Epistemic States;
- Exchanges;
- shards;
- datasets;
- Runtime Packs;
- reader policies;
- federation manifests.

Validation produces Validation Reports.

---

## Important v5 distinction

Validation is scoped.

A failed or incomplete validation does not necessarily mean the artifact cannot exist. It means the artifact or assertion must not be presented as validated outside the supporting policy, scope, certainty level, and authority channel.

---

## Outputs

Common outputs:

- Working Exchange;
- Validation Reports;
- warnings and errors;
- lineage records;
- optional Authority Recognition artifacts;
- optional Reference Exchange when recognition applies.

---

## Operational checklist

- [ ] Is the input represented as or projected into Structured Epistemic State?
- [ ] Are assertion statuses explicit?
- [ ] Are certainty levels explicit?
- [ ] Are validation policies declared?
- [ ] Are authority channels declared where relevant?
- [ ] Are scope fields present?
- [ ] Are provenance and evidence references preserved?
- [ ] Are build-affecting policies recorded?
- [ ] Are Validation Reports emitted?

---

## Related pages

- [[Artifact-Exchange]]
- [[Artifact-Validation-Report]]
- [[Trust-Authority-and-Signatures]]
- [[Identity-and-Determinism]]
