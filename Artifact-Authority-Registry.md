# Artifact: Authority Registry

The **Authority Registry** defines authority channels, trust roots, validation policies, recognition policies, and scoped rules used to decide which authorities are acceptable for which purposes.

It is the policy artifact that makes plural authority usable without hiding disagreement.

---

## What it is

A versioned, content-addressed registry that records:

- authority channels;
- trust roots;
- validation policies;
- recognition policies;
- revocation references;
- scope rules;
- signature material.

---

## Why it exists

Kristal v5 assumes authority is plural.

Different groups, institutions, communities, validators, publishers, and research collectives may recognize different artifacts or assertions for different scopes.

The Authority Registry makes those boundaries explicit.

---

## What it contains

### Authority channels

Authority channels identify who is making a validation, recognition, publication, or policy decision.

Examples:

- individual;
- community;
- research collective;
- academic institution;
- standards body;
- company;
- government;
- intergovernmental organization;
- AI validator;
- hybrid collective.

### Trust roots

Trust roots anchor verification for signatures and recognition.

### Policies

The registry may include or reference:

- validation policies;
- recognition policies;
- revocation policies;
- delegation rules;
- scope rules.

---

## How consumers use it

A consumer typically:

1. loads the authority registry referenced by an artifact, shard, federation, or local configuration;
2. identifies the active authority channel and scope;
3. verifies signatures and trust roots where required;
4. checks whether the authority is recognized for the target domain/scope;
5. applies the active reader policy.

---

## Related pages

- [[Trust-Authority-and-Signatures]]
- [[Artifact-Federation-Manifest]]
- [[Artifact-Shard-Manifest]]
- [[Artifact-Validation-Report]]

---

## Technical details

- Schema: `kristal-docs-v5/02-schemas/authority-registry.schema.json`
- Example: `kristal-docs-v5/10-examples/authority-registry.example.json`
- Core spec: `kristal-docs-v5/01-core-spec/authority-recognition.md`
