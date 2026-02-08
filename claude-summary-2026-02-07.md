# MMA Peel Test — Project Summary

**Date:** 2026-02-07 17:00
**Status:** SCL code design complete — TIA Portal implementation in progress

---

## What This Project Is

PLC software design for extending the MMA production line at Webasto with peel testing functionality. Peel tests (destructive adhesion quality tests) run on dedicated roof assemblies that cycle through the finish line alongside production roofs.

**Source specification:** Peel_Tests_MMA - Prozess 2.3 - 2025-12-05.pptx (Ansgar Gerken)

---

## Current State

### TIA Portal — Blocks Created

All blocks exist in TIA Portal under `Global_PT_Management` and `Utility functions`:

| Block | TIA ID | Status |
|-------|--------|--------|
| FC_Handle_CreatePTc | FC9 | Created |
| FC_Handle_CreatePts | FC27 | Created |
| FC_Handle_Delete | FC43 | Created |
| FC_Handle_GetDetail | FC37 | Created |
| FC_Handle_GetDetailSections | FC42 | Created |
| FC_Handle_LookupByLabel | FC38 | Created |
| FC_Handle_QueryByBatch | FC41 | Created |
| FC_Handle_RequestNewPt | FC47 | Created |
| FC_Handle_SyncBatch_FA020 | FC31 | Created |
| FC_Handle_SyncBatch_FA130 | FC32 | Created |
| FC_Handle_UpdateSections | FC44 | Created |
| FB_PT_Client | FB119 | Created |
| FB_PT_Server | FB120 | Created |
| DB_PT_Table | DB153 | Created |
| FC_AgeDays | FC29 | Created |
| FC_DispatchCmd | FC36 | Created |
| FC_RecalcBatchStates | FC30 | Created |
| FC_ResolveTypeIndex | FC28 | Created |
| FC_RandomSector | — | Design complete, not yet in TIA |

Additional: `DB_PT_Temp` — global DB for `GlobalCycleCount : UDInt` (OB1 cycle counter, used as random seed and timeout base).

### Not Yet Done
- HMI screen design for FA130 (table display, disposal prompts, request buttons)
- MES process value integration (FA130/FA131 write logic)
- Testing and commissioning

---

## Architecture

```
  FA020 PLC                    FAA1 PLC                    FA130 PLC
  (Creation)                   (Central Server)            (Finish Line)
      |                             |                           |
      |--- PN/PN Coupler 1 --------|                           |
      |    (4 areas, 634 B/cycle)   |                           |
      |                             |--- PN/PN Coupler 2 ------|
      |                             |    (4 areas, 634 B/cycle) |
      |                             |                           |
  FB_PT_Client              FB_PT_Server               FB_PT_Client
  CMD_CREATE_PTC/PTS        DB_PT_Table [DB153]        CMD_UPDATE_SECTIONS
  CMD_SYNC_BATCH            4 named type tables        CMD_LOOKUP_BY_LABEL
  CMD_QUERY_BY_BATCH        FC_DispatchCmd             CMD_REQUEST_NEW_PT
                            CASE routing               CMD_SYNC_BATCH
```

### Coupler Areas (per coupler, 4 areas)

| Area | Direction | UDT | Size |
|------|-----------|-----|------|
| 1 | Client→FAA1 | UDT_PT_Cmd | 64 B |
| 2 | Client→FAA1 | UDT_PT_Cmd_Payload | 253 B |
| 3 | FAA1→Client | UDT_PT_Cmd | 64 B |
| 4 | FAA1→Client | UDT_PT_Cmd_Payload | 253 B |

Total per coupler: 634 B/cycle. Both couplers: 1268 B/cycle.

---

## Type Tables — DB_PT_Table [DB153]

Named DB members (not array — S7 SCL cannot dynamically index named members). Dispatcher uses CASE routing.

**Current (4 active):**

| Index | DB Member | Status |
|-------|-----------|--------|
| 1 | `"DB_PT_Table"."BR244_X174-AL".rows` | Active |
| 2 | `"DB_PT_Table"."BR244_X244-AL".rows` | Active |
| 3 | `"DB_PT_Table"."BR244_H244-AL".rows` | Active |
| 4 | `"DB_PT_Table"."BR244_W244-AL".rows` | Active |

**Planned (8 more — add CASE branch + typeConfig entry each):**

| Index | DB Member |
|-------|-----------|
| 5 | BR244_X174-Basic-F |
| 6 | BR244_X174-Basic-W |
| 7 | BR244_X244-Basic-F |
| 8 | BR244_X244-Basic-W |
| 9 | BR244_H244-Basic-F |
| 10 | BR244_H244-Basic-W |
| 11 | BR244_W244-Basic-F |
| 12 | BR244_W244-Basic-W |

