# Concepts & Mental Model

This page explains Kristal v5 in system terms: what the pieces are, how they fit, and what guarantees you should expect.

---

## Mental model in one sentence

Kristal turns structured epistemic work into portable, verifiable artifacts without confusing existence, integrity, validation, authority, certainty, or reader visibility.

---

## The core loop

1. **Collect** signals, drafts, datasets, submissions, or extracted claims.
2. **Represent** them as a Structured Epistemic State.
3. **Compile** them into a Working Artifact.
4. **Validate** assertions, datasets, artifacts, or shards under scoped policies.
5. **Recognize** authority for declared scopes.
6. **Publish** working or reference artifacts.
7. **Package** Runtime Packs for offline/query use.
8. **Read/query/render** through explicit reader policies.
9. **Evolve** through versions, forks, revocations, rollback, and federation.

---

## The separation that matters

```text
artifact existence
≠ artifact integrity
≠ assertion status
≠ certainty level
≠ validation status
≠ authority recognition
≠ reader visibility
≠ runtime activation
```

This is the core of Kristal v5.

An artifact may be technically valid and still contain uncertain, disputed, fictional, mythological, speculative, or rejected assertions.

---

## Structured Epistemic State

The Structured Epistemic State is the normative input unit for Kristal v5.

It can contain assertions, provenance, evidence, certainty, validation metadata, authority references, scope, and lineage.

`Claim-IR` may still be used by extractors and resolvers, but it is not the universal required input boundary.

---

## Working vs Reference artifacts

A **Working Artifact** is compiled, portable, and queryable. It may contain unvalidated or disputed material if those states are explicit.

A **Reference Artifact** is recognized for a declared scope by one or more authority channels.

Reference does not mean universal certainty or universal agreement.

---

## Validation

Validation is scoped. It answers questions like:

- What was evaluated?
- Which validation policy applied?
- Which authority channel issued the validation?
- What status was assigned?
- What certainty level and `validated_as` classification apply?
- Which evidence supports the result?

Validation can apply to assertions, artifacts, datasets, shards, runtime packs, reader policies, and federations.

---

## Authority

Authority is plural.

Different authority channels may recognize different assertions, corpora, policies, or reference artifacts for different scopes.

Federation must preserve those authority labels rather than merging everything into a single undifferentiated truth layer.

---

## Reader policy

Reader policy determines what a reader, runtime, query, export, or renderer may expose.

Examples:

- `reference_only`
- `validated_only`
- `high_certainty_only`
- `research`
- `creative`
- `all_with_labels`
- `custom`

---

## Integrity

Integrity protects artifacts. It does not decide whether every assertion is true.

Hashes, signatures, trust roots, and reproducibility checks answer whether an artifact is the artifact it claims to be.

They do not erase uncertainty, disagreement, fiction, mythology, or scoped validation labels.

---

## Referents

Kristal separates **identity of what an assertion is about** from the assertion itself. Referent Registry `1.0.0` provides stable refs and shallow kinds; Structured Epistemic State carries assertions, evidence, provenance, certainty, validation and authority.

A referent is not a truth claim, and a consumer's preferred navigation lens is not Kristal ontology. See [Referents & Domain-Neutral Model](Referents-and-Domain-Neutral-Model).
