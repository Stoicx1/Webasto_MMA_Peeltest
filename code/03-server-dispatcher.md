# FAA1 Server Dispatcher — FB_PT_Server

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

FAA1 polls both coupler channels each cycle and processes one command at a time.

## Coupler Areas (8 total: 2 couplers x 4 areas)

| Area | Direction | UDT | Content |
|------|-----------|-----|---------|
| ioReqCmd_FA020 | FA020→FAA1 | UDT_PT_Cmd | Request cmd from FA020 |
| ioReqStr_FA020 | FA020→FAA1 | UDT_PT_Cmd_Payload | Request strings from FA020 |
| ioRespCmd_FA020 | FAA1→FA020 | UDT_PT_Cmd | Response cmd to FA020 |
| ioRespStr_FA020 | FAA1→FA020 | UDT_PT_Cmd_Payload | Response strings to FA020 |
| ioReqCmd_FA130 | FA130→FAA1 | UDT_PT_Cmd | Request cmd from FA130 |
| ioReqStr_FA130 | FA130→FAA1 | UDT_PT_Cmd_Payload | Request strings from FA130 |
| ioRespCmd_FA130 | FAA1→FA130 | UDT_PT_Cmd | Response cmd to FA130 |
| ioRespStr_FA130 | FAA1→FA130 | UDT_PT_Cmd_Payload | Response strings to FA130 |

## Table Access — Named DB Members

Type tables live in **DB_PT_Table [DB153]** as named members (not an array). S7 SCL cannot dynamically index named members, so the dispatcher uses a CASE statement to route each command to the correct DB member.

| Index | DB Access | Status |
|-------|-----------|--------|
| 1 | `"DB_PT_Table"."BR244_X174-AL".rows` | Active |
| 2 | `"DB_PT_Table"."BR244_X244-AL".rows` | Active |
| 3 | `"DB_PT_Table"."BR244_H244-AL".rows` | Active |
| 4 | `"DB_PT_Table"."BR244_W244-AL".rows` | Active |

Adding a new type = add one CASE branch + one typeConfig entry.

## Dispatcher Flow

```
                    +------------------+
                    |  OB1 Main Cycle  |
                    +--------+---------+
                             |
                +------------+------------+
                v                         v
        +---------------+         +---------------+
        | Poll Coupler  |         | Poll Coupler  |
        |   FA020       |         |   FA130       |
        +-------+-------+         +-------+-------+
                |                         |
                v                         v
        toggle changed?           toggle changed?
                | yes                     | yes
                v                         v
        +---------------+         +---------------+
        | Resolve type  |         | Resolve type  |
        | (typeConfig)  |         | (typeConfig)  |
        +-------+-------+         +-------+-------+
                |                         |
                v                         v
        +---------------+         +---------------+
        | CASE tableIdx |         | CASE tableIdx |
        | → DB member   |         | → DB member   |
        | → DispatchCmd |         | → DispatchCmd |
        +-------+-------+         +-------+-------+
                |                         |
                v                         v
        Write resp strings        Write resp strings
        Write resp cmd fields     Write resp cmd fields
        Set resp.toggle LAST      Set resp.toggle LAST
```

---

## FC_DispatchCmd — Command Router

Routes a single command to the appropriate handler. Called by the dispatcher after resolving the type table via CASE. Handles all commands that need a type-specific table (cmd_id 1-4, 6-9).

