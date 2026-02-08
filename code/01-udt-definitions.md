# SCL UDT Definitions

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## Coupler Layout

The PN/PN coupler has a **253-byte max per transfer area**. Mailbox is split into two areas per direction:

| Area | Direction | UDT | Size | Content |
|------|-----------|-----|------|---------|
| 1 | FA020→FAA1 | UDT_PT_Cmd | 64 B | Request cmd fields |
| 2 | FA020→FAA1 | UDT_PT_Cmd_Payload | 253 B | Request string payloads |
| 3 | FAA1→FA020 | UDT_PT_Cmd | 64 B | Response cmd fields |
| 4 | FAA1→FA020 | UDT_PT_Cmd_Payload | 253 B | Response string payloads |

Same layout for FA130↔FAA1 coupler. Total per coupler: 634 bytes/cycle.

---

## UDT_PT_Cmd — Area 1, both directions (64 bytes)

Symmetric structure used for both request and response. Unused fields are zeroed.

```
TYPE "UDT_PT_Cmd"
VERSION : '1.0'
    STRUCT
        toggle        : Bool;          // 0.0  REQ_TOGGLE (req) / ACK_TOGGLE (resp)
        client_id     : USInt;         // 1    req: sender ID (20/130), resp: echo or 0
        req_id        : UDInt;         // 2    both: request identifier
        cmd_id        : USInt;         // 6    both: command identifier
        pt_variant    : USInt;         // 7    both: 1=PTc, 2=PTs
        pt_id         : UDInt;         // 8    both: peel test record ID
        status        : USInt;         // 12   req: 0, resp: 0=OK/1=BUSY/2=ERR
        _reserve1     : USInt;         // 13   (padding / future use)
        error_code    : UInt;          // 14   req: 0, resp: error code
        flags         : Word;          // 16   req: request flags, resp: 0
        nPayload1     : UDInt;         // 18   both: numeric payload 1
        nPayload2     : UDInt;         // 22   both: numeric payload 2
        nPayload3     : UDInt;         // 26   both: numeric payload 3
        pt_type       : String[18];    // 30   req: type filter, resp: type echo (20 bytes)
        _reserve      : Array[1..14] of Byte;  // 50  (future expansion, 14 bytes)
    END_STRUCT;                        // TOTAL: 64 bytes
END_TYPE
```

**Byte accounting:** Bool(1) + USInt(1) + UDInt(4) + USInt(1) + USInt(1) + UDInt(4) + USInt(1) + USInt(1) + UInt(2) + Word(2) + UDInt(4) + UDInt(4) + UDInt(4) + String[18](20) + Array[14](14) = **64 bytes**

---

## UDT_PT_Cmd_Payload — Area 2, both directions (253 bytes)

Symmetric structure for string payloads. Unused fields contain empty strings / zero.

```
TYPE "UDT_PT_Cmd_Payload"
VERSION : '1.0'
    STRUCT
        sPayload1     : String[106];   // 0    birth label, batch string (108 bytes)
        sPayload2     : String[106];   // 108  birth label, batch, pt_type (108 bytes)
        sMessage      : String[34];    // 216  error feedback e.g. 'BATCH_MISMATCH' (36 bytes)
        _reserve      : Byte;          // 252  (future expansion, 1 byte)
    END_STRUCT;                        // TOTAL: 253 bytes
END_TYPE
```

**Byte accounting:** String[106](108) + String[106](108) + String[34](36) + Byte(1) = **253 bytes**

**Key changes from previous design:**
- Two separate UDTs (CmdRequest/CmdResponse) replaced by one symmetric UDT_PT_Cmd + one symmetric UDT_PT_Cmd_Payload
- sPayload3 eliminated (no command ever used it)
- sMessage added (String[34] — short error feedback like `'BATCH_MISMATCH'`, `'PT_EXPIRED'`)
- String[128] reduced to String[106] (fits both serial=106 and batch=100)
- pt_type moved into Area 1 (cmd) since it's small (18 chars = 20 bytes)
- pt_variant present in both directions (was missing from old response)
- status + error_code present in both directions (unused fields = 0, symmetric layout)

---

## UDT_PT_TableRow (FAA1 internal)

One row of a per-type peel test table. Each type table holds up to 14 rows (7 batches x 2 variants).

**Batch state model:** `batch_state` replaces the old `active : Bool` field.
- **0 = EMPTY** — Slot is free. Only set by eviction (8th batch) or creation overwrite of a DISABLED row.
- **1 = ACTIVE** — Among the 3 newest batches, usable at FA130 (CMD_UPDATE_SECTIONS allowed).
- **2 = DISABLED** — Kept for traceability (old batch, disposed, or broken). CMD_UPDATE_SECTIONS rejected (error 13 PT_DISABLED). Creation handlers may overwrite DISABLED rows of the same batch.

`FC_RecalcBatchStates` reassigns states: the 3 newest batches (by `batch_last_used_ts`) become ACTIVE, all others become DISABLED.
Called after: CMD_CREATE_PTC, CMD_CREATE_PTS, CMD_DELETE, CMD_UPDATE_SECTIONS.
**NOT** called after: CMD_REQUEST_NEW_PT (broken row must stay DISABLED until replacement CMD_CREATE triggers recalc).

