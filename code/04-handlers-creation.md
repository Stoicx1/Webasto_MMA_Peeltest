# Command Handlers — Creation (PTc & PTs)

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## FC_Handle_CreatePtc (cmd_id = 1)

Create new PTc entry. Validates batch match, checks duplicates, evicts oldest batch if 7 already exist (8th batch rule), auto-clears pending request. Table is already type-specific (dispatcher resolved type index).

```
FUNCTION "FC_Handle_CreatePtc" : Void
VAR_IN_OUT
    reqCmd     : "UDT_PT_Cmd";
    reqStr     : "UDT_PT_Cmd_Payload";
    respCmd    : "UDT_PT_Cmd";
    respStr    : "UDT_PT_Cmd_Payload";
    table      : Array[1..14] of "UDT_PT_TableRow";
    pendingReq : "UDT_PT_PendingRequest";
END_VAR
VAR_INPUT
    batch_FA020     : String;
    batch_FA130     : String;
    nextPtId        : UDInt;
END_VAR
VAR_TEMP
    i : Int;
    batchCount : Int;
    oldestIdx : Int;
    oldestTs : DTL;
    emptyIdx : Int;
    nowTs : DTL;
    retval : Int;
END_VAR

// Read system time once
#retval := RD_SYS_T(#nowTs);

// Step 1: Validate batch match
IF #batch_FA020 <> #batch_FA130 THEN
    #respCmd.status := 2;      // ERR
    #respCmd.error_code := 9;  // BATCH_MISMATCH
    #respStr.sMessage := 'BATCH_MISMATCH';
    RETURN;
END_IF;

// Step 2: Check no duplicate PTc for this batch (table is already type-specific)
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = 1  // PTc
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        #respCmd.status := 2;
        #respCmd.error_code := 5;  // PTC_ALREADY_EXISTS
        #respCmd.pt_id := #table[#i].pt_id;
        #respStr.sMessage := 'PTC_ALREADY_EXISTS';
        RETURN;
    END_IF;
END_FOR;

// Step 3: Count distinct batches, find oldest
#batchCount := 0;  // distinct batch counter
#oldestTs := DTL#2099-12-31-23:59:59.0;
#oldestIdx := 0;
#emptyIdx := 0;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0 THEN
        // Count as new batch only if PTc (each batch has exactly one PTc)
        IF #table[#i].pt_variant = 1 THEN
            #batchCount := #batchCount + 1;
        END_IF;
        IF #table[#i].batch_last_used_ts < #oldestTs THEN
            #oldestTs := #table[#i].batch_last_used_ts;
            #oldestIdx := #i;
        END_IF;
    ELSIF #table[#i].batch_state = 0 AND #emptyIdx = 0 THEN
        #emptyIdx := #i;
    END_IF;
END_FOR;

// Step 4: Evict oldest batch if already 7 batches present (8th batch rule)
IF #batchCount >= 7 THEN
    // Find and clear all rows with oldest batch (both PTc + PTs)
    FOR #i := 1 TO 14 DO
        IF #table[#i].batch_state <> 0
           AND #table[#i].batch_string = #table[#oldestIdx].batch_string THEN
            #table[#i].batch_state := 0;  // EMPTY
            #respCmd.nPayload1 := #table[#i].pt_id;  // report evicted
        END_IF;
    END_FOR;
    // Find new empty slot
    #emptyIdx := 0;
    FOR #i := 1 TO 14 DO
        IF #table[#i].batch_state = 0 THEN
            #emptyIdx := #i;
            EXIT;
        END_IF;
    END_FOR;
END_IF;

// Step 5: Insert new PTc row
IF #emptyIdx = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 99;  // TABLE_FULL (should not happen)
    #respStr.sMessage := 'TABLE_FULL';
    RETURN;
END_IF;

#table[#emptyIdx].batch_state := 1;  // ACTIVE (recalc will adjust)
#table[#emptyIdx].pt_id := #nextPtId;
#table[#emptyIdx].pt_type := #reqCmd.pt_type;
#table[#emptyIdx].pt_variant := 1;  // PTc
#table[#emptyIdx].batch_string := #reqStr.sPayload1;
#table[#emptyIdx].birthlabel_string := #reqStr.sPayload2;
#table[#emptyIdx].first_used_ts := #nowTs;
#table[#emptyIdx].batch_last_used_ts := #nowTs;
#table[#emptyIdx].usage_count := 1;
#table[#emptyIdx].start_sector := 0;     // N/A for PTc
#table[#emptyIdx].max_sections := 0;     // N/A for PTc
#table[#emptyIdx].current_section := 0;  // N/A for PTc

// Step 6: Auto-clear pending request if this fulfills it
IF #pendingReq.active
   AND #pendingReq.pt_variant = 1
   AND #pendingReq.pt_type = #reqCmd.pt_type
   AND #pendingReq.batch_string = #reqStr.sPayload1 THEN
    #pendingReq.active := FALSE;
END_IF;

// Step 7: Recalculate batch states (3 newest ACTIVE, rest DISABLED)
"FC_RecalcBatchStates"(table := #table);

// Response
#respCmd.pt_id := #nextPtId;
#respCmd.status := 0;  // OK
#respCmd.error_code := 0;
// Caller must increment nextPtId after successful return
```

