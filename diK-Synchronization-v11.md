# diK — synchronisation Wikidata et évolution des identifiants

Ce guide décrit les **capacités connues de diK 1.0.0-alpha.7**, application externe au Framework draft.4. Elles sont **non normatives** : `schemas/v11` et le canon Kristal KQ/KP ne changent pas avec un import.

## External reconciliation decisions

> Source: `spec/v11/Identity-and-Wikidata.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Future Wikidata alignment

On a later Wikidata dump:

1. discover possible corresponding Q/P using multilingual lexicon, type and structured context;
2. record each as candidate rather than exact;
3. verify scope and meaning; accept/reject with provenance;
4. publish a new crosswalk version/record, keeping historical mapping decisions auditable;
5. leave the internal KQ/KP, graph and existing commitment unchanged.

External redirects, splits, merges and Wikidata reuse of labels MUST NOT trigger local silent merges. When external meaning changes, record a superseding decision. A failed or offline mirror does not affect the internal graph.

## Sources, vérification, reprise

- `dik sync fetch` : acquisition explicite d'un dump HTTPS officiel et tentative de reprise `Range` / `If-Range`; pas de récupération réseau implicite pendant la résolution de dictionnaires.
- `dik sync import-mirror` : import seulement quand une empreinte SHA-256 amont est fournie et vérifiée indépendamment du manifeste téléchargé.
- `dik sync import-large` : import en flux depuis un dump local JSON/JSONL, gzip/bzip2; checkpoints SQLite et sortie immuable. Le flux compressé doit être **rejoué** depuis le début jusqu'au checkpoint (pas de seek arbitraire).
- `dik sync diff` : différences lexicales entre snapshots conservés, sans effacer les couches locales révisées.
- `dik sync evolution` et `extract-redirects` : rapports de redirections externes et collisions à revoir, sans modifier les KQ/KP; l'adaptateur API ciblé n'est pas un moteur exhaustif d'import des redirects.

## Une absence n'est pas une suppression sémantique

Un QID manquant, une langue non traduite ou une redirection ne signifie pas qu'un concept Kristal doive être supprimé, fusionné ou renuméroté. Les correspondances `accepted + exactMatch` exigent des preuves et une revue. Les homonymes dans 300+ langues ne sont pas une identité.

## Performance et limites

L'index SQLite du chemin `import-large` est **dérivé** et réparable, pas le dépôt canonique. La mémoire utilisée pour les identités déjà approuvées dans le crosswalk reste proportionnelle au nombre de correspondances chargées; le dump complet Wikidata et les 300 langues réellement peuplées ne sont **pas** qualifiés industriellement. Le benchmarking synthétique diK ne vaut pas une preuve de débit sur un miroir massif.

**Guide de promotion :** [[diK-Authoring-Exchange-v11]]. **Versions et limites :** [[Status-v11]].
