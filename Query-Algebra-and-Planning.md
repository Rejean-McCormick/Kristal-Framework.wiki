# Query Algebra and Planning

**Version boundary.** This is an inherited v8 query/AI profile, not a new v11 canonical graph contract. V11 strict identities are namespace-scoped; lexical resolution and external Wikidata mappings remain distinct. The V8 algebra is not a declaration that every reader supports every operator; consult capability and completeness metadata. See [Reference Runtime v8](Reference-Runtime-v8) and [Kristal v11](Kristal-v11).

KQP uses a typed algebra so different engines can execute the same semantic request without interpreting arbitrary JSON differently.

## Core operators

A conforming engine should normalize supported requests into operations equivalent to:

```text
RESOLVE(roots)
SCOPE(namespaces, kristals, shards, sources)
TRAVERSE(direction, properties, depth, limits)
FILTER(status, role, time, source, property)
EVIDENCE(closure, depth)
PROJECT(fields, encoding)
PAGE(cursor, size)
```

Mode names are conveniences over this algebra. Engines may optimize execution order but must preserve declared semantics.

## Cost-based planning

Implementations may choose indexes or shard order based on estimated cost. Planning metadata should expose indexes used, shards contacted and limits applied. Optimization must not silently broaden filters or change semantic meaning.

## Validation pipeline

```text
parse
 ↓
schema validation
 ↓
semantic validation
 ↓
capability / scope validation
 ↓
budget normalization
 ↓
plan
 ↓
execute
```

Schema validity alone does not prove semantic validity, authorization or capability support.
