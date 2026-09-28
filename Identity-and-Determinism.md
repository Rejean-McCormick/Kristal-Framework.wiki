# Identity and Determinism

Kristal v5 is designed so independent builders can produce the same identifiers and verifiable artifacts from the same inputs, policies, profiles, and compiler configuration.

This page explains the operational model. Exact technical canonicalization and hashing rules are defined in the technical docs.

---

## Identity

Identity answers: **which artifact is this?**

Kristal artifacts use content-derived identifiers and hash references so consumers can verify that the artifact they received matches the artifact that was built, signed, published, or activated.

Identity protects artifacts. It does not decide whether every assertion inside an artifact is true.

---

## Determinism

Determinism answers: **will the same inputs produce the same output?**

A deterministic build requires declared:

- inputs;
- source snapshots;
- compiler identity;
- compiler configuration;
- build-affecting policies;
- technical canonicalization profile;
- hashing rules;
- optional profile behavior that affects output.

---

## Technical canonicalization

In Kristal v5, the word **canonicalization** should be used for the technical hashing process only: producing a stable byte representation for identity, hashes, and signatures.

It should not be used to mean epistemic authority, truth, or reference acceptance.

---

## What must be recorded

At minimum, identity-bearing artifacts should record:

1. **Inputs**
   - source snapshots;
   - Structured Epistemic State references;
   - prior artifacts;
   - recipes or subset policies.

2. **Policies**
   - ordering;
   - membership filters;
   - reader policy materialization;
   - authority or validation filters that affect output.

3. **Tooling identity**
   - compiler name and version;
   - configuration hash;
   - build identifiers.

4. **Integrity metadata**
   - hash algorithm;
   - technical canonicalization profile;
   - hash target policy;
   - signatures where applicable.

---

## Strict verification

When a manifest declares that hashes, signatures, trust roots, revocation data, or activation rules are mandatory, consumers should enforce those requirements strictly.

Strict verification failure protects the artifact boundary.

It does not erase the need to preserve assertion status, certainty level, validation status, authority recognition, and reader visibility labels.

---

## What is not part of identity

The following should not change content identity unless a profile explicitly makes them identity-bearing:

- wall-clock timestamps used only for logging;
- local paths;
- hostnames;
- transient deployment metadata;
- runtime cache state;
- UI rendering state;
- operational logs.

---

## Technical details

- `kristal-docs-v5/01-core-spec/ids-canonicalization-hashing.md`
- `kristal-docs-v5/03-reproducibility/deterministic-build-rules.md`
- `kristal-docs-v5/09-test-vectors/jcs/`

## Referent identity

Referent Registry adds stable **semantic references** (`ref`) but does not replace artifact identity, canonicalization or content hashes. A Wikidata QID or other external identifier is an anchor owned by another system; it is not automatically the Kristal internal identity.
