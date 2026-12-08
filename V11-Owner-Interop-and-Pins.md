# V11 Owner Interop and Pins

**December 7, 2026 snapshot review.** Framework 11.0.0-draft.4 remains a draft. Branch 02 records pinned source compatibility with Kit and diK, not final standard ratification.

## Pin exact source
The supplied Kit 4.0.0-draft.4 pins 13 Framework files with `kristal-integration-framework-pin/v11.0-draft.4`. diK alpha.7 vendors 11 draft.3 schema copies which are byte-identical to the supplied draft.4 equivalents. This establishes schema parity only, not runtime interchangeability. Use the existing read-only checker:

```bash
python tools/v11/check_consumer_pin.py --consumer-pin ../Authoring-Kit/contracts/v11-framework-pin.json
python tools/validate_all.py
```
Adapt the path to the actual selected checkout; missing/changed source must fail.

## Authority and qualification
Framework owns namespace-scoped KQ/KP/KA/KS, graph and lexical separation. Arketype metadata and SenTient Q/P candidates do not mint or admit identity; diK dictionary operations and Kit reviewed transactions remain distinct. Verify both producer and consumer fixtures for namespaces, crosswalks, lexical fallback, literals and hashes. Never change frozen schemas/TCK merely to make consumer tests pass. Neither parity nor a local fixture grants publication or full v11 TCK qualification.

## Repository evidence

- `docs/32_BRANCH02_FINAL_SYSTEM_INTEROPERABILITY.md`
- `tools/v11/check_consumer_pin.py`
- `README.md`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.
