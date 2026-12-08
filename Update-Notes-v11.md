# Mise à jour du wiki — Framework v11 draft.4

**17 octobre 2026.** Révision synchronisée du Framework et de ce wiki à partir des archives fournies par l'utilisateur.

- Nouveau précontrôle read-only `tools/v11/interop_preflight.py` et documentation d'échange pour **diK `1.0.0-alpha.7`** et **Authoring Kit `4.0.0-draft.3`**.
- Navigation et pages v11 mises à jour, avec distinctions explicites entre Framework (contrats), Kit (production canonique) et diK (travail lexical).
- Contrats sémantiques v11, schémas `schemas/v11/*.schema.json`, tests TCK et engagements historiques v6–v10 **inchangés**.
- Nouveaux guides : [[diK-Authoring-Exchange-v11]], [[diK-Synchronization-v11]], [[Conformance-and-Ecosystem-v11]].
- Anciennes pages v6–v10 conservées comme références historiques. Le wiki demeure informatif : aucune publication GitHub, aucune activation de Kristal ou décision de crosswalk n'est effectuée.

**Ce qui n'est pas certifié :** import Wikidata complet sur des dizaines de Go, 300 langues réellement peuplées, revue cryptographiquement authentifiée, synchronisation/deltas exhaustive, reprise après panne physique, qualification de chaque instance diK+Kit en production.


## 28 October 2026 — UNESCO classification companion (no Framework version bump)

The Manager/Icon Generator subject-domain classification is consolidated on the pinned UNESCO Thesaurus reference spine (7 domains, 88 microthesauri). ISCED-F remains historical only; it is not an icon classification, a current filter or a source for automatic crosswalks. Arketype remains independent for structure/usage. A new optional Framework companion profile and read-only inspection tool are documented at [[UNESCO-Thesaurus-Classification-v11]]. Historical normative contracts and v11 TCK fixtures remain unchanged. Windows folder icons stay opt-in and disabled by default in Manager.

## Référence propriétaire — snapshot du 7 décembre 2026

v11 legacy resolution; do not silently reinterpret older versions.

### Non-destructive legacy resolution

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

A specialized dictionary application MAY emit `kristal_dik_conversion_plan`, a non-executable manifest of exact JSON Pointer source paths, original values, target KQ/KP IDs and per-operation review decisions. The Framework supplies a read-only plan/schema/digest validator, **not** an automatic rewriting command. Only a producer implementing explicit identity-role checks, all-approved decisions, new logical revision creation and source-commitment preservation can apply a reviewed plan. See diK interoperability (`diK-Interoperability.md`).

Source du dépôt : `spec/v11/Legacy-Resolution.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
