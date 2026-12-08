# Authoring Kit 4.0.0-draft.4 — producteur de Kristal v11

**Profil documenté :** Framework `11.0.0-draft.4` et Kit `4.0.0-draft.4`. La source Branch 02 identifie un pin exact de 13 fichiers Framework et un échange sur fixture locale. Les anciens kits draft.3 conservent leur propre pin historique ; ni parité de schémas ni fixture locale ne certifient toutes les installations. Vérifier le pin du checkout réellement utilisé avant tout import.

## Draft.4 Kit pin and acceptance

> Source: `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Verified local source interfaces

- The supplied Kit 4.0.0-draft.4 declares `kristal-integration-framework-pin/v11.0-draft.4` and hashes 13 Framework source files. Run `python tools/v11/check_consumer_pin.py --consumer-pin <kit>/contracts/v11-framework-pin.json` for a **read-only** independent check against this Framework checkout. A changed hash, unsupported version or missing file is rejected.
- diK alpha.7 includes vendored copies of **11 v11 JSON schemas** originating in the Framework draft.3 contract. The supplied draft.4 schemas are byte-identical to these 11 copies. **Schema parity does not prove runtime or version-wide interchangeability**. diK's own read-only checker can compare the selected sources.
- Authoring Kit's optional `scripts/check_branch02_interop.py` exercises a real pinned Kit/Framework *fixture* and records that the Framework reference and Kit coverage reports match, with no canonical changes.
- Arketype design metadata is not a namespace or identity authority. Its new external Kit option is explicitly selected, and leaves the 19 historical templates in place.
- Kristalizer's explicit Kit dependency can be inspected with `kit-status --framework PATH`, refusing unapproved versions and mismatched pin bytes.
- SenTient produces **unreviewed external Q/P candidates**, not Framework semantic identities or an `accepted exactMatch` decision.

### Implementation and acceptance requirements

1. Pin an exact Framework version *and* the 13 corresponding source file digests before authoring/reading v11 graph data.
2. Require independent producer/consumer fixtures for graph, registry, crosswalk, dictionary catalog and literal handling; include invalid namespace, unapproved Q/P match, missing/fallback lexical coverage and changed digest cases.
3. Treat every import plan, candidate lexical catalog and structure template as noncanonical until the authorized Kit workspace accepts it by a distinct reviewed transaction.
4. Do not promote the draft.3-to-draft.4 byte parity result to full v11 TCK, actual dictionary import verification or permission to publish a Kristal.
5. Future Framework revisions require a separately approved compatibility decision; do not edit frozen v11 schemas/TCK to satisfy application tests.

**Proof command for this snapshot:**

```bash
python tools/v11/check_consumer_pin.py --consumer-pin ../Authoring-Kit/contracts/v11-framework-pin.json
python tools/validate_all.py
```

A local source-tree path must be adapted to the actual user's checkouts; the commands do not contact GitHub. See the accompanying Branch02 `HANDOFF.md` for consumed schemas, proof limits and open owner decisions.

## Rôles

L'Authoring Kit crée les graphes et registres canoniques; diK produit des catalogues/dictionnaires, mesures et propositions. Le Framework vérifie les contrats. Les identifiants Q/P de Wikidata ne deviennent jamais des KQ/KP canoniques. Voir [[diK-Authoring-Exchange-v11]].

## Parcours v11 strict

```bash
python tools/kristal.py check-v11 ./My-Kristal
python tools/kristal.py coverage-v11 ./My-Kristal --locales fr,en,fr-CA
python tools/kristal.py check ./My-Kristal
python tools/kristal.py build-v9 ./My-Kristal
```

Ces commandes viennent du dépôt **Authoring Kit**, pas du Framework ou de diK. L'activation du profil v11 se fait explicitement via `enable-v11`, sur un projet pourvu des artefacts nécessaires. Les anciens Kristals v9/v10 restent valides sous leurs propres contrats.

## Import d'un catalogue diK

```bash
python tools/kristal.py import-dik-catalog ./My-Kristal \
  --catalog /immutable/dik/output/catalog.json \
  --revision wd-review-001 --register \
  --artifact-id urn:project:dik:wd-review-001 \
  --contract-id project.v11.lexical-catalog
python tools/kristal.py select-v11-catalog ./My-Kristal \
  --catalog canon/domain/v11/dictionaries/dik-revisions/wd-review-001/catalog.json
python tools/kristal.py check-v11 ./My-Kristal
```

Un catalogue ne devient pas actif parce qu'il vient de diK. Le Kit ajoute une nouvelle révision avec contrôle des hashes et du namespace, en conservant les corrections curatées existantes. `recover-v11` propose `status`, `finish`, `rollback` sous conditions ; les pannes système physiques ne sont pas encore totalement qualifiées.

## Limites

Pas de traduction automatique de tous les héritages, pas d'authentification cryptographique des réviseurs et pas de démonstration de reprise multi-processus après panne de courant. Le Kit ne résout pas de façon implicite les conflits de lexiques. Voir [[Legacy-Migration-v11]] et [[Conformance-and-Ecosystem-v11]].
