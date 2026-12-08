# Statut — Kristal Framework v11 draft.4

## Vérification indépendante du snapshot — 8 décembre 2026

Dans une copie Linux isolée, `python tools/validate_all.py` s’est terminé avec `Kristal monorepo validation: PASS`. Il couvre la validation du standard, les fixtures v11, le catalogue, la couverture diK, le plan, le précontrôle Kit, les tests négatifs, les liens et l’implémentation de référence. Ce résultat ne ratifie pas le draft.4 et ne qualifie ni un Kit externe installé, ni les données réelles, ni une publication.

> **December 7, 2026 update:** Framework 11.0.0-draft.4 remains a draft. Branch 02 records pinned source compatibility with Kit and diK, not final standard ratification. See [V11 Owner Interop and Pins](V11-Owner-Interop-and-Pins). Dated evidence below retains its original scope.

**Version Framework :** `11.0.0-draft.4` (révision d'outillage/documentation). **Contrats de sémantique stricts :** schémas v11 et vecteurs TCK **inchangés** depuis `11.0.0-draft.3`. Le standard reste **draft**; il n'est pas ratifié ni qualifié en production.

## Périmètre vérifié du Framework

- Identités canoniques opaques KQ/KP/KA/KS dans leur namespace, dictionnaires séparés par langue, crosswalk Wikidata Q/P externe `accepted + exactMatch` avec preuves KS.
- Validateurs, schémas, fixtures et TCK v11 ; historique v6–v10 et engagements v9 préservés.
- **Draft.4 :** nouvel outil `tools/v11/interop_preflight.py` en lecture seule pour vérifier un catalogue diK contre le registre/crosswalk du producteur et l'éligibilité à l'import Kit.
- Les tests du Framework sont des preuves **locales** et ne rendent pas automatiquement diK, Kit ou le wiki normatifs.

## Versions applicatives connues au 17 octobre 2026

| Application | Version livrée dans la conversation | Frontière et réserves |
|---|---|---|
| Framework | `11.0.0-draft.4` | Nouveau précontrôle, schémas et TCK v11 toujours à la base draft.3 |
| diK | `1.0.0-alpha.7` | CLI/atelier, imports locaux reprenables, lexiques, conflits, Wikidata, propositions ; non certifié sur dump réel massif |
| Authoring Kit | `4.0.0-draft.3` | Producteur canonique, enregistrement/sélection explicite de catalogues candidats, reprise de certaines transactions |
| Integration Pack | `0.2.0-alpha.1-v11` (référence fournie historiquement) | Lecteur/projection ; qualification croisée finale non établie dans ce snapshot |
| Arketype | `1.5.0` (mention du précédent wiki) | Compagnon optionnel de scaffold ; version non revérifiée pour cette livraison |

## Pas encore établi

Conformité stable de toute la pile, WIkidata intégralement traduit en 300 langues, collision résolue sans revue, import réel multi-Go testé, KQ globalement alloués ou toute migration legacy automatiquement réversible. Les approbations de diK sans signature restent des décisions déclaratives.

**Machine authority :** `VERSION`, `contracts/release.json`, `spec/v11`, `schemas/v11`, `tck/v11`, compatibility locks dans le même dépôt. Ce wiki est explicatif, pas normatif.

**Voir :** [[diK-Authoring-Exchange-v11]] · [[diK-Synchronization-v11]] · [[Conformance-and-Ecosystem-v11]].
