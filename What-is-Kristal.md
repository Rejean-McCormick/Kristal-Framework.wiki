# What is Kristal?

Kristal is a **portable structured memory, semantic interoperability and bounded actionability standard** for preserving knowledge/state as explicit, traceable material that can be reused by humans and machines.

In v8, the system is layered:

```text
v6 portable state
   +
v7 semantic identity / Kristall
   +
v8 Language + AI Query capabilities
```

## One-sentence definition

> Kristal preserves structured meaning and provenance independently from storage, language and AI presentation, then exposes that meaning through deterministic projections and bounded queries without confusing read models with authority.

## What Kristal is for

Kristal is useful when you need to:

- preserve human and AI work instead of recreating it;
- keep facts, rules, observations, local policies and derived work distinct;
- preserve uncertainty, scope, provenance, disagreement and succession;
- assign stable semantic identity independent from labels/language;
- compose many Kristals into a larger Kristall without flattening source boundaries;
- render the same semantic material through different languages/domain lexicons;
- let AI retrieve exact semantic/evidence slices instead of loading an entire corpus;
- automate deterministic portions of work without manufacturing execution authority.

## What Kristal is not

Kristal is not:

- one global oracle or single truth database;
- a mandatory graph database;
- a language-specific ontology;
- a vector database or RAG format;
- a workflow engine;
- an operational application database;
- an authority that makes a claim official merely by storing it;
- an actuator that gains permission because an action is marked automatic.

## Representation is not meaning

Human labels are projections of semantic identity:

```text
KQ… semantic identity
     ├── fr lexical Kristal → terme français
     ├── en lexical Kristal → English term
     └── domain lexicon     → specialist term
```

See [[Language-Layer]].

## AI query is not truth creation

An AI may discover candidate IDs and request exact semantic/evidence context. The deterministic query engine, capability gates and source contracts remain outside the model.

See [[AI-Query-Layer]] and [[Security-and-Trust-Boundaries]].
