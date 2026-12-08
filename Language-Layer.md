# Language Layer

The v8 Language Layer separates **stable semantic identity** from **human language**.

It supports many languages, specialist vocabularies, education levels, regional terminology and project-specific lexical choices without embedding every translation in every semantic Kristal.

## v11 lexical separation (additive profile)

> Source: `spec/v11/Lexical-Boundary.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

The canonical graph **does not contain `label`, `name`, `preferred_label`, translated properties or human-language identity slugs**. Those belong to external `kristal_lexical_dictionary` artifacts keyed by KQ/KP + `namespace_id` + locale. Dict entries MAY include synonyms and contextual domain KQ IDs. Dictionary labels and definitions are presentation/search data, never semantic identity or epistemic authority.

The v8 layered lexicon remains a valid historical reader format; the new v11 dictionary profile is strict and language-specific. A future adapter MAY import compatible v8 entries after explicit normalization into namespace-scoped KQ/KP; `kristal_v6`, `external`, and unresolved source referents MUST NOT masquerade as v11 canonical IDs.

Render: resolve semantic ref → select dictionaries by locale + declared fallback/precedence → select visible term; missing translation leaves the KQ/KP visible as a missing lexicalization, **not missing meaning**.

Resolve legacy words: locale and expected identity kind are mandatory, contextual domain KQ can filter candidates, duplicate/ambiguous matches are reported and never auto-merged. A word appearing in a quotation or an explicitly typed literal **does not require conversion**: only places previously used as identity or predicate need to be migrated.

For operational import/curation, use Dictionary management (`spec/v11/Dictionary-Management.md`): source/curated layers, per-locale audit and explicit provenance. v11 lexical dictionary artifacts remain supported; the draft.2 catalog profile adds managed imported and curated layers.

## Lexical Kristal

A `kristall_lexicon` is an external companion artifact. Each lexical entry points to a semantic reference and provides language-specific lexical material.

Default identity spaces are:

- `kristall` — v7/v8 `KQ`, `KP`, `KA`, `KS` identities;
- `kristal_v6` — stable v6 namespaced referents where no v7 mapping is required;
- `external` — an explicitly declared external identity space.

A lexicon may be incomplete. `lexical_status: missing` records a known gap and must never be replaced by an invented translation.

## Locale and script

Language and requested locale use BCP 47 syntax, for example:

```text
fr
fr-CA
sr-Cyrl
```

Lexicons may also declare default script, writing direction and optional morphology. These assist rendering but do not change semantic assertions.

## Composition

Lexicons should be small and composable:

```text
fr-core
+ fr-science
+ fr-chemistry
+ fr-science-college
+ fr-CA
+ project lexical delta
```

Domain, education and geographic scopes should use semantic identities where stable IDs exist.

## Non-authority

Definitions, glosses, synonyms and usage notes in lexical artifacts are explanatory lexical material. They cannot override semantic assertions, ontology constraints, provenance or authority rules.

See [[Lexical-Resolution]] and [[Semantic-Universe-and-Lexical-Kristals]].
