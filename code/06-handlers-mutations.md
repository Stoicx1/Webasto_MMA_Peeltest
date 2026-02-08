# Command Handlers — Mutations (Delete, UpdateSections, RequestNewPt)

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## FC_Handle_Delete (cmd_id = 3)

Disable a PT entry in FAA1 table by composite key (pt_variant + batch_string). Sets batch_state=2 (DISABLED) for traceability — only eviction (8th batch) truly frees slots. Table is already type-specific.

```
FUNCTION "FC_Handle_Delete" : Void
VAR_IN_OUT
    reqCmd  : "UDT_PT_Cmd";
    reqStr  : "UDT_PT_Cmd_Payload";
    respCmd : "UDT_PT_Cmd";
    table   : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_TEMP
    i : Int;
END_VAR

// Find and DISABLE row by pt_variant + batch_string (reqStr.sPayload1)
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = #reqCmd.pt_variant
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        #table[#i].batch_state := 2;  // DISABLED (traceability; eviction on table full cleans up)
        #respCmd.pt_id := #table[#i].pt_id;
        #respCmd.status := 0;  // OK (disabled)
        #respCmd.error_code := 0;
        // Recalculate batch states (keeps freshness ranking current)
        // Note: may set the disabled row back to ACTIVE if batch is in top 3 — accepted as cosmetic
        // (physically disposed/broken roof won't be scanned again; age/usage guards reject if it is)
        "FC_RecalcBatchStates"(table := #table);
        RETURN;
    END_IF;
END_FOR;

// Not found
#respCmd.status := 2;
#respCmd.error_code := 2;  // PT_NOT_FOUND
```

---

## FC_Handle_UpdateSections (cmd_id = 7)

Increment PTs usage counter, calculate next section with wrap-around. Validates batch state (must be ACTIVE), age, and usage limits. Looks up by composite key (pt_variant=2 + batch_string).

```
FUNCTION "FC_Handle_UpdateSections" : Void
VAR_IN_OUT
    reqCmd  : "UDT_PT_Cmd";
    reqStr  : "UDT_PT_Cmd_Payload";
    respCmd : "UDT_PT_Cmd";
    respStr : "UDT_PT_Cmd_Payload";
    table   : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_INPUT
    typeConfig : "UDT_PT_Config";   // Per-type settings (expiry_days, etc.)
END_VAR
VAR_TEMP
    i : Int;
    idx : Int;
    ageDays : UInt;
    newSection : UInt;
    nowTs : DTL;
    retval : Int;
END_VAR

// Read system time once
#retval := RD_SYS_T(#nowTs);

// Step 1: Find row by pt_variant=2 + batch_string (reqStr.sPayload1)
#idx := 0;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = 2
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        #idx := #i;
        EXIT;
    END_IF;
END_FOR;

IF #idx = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 2;  // PT_NOT_FOUND
    #respStr.sMessage := 'PT_NOT_FOUND';
    RETURN;
END_IF;

// Step 2: (removed — redundant variant check; Step 1 search already filters by pt_variant=2)

// Step 3: Check batch state — must be ACTIVE (not DISABLED)
IF #table[#idx].batch_state <> 1 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 13;  // PT_DISABLED
    #respStr.sPayload1 := #table[#idx].birthlabel_string;
    #respStr.sMessage := 'PT_DISABLED';
    RETURN;
END_IF;

// Step 4: Check expiry (configurable per type, default 56 days)
// Skip check on first pass (first_used_ts not yet set until first CMD_UPDATE_SECTIONS)
IF #table[#idx].first_used_ts.YEAR >= 2000 THEN
    #ageDays := "FC_AgeDays"(dtStart := #table[#idx].first_used_ts, dtEnd := #nowTs);
    IF #ageDays > #typeConfig.expiry_days THEN
        #respCmd.status := 2;
        #respCmd.error_code := 7;  // PT_EXPIRED
        #respStr.sPayload1 := #table[#idx].birthlabel_string;
        #respStr.sMessage := 'PT_EXPIRED';
        RETURN;
    END_IF;
END_IF;

// Step 5: Check usage limit
IF #table[#idx].usage_count >= #table[#idx].max_sections THEN
    #respCmd.status := 2;
    #respCmd.error_code := 8;  // PT_OVERUSED
    #respStr.sPayload1 := #table[#idx].birthlabel_string;
    #respStr.sMessage := 'PT_OVERUSED';
    RETURN;
END_IF;

// Step 6: Set first_used_ts on first pass (not yet set from creation)
IF #table[#idx].first_used_ts.YEAR < 2000 THEN
    #table[#idx].first_used_ts := #nowTs;
END_IF;

// Step 7: Increment and calculate
#table[#idx].usage_count := #table[#idx].usage_count + 1;
#newSection := #table[#idx].start_sector + #table[#idx].usage_count - 1;
IF #newSection > #table[#idx].max_sections THEN
    #newSection := #newSection - #table[#idx].max_sections;
END_IF;
#table[#idx].current_section := #newSection;
#table[#idx].batch_last_used_ts := #nowTs;

// Step 8: Recalculate batch states (batch_last_used_ts changed)
"FC_RecalcBatchStates"(table := #table);

// Step 9: Response
#respCmd.pt_id := #table[#idx].pt_id;
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := UINT_TO_UDINT(#newSection);             // Section to use
#respCmd.nPayload2 := UINT_TO_UDINT(#table[#idx].usage_count); // New usage count
// Bit0 of nPayload3 = last_section flag
IF #table[#idx].usage_count = #table[#idx].max_sections THEN
    #respCmd.nPayload3 := 1;  // LAST_SECTION
ELSE
    #respCmd.nPayload3 := 0;
END_IF;
#respStr.sPayload1 := #table[#idx].birthlabel_string;
#respStr.sPayload2 := #table[#idx].batch_string;
```

