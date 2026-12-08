# Lexical Resolution

A `kristall_lexicon_stack` declares deterministic lexical precedence.

## v11 coverage and crosswalk separation

> Source: `spec/v11/diK-Interoperability.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Two independent dictionaries

1. Lexical dictionaries: `({namespace}, KQ/KP, locale, optional domain)` -> labels/aliases, source, precedence, review.
2. Alignment crosswalk: `({namespace}, KQ/KP) ↔ (system, Q/P)`, relation (`exactMatch` etc.), status, evidence and review.

One does not imply the other. The same term may label distinct KQ IDs. A `closeMatch` MUST NOT be used as an exact-mapping bridge to import a label as verified. No new Wikidata Q/P identifiers are minted internally. When an external Q/P appears later, add a reviewed crosswalk revision while preserving internal IDs and historical commitments.

### Coverage contract

`schemas/v11/kristal-dik-coverage-report.schema.json` specifies a machine-readable summary for a canonical `kristal_semantic_graph` and a `kristal_dictionary_catalog`.

- Denominator: **distinct KQ IDs** referenced as entities; independently **distinct KP IDs** referenced as properties including qualifiers. KA/KS are separately checked for referential integrity, not implicitly counted as untranslated KQ items.
- Every requested locale has four mutually exclusive statuses: `direct`, `fallback` (explicitly declared locale fallback only), `missing`, `conflicted`.
- `complete_direct` means every KQ **and** KP has a direct label in that locale. `complete_usable` additionally accepts explicit fallback labels. These MUST NOT be conflated.
- An empty selected locale set is invalid. Every requested locale MUST be declared in the chosen catalog. No unreviewed/generated translation counts as direct.
- `all_locales_direct` / `all_locales_usable` count the KQ/KP covered **in every selected locale**; they are not percentages over all Wikidata.
- Source catalog and semantic graph SHA-256, graph ID and namespace MUST be included so the report is reproducible. Detailed missing lists MAY be separated into hashed JSONL shards by future profiles; the reference implementation includes a deterministic bounded sample and truncation flag.
- This report applies to **v11 canonical input**. A legacy Kristal with unresolved words MUST undergo semantic inventory first; its denominator is unknown and no 100% completeness may be claimed.
- Crosswalk completeness is a **separate report/metric**, never counted as lexical completeness.

## Resolution algorithm

For a semantic reference and requested locale:

1. validate locale and stack policy;
2. select compatible lexicons and explicitly allowed fallbacks;
3. discard entries not marked `resolved`;
4. select the matching entry with highest declared precedence;
5. if equal-precedence entries disagree, return a conflict;
6. if none resolve, return the semantic reference with `lexical_status: missing`.

Locale fallback such as `fr-CA → fr` is allowed only when declared by policy. Fallback does not create semantic equivalence.

## Recommended precedence

```text
base language
  < general domain
  < specialist domain
  < education / region
  < project delta
```

Precedence is a **rendering rule**, not semantic authority. A project may prefer another display term without changing the concept.

## AI-generated translations

A language model may propose lexical candidates during curation, but generated translations must not become canonical lexical output without an explicit curation/admission step.

## Conflict visibility

Lexical disagreement is data. Resolvers expose conflicting candidates and lexicon provenance instead of silently choosing one.