---

## FC_Handle_CreatePts (cmd_id = 2)

Create new PTs entry. Requires PTc to already exist. Generates random start sector, auto-clears pending request. Table and typeConfig are already type-specific (dispatcher resolved type index).

```
FUNCTION "FC_Handle_CreatePts" : Void
VAR_IN_OUT
    reqCmd     : "UDT_PT_Cmd";
    reqStr     : "UDT_PT_Cmd_Payload";
    respCmd    : "UDT_PT_Cmd";
    respStr    : "UDT_PT_Cmd_Payload";
    table      : Array[1..14] of "UDT_PT_TableRow";
    pendingReq : "UDT_PT_PendingRequest";
END_VAR
VAR_INPUT
    batch_FA020 : String;
    batch_FA130 : String;
    nextPtId    : UDInt;
    typeConfig  : "UDT_PT_Config";   // Single config (dispatcher already resolved)
END_VAR
VAR_TEMP
    i : Int;
    emptyIdx : Int;
    ptcFound : Bool;
    startSector : UInt;
    maxSect : UInt;
    nowTs : DTL;
    retval : Int;
END_VAR

// Read system time once
#retval := RD_SYS_T(#nowTs);

// Step 1: Validate batch match
IF #batch_FA020 <> #batch_FA130 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 9;  // BATCH_MISMATCH
    #respStr.sMessage := 'BATCH_MISMATCH';
    RETURN;
END_IF;

// Step 2: PTc must exist for this batch (table is already type-specific)
#ptcFound := FALSE;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = 1  // PTc
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        #ptcFound := TRUE;
        EXIT;
    END_IF;
END_FOR;
IF NOT #ptcFound THEN
    #respCmd.status := 2;
    #respCmd.error_code := 4;  // PTC_NOT_EXISTS
    #respStr.sMessage := 'PTC_NOT_EXISTS';
    RETURN;
END_IF;

// Step 3: Check no duplicate PTs for this batch
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = 2  // PTs
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        #respCmd.status := 2;
        #respCmd.error_code := 6;  // PTS_ALREADY_EXISTS
        #respCmd.pt_id := #table[#i].pt_id;
        #respStr.sMessage := 'PTS_ALREADY_EXISTS';
        RETURN;
    END_IF;
END_FOR;

// Step 4: Get max_sections from config (dispatcher already resolved type)
#maxSect := #typeConfig.max_sections;

// Step 5: Generate random start sector (excluding configured sectors)
#startSector := "FC_RandomSector"(
    maxSections := #maxSect,
    excludedSectors := #typeConfig.excluded_sectors,
    excludedCount := #typeConfig.excluded_count);

// Step 6: Find empty slot
#emptyIdx := 0;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state = 0 THEN
        #emptyIdx := #i;
        EXIT;
    END_IF;
END_FOR;
IF #emptyIdx = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 99;  // TABLE_FULL
    #respStr.sMessage := 'TABLE_FULL';
    RETURN;
END_IF;

// Step 7: Insert PTs row
#table[#emptyIdx].batch_state := 1;  // ACTIVE (recalc will adjust)
#table[#emptyIdx].pt_id := #nextPtId;
#table[#emptyIdx].pt_type := #reqCmd.pt_type;
#table[#emptyIdx].pt_variant := 2;  // PTs
#table[#emptyIdx].batch_string := #reqStr.sPayload1;
#table[#emptyIdx].birthlabel_string := #reqStr.sPayload2;
#table[#emptyIdx].first_used_ts := DTL#1970-01-01-00:00:00;  // Set on first CMD_UPDATE_SECTIONS
#table[#emptyIdx].batch_last_used_ts := #nowTs;
#table[#emptyIdx].usage_count := 0;              // No passes yet
#table[#emptyIdx].start_sector := #startSector;
#table[#emptyIdx].max_sections := #maxSect;
#table[#emptyIdx].current_section := 0;          // Not yet calculated

// Step 8: Auto-clear pending request if this fulfills it
IF #pendingReq.active
   AND #pendingReq.pt_variant = 2
   AND #pendingReq.pt_type = #reqCmd.pt_type
   AND #pendingReq.batch_string = #reqStr.sPayload1 THEN
    #pendingReq.active := FALSE;
END_IF;

// Step 9: Recalculate batch states (3 newest ACTIVE, rest DISABLED)
"FC_RecalcBatchStates"(table := #table);

// Response
#respCmd.pt_id := #nextPtId;
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := UINT_TO_UDINT(#startSector);  // Random start sector
#respCmd.nPayload2 := UINT_TO_UDINT(#maxSect);      // Max sections for type
```
