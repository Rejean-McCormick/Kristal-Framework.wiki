# Workflow: Federation & Curation

Federation composes shards from multiple scopes, publishers, or authority channels without rewriting them into a single flattened status.

Curation selects and labels material. It does not erase disagreement.

---

## When to federate

Use federation when you need:

- multiple publishers;
- multiple authority channels;
- scoped domains or subdomains;
- independent update cadence;
- tenant-specific views;
- reference and working material side by side;
- reader-policy-selected visibility;
- preserved disagreement.

---

## Federation inputs

Typical inputs:

- Shard Manifests;
- shard Exchanges;
- Validation Reports;
- Authority Recognition artifacts;
- Authority Registry;
- Reader Policies;
- Composition Policy.

---

## Composition

A Federation Manifest records composition rules.

The recommended default conflict behavior is:

```text
preserve_disagreement
```

This means conflicting assertions can coexist when their authority channel, validation status, certainty level, validated-as classification, or scope differs.

---

## Curation

A curator may select which shards are included and which reader policies are available.

Curation must preserve:

- source shard IDs;
- authority channels;
- validation references;
- certainty levels;
- `validated_as` labels;
- scopes;
- disagreement labels.

---

## Reader policy

Different reader policies can expose different views of the same federation.

For example:

- reference-only science education view;
- validated-only with labels;
- research-all-with-labels;
- creative/mythology view.

---

## Related pages

- [[Artifact-Federation-Manifest]]
- [[Artifact-Shard-Manifest]]
- [[Artifact-Authority-Registry]]
- [[Trust-Authority-and-Signatures]]
