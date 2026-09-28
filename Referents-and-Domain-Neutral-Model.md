# Referents & Domain-Neutral Model

Kristal v5.0.0-rc.3 introduces **Referent Registry 1.0.0** as a small identity layer for the things assertions talk about.

A referent has a stable internal `ref`, a shallow `kind`, one or more labels, and optional external identifiers/classifications.

Core kinds are deliberately limited:

```text
person
collective
work
edition
manifestation
document
concept
place
installation
activity
process
event
physical_object
system
other
```

This is **not** a universal domain ontology. A consumer may organize one corpus around people, another around installations/processes, and another around works. Those are projection/navigation choices, not changes to Kristal semantics.

## Actors

The profile fixes only two actor-oriented distinctions: `person` and `collective`. It does not require a universal split of collectives into organization, group, institution, company, council, movement, and so on. Such distinctions belong in classifications or domain extensions.

## Concepts

A concept may be a first-class referent, but concepts do not become a mandatory second axis parallel to people. A consumer glossary is normally a derived index over concepts linked to people, works, processes, documents and assertions.

## External identifiers

Wikidata QIDs, VIAF IDs, Project Gutenberg IDs and similar identifiers are external anchors. They assist matching/discovery/provenance but do not replace the internal `ref` and do not establish epistemic validity.

## Documentary material

When relevant, preserve:

```text
work != edition != manifestation
```

The work is the intellectual/creative object, the edition is an editorial realization, and the manifestation is a concrete physical/digital carrier or provider file.

Formal contract: `kristal-framework/docs/Technical-Reference/kristal-docs-v5/01-core-spec/referents-and-domain-neutral-model.md` and `02-schemas/referent-registry.schema.json`.
