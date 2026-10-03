# FAQ

## What is Kristal v8 in one sentence?
Kristal v8 preserves the v6 portable state and v7 semantic identity model while adding external composable language Kristals and an AI-native exact query/context layer.

## Does v8 replace v6 or v7?
No. v8 is additive. Valid v6/v7 artifacts remain valid unchanged and can be adapted/read by v8 processors.

## Is Kristal language-agnostic?
The canonical semantic layer is intended to be language-independent. v8 externalizes human lexicalization into companion lexical Kristals.

## Are labels semantic identity?
No. `IDENTITY != LABEL`. KQ/KP/KA/KS identities and v6 referent identities remain separate from French, English or other labels.

## Do we need 300 labels inside every Kristal to support 300 languages?
No. Language/domain/region/project lexicons are separate, composable artifacts. Users load only the relevant lexical stack.

## What happens if a translation is missing?
The resolver preserves the semantic ID and reports `lexical_status: missing`. It does not invent a canonical translation.

## Is KQP just vector search/RAG?
No. Approximate search can discover candidate IDs, but exact semantic query begins after identity resolution and traverses declared relations/assertions/evidence.

## Can an AI query a Kristal without loading the entire thing?
Yes. KQP supports bounded exact queries, pagination and semantic slices; the AI Context Compiler then selects semantic atoms under explicit byte/token budgets.

## Does a partial query mean the missing fact is false?
No. `PARTIAL RESULT != NEGATIVE RESULT` and `OMISSION BY BUDGET != NEGATION`.

## Are query indexes authoritative?
No. They are rebuildable read models: `QUERY INDEX != SOURCE OF TRUTH`.

## Can model output directly change a Kristal?
Not merely because it came from a model. `MODEL OUTPUT != AUTHORITY`. Mutation/admission requires separate deterministic validation/authorization.

## What is a semantic fingerprint?
An optional versioned digest over a declared semantic projection. It is distinct from inherited canonical byte/content hashes.

## Does v8 require a graph database?
No. The standard defines semantic/query boundaries, not a storage vendor.

## Does the reference runtime implement everything?
It implements local Reader/Language/Query/AI-Context/Integrity reference behavior but does not currently claim remote V8-Federation transport conformance. See [[Reference-Runtime-v8]].

## How do I migrate from v7?
You normally do not rewrite the v7 core. Add capabilities around it. See [[Migration-v7-to-v8]].

## How do I migrate old v5 material?
Use [[Migration-v5-to-v6]] first for the portable semantic generation, then add v7/v8 capabilities as appropriate.
