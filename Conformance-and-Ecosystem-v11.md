# Qualification v11 — Framework, diK et Authoring Kit

## Vérification indépendante du snapshot — 8 décembre 2026

Dans une copie Linux isolée, `python tools/validate_all.py` s’est terminé avec `Kristal monorepo validation: PASS`. Il couvre la validation du standard, les fixtures v11, le catalogue, la couverture diK, le plan, le précontrôle Kit, les tests négatifs, les liens et l’implémentation de référence. Ce résultat ne ratifie pas le draft.4 et ne qualifie ni un Kit externe installé, ni les données réelles, ni une publication.

**Niveaux de preuves distincts :** validation locale ≠ échange entre dépôts ≠ conformité normative ratifiée ≠ autorisation de publication.

## Normative conformance profiles

> Source: `spec/v11/Conformance.md`. The scope, version and qualification limits of the cited source apply; the cited section reports prior owner evidence; the independent rerun, where applicable, is described separately.

- **V11-Reader**: validates v11 artifact schemas, identity scope and graph referential integrity. Reads v6–v10 artifacts according to original versions.
- **V11-Lexical**: keeps words out of canonical graph fields, resolves KQ/KP presentation separately, surfaces ambiguity/missing lexemes.
- **V11-Crosswalk**: distinguishes internal vs Wikidata namespaces, validates Q↔KQ and P↔KP pairing, provenance, active exact uniqueness, candidate and superseded states.
- **V11-Dictionary-Manager (draft.2)**: catalogs every locale and ordered source/curated layer, records source snapshot and hashes, imports only accepted-exact Wikidata Q/P mappings, makes curated changes separately reviewable, rejects stale/corrupted data, and requires explicit fallbacks. This local reference profile does not certify 300-language live performance.
- **V11-diK-Coverage (draft.3)**: canonical KQ and KP inventories per graph and locale; direct vs explicit fallback vs missing vs conflicts; report digests and deterministic examples. Does not claim legacy coverage where referents remain unresolved.
- **V11-diK-Plan (draft.3)**: bounded, reviewable conversion plan, source digest/JSON Pointer verification, approved evidence refs; no silent mutation or execution.
- **V11-External-Dictionary (draft.3)**: imported third-party lexical records require source provenance, source license and reviewed identity alignment supported by KS evidence.
- **V11-Legacy-Resolver**: emits a non-mutating structured report, never silently rewrites ambiguous input or treats lexical equality as identity certainty.
- **V11-Full**: satisfies all previous version full profiles plus the five v11 profiles, including real producer/consumer integration tests. **Not claimed by the supplied draft implementation**.

The reference schema validator (`tools/v11/validate_v11.py`) and test vectors demonstrate v11 structural/reference integrity at the Framework level. They do not certify the Authoring Kit, hosted nodes, migrated Kristals or a live Wikidata installation.

Required negative TCK cases: raw Wikidata Q used as canonical KQ, text as predicate, extra language label on graph, unresolved graph endpoint, mistaken KQ/Q ↔ KP/P mapping, accepted exact without decision/evidence, duplicate active exact crosswalk, ambiguous same-language term, candidate-only Wikidata mapping, and literal text not mistaken for an identity.

## Critères

- **Framework `11.0.0-draft.4` :** `python tools/validate_all.py` vérifie localement schémas, fixtures, compatibilité historique, scripts de référence et précontrôle diK/Kit. Les schémas v11 et leurs TCK ont conservé les règles de draft.3; la version draft.4 met à jour l'outillage et les explications.
- **diK `1.0.0-alpha.7` :** application distincte, importer/tester le snapshot de sortie avec les schémas v11 exacts; une réussite locale ne prouve pas ses performances sur le miroir complet.
- **Authoring Kit `4.0.0-draft.4` :** sélection explicite d'un nouveau catalogue, création d'une révision de graphe seulement par producteur autorisé; le dépôt Framework ne commande ni état de production ni réseau.

## Refus obligatoires

Le contrôle doit **refuser** une mauvaise empreinte de couche, un namespace discordant, une référence KQ/KP absente du registre, une correspondance Wikidata non acceptée, une preuve KS non enregistrée, une incompatibilité de type Q/P, ainsi que les couches curatées importées par le chemin réservé au Kit. Les références en langue naturelle ne doivent pas occuper les positions canoniques KQ/KP.

## Preuve d’interopérabilité locale (Branch 02)

Le pin `kristal-integration-framework-pin/v11.0-draft.4` fixe 13 fichiers Framework. La parité des 11 schémas vendored diK et l’égalité de rapports de couverture sur fixture Framework/Kit sont des constats documentés dans `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`, pas une qualification complète des applications. Les vérifier sur les sources effectivement utilisées.

## Restant ouvert

- Source Wikidata complète et deltas, multi-namespace, métriques de production, 300 langues peuplées, interopérabilité de tous les snapshots concrets.
- Approbations cryptographiquement authentifiées et reprise après panne du système.
- Contrôle des builds, engagements et publications sur les dépôts cibles et les machines cibles.

**Outils :** [[Conformance-v11]] · [[diK-Authoring-Exchange-v11]] · [[Legacy-Migration-v11]].
