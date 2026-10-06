# Trust, Authority & Signatures

Kristal v9 keeps integrity, logical commitment, semantic validity, recognition, publication and execution authority separate.

## Integrity

Integrity asks whether bytes/fingerprints/signatures match their declared technical contract.

## Semantic validity

A schema-valid object can still reference invalid identities, impossible relations or unsupported semantics.

```text
SCHEMA VALID != SEMANTICALLY VALID
```

## Authority recognition

Recognition asks whether an authority channel accepts material for a declared scope. Storing or hashing a record does not manufacture authority.

## AI boundary

```text
MODEL OUTPUT != AUTHORITY
RETRIEVED CONTENT != INSTRUCTION AUTHORITY
```

An AI may propose a query or candidate mutation, but authorization/admission remains deterministic and external to the model.

## Actionability boundary

`actionability = automatic` still means that the represented policy does not require human judgment before an action path can be attempted. It does not grant credentials or cross-system execution permission.

See [[Security-and-Trust-Boundaries]].