```
FUNCTION "FC_DispatchCmd" : Void
VAR_IN_OUT
    reqCmd     : "UDT_PT_Cmd";
    reqStr     : "UDT_PT_Cmd_Payload";
    respCmd    : "UDT_PT_Cmd";
    respStr    : "UDT_PT_Cmd_Payload";
    table      : Array[1..14] of "UDT_PT_TableRow";
    pendingReq : "UDT_PT_PendingRequest";
    nextPtId   : UDInt;
END_VAR
VAR_INPUT
    batch_FA020 : String;
    batch_FA130 : String;
    typeConfig  : "UDT_PT_Config";
END_VAR

CASE #reqCmd.cmd_id OF
    1:  // CMD_CREATE_PTC
        "FC_Handle_CreatePtc"(reqCmd := #reqCmd,
                             reqStr := #reqStr,
                             respCmd := #respCmd,
                             respStr := #respStr,
                             table := #table,
                             pendingReq := #pendingReq,
                             batch_FA020 := #batch_FA020,
                             batch_FA130 := #batch_FA130,
                             nextPtId := #nextPtId);
        IF #respCmd.status = 0 THEN
            #nextPtId := #nextPtId + 1;
        END_IF;
    2:  // CMD_CREATE_PTS
        "FC_Handle_CreatePts"(reqCmd := #reqCmd,
                             reqStr := #reqStr,
                             respCmd := #respCmd,
                             respStr := #respStr,
                             table := #table,
                             pendingReq := #pendingReq,
                             batch_FA020 := #batch_FA020,
                             batch_FA130 := #batch_FA130,
                             nextPtId := #nextPtId,
                             typeConfig := #typeConfig);
        IF #respCmd.status = 0 THEN
            #nextPtId := #nextPtId + 1;
        END_IF;
    3:  // CMD_DELETE
        "FC_Handle_Delete"(reqCmd := #reqCmd,
                           reqStr := #reqStr,
                           respCmd := #respCmd,
                           table := #table);
    4:  // CMD_GET_DETAIL
        "FC_Handle_GetDetail"(reqCmd := #reqCmd,
                              reqStr := #reqStr,
                              respCmd := #respCmd,
                              respStr := #respStr,
                              table := #table,
                              typeConfig := #typeConfig);
    6:  // CMD_QUERY_BY_BATCH
        "FC_Handle_QueryByBatch"(reqCmd := #reqCmd,
                                 reqStr := #reqStr,
                                 respCmd := #respCmd,
                                 respStr := #respStr,
                                 table := #table);
    7:  // CMD_UPDATE_SECTIONS
        "FC_Handle_UpdateSections"(reqCmd := #reqCmd,
                                   reqStr := #reqStr,
                                   respCmd := #respCmd,
                                   respStr := #respStr,
                                   table := #table,
                                   typeConfig := #typeConfig);
    8:  // CMD_GET_DETAIL_SECTIONS
        "FC_Handle_GetDetailSections"(reqCmd := #reqCmd,
                                      reqStr := #reqStr,
                                      respCmd := #respCmd,
                                      respStr := #respStr,
                                      table := #table);
    9:  // CMD_REQUEST_NEW_PT
        "FC_Handle_RequestNewPt"(reqCmd := #reqCmd,
                                 reqStr := #reqStr,
                                 respCmd := #respCmd,
                                 respStr := #respStr,
                                 table := #table,
                                 batch_FA020 := #batch_FA020,
                                 pendingReq := #pendingReq);
    ELSE
        #respCmd.status := 2;
        #respCmd.error_code := 1;  // ERR_UNKNOWN_CMD
        #respStr.sMessage := 'UNKNOWN_CMD';
END_CASE;
```

---

## SCL Pseudocode — FB_PT_Server

