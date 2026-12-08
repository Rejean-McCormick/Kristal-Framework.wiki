# Quickstart — Kristal Framework

**Current development profile:** `11.0.0-draft.4` (proposed standard). The Framework is a normative repository and reference tooling, not a deployed authoring service. The v6–v10 contracts remain readable under their own profiles; this procedure does not convert existing Kristals.

## 1. Choose a profile before opening data

For strict v11, graph identities are namespace-scoped KQ/KP/KA/KS. Language forms belong in separate dictionaries; Wikidata identifiers belong to an explicitly reviewed external crosswalk. Use [Semantic Identity v11](Semantic-Identity-v11) and [Dictionary Management v11](Dictionary-Management-v11). For legacy snapshots, use the pinned historical contract rather than changing identifiers to make validation pass.

## 2. Run reference checks from the Framework root

Commands declared by the supplied README; adapt Python environment to the checkout. They are examples, not a claim that this wiki update executed them.

```bash
python tools/validate_all.py
python tools/v11/validate_v11.py
python tools/v11/dictionaries.py audit --catalog examples/v11/dictionaries/catalog.json --crosswalk examples/v11/external-crosswalk.example.json --registry examples/v11/identity-registry.example.json
python tools/v11/dictionaries.py resolve --catalog examples/v11/dictionaries/catalog.json --id KQ1001 --locale fr-CA
python tools/v11/dik_coverage.py --graph examples/v11/semantic-graph.example.json --registry examples/v11/identity-registry.example.json --crosswalk examples/v11/external-crosswalk.example.json --catalog examples/v11/dictionaries/catalog.json --locales fr,en,fr-CA
python tools/v11/interop_preflight.py --catalog examples/v11/dictionaries/catalog.json --registry examples/v11/identity-registry.example.json --crosswalk examples/v11/external-crosswalk.example.json --graph examples/v11/semantic-graph.example.json --locales fr,en,fr-CA
python tools/v11/dik_conversion_plan.py --plan examples/v11/dik-conversion-plan.example.json --registry examples/v11/identity-registry.example.json --source examples/v11/dik-legacy-sample.json
python tools/v11/resolve_legacy.py --requests examples/v11/legacy-resolution-requests.example.json --lexicon examples/v11/lexicon-fr.example.json --crosswalk examples/v11/external-crosswalk.example.json
```

The validator checks the Framework-local profiles. The dictionary audit, resolve and coverage tools inspect versioned lexical inputs. `interop_preflight` is read-only. `dik_conversion_plan` checks a proposed conversion, and `resolve_legacy` produces candidate mappings, not automatic canonical identity creation.

## 3. Inspect the result and stop at the right boundary

Do not equate valid schema with semantic truth or approved identity. Do not replace existing v9 commitments, v10 host bindings or old registry contents with new v11 example data. The Kit owns explicit workspace admissions; release and activation are separate decisions. Local checks do not qualify every consumer, real dictionary import, public publication or clinical use.

See [Workflow: Build and Validate](Workflow-Build-and-Validate), [Workflows](Workflows) and [Conformance v11](Conformance-v11).

Sources: `README.md`, `spec/v11/01-core-spec/kristal-v11-core-spec.md`, `spec/v11/Conformance.md`, `tools/v11/interop_preflight.py`. All example paths above are present in the snapshot.
