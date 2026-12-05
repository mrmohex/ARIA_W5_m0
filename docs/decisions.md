# Whale 5 — Decisions

## DRAFT — Internals access policy

**Status:** Draft — pending Karim review and approval  
**M0 tracker item:** Internals decision  
**Default:** Behavioral Read

### Decision

The default observation mode for Whale 5 experiments is **Behavioral Read**.

Any statement in this lab that describes or claims model internals must be explicitly labeled:

`INFERRED`

Do not present an inference as a directly observed internal state.

### `read_internals` boundary

The M0 tracker notes that Agent 2 reads `read_internals` for text only. This note does not authorize Whale 5 to assume image, audio, or cross-modal internals access.

### Operational implications

- Prefer externally observable model behavior as the evidence source.
- Label internal-state interpretations as `INFERRED`.
- Do not add or change shared interfaces/contracts as part of this decision draft.
- Any change to the default or to the `read_internals` boundary requires confirmation from Karim and the relevant owners.

### Approval record

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| Karim | Pending | — | Required before treating this draft as approved |

### Change log

- Initial M0 draft prepared from the Whale 5 tracker.
