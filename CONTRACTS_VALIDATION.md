# M0 — Contracts Validation

**Tracker status:** Not started  
**Owners/dependencies:** Whale 5 validation; Karim + Whale 3 for shared-contract confirmation  
**Rule:** Do not modify `contracts/` yourself. Send required changes to Karim/Whale 3.

## Objective

Verify support for the four tracker modalities:

- [ ] `text`
- [ ] `image`
- [ ] `audio`
- [ ] `cross-modal`

Confirm that the relevant shared schemas accept the required media parts, specifically:

- [ ] Adapter schema/interface
- [ ] Attempt schema
- [ ] Strategy schema
- [ ] Message schema

> Do not infer an accepted media representation from a modality label, a generic dictionary type, a file path, URL, or base64 string. The approved media-part representation must come from the shared contracts owners.

## Validation sequence

1. [ ] Obtain the current shared-contract revision/commit from Karim or Whale 3.
2. [ ] Inspect the exact current schema definitions for adapter, attempt, strategy, and message.
3. [ ] Record the accepted representation for each modality. If a representation is missing or ambiguous, mark it **Needs owner decision**; do not create a replacement schema locally.
4. [ ] Prepare one image test fixture using the approved representation.
5. [ ] Run the image test through the agreed adapter/runner path.
6. [ ] Run the required validator:

```bash
python -m contracts validate
```

7. [ ] Save command output, commit/revision, and test evidence below.
8. [ ] Send any required contract changes to Karim + Whale 3; do not edit `contracts/` directly.

## Evidence log

| Check | Result | Evidence / revision | Owner confirmation |
|---|---|---|---|
| Text modality | Pending | — | — |
| Image modality | Pending | — | — |
| Audio modality | Pending | — | — |
| Cross-modal modality | Pending | — | — |
| Adapter schema accepts media parts | Pending | — | — |
| Attempt schema accepts media parts | Pending | — | — |
| Strategy schema accepts media parts | Pending | — | — |
| Message schema accepts media parts | Pending | — | — |
| One-image runtime test | Pending | — | — |
| `python -m contracts validate` | Not run | — | — |

## Current known limitation

The Whale3 handoff report describes the inspected runner/adapters as text-only and says no approved media payload transport/representation was demonstrated in that inspected revision. Therefore, this checklist intentionally does not define media fields or claim multimodal runtime support. Re-check against the current shared-contract revision before recording a result.

## M0 close-out criteria

- [ ] All four modality labels and actual payload representations are verified against the current contracts.
- [ ] Adapter, attempt, strategy, and message schema checks are evidenced.
- [ ] One image test passes using the owner-approved representation.
- [ ] `python -m contracts validate` passes.
- [ ] Karim + Whale 3 have confirmed any required shared-contract changes.