Each table: `Array[1..14] of "UDT_PT_TableRow"` (7 batches x 2 variants: PTc + PTs).

---

## Data Model

### Batch State

| Value | Name | Meaning |
|-------|------|---------|
| 0 | EMPTY | Slot free (no data or deleted) |
| 1 | ACTIVE | Among 3 newest batches — usable at FA130 |
| 2 | DISABLED | Kept for traceability — CMD_UPDATE_SECTIONS rejected |

`FC_RecalcBatchStates` runs after every mutation: sorts batches by `batch_last_used_ts`, top 3 = ACTIVE, rest = DISABLED.

### Batch Eviction
- Up to **7 batches** per type table
- **8th batch** via CMD_CREATE_PTC: oldest batch evicted (both PTc + PTs cleared)

### Primary Key
- Composite: `pt_type` + `pt_variant` + `batch_string`
- `pt_id` kept internally for logging only

---

## UDTs

| UDT | Size | Used by |
|-----|------|---------|
| UDT_PT_Cmd | 64 B | All PLCs (coupler Area 1/3) |
| UDT_PT_Cmd_Payload | 253 B | All PLCs (coupler Area 2/4) |
| UDT_PT_TableRow | — | FAA1 (batch_state, DTL timestamps) |
| UDT_PT_Table | — | FAA1 (wrapper: Array[1..14] of TableRow) |
| UDT_PT_Config | — | FAA1 (Array[1..12], per-type settings) |
| UDT_PT_PendingRequest | — | FAA1 (glass-breakage replacement request) |

### Key UDT Fields

**UDT_PT_Cmd (64 B):** toggle, client_id, req_id, cmd_id, pt_variant, pt_id, status, error_code, flags, nPayload1-3, pt_type : String[18], _reserve[14]

**UDT_PT_Cmd_Payload (253 B):** sPayload1 : String[106], sPayload2 : String[106], sMessage : String[34], _reserve

**UDT_PT_TableRow:** batch_state : USInt, pt_id, pt_type : String[18], pt_variant, batch_string : String[100], birthlabel_string : String[106], first_used_ts : DTL, batch_last_used_ts : DTL, usage_count, start_sector, max_sections, current_section

---

## Command Protocol

| cmd_id | Command | Sender | Key Fields |
|--------|---------|--------|------------|
| 1 | CMD_CREATE_PTC | FA020 | pt_type, batch (sPayload1), birthlabel (sPayload2) |
| 2 | CMD_CREATE_PTS | FA020 | pt_type, batch (sPayload1), birthlabel (sPayload2) |
| 3 | CMD_DELETE | FA020/FA130 | pt_type, pt_variant, batch (sPayload1) |
| 4 | CMD_GET_DETAIL | FA020/FA130 | pt_type, pt_variant, batch (sPayload1) |
| 5 | CMD_LOOKUP_BY_LABEL | FA020/FA130 | birthlabel (sPayload1) — searches all tables |
| 6 | CMD_QUERY_BY_BATCH | FA020/FA130 | pt_type, batch (sPayload1) |
| 7 | CMD_UPDATE_SECTIONS | FA130 | pt_type, batch (sPayload1) — ACTIVE only |
| 8 | CMD_GET_DETAIL_SECTIONS | FA130 | pt_type, batch (sPayload1) |
| 9 | CMD_REQUEST_NEW_PT | FA130 | pt_type, pt_variant, batch (sPayload1) |
| 10 | CMD_SYNC_BATCH | FA020/FA130 | batch (sPayload1), pt_request_active flag |
| 20 | CMD_HEARTBEAT | FA020/FA130 | (none) |

---

## Error Codes

| Code | Name | When |
|------|------|------|
| 0 | OK | Success |
| 1 | UNKNOWN_CMD | cmd_id not recognized |
| 2 | PT_NOT_FOUND | Record not in table |
| 3 | BATCH_NOT_FOUND | Batch not in table for type |
| 4 | PTC_NOT_EXISTS | Cannot create PTs without PTc |
| 5 | PTC_ALREADY_EXISTS | Duplicate PTc |
| 6 | PTS_ALREADY_EXISTS | Duplicate PTs |
| 7 | PT_EXPIRED | Age > 56 days |
| 8 | PT_OVERUSED | Usage >= max sections |
| 9 | BATCH_MISMATCH | FA020 batch != FA130 batch |
| 10 | LABEL_NOT_FOUND | Birth label not in any table |
| 11 | INVALID_VARIANT | pt_variant not 1 or 2 |
| 12 | INVALID_TYPE | pt_type not in typeConfig |
| 13 | PT_DISABLED | Batch not among 3 newest (DISABLED) |
| 99 | TABLE_FULL | Internal error |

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

