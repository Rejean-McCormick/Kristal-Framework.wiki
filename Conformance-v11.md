# Conformance — v11 draft.4 (semantic profiles inherited from draft.3)

## Independent snapshot verification — 2026-12-08

In an isolated Linux copy, `python tools/validate_all.py` completed with `Kristal monorepo validation: PASS`. It runs standard checks, v11 fixture/schema and dictionary/coverage/plan/preflight checks, negative tests, reader discovery, compatibility alignment, documentation and reference implementation tests. This does not ratify draft.4, qualify an installed external Kit or authorize publication.

**Draft profile; not final cross-repository certification.** The authoritative sources are Framework `schemas/v11`, `spec/v11`, `tck/v11` and compatibility locks.

| Reference profile | Minimum behavior |
|---|---|
| Reader | Validate strict graph/register semantics and historic formats under their declared versions |
| Lexical | Separate KQ/KP identities from words, preserve missing/ambiguous translations |
| Crosswalk | Differentiate local and Wikidata namespaces, exact/near match, evidence and active conflicts |
| Dictionary Manager | Versioned source/import/curation layers, hashes, fallback and locale isolation |
| diK Coverage | KQ/KP counts separately by locale; distinguish direct/fallback/missing/conflicted |
| diK Plan | Verify JSON Pointer/source hash/target roles/review evidence, **no silent execution** |
| External source | Source system, snapshot, licensing and evidence-backed alignment |
| Full | All inherited version contracts **plus** full relevant producer and consumer qualification |

## Consumer acceptance gates

> Source: `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`. The scope, version and qualification limits of the cited source apply; the cited section reports prior owner evidence; the independent rerun, where applicable, is described separately.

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

## Acceptance boundaries at draft.4

The draft.3 conformance profiles retain their rules. Draft.4 adds a read-only pinned Kit/diK interoperability check; it does not upgrade the standard to final. `V11-Full` is explicitly not claimed. A Framework-local structural test, source-pin match, producer-consumer integration run and publication/activation approval are four different forms of evidence.

| Negative vector | Required interpretation |
|---|---|
| Raw Wikidata Q as canonical subject; text predicate; extra graph label | Reject strict graph input |
| Unresolved endpoint or duplicate active exact crosswalk | Reject integrity failure |
| KQ/Q and KP/P mismatched; exact mapping without evidence | Reject mapping |
| Ambiguous label or candidate-only mapping | Preserve ambiguity, do not promote |
| Literal text | Preserve data, never migrate it merely because it resembles an ID |
| Legacy bytes and commitments | Validate against the original contract, not v11 retroactively |

`python tools/validate_all.py` and `python tools/v11/validate_v11.py` are the repository's reference checks. Use the TCK and exact input revisions for any reported result. None of those checks alone qualifies the Kit, diK, a hosted node, a live Wikidata import or every legacy Kristal.

**Source basis (7 December snapshot):** `Kristal-Framework/spec/v11/Conformance.md`; `Kristal-Framework/README.md`; `Kristal-Framework/tools/validate_all.py`; `Kristal-Framework/tools/v11/validate_v11.py`. Source inspection only; no fresh test run.

## Negative test examples

- Using raw `wikidata:Q8018` instead of a KQ entity in the graph;
- using a French or English word instead of a KP predicate;
- an unresolved object reference or wrong KQ↔P / KP↔Q pairing;
- an `accepted exactMatch` without review/KS evidence;
- multiple contradictory active exact mappings;
- a candidate-only external mapping treated as a verified label;
- interpreting a text quotation as a subject or predicate ID;
- claiming a fallback (fr-CA → fr) is a direct fr-CA translation;
- applying a proposed plan to a source whose SHA-256 changed.

## Commands in Framework root

```bash
python tools/v11/validate_v11.py
python -m unittest discover -s tools/tests -p 'test_v11_*.py'
python tools/v11/dictionaries.py audit \
  --catalog examples/v11/dictionaries/catalog.json \
  --crosswalk examples/v11/external-crosswalk.example.json \
  --registry examples/v11/identity-registry.example.json
```

The checks demonstrate the local reference implementation only. They do not prove that every historical Kristal is migrated, that all Wikidata data is correct, or that independently supplied Authoring Kit/diK/Arketype code is production-qualified. See [[Status-v11]].


**Draft.4 scope:** new Framework read-only diK/Authoring Kit preflight and wiki update; semantic v11 schema/TCK bytes are unchanged from draft.3. See [[diK-Authoring-Exchange-v11]] and [[Conformance-and-Ecosystem-v11]].

**Draft.4 local preflight:** `tools/v11/interop_preflight.py` validates catalog/registry/crosswalk and can compare per-graph locale coverage, refusing unapproved sources. This does **not** independently qualify every diK alpha.7 or Authoring Kit draft.3 release. See [[Conformance-and-Ecosystem-v11]].
