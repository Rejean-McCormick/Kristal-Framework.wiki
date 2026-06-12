# Trust, Authority & Signatures

Kristal v5 separates artifact integrity from authority recognition.

A signature may prove that a key signed an artifact. It does not by itself prove universal truth, universal authority, or reader visibility.

---

## Artifact integrity

Integrity asks:

- Does the content hash match?
- Was the declared technical canonicalization used?
- Does the signature verify?
- Is the key trusted for this purpose?
- Has the artifact, key, or authority channel been revoked?

---

## Authority recognition

Authority recognition asks:

- Which authority channel recognizes this artifact, assertion, dataset, shard, policy, or runtime pack?
- For which scope?
- Under which validation policy?
- With which recognition status?
- At what certainty level?
- As what kind of assertion or corpus?

---

## Authority channels

An authority channel may represent:

- an individual;
- a community;
- a research collective;
- an academic institution;
- a standards body;
- a company;
- a government;
- an intergovernmental organization;
- an AI validator;
- a hybrid collective.

Authority is scoped. A channel may be trusted for one domain, jurisdiction, tenant, language, time window, or environment and not another.

---

## Signatures

Signatures protect artifact identity and attest that a signer produced, published, validated, recognized, or approved a declared target.

Consumers still need policy to decide whether that signer is acceptable for the target scope.

---

## Authority Registry

The Authority Registry records:

- authority channels;
- trust roots;
- validation policies;
- recognition policies;
- revocation references;
- scope rules.

See: [[Artifact-Authority-Registry]]

---

## Reader policy

Even when an artifact verifies and an authority recognizes it, a reader policy may still hide or label it.

Reader policy controls visibility.

---

## Technical details

- `kristal-docs-v5/01-core-spec/signatures-trust.md`
- `kristal-docs-v5/01-core-spec/authority-recognition.md`
- `kristal-docs-v5/02-schemas/authority-recognition.schema.json`
- `kristal-docs-v5/02-schemas/authority-registry.schema.json`
