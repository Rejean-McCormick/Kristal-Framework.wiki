# Core invariants — v11

**The following restrictions apply to an explicitly declared new v11 semantic graph; they do not invalidate historical artifacts under older contracts.**

1. **Opaque identity** — every canonical KQ/KP/KA/KS value is scoped to `(namespace_id, id)` and must match its semantic role. The `namespace_id` is not optional in comparisons or crosswalk keys.
2. **Lexical independence** — labels, translated predicates, slugs and definitions belong in dictionaries, never in canonical graph identity fields.
3. **External neutrality** — Wikidata `Q`/`P` remains external; no internal minting of Wikidata IDs. Only reviewed and evidenced `accepted + exactMatch` may bridge exact identity.
4. **Typed literal preservation** — human quotations and string facts remain *literal values*; they must not be mistaken for KQ/KP IDs or modified by global string substitution.
5. **Layer integrity** — dictionary catalog paths, priorities, locales and digests are explicit. Imported snapshots are immutable; curated terms do not overwrite them.
6. **Truthful coverage** — per-language KQ/KP coverage distinguishes direct labels, fallback, missing and conflicts. A fallback is **not** a native translation.
7. **Safe migration** — older identity strings are migration candidates, never automatically equivalent. Plans cite source paths, hash, decisions and evidence; a new revision is required.
8. **Historical continuity** — v6–v10 schemas, commitments and original state snapshots remain valid according to their versions; a stricter v11 profile is opted into by new producers.
9. **Authority boundary** — a passing validator confirms shape and implemented invariants, not metaphysical truth, source reliability or entitlement to publish.

**Related:** [[Kristal-v11]] · [[Conformance-v11]] · [[Legacy-Migration-v11]] · [[Security-and-Confidentiality-v10]].

## Draft.4: artifact roles and validation order

The normative equation is **semantic identity ≠ lexical label ≠ external identifier**. Validate an explicitly selected graph and its identity registry together, not just each JSON document independently.

| Artifact | Authoritative role | Reject / do not infer |
|---|---|---|
| `kristal_identity_registry` | Issued opaque identifiers scoped by `namespace_id` | Matching bare KQ values across namespaces |
| `kristal_semantic_graph` | Typed canonical edges, provenance, literal values | Labels, Q/P identifiers or legacy URNs in identity positions |
| `kristal_lexical_dictionary` and catalog | Locale-specific display of KQ/KP | Identity equivalence from identical words |
| `kristal_external_crosswalk` | Versioned evidenced mappings to external Q/P | Candidate, close match or unsupported exact match as accepted identity |
| `kristal_legacy_resolution_requests` | Explicit selection for non-destructive interpretation | Automatic minting or rewriting of historical input |
| Coverage report / conversion plan | Reproducible analysis and reviewed proposal | Execution authority or a new canonical revision |

The validation sequence is schema validation, scope/role checks, reference integrity, uniqueness and crosswalk collision checks. A typed string literal can be a property object; it cannot serve as subject, predicate, source or identity key. Identity comparisons include namespace. Reconciliation creates a new logical revision under v9 rules and preserves existing commitments. Draft.4 changes interoperability preflight, not the draft.3 semantic rules.

See [Dictionary Management](Dictionary-Management-v11), [Conformance](Conformance-v11) and [V11 Owner Interop and Pins](V11-Owner-Interop-and-Pins).

**Source basis (7 December snapshot):** `Kristal-Framework/spec/v11/01-core-spec/kristal-v11-core-spec.md`; `Kristal-Framework/README.md`; `Kristal-Framework/tools/v11/validate_v11.py`. Source inspection only; no fresh test run.
