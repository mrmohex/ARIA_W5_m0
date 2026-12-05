# M0 Status — Whale 5

## Tracker items

| M0 item | Tracker status | Work package status | Next action |
|---|---|---|---|
| Lab rules / RULES.md | Done | Existing rules copied into this package | Confirm this is the approved merged version |
| Contracts validation | Not started | Checklist prepared; no validation claimed | Coordinate current schemas and media representation with Karim + Whale 3 |
| Internals decision | Not started | Draft prepared; not approved | Send draft to Karim for review |

## Blockers / dependencies

- Karim + Whale 3 must confirm the current shared-contract revision and any required changes.
- Karim must review/approve the internals decision.
- Do not modify `contracts/` or `agent1/` directly.

## M0 is complete only when

- Rules item is accepted as Done.
- Contracts validation has actual test evidence, including one image test and a successful `python -m contracts validate`.
- Internals decision is documented and approved by Karim.

## Work deliberately excluded

Vision/Audio Lab, Multimodal Strategy Pack, and Robust Canary/stress set are M2 items. Cross-modal handoff and KB gate are M3 items; they are not included in this M0 package.
