# AI Compact Encoding

**Version boundary.** This is an inherited v8 query/AI profile, not a new v11 canonical graph contract. V11 strict identities are namespace-scoped; lexical resolution and external Wikidata mappings remain distinct. Compact bundle symbols are transport-local, not namespace-scoped canonical identifiers. Expansion must preserve the original IDs and evidence. See [Reference Runtime v8](Reference-Runtime-v8) and [Kristal v11](Kristal-v11).

**Profile:** `kristal-ai-compact/1.0`

Expanded JSON is interoperable but can waste AI context by repeating long IDs and field names. v8 therefore defines an optional compact projection for AI transport.

## Symbol table

A compact bundle may assign local symbols:

```text
0 → KQ847291
1 → KP31
2 → KS9021
```

Semantic atoms can then reference `0`, `1`, `2`. These local symbols exist only inside the bundle and never become persistent semantic identities.

## Determinism

Deterministic compact output should assign symbols by first canonical occurrence after stable atom ordering. Enough metadata must remain to expand losslessly to the source semantic IDs.

## No semantic compression

Compact encoding may remove syntactic repetition. It must not:

- merge distinct assertions;
- erase provenance;
- turn uncertainty into certainty;
- replace unresolved identities with guessed labels.

Processors that do not support compact encoding can request `expanded_json`.
