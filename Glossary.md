# Glossary

A compact reference of Kristal v5 terms used across the wiki. Formal definitions live in the technical docs.

---

## Artifact
A packaged, distributable unit produced or consumed by the Kristal pipeline.

## Artifact integrity
The technical property that an artifact matches its declared identity, hashes, signatures, and verification metadata.

## Assertion
A structured statement or claim-like unit inside a Kristal artifact. Assertions may be factual, hypothetical, disputed, fictional, mythological, symbolic, institutional, technical, or policy-oriented.

## Assertion status
The epistemic state of an assertion, such as `hypothesis`, `claimed`, `sourced`, `disputed`, `reviewed`, `validated`, `rejected`, `retracted`, or `superseded`.

## Authority channel
The entity or channel that issues validation, recognition, publication, policy, or trust decisions for a declared scope.

## Authority recognition
A scoped decision that an authority channel recognizes a target as valid, accepted, disputed, deprecated, rejected, or revoked under a declared policy.

## Authority Registry
A v5 artifact that records authority channels, trust roots, validation policies, recognition policies, revocation references, and scope rules.

## Certainty level
A label describing certainty, such as `unknown`, `speculative`, `low`, `medium`, `high`, `established`, or `not_applicable`.

## Claim-IR
An extractor proposal profile that may be used by extraction pipelines. It is not the universal required input boundary for Kristal v5.

## Compilation
The deterministic process of producing a portable artifact from a Structured Epistemic State or accepted input.

## Federation
A composition of multiple shards or artifacts that preserves source identity, authority, validation, certainty, scope, and disagreement labels.

## Federation Manifest
A manifest that defines shard composition, authority references, validation policy references, reader policy references, and disagreement-preserving composition rules.

## Integrity
Hashing, signatures, reproducibility, and verification mechanisms that protect artifact identity.

## Reader policy
A policy that determines what material a reader, query, export, renderer, or runtime is allowed to expose.

## Reference Artifact
An artifact recognized by one or more authority channels for a declared scope.

## Runtime Pack
An offline-capable, query-optimized artifact derived from an Exchange or shard set.

## Scope
The domain, subdomain, jurisdiction, time window, tenant, environment, or language context where a status, validation, or recognition applies.

## Shard
A scoped artifact or artifact subset used for independent publishing, update, validation, and federation.

## Shard Manifest
A manifest describing a shard’s identity, scope, authority channel, validation references, recognition references, and integrity metadata.

## Structured Epistemic State
The normative Kristal v5 input unit for representing assertions with provenance, evidence, scope, certainty, validation, authority, and lineage metadata.

## Technical canonicalization
A stable byte-representation process used for hashing and signatures. It is not an epistemic authority claim.

## Validation
A scoped evaluation of a target under a validation policy.

## Validation Report
An artifact recording validation target, policy, findings, status, certainty, `validated_as`, evidence, and issuer authority channel.

## Validated as
A classification of what kind of thing the assertion is validated as, for example `high_confidence_fact`, `institutional_reference`, `publisher_declaration`, `technical_specification`, `mythological_corpus`, `fictional_corpus`, `symbolic_model`, or `disputed_position`.

## Working Artifact
A compiled artifact that may be used for review, research, staging, or collaboration before authority recognition as a reference artifact.

## Referent
A stable internal identity for something an assertion can be about. Referents have a shallow `kind`, labels and optional external identifiers; they do not by themselves assert facts.

## Referent Registry
The optional Kristal v5 profile (`kristal.referent-registry/1.0.0`) that records stable referents independently from epistemic assertions.

## External identifier
An identifier owned by another system, such as a Wikidata QID, VIAF ID or Project Gutenberg ID. It may support matching and provenance but does not replace the Kristal internal `ref`.

## Consumer projection
A domain/application view over pinned Kristal artifacts. A projection may be people-first, process-first, place-first, work-first or domain-specific without changing Kristal semantics.

## Derived glossary / index
A rebuildable consumer navigation structure over concepts and linked assertions. It is not a second epistemic canon.