```
TYPE "UDT_PT_TableRow"
VERSION : '2.0'
    STRUCT
        batch_state        : USInt;       // 0=EMPTY, 1=ACTIVE, 2=DISABLED
        pt_id              : UDInt;       // Internal ID (auto-increment, kept for logging)
        pt_type            : String[18];  // Redundant (table is per-type) but kept for integrity
        pt_variant         : USInt;       // 1=PTc, 2=PTs
        batch_string       : String[100]; // Exact batch with leading zeros
        birthlabel_string  : String[106]; // Birth label serial from MES
        first_used_ts      : DTL;         // System time at first use — 56-day expiry check
        batch_last_used_ts : DTL;         // System time at last use — oldest-batch eviction & state sort key
        usage_count        : UInt;        // PTs: 0..max, PTc: 1
        start_sector       : UInt;        // PTs random start (1..max_sections)
        max_sections       : UInt;        // From config per type
        current_section    : UInt;        // Last calculated section
    END_STRUCT;
END_TYPE
```

---

## UDT_PT_Table (FAA1 internal — wrapper)

Wrapper needed because S7 SCL does not support nested arrays in VAR_IN_OUT. Each type table holds up to 14 rows (7 batches x 2 variants: PTc + PTs).

```
TYPE "UDT_PT_Table"
VERSION : '1.0'
    STRUCT
        rows : Array[1..14] of "UDT_PT_TableRow";
    END_STRUCT;
END_TYPE
```

---

## Type Tables — DB_PT_Table [DB153]

The server stores per-type tables as named members in a Global DB. Currently 4 AL types are configured; Basic-F and Basic-W variants will be added later.

**Current (as implemented in TIA Portal):**

| # | DB Member | type | Status |
|---|-----------|------|--------|
| 1 | BR244_X174-AL | "UDT_PT_Table" | Active |
| 2 | BR244_X244-AL | "UDT_PT_Table" | Active |
| 3 | BR244_H244-AL | "UDT_PT_Table" | Active |
| 4 | BR244_W244-AL | "UDT_PT_Table" | Active |

**Planned (to be added later):**

| # | DB Member | type | Status |
|---|-----------|------|--------|
| 5 | BR244_X174-Basic-F | "UDT_PT_Table" | Planned |
| 6 | BR244_X174-Basic-W | "UDT_PT_Table" | Planned |
| 7 | BR244_X244-Basic-F | "UDT_PT_Table" | Planned |
| 8 | BR244_X244-Basic-W | "UDT_PT_Table" | Planned |
| 9 | BR244_H244-Basic-F | "UDT_PT_Table" | Planned |
| 10 | BR244_H244-Basic-W | "UDT_PT_Table" | Planned |
| 11 | BR244_W244-Basic-F | "UDT_PT_Table" | Planned |
| 12 | BR244_W244-Basic-W | "UDT_PT_Table" | Planned |

All names fit within String[18] (max 18 chars).

---

## UDT_PT_Config (FAA1 per-type configuration)

Per-type settings for section count, expiry, and excluded sectors. Used as `Array[1..12]` (one per roof type).

```
TYPE "UDT_PT_Config"
VERSION : '1.0'
    STRUCT
        type_name          : String[18];
        max_sections       : UInt;        // e.g., 26 for X244
        expiry_days        : UInt;        // Default 56
        excluded_sectors   : Array[1..5] of UInt;  // Sectors excluded from random start
        excluded_count     : USInt;       // How many excluded sectors
    END_STRUCT;
END_TYPE
```

---

## UDT_PT_PendingRequest (FAA1 internal)

Stores a glass-breakage replacement request from FA130, awaiting fulfillment by FA020.

```
TYPE "UDT_PT_PendingRequest"
VERSION : '1.0'
    STRUCT
        active         : Bool;
        pt_type        : String[18];
        pt_variant     : USInt;       // 1=PTc, 2=PTs
        batch_string   : String[100]; // Match coupler string size
        broken_pt_id   : UDInt;       // pt_id of the broken roof (for deletion)
        created_ts     : DTL;         // When request was created
    END_STRUCT;
END_TYPE
```

**Single-pendingReq constraint:** Only ONE pending request is supported at a time. FC_Handle_RequestNewPt rejects a new request (error 14, ERR_PENDING_ALREADY_ACTIVE) if a pending for a *different* type+variant is already active. Same type+variant re-request is allowed (idempotent overwrite). HMI should inform operator: "Wait for current pending to be fulfilled." Future upgrade path: `Array[1..4] of UDT_PT_PendingRequest`.

---

## Retention Strategy

Data that must survive a PLC power cycle:

| Data Block | Member(s) | Retention | Notes |
|------------|-----------|-----------|-------|
| DB_PT_Table [DB153] | All type tables | **RETAIN** | Core peel test data, must persist |
| FB_PT_Server instance DB | `nextPtId` | **RETAIN** | Must be monotonically increasing |
| FB_PT_Server instance DB | `batch_FA020`, `batch_FA130` | **RETAIN** | Re-synced quickly via CMD_SYNC_BATCH, but retaining avoids brief mismatch window |
| FB_PT_Server instance DB | `pendingReq` | **RETAIN** | In-flight glass breakage request must survive power cycle |
| DB_PT_Temp | `GlobalCycleCount` | Non-retentive | Used only for PRNG seed, OK to reset |

**OB100 Startup Logic (safety net):**

Even with RETAIN, compute `nextPtId` on startup as a safety net against instance DB retention failure:

```
// OB100 — Startup
// Scan all type tables, find max pt_id, set nextPtId := max + 1
// This ensures nextPtId is always valid even if FB instance DB retention fails
#maxPtId := 0;
// For each type table (CASE routing, same as dispatcher):
FOR #i := 1 TO 14 DO
    IF <table>[#i].batch_state <> 0
       AND <table>[#i].pt_id > #maxPtId THEN
        #maxPtId := <table>[#i].pt_id;
    END_IF;
END_FOR;
// ... repeat for all type tables ...
"DB_PT_Server".nextPtId := #maxPtId + 1;
```