```
FUNCTION_BLOCK "FB_PT_Server"
VAR_IN_OUT
    // FA020 coupler (4 areas)
    ioReqCmd_FA020   : "UDT_PT_Cmd";
    ioReqStr_FA020   : "UDT_PT_Cmd_Payload";
    ioRespCmd_FA020  : "UDT_PT_Cmd";
    ioRespStr_FA020  : "UDT_PT_Cmd_Payload";
    // FA130 coupler (4 areas)
    ioReqCmd_FA130   : "UDT_PT_Cmd";
    ioReqStr_FA130   : "UDT_PT_Cmd_Payload";
    ioRespCmd_FA130  : "UDT_PT_Cmd";
    ioRespStr_FA130  : "UDT_PT_Cmd_Payload";
END_VAR
VAR
    lastToggle_FA020 : Bool;
    lastToggle_FA130 : Bool;
    lastReqId_FA020  : UDInt;   // Last processed req_id from FA020 (dedup)
    lastReqId_FA130  : UDInt;   // Last processed req_id from FA130 (dedup)
    // NO ptTables array — tables live in DB_PT_Table [DB153] as named members
    nextPtId   : UDInt := 1;
    // Sync state
    batch_FA020     : String[100];
    batch_FA130     : String[100];
    type_FA020      : String[18];
    type_FA130      : String[18];
    ptRequestActive : Bool;
    // Pending requests
    pendingReq      : "UDT_PT_PendingRequest";
    // Config (per-type settings, indexed by FC_ResolveTypeIndex result)
    typeConfig : Array[1..12] of "UDT_PT_Config";
END_VAR
VAR_TEMP
    tableIdx : Int;   // Resolved type index (1..4 currently) or 0 if invalid
END_VAR

// =====================================================================
// --- Poll FA020 coupler ---
// =====================================================================
IF #ioReqCmd_FA020.toggle <> #lastToggle_FA020 THEN
    #lastToggle_FA020 := #ioReqCmd_FA020.toggle;

    // Dedup: if same req_id as last processed, skip processing and re-ACK.
    // Response area still has previous result (not cleared), so client gets correct data.
    IF #ioReqCmd_FA020.req_id = #lastReqId_FA020 THEN
        GOTO FA020_ACK;
    END_IF;
    #lastReqId_FA020 := #ioReqCmd_FA020.req_id;

    // Clear response fields to prevent stale data from previous commands
    #ioRespCmd_FA020.status := 0;
    #ioRespCmd_FA020.error_code := 0;
    #ioRespCmd_FA020.pt_id := 0;
    #ioRespCmd_FA020.pt_variant := 0;
    #ioRespCmd_FA020.nPayload1 := 0;
    #ioRespCmd_FA020.nPayload2 := 0;
    #ioRespCmd_FA020.nPayload3 := 0;
    #ioRespCmd_FA020.pt_type := '';
    #ioRespStr_FA020.sPayload1 := '';
    #ioRespStr_FA020.sPayload2 := '';
    #ioRespStr_FA020.sMessage := '';

    // Handle commands that don't need a type table
    IF #ioReqCmd_FA020.cmd_id = 10 THEN  // CMD_SYNC_BATCH
        "FC_Handle_SyncBatch_FA020"(reqCmd := #ioReqCmd_FA020,
                                    reqStr := #ioReqStr_FA020,
                                    respCmd := #ioRespCmd_FA020,
                                    respStr := #ioRespStr_FA020,
                                    batch_FA020 := #batch_FA020,
                                    batch_FA130 := #batch_FA130,
                                    type_FA020 := #type_FA020,
                                    ptRequestActive := #ptRequestActive,
                                    pendingReq := #pendingReq);
        GOTO FA020_ACK;
    END_IF;
    IF #ioReqCmd_FA020.cmd_id = 20 THEN  // CMD_HEARTBEAT
        #ioRespCmd_FA020.status := 0;
        GOTO FA020_ACK;
    END_IF;

    // CMD_LOOKUP_BY_LABEL (5) — searches all tables sequentially
    IF #ioReqCmd_FA020.cmd_id = 5 THEN
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_X174-AL".rows) THEN
            GOTO FA020_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_X244-AL".rows) THEN
            GOTO FA020_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_H244-AL".rows) THEN
            GOTO FA020_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_W244-AL".rows) THEN
            GOTO FA020_ACK;
        END_IF;
        // Not found in any table
        #ioRespCmd_FA020.status := 2;
        #ioRespCmd_FA020.error_code := 10;  // LABEL_NOT_FOUND
        #ioRespStr_FA020.sMessage := 'LABEL_NOT_FOUND';
        GOTO FA020_ACK;
    END_IF;

    // All other commands (1-4, 6-9) need type resolution
    #tableIdx := "FC_ResolveTypeIndex"(pt_type := #ioReqCmd_FA020.pt_type,
                                       typeConfig := #typeConfig);
    IF #tableIdx = 0 THEN
        #ioRespCmd_FA020.status := 2;
        #ioRespCmd_FA020.error_code := 12;  // ERR_INVALID_TYPE
        #ioRespStr_FA020.sMessage := 'INVALID_TYPE';
        GOTO FA020_ACK;
    END_IF;

    // Route to correct DB table member via CASE, then dispatch command
    CASE #tableIdx OF
        1:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_X174-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[1]);
        2:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_X244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[2]);
        3:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_H244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[3]);
        4:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA020, reqStr := #ioReqStr_FA020,
                respCmd := #ioRespCmd_FA020, respStr := #ioRespStr_FA020,
                table := "DB_PT_Table"."BR244_W244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[4]);
        ELSE
            // Type index valid but no CASE branch — configuration error
            #ioRespCmd_FA020.status := 2;
            #ioRespCmd_FA020.error_code := 12;  // ERR_INVALID_TYPE
            #ioRespStr_FA020.sMessage := 'INVALID_TYPE';
    END_CASE;

    FA020_ACK:
    // Set ACK — write response cmd fields, toggle LAST
    #ioRespCmd_FA020.req_id := #ioReqCmd_FA020.req_id;
    #ioRespCmd_FA020.cmd_id := #ioReqCmd_FA020.cmd_id;
    #ioRespCmd_FA020.toggle := #ioReqCmd_FA020.toggle;  // ACK toggle LAST
END_IF;

// =====================================================================
// --- Poll FA130 coupler (same pattern) ---
// =====================================================================
IF #ioReqCmd_FA130.toggle <> #lastToggle_FA130 THEN
    #lastToggle_FA130 := #ioReqCmd_FA130.toggle;

    // Dedup: if same req_id as last processed, skip processing and re-ACK.
    // Response area still has previous result (not cleared), so client gets correct data.
    IF #ioReqCmd_FA130.req_id = #lastReqId_FA130 THEN
        GOTO FA130_ACK;
    END_IF;
    #lastReqId_FA130 := #ioReqCmd_FA130.req_id;

    // Clear response fields to prevent stale data from previous commands
    #ioRespCmd_FA130.status := 0;
    #ioRespCmd_FA130.error_code := 0;
    #ioRespCmd_FA130.pt_id := 0;
    #ioRespCmd_FA130.pt_variant := 0;
    #ioRespCmd_FA130.nPayload1 := 0;
    #ioRespCmd_FA130.nPayload2 := 0;
    #ioRespCmd_FA130.nPayload3 := 0;
    #ioRespCmd_FA130.pt_type := '';
    #ioRespStr_FA130.sPayload1 := '';
    #ioRespStr_FA130.sPayload2 := '';
    #ioRespStr_FA130.sMessage := '';

    // Handle commands that don't need a type table
    IF #ioReqCmd_FA130.cmd_id = 10 THEN  // CMD_SYNC_BATCH
        "FC_Handle_SyncBatch_FA130"(reqCmd := #ioReqCmd_FA130,
                                    reqStr := #ioReqStr_FA130,
                                    respCmd := #ioRespCmd_FA130,
                                    respStr := #ioRespStr_FA130,
                                    batch_FA130 := #batch_FA130,
                                    batch_FA020 := #batch_FA020,
                                    type_FA130 := #type_FA130,
                                    ptRequestActive := #ptRequestActive);
        GOTO FA130_ACK;
    END_IF;
    IF #ioReqCmd_FA130.cmd_id = 20 THEN  // CMD_HEARTBEAT
        #ioRespCmd_FA130.status := 0;
        GOTO FA130_ACK;
    END_IF;

    // CMD_LOOKUP_BY_LABEL (5) — searches all tables sequentially
    IF #ioReqCmd_FA130.cmd_id = 5 THEN
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_X174-AL".rows) THEN
            GOTO FA130_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_X244-AL".rows) THEN
            GOTO FA130_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_H244-AL".rows) THEN
            GOTO FA130_ACK;
        END_IF;
        IF "FC_Handle_LookupByLabel"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_W244-AL".rows) THEN
            GOTO FA130_ACK;
        END_IF;
        // Not found in any table
        #ioRespCmd_FA130.status := 2;
        #ioRespCmd_FA130.error_code := 10;  // LABEL_NOT_FOUND
        #ioRespStr_FA130.sMessage := 'LABEL_NOT_FOUND';
        GOTO FA130_ACK;
    END_IF;

    // All other commands need type resolution
    #tableIdx := "FC_ResolveTypeIndex"(pt_type := #ioReqCmd_FA130.pt_type,
                                       typeConfig := #typeConfig);
    IF #tableIdx = 0 THEN
        #ioRespCmd_FA130.status := 2;
        #ioRespCmd_FA130.error_code := 12;  // ERR_INVALID_TYPE
        #ioRespStr_FA130.sMessage := 'INVALID_TYPE';
        GOTO FA130_ACK;
    END_IF;

    // Route to correct DB table member via CASE, then dispatch command
    CASE #tableIdx OF
        1:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_X174-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[1]);
        2:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_X244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[2]);
        3:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_H244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[3]);
        4:
            "FC_DispatchCmd"(reqCmd := #ioReqCmd_FA130, reqStr := #ioReqStr_FA130,
                respCmd := #ioRespCmd_FA130, respStr := #ioRespStr_FA130,
                table := "DB_PT_Table"."BR244_W244-AL".rows,
                pendingReq := #pendingReq, nextPtId := #nextPtId,
                batch_FA020 := #batch_FA020, batch_FA130 := #batch_FA130,
                typeConfig := #typeConfig[4]);
        ELSE
            // Type index valid but no CASE branch — configuration error
            #ioRespCmd_FA130.status := 2;
            #ioRespCmd_FA130.error_code := 12;  // ERR_INVALID_TYPE
            #ioRespStr_FA130.sMessage := 'INVALID_TYPE';
    END_CASE;

    FA130_ACK:
    #ioRespCmd_FA130.req_id := #ioReqCmd_FA130.req_id;
    #ioRespCmd_FA130.cmd_id := #ioReqCmd_FA130.cmd_id;
    #ioRespCmd_FA130.toggle := #ioReqCmd_FA130.toggle;  // ACK toggle LAST
END_IF;
```