### Data Blocks

| Block | TIA ID | Contents |
|-------|--------|----------|
| DB_PT_Table | DB153 | 4 named type tables (BR244_X174/X244/H244/W244-AL), each Array[1..14] of UDT_PT_TableRow |
| DB_PT_Temp | — | GlobalCycleCount : UDInt (OB1 cycle counter) |

---

## Design Documents (code/)

| # | File | Contents |
|---|------|----------|
| 1 | [01-udt-definitions.md](code/01-udt-definitions.md) | 6 UDTs, DB_PT_Table member layout, batch state model |
| 2 | [02-client-handshake.md](code/02-client-handshake.md) | FB_PT_Client state machine (IDLE→SEND→WAIT_ACK), timeout via DB_PT_Temp.GlobalCycleCount |
| 3 | [03-server-dispatcher.md](code/03-server-dispatcher.md) | FB_PT_Server, FC_DispatchCmd, CASE routing to named DB members, LookupByLabel per-table search |
| 4 | [04-handlers-creation.md](code/04-handlers-creation.md) | FC_Handle_CreatePtc (8th batch eviction), FC_Handle_CreatePts (random sector via FC_RandomSector) |
| 5 | [05-handlers-queries.md](code/05-handlers-queries.md) | FC_Handle_GetDetail, LookupByLabel (Bool return), QueryByBatch, GetDetailSections |
| 6 | [06-handlers-mutations.md](code/06-handlers-mutations.md) | FC_Handle_Delete, UpdateSections (PT_DISABLED check, expiry, overuse), RequestNewPt |
| 7 | [07-handlers-sync.md](code/07-handlers-sync.md) | FC_Handle_SyncBatch_FA020/FA130 (batch exchange, pt_request_active) |
| 8 | [08-mechanisms.md](code/08-mechanisms.md) | Worked examples, error recovery matrix, section wrap-around, batch eviction |
| 9 | [09-utility-functions.md](code/09-utility-functions.md) | FC_ResolveTypeIndex, FC_AgeDays, FC_RandomSector, FC_RecalcBatchStates |

---

## Other Documents

| File | Description |
|------|-------------|
| [scl-tia-portal-syntax.md](scl-tia-portal-syntax.md) | Verified SCL syntax reference (return values, RD_SYS_T, DTL, String rules, named params) |
| [claude-summary-2026-02-05.md](claude-summary-2026-02-05.md) | Original PPTX extraction (process spec) |
| [claude-summary-commands-2026-02-07.md](claude-summary-commands-2026-02-07.md) | Command reference (request/response fields, all error codes) |
| [CLAUDE.md](CLAUDE.md) | Claude Code project instructions |
| `Peel_Tests_MMA...pptx` | Original specification (3.4 MB) |

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| FAA1 as central server | Single source of truth, avoids split-brain between clients |
| PN/PN coupler 253B areas | Hardware constraint — mailbox split into cmd (64B) + strings (253B) |
| Toggle-last handshake | Atomicity guard for coupler transfer |
| Named DB members + CASE routing | S7 SCL cannot dynamically index named struct members |
| FC_DispatchCmd helper | Avoids duplicating cmd_id routing per CASE branch |
| LookupByLabel single-table Bool return | Dispatcher calls per table until found; scales when adding types |
| 7 batches kept, 3 ACTIVE | Traceability for older batches, stale PTs blocked at FA130 |
| Composite key (type+variant+batch) | Natural keys, no server-side auto-increment dependency |
| FC_RecalcBatchStates after every mutation | Guarantees batch state consistency |
| DTL timestamps (not UDInt epoch) | Native S7-1500 type, direct comparison support |
| `#retval := RD_SYS_T(#nowTs)` | Returns Int, writes DTL; read once per function into temp var |
| FC_AgeDays approximate day calc | Month=30 approximation, max ~2 day error, sufficient for 56-day expiry |
| `"DB_PT_Temp".GlobalCycleCount` | UDInt cycle counter for FC_RandomSector seed and FB_PT_Client timeout |
| Plain `String` in interfaces | VAR_INPUT/VAR_IN_OUT/VAR_OUTPUT: no length spec. STRUCT/VAR_TEMP/FB VAR: String[N] required |
| `#FunctionName := value` | Function return value assignment inside FC body (# prefix, no quotes) |
