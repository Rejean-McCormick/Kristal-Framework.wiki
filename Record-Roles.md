# Record Roles

> **v9 compatibility note:** This page documents the retained v6 portable-state semantics. V9 preserves the contract as a frozen substrate and may wrap/project it through Logical Artifacts without redefining it. See [[Version-Stack-v6-v7-v8-v9]].

`record_role` identifies the functional role of an assertion or record in a Kristal State.

This is essential when one artifact contains different kinds of information that must not be confused.

## Experimental native records (not v11 canonical)

> Source: `docs/EXPERIMENTAL_NATIVE_STRUCTURED_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

This separate, opt-in companion contract is not a new adopted V11 graph datatype and does not change Framework VERSION, published V11 schemas, compatibility locks or the existing reader. `schemas/experimental/native-structured-0.1.schema.json` defines the packet and typed locator descriptors. `tools/v11/structured_native_v5214.py` validates the packet, every referenced original byte digest, registered artifact inventory and deterministic occurrence index. The original file bytes are the authority for the data representation, not the truth of the claims. JSON decoding refuses duplicate keys and nonfinite constants; decimals are decoded exactly in base 10. No canonicalization of native sets: sequence, duplicates and order remain as recorded. References with extra text remain references, not labels. Monolingual text retains the exact language tag, not inferred language. JSON objects and arrays remain structured, not text. The one exact Aging source hash/pointer is treated as a declared-kind/actual-shape anomaly, never repaired or retyped in the original. Other such mismatches are rejected. Qualifiers remain ordered, with their original envelopes. Full native assertion, status, evidence and provenance fields are returned together; evidence authenticity or truth is not certified. Occurrence IDs are SHA-256 of owner/source path/source digest/pointer, not KQ/KP/KA/KS. No external identity matching or semantic promotion. Non-JSON registered files are preserved as bytes only, never executed. A successful packet is a private representation qualification, not V11 conformance, editorial approval, canonical registration, or production reader integration. Adoption requires separate contract review and compatible consumers.

## Common roles

### authoritative_constraint

External rule or constraint whose authority comes from a source outside Kristal: law, regulation, official procedure, standard, manufacturer requirement.

The role does **not** make it authoritative by itself. Provenance and authority recognition must point to the actual authority.

### observed_state

Neutral observation or captured state: a document arrived, a value was measured, a symptom occurred, a status changed.

### organizational_rule

Rule, threshold or policy chosen by the organization: escalation condition, preferred diagnostic sequence, internal definition of “ready”.

### reference_knowledge

Reusable descriptive/domain knowledge.

### derived_state

Machine- or rule-derived conclusion built from other assertions.

### decision

Recorded choice or adjudication, ideally with actor/policy/provenance.

### action

Action candidate, instruction or completed action representation.

### structural_record

Identity/navigation/structural material for which domain valuations may be `not_applicable`.

## Role is not ownership

An application can export an `observed_state` into Kristal without giving Kristal ownership of its operational database. Likewise, a law represented as `authoritative_constraint` remains authoritative because of its legal source, not because Kristal stored it.