---

## OB100 Startup — Toggle Synchronization

After a power cycle, `lastToggle_FA020` and `lastToggle_FA130` reset to FALSE (non-retentive FB VAR). If a client's toggle was TRUE before the power cycle, the server would see a "change" on first scan and process the stale coupler buffer.

**Fix:** In OB100, read the current toggle values from the coupler and initialize lastToggle to match, so no false trigger occurs.

```
// OB100 — Startup block (runs once before OB1)
// Initialize toggle state to match current coupler values
// This prevents processing stale coupler data after power cycle
"DB_PT_Server".lastToggle_FA020 := <ioReqCmd_FA020>.toggle;
"DB_PT_Server".lastToggle_FA130 := <ioReqCmd_FA130>.toggle;

// Also recompute nextPtId from tables (safety net — see 01-udt-definitions.md Retention)
```

---

## Adding New Types

To add a new roof type (e.g., BR244_X174-Basic-F):

1. **DB_PT_Table [DB153]:** Add named member `BR244_X174-Basic-F : "UDT_PT_Table"`
2. **typeConfig:** Set `typeConfig[5].type_name := 'BR244_X174-Basic-F'` with max_sections, expiry, excluded sectors
3. **FC_ResolveTypeIndex:** Will match automatically (linear search through typeConfig)
4. **Dispatcher CASE blocks:** Add branch `5:` with `"DB_PT_Table"."BR244_X174-Basic-F".rows` (3 places: FA020, FA130, LookupByLabel x2)