---

## FC_Handle_RequestNewPt (cmd_id = 9)

FA130 requests a new PT after glass breakage. FAA1 disables broken record (batch_state=2) and stores as pending request (batch match) or disables only (batch mismatch). Table is already type-specific.

**Key design decisions:**
- `broken_pt_id` (nPayload1) is **mandatory** — reject with error 2 (PT_NOT_FOUND) if 0 or not found. Operator must scan the broken roof's label first.
- Disables (batch_state=2), NOT deletes. Preserves row for traceability; eviction handles cleanup.
- FC_RecalcBatchStates deliberately NOT called — broken row stays DISABLED until replacement CMD_CREATE triggers recalc. (If called, RecalcBatchStates could promote the disabled row back to ACTIVE if its batch is in the top 3 — "zombie ACTIVE". Skipping the call avoids this.)
- Uses `broken_pt_id` (nPayload1), NOT batch string, because the broken PT's batch may differ from FA130's current batch (e.g., operator loads an old PTs roof, glass breaks, but FA130's Hexin batch has changed).
- Only ONE pending request at a time. If a different type+variant pending is already active, the request is rejected (error 14). Same type+variant re-request is allowed (idempotent overwrite).
- Match branch: disables broken record AND stores pendingReq (using FA130's current batch for the replacement). Replacement CMD_CREATE_PTS will overwrite the disabled row.
- Mismatch branch: disables broken record only, no pendingReq (FA020 can't produce FA130's batch).

```
FUNCTION "FC_Handle_RequestNewPt" : Void
VAR_IN_OUT
    reqCmd      : "UDT_PT_Cmd";
    reqStr      : "UDT_PT_Cmd_Payload";
    respCmd     : "UDT_PT_Cmd";
    respStr     : "UDT_PT_Cmd_Payload";
    table       : Array[1..14] of "UDT_PT_TableRow";
    batch_FA020 : String;
    pendingReq  : "UDT_PT_PendingRequest";
END_VAR
VAR_TEMP
    i : Int;
    found : Bool;
    retval : Int;
END_VAR

// broken_pt_id is MANDATORY — must identify which roof broke
IF #reqCmd.nPayload1 = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 2;  // PT_NOT_FOUND
    #respStr.sMessage := 'SCAN_LABEL_FIRST';
    RETURN;
END_IF;

// Guard: reject if a DIFFERENT type+variant pending is already active
// Same type+variant is allowed (idempotent overwrite of the same pending)
IF #pendingReq.active
   AND (#pendingReq.pt_type <> #reqCmd.pt_type
        OR #pendingReq.pt_variant <> #reqCmd.pt_variant) THEN
    #respCmd.status := 2;
    #respCmd.error_code := 14;  // ERR_PENDING_ALREADY_ACTIVE
    #respStr.sMessage := 'PENDING_ACTIVE';
    RETURN;
END_IF;

// Find and DISABLE broken PT by pt_id (nPayload1) — applies to BOTH branches
// Uses pt_id (not batch string) because broken PT's batch may differ from current
#found := FALSE;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_id = #reqCmd.nPayload1 THEN
        #table[#i].batch_state := 2;  // DISABLED (not EMPTY — preserve for traceability)
        #found := TRUE;
        EXIT;
    END_IF;
END_FOR;

IF NOT #found THEN
    #respCmd.status := 2;
    #respCmd.error_code := 2;  // PT_NOT_FOUND
    #respStr.sMessage := 'PT_NOT_FOUND';
    RETURN;
END_IF;

// NOTE: FC_RecalcBatchStates deliberately NOT called here.
// The disabled row stays DISABLED until the replacement CMD_CREATE triggers recalc.

// Compare FA020's batch with FA130's current batch (reqStr.sPayload1)
IF #batch_FA020 = #reqStr.sPayload1 THEN
    // Batches match -> store pending request for FA020 to pick up
    // Replacement will use FA130's current batch (correct — new glass will be from this batch)
    #pendingReq.active := TRUE;
    #pendingReq.pt_type := #reqCmd.pt_type;
    #pendingReq.pt_variant := #reqCmd.pt_variant;
    #pendingReq.batch_string := #reqStr.sPayload1;
    #pendingReq.broken_pt_id := #reqCmd.nPayload1;
    #retval := RD_SYS_T(#pendingReq.created_ts);

    #respCmd.status := 0;  // OK
    #respCmd.nPayload1 := 1;  // pending_created = true
ELSE
    // Batch mismatch -> broken record already disabled above, no pending created
    // FA020 can't produce FA130's batch, so no replacement possible
    #respCmd.status := 0;  // OK (not BUSY — status=1 means BUSY per protocol)
    #respCmd.nPayload1 := 0;  // no pending (disabled_only)
END_IF;
```
