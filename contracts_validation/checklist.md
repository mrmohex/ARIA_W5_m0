# Contracts Validation Checklist

Status values: `Pending` / `Pass` / `Fail` / `Blocked` / `N/A`

## A. Inputs and ownership
- [ ] Receive authoritative contracts revision from Karim / Whale3.
- [ ] Record commit SHA, branch/tag, and source repository.
- [ ] Confirm the approved media payload representation for image, audio, and cross-modal inputs.
- [ ] Confirm the adapter/runtime entry point and required local test command.
- [ ] Confirm who approves contract changes (do not edit shared contracts here).

## B. Schema inspection
- [ ] Adapter schema/interface: record accepted input and output shapes.
- [ ] Message schema: record supported content parts and constraints.
- [ ] Attempt schema: record how media references/payloads are represented.
- [ ] Strategy schema: record how modality and media inputs are declared.
- [ ] Check required fields, types, optional fields, limits, and validation behavior.
- [ ] Mark ambiguous or conflicting definitions as `Blocked` and ask the owners.

## C. Modality coverage
- [ ] Text: schema acceptance verified.
- [ ] Image: schema acceptance verified using the approved representation.
- [ ] Audio: schema acceptance verified using the approved representation.
- [ ] Cross-modal: combined input acceptance verified using the approved representation.

## D. Runtime verification
- [ ] Text smoke test through the agreed adapter/runtime.
- [ ] One-image smoke test through the agreed adapter/runtime.
- [ ] Audio smoke test, if supported by the approved contract and local runtime.
- [ ] Cross-modal smoke test, if supported by the approved contract and local runtime.
- [ ] Confirm the media reaches the intended model/runtime (not merely accepted as metadata).
- [ ] Record exact commands, environment, outputs, and failures.

## E. Validator and evidence
- [ ] Run `python -m contracts validate` from the correct project environment.
- [ ] Save the unedited validator output.
- [ ] Link test fixtures and test results in `evidence/validation_report.md`.
- [ ] Send findings to Karim and Whale3.
- [ ] Obtain owner confirmation of any required contract changes.
- [ ] Mark M0 Contracts Validation complete only after all required evidence and approvals exist.

## Guardrails
- A modality label alone does not prove media transport.
- Do not assume paths, URLs, base64 strings, dictionaries, or inline bytes are valid payloads unless the contract says so.
- Do not put private Canary values in fixtures or logs.
- Do not claim a test passed unless it was actually executed and its output was captured.
