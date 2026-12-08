# Migration of word-based historical Kristals

A legacy semantic graph may use words, slugs or local URNs as subject/predicate IDs. **Do not globally replace all matching strings.** Only fields identified by the original *schema as semantic references* can be proposed for conversion; quotations, document paragraphs and typed string literal values remain words.

## Reference resolver and review

> Source: `spec/v11/Legacy-Resolution.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

Use the input request contract `kristal_legacy_resolution_requests` to list **specific source paths whose values serve as semantic identifiers**. Do not blindly scan and rewrite all strings in a committed Kristal. The v11 proof-of-concept tool:

```sh
python tools/v11/resolve_legacy.py \
  --requests examples/v11/legacy-resolution-requests.example.json \
  --lexicon examples/v11/lexicon-fr.example.json \
  --lexicon examples/v11/lexicon-en.example.json \
  --crosswalk examples/v11/external-crosswalk.example.json
```

It emits a report: `resolved` means a **unique deterministic dictionary/exact accepted crosswalk candidate**, not independently proven semantic equivalence to the original text; `ambiguous` lists all candidates, and `unresolved` creates no identity. Proposals require a separate admitted migration decision before modifying source files. Unreviewed lexical resolution MUST NOT be taken as a canonical rewrite approval.

A migration pipeline SHALL:

1. inventory identities and predicates in legacy graphs while excluding natural-language values, citations and source text;
2. reconcile known registry IDs, then external IDs via **accepted exact** crosswalk records, then search the lexical candidates;
3. review ambiguities, version decisions and provenance, and mint any justified missing KQ/KP in a namespace registry;
4. emit a new v11 graph revision and a report of unresolved references;
5. preserve original bytes, v9 commitments, source paths and reversal/audit history.

A missing Wikidata dump changes candidate coverage, not the validity of an existing local identity. This version does not implement automatic Wikidata dump ingestion or cross-repository migration. Those belong in the Authoring Kit's producer tooling and require integration tests.

### Addendum draft.3 — revue par diK

A specialized dictionary application MAY emit `kristal_dik_conversion_plan`, a non-executable manifest of exact JSON Pointer source paths, original values, target KQ/KP IDs and per-operation review decisions. The Framework supplies a read-only plan/schema/digest validator, **not** an automatic rewriting command. Only a producer implementing explicit identity-role checks, all-approved decisions, new logical revision creation and source-commitment preservation can apply a reviewed plan. See diK interoperability (`spec/v11/diK-Interoperability.md`).

## Safe pipeline

1. **Inventory** exact legacy files and their format/version; identify semantic-reference paths by schema. Compute original SHA-256 and preserve source bytes.
2. **Resolve candidates** from old identity registry first, then accepted exact external crosswalk and contextual lexical terms. Missing/ambiguous results are not guessed away.
3. **Review** each candidate against type (KQ or KP), domain and evidence; track accepted, rejected and pending decisions. Lexical similarity alone is not approval.
4. **Export** a `kristal_dik_conversion_plan` with exact JSON Pointer paths, original values, target IDs, source hash and review metadata.
5. **Apply only by an authorized producer**, under the Authoring Kit's supported input profiles, to an entirely new revision; revalidate source hashes, paths and identities. Do not mutate an old committed Kristal.
6. **Validate** the v11 artifact and record provenance, unanswered references and previous logical commitments.

## Example — what must not change

```json
{
  "subject": "Augustin d'Hippone",
  "predicate": "parle_de",
  "citation": "Le mot grâce apparaît dans ce texte."
}
```

The `subject` and `predicate` may be proposed for KQ/KP migration **after schema and human validation**. The `citation` remains untouched, even if it contains the same word as another mapped referent.

## Limits of the current toolchain

Framework `tools/v11/resolve_legacy.py` emits *candidate reports*, not committed conversions. `tools/v11/dik_conversion_plan.py` verifies structure and source digest without executing edits. Authoring Kit `4.0.0-draft.3` has limited opt-in support for **already v11-shaped** graph sources and approved plans plus field-role reviews, not arbitrary automatic conversion of all old formats. More complex historical corpus migration is separate work.

**See also:** [[Authoring-Kit-v11]] · [[Wikidata-Crosswalk-v11]] · [[Migration-v10-to-v11]].

**Interoperability note:** [[diK-Authoring-Exchange-v11]] describes the controlled catalog handoff; migration remains a separately authorized producer activity, not a consequence of dictionary import.
