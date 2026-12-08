# Workflow: Federation & Curation

V9 federation composes independently governed states/artifacts without erasing source identity, disagreement or uncertainty.

## v11 coverage reports

> Source: `spec/v11/diK-Interoperability.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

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

## Pin exact children

A parent State Snapshot references exact child commitments, not mutable `latest` aliases.

## Preserve authority

```text
REFERENCE != OWNERSHIP TRANSFER
STATE COMPOSITION != AUTHORITY MERGE
```

A parent can compose a child without becoming the child's epistemic authority.

## Preserve semantic distinctions

Do not merge material merely because rendered text looks similar. Differences may exist in semantic ID, valuation, applicability, record role, validation/recognition, temporal scope or source authority.

## Shards and segments

A semantic shard may be independently curated/versioned. Its physical materialization may contain many segments.

```text
SHARD != SEGMENT
```

## Federated query

The v8 query coordinator preserves shard/source provenance and parent budgets. Unavailable child state/shards yield explicit partial/unknown coverage instead of silent absence.

## Lexical federation

Semantic and lexical federation remain orthogonal. A domain state can be rendered through several lexical stacks without changing the state commitment.

See [[Federation-and-Coverage-v9]] and [[Federation-Pagination-and-Continuations]].
