# Semantic Universe and Lexical Kristals

## v11 dictionary and crosswalk distinction

> Source: `spec/v11/Lexical-Boundary.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

The canonical graph **does not contain `label`, `name`, `preferred_label`, translated properties or human-language identity slugs**. Those belong to external `kristal_lexical_dictionary` artifacts keyed by KQ/KP + `namespace_id` + locale. Dict entries MAY include synonyms and contextual domain KQ IDs. Dictionary labels and definitions are presentation/search data, never semantic identity or epistemic authority.

The v8 layered lexicon remains a valid historical reader format; the new v11 dictionary profile is strict and language-specific. A future adapter MAY import compatible v8 entries after explicit normalization into namespace-scoped KQ/KP; `kristal_v6`, `external`, and unresolved source referents MUST NOT masquerade as v11 canonical IDs.

Render: resolve semantic ref → select dictionaries by locale + declared fallback/precedence → select visible term; missing translation leaves the KQ/KP visible as a missing lexicalization, **not missing meaning**.

Resolve legacy words: locale and expected identity kind are mandatory, contextual domain KQ can filter candidates, duplicate/ambiguous matches are reported and never auto-merged. A word appearing in a quotation or an explicitly typed literal **does not require conversion**: only places previously used as identity or predicate need to be migrated.

For operational import/curation, use Dictionary management (`spec/v11/Dictionary-Management.md`): source/curated layers, per-locale audit and explicit provenance. v11 lexical dictionary artifacts remain supported; the draft.2 catalog profile adds managed imported and curated layers.

## Language-neutral semantic universe

v8 does not create a second semantic identity system. The semantic universe is built from the existing v7 identity model (`KQ`, `KP`, `KA`, `KS`), v6-compatible referent mappings and declared external KOS crosswalks.

A large deployment may federate and shard the universe by subject:

```text
semantic universe
├── core
├── mathematics
├── physics
├── chemistry
├── biology
│   ├── botany
│   └── zoology
├── medicine
├── law
└── engineering
```

External systems such as Wikidata, UNESCO vocabularies, MeSH, GBIF or GeoNames may supply mappings, labels and evidence. Their IDs remain external mappings unless explicitly represented as Kristall semantic identities.

## Domain ownership with global contracts

Specialist communities may steward domain shards while shared contracts preserve identity syntax, provenance, compatibility, fingerprint profiles and query semantics.

## Orthogonal lexical universe

Language partitioning is independent from semantic partitioning:

```text
fr
├── core
├── science
├── chemistry
├── science-college
├── botany
└── botany-north-america

en
├── core
└── ...
```

A chemistry semantic shard can therefore be rendered in French, English or another language without modifying the chemistry Kristal.

## Companion pattern

A project can publish a small lexical delta next to its semantic Kristal:

```text
chemistry-course.kristal
chemistry-course.fr.lexicon.kristal
chemistry-course.es.lexicon.kristal
```

The project companion should contain only what is not already covered by the user's base/domain lexical stacks.

## Coverage generation

A lexical-delta generator should:

1. enumerate semantic references used by a target Kristal;
2. resolve them through the selected lexicon stack;
3. emit unresolved references as `lexical_status: missing`;
4. never invent a lexical value.
