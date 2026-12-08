# Valuations & Value Semantics

> **v9 compatibility note:** This page documents the retained v6 portable-state semantics. V9 preserves the contract as a frozen substrate and may wrap/project it through Logical Artifacts without redefining it. See [[Version-Stack-v6-v7-v8-v9]].

Kristal v6 replaces the old assumption of one universal `certainty_level` with **typed valuations**.

A valuation answers two separate questions:

1. **Which dimension is being measured?**
2. **What kind of value represents that dimension?**

## Experimental native typed values (0.1)

> Source: `docs/EXPERIMENTAL_NATIVE_STRUCTURED_0_1.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

This separate, opt-in companion contract is not a new adopted V11 graph datatype and does not change Framework VERSION, published V11 schemas, compatibility locks or the existing reader. `schemas/experimental/native-structured-0.1.schema.json` defines the packet and typed locator descriptors. `tools/v11/structured_native_v5214.py` validates the packet, every referenced original byte digest, registered artifact inventory and deterministic occurrence index. The original file bytes are the authority for the data representation, not the truth of the claims. JSON decoding refuses duplicate keys and nonfinite constants; decimals are decoded exactly in base 10. No canonicalization of native sets: sequence, duplicates and order remain as recorded. References with extra text remain references, not labels. Monolingual text retains the exact language tag, not inferred language. JSON objects and arrays remain structured, not text. The one exact Aging source hash/pointer is treated as a declared-kind/actual-shape anomaly, never repaired or retyped in the original. Other such mismatches are rejected. Qualifiers remain ordered, with their original envelopes. Full native assertion, status, evidence and provenance fields are returned together; evidence authenticity or truth is not certified. Occurrence IDs are SHA-256 of owner/source path/source digest/pointer, not KQ/KP/KA/KS. No external identity matching or semantic promotion. Non-JSON registered files are preserved as bytes only, never executed. A successful packet is a private representation qualification, not V11 conformance, editorial approval, canonical registration, or production reader integration. Adoption requires separate contract review and compatible consumers.

## Supported semantic families

Typical value semantics include:

| Semantics | Example |
|---|---|
| boolean | document received: true/false |
| categorical | native / introduced / cultivated |
| set | applicable dimensions: {energy, information} |
| ordinal | low < medium < high |
| scalar | wear = 0.72 |
| interval | expected pressure = 350–400 kPa |
| probability | P(cause \| observations) = 0.72 |
| distribution | competing diagnostic hypotheses |
| vector | support + severity + cost + testability |
| partial_order | alternatives incomparable without preferences |
| state | draft → review → approved |
| temporal | instant, interval, duration, recurrence |

## Value state is separate from value

These are not numbers:

```text
unknown
not_applicable
indeterminate
not_measured
```

In particular:

```text
unknown ≠ 0
not_applicable ≠ low
```

## Ordinal “grayscale”

The old certainty vocabulary was best understood as an ordinal grayscale: values were ordered, but distances were not necessarily equal.

In v6 an ordinal scale can still be used, but the dimension must be explicit. For example:

```text
dimension = diagnostic_support
value_semantics = ordinal
value = high
```

is not equivalent to:

```text
dimension = intervention_necessity
value = high
```

## Measurement is not policy threshold

A continuous or ordinal measurement should preserve nuance. Policy can later derive an action boundary:

```text
risk < 0.20       → automatic path allowed
0.20 ≤ risk < .60 → human review
risk ≥ .60        → specialist decision
```

The threshold belongs to policy/actionability. It does not redefine the underlying measurement.

## Avoid fake precision

Do not convert qualitative review into `0.83` just because a scalar field exists. Use a measurement type only when the domain has a defensible interpretation and method.

## Scaling and operational boundaries

A rich measurement may later be projected to a simple action boundary, but the measurement and the policy threshold remain separate. See [[Measurement-Scaling-and-Decision-Boundaries]] for binary projections, continuous measures, vectors, partial orders and legacy down-projection.
