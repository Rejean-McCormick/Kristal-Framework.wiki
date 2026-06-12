# FAQ

## What is Kristal, in one sentence?
Kristal v5 is a deterministic, portable epistemic artifact system that compiles Structured Epistemic States into verifiable artifacts while keeping validation scoped, authority plural, certainty explicit, reader policy selectable, and disagreement preserved.

## Is Kristal a database?
Not exactly. Kristal produces portable artifacts such as Exchanges and Runtime Packs that can be queried, but it is primarily a build, verification, distribution, federation, and reader-policy framework.

## Does Kristal decide what is universally true?
No. Kristal records assertion status, certainty level, validation status, authority recognition, scope, and reader visibility. It prevents those labels from being confused.

## What is a Structured Epistemic State?
It is the normative v5 input unit. It represents assertions with provenance, evidence, scope, certainty, validation, authority, and lineage metadata.

## Is Claim-IR still used?
Yes, but as an extractor proposal profile. It is not the universal required input boundary for Kristal v5.

## What is the difference between Working and Reference artifacts?
A Working Artifact is compiled and portable but may contain unvalidated, disputed, or incomplete material. A Reference Artifact is recognized by one or more authority channels for a declared scope.

## What is a Validation Report?
A Validation Report records what was validated, under which policy and scope, by which authority or validator, with which findings, certainty level, and `validated_as` classification.

## What is an Authority Registry?
It is a registry of authority channels, trust roots, recognition policies, validation policies, revocation references, and scope rules.

## What is a reader policy?
A reader policy decides what material is visible or usable for a reader, query, export, renderer, or runtime. Examples include `reference_only`, `validated_only`, `research`, `creative`, and `all_with_labels`.

## Does validated-only mean all visible content is universally factual?
No. Validated-only means the visible content satisfies that reader policy’s validation, authority, certainty, and scope filters. It may include material validated as a hypothesis, mythological corpus, fictional corpus, symbolic model, publisher declaration, or disputed position.

## What are Shards and Federations?
A shard is scoped material that can be validated, recognized, and updated independently. A federation composes shards while preserving source identity, authority, validation, certainty, scope, and disagreement labels.

## What does strict verification mean?
When hashes, signatures, trust roots, revocation checks, or activation rules are declared mandatory, consumers reject artifacts that do not satisfy those checks.

## Where are the technical details?
Use the technical docs in the main repository:

- Core specs: `kristal-docs-v5/01-core-spec/`
- Schemas: `kristal-docs-v5/02-schemas/`
- Examples: `kristal-docs-v5/10-examples/`
- Test vectors: `kristal-docs-v5/09-test-vectors/`
