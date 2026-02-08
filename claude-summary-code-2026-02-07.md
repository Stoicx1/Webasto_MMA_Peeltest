# MMA Peel Test — Code Design Index

**Date:** 2026-02-07
**Status:** Design complete — TIA Portal implementation in progress

---

## Documentation Map

| # | File | Contents |
|---|------|----------|
| 1 | [01-udt-definitions.md](code/01-udt-definitions.md) | UDT_PT_Cmd, UDT_PT_Cmd_Payload, UDT_PT_TableRow (batch_state), UDT_PT_Table, UDT_PT_Config, UDT_PT_PendingRequest, DB_PT_Table member layout |
| 2 | [02-client-handshake.md](code/02-client-handshake.md) | FB_PT_Client state machine (IDLE→SEND→WAIT_ACK), timeout via DB_PT_Temp.GlobalCycleCount |
| 3 | [03-server-dispatcher.md](code/03-server-dispatcher.md) | FB_PT_Server dual-coupler polling (8 areas), FC_DispatchCmd helper, CASE routing to named DB members |
| 4 | [04-handlers-creation.md](code/04-handlers-creation.md) | FC_Handle_CreatePtc (8th batch eviction, FC_RecalcBatchStates), FC_Handle_CreatePts (FC_RandomSector, PTc prerequisite) |
| 5 | [05-handlers-queries.md](code/05-handlers-queries.md) | FC_Handle_GetDetail, LookupByLabel (single table, Bool return), QueryByBatch, GetDetailSections |
| 6 | [06-handlers-mutations.md](code/06-handlers-mutations.md) | FC_Handle_Delete, UpdateSections (PT_DISABLED check, expiry, overuse), RequestNewPt |
| 7 | [07-handlers-sync.md](code/07-handlers-sync.md) | FC_Handle_SyncBatch_FA020/FA130 (batch exchange, pt_request_active) |
| 8 | [08-mechanisms.md](code/08-mechanisms.md) | Worked examples, error recovery, section wrap-around, batch eviction, batch state recalculation |
| 9 | [09-utility-functions.md](code/09-utility-functions.md) | FC_ResolveTypeIndex, FC_AgeDays, FC_RandomSector, FC_RecalcBatchStates |

---

## Related Documents

| Document | Contents |
|----------|----------|
| [claude-summary-2026-02-07.md](claude-summary-2026-02-07.md) | **Project status overview** (architecture, decisions, TIA block IDs) |
| [claude-summary-2026-02-05.md](claude-summary-2026-02-05.md) | Original process summary (from PPTX) |
| [claude-summary-commands-2026-02-07.md](claude-summary-commands-2026-02-07.md) | Command reference (request/response fields, error codes) |
| [scl-tia-portal-syntax.md](scl-tia-portal-syntax.md) | Verified SCL syntax reference |

---

## Coupler Architecture

Each PN/PN coupler uses 4 transfer areas (253-byte max each):

| Area | Direction | UDT | Size | Content |
|------|-----------|-----|------|---------|
| 1 | Client→FAA1 | UDT_PT_Cmd | 64 B | Request command fields |
| 2 | Client→FAA1 | UDT_PT_Cmd_Payload | 253 B | Request string payloads |
| 3 | FAA1→Client | UDT_PT_Cmd | 64 B | Response command fields |
| 4 | FAA1→Client | UDT_PT_Cmd_Payload | 253 B | Response string payloads |

Total per coupler: 634 bytes/cycle. Both couplers: 1268 bytes/cycle.

---

## Block/Function List

| Block | Type | TIA ID | Design File | PLC |
|-------|------|--------|-------------|-----|
| FB_PT_Client | FB | FB119 | [02-client-handshake](code/02-client-handshake.md) | FA020, FA130 |
| FB_PT_Server | FB | FB120 | [03-server-dispatcher](code/03-server-dispatcher.md) | FAA1 |
| FC_DispatchCmd | FC | FC36 | [03-server-dispatcher](code/03-server-dispatcher.md) | FAA1 |
| FC_Handle_CreatePtc | FC | FC9 | [04-handlers-creation](code/04-handlers-creation.md) | FAA1 |
| FC_Handle_CreatePts | FC | FC27 | [04-handlers-creation](code/04-handlers-creation.md) | FAA1 |
| FC_Handle_Delete | FC | FC43 | [06-handlers-mutations](code/06-handlers-mutations.md) | FAA1 |
| FC_Handle_GetDetail | FC | FC37 | [05-handlers-queries](code/05-handlers-queries.md) | FAA1 |
| FC_Handle_LookupByLabel | FC | FC38 | [05-handlers-queries](code/05-handlers-queries.md) | FAA1 |
| FC_Handle_QueryByBatch | FC | FC41 | [05-handlers-queries](code/05-handlers-queries.md) | FAA1 |
| FC_Handle_UpdateSections | FC | FC44 | [06-handlers-mutations](code/06-handlers-mutations.md) | FAA1 |
| FC_Handle_GetDetailSections | FC | FC42 | [05-handlers-queries](code/05-handlers-queries.md) | FAA1 |
| FC_Handle_RequestNewPt | FC | FC47 | [06-handlers-mutations](code/06-handlers-mutations.md) | FAA1 |
| FC_Handle_SyncBatch_FA020 | FC | FC31 | [07-handlers-sync](code/07-handlers-sync.md) | FAA1 |
| FC_Handle_SyncBatch_FA130 | FC | FC32 | [07-handlers-sync](code/07-handlers-sync.md) | FAA1 |
| FC_ResolveTypeIndex | FC | FC28 | [09-utility-functions](code/09-utility-functions.md) | FAA1 |
| FC_RecalcBatchStates | FC | FC30 | [09-utility-functions](code/09-utility-functions.md) | FAA1 |
| FC_AgeDays | FC | FC29 | [09-utility-functions](code/09-utility-functions.md) | FAA1 |
| FC_RandomSector | FC | — | [09-utility-functions](code/09-utility-functions.md) | FAA1 |

---

## Data Blocks

| Block | TIA ID | Contents |
|-------|--------|----------|
| DB_PT_Table | DB153 | 4 named type tables (BR244_X174/X244/H244/W244-AL), each Array[1..14] of UDT_PT_TableRow |
| DB_PT_Temp | — | GlobalCycleCount : UDInt (OB1 cycle counter for random seed + timeout) |

---

## UDT List

| UDT | Size | Used by |
|-----|------|---------|
| UDT_PT_Cmd | 64 B | All PLCs (coupler Area 1 / Area 3) |
| UDT_PT_Cmd_Payload | 253 B | All PLCs (coupler Area 2 / Area 4) |
| UDT_PT_TableRow | — | FAA1 only (batch_state: 0=EMPTY, 1=ACTIVE, 2=DISABLED; DTL timestamps) |
| UDT_PT_Table | — | FAA1 only (wrapper: Array[1..14] of TableRow) |
| UDT_PT_Config | — | FAA1 only (Array[1..12], one per roof type) |
| UDT_PT_PendingRequest | — | FAA1 only (DTL created_ts) |
