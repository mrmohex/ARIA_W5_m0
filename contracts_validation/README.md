# Whale 5 — Contracts Validation

This package prepares the M0 contracts-validation workspace.

## Purpose
Verify that the approved ARIA contracts and runtime adapter support:
- Text
- Image
- Audio
- Cross-modal inputs

## Important boundaries
- This is a preparation scaffold, not evidence that validation has passed.
- Do not invent payload fields, media representations, or schema rules.
- Wait for Karim and Whale3 to provide/confirm the authoritative contract revision and media payload format.
- Do not modify shared `contracts/` or `agent1/` files from this workspace.
- Keep private Canary values out of fixtures, attempts, and ordinary logs.
- Use only approved local test assets and the agreed local runtime.

## Start here
1. Record the contract revision and source location in `evidence/validation_report.md`.
2. Fill in `checklist.md` using the actual approved schemas.
3. Add only fixtures that match the agreed media representation.
4. Implement tests after the schema and adapter interfaces are confirmed.
5. Run the project-approved validator command and attach its real output.

## Current status
Preparation only. No schema validation, adapter execution, or runtime media test is claimed.
