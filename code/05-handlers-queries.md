# Command Handlers — Queries (Read-Only)

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## FC_Handle_GetDetail (cmd_id = 4)

Get full details of a PT record by composite key (pt_variant + batch_string). Table is already type-specific (dispatcher resolved type index). Calculates age and status flags.

```
FUNCTION "FC_Handle_GetDetail" : Void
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
    flags : UDInt;
    nowTs : DTL;
    retval : Int;
END_VAR

// Read system time once
#retval := RD_SYS_T(#nowTs);

// Find row by pt_variant + batch_string (reqStr.sPayload1)
#idx := 0;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].pt_variant = #reqCmd.pt_variant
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

// Calculate age in days
IF #table[#idx].first_used_ts.YEAR >= 2000 THEN
    #ageDays := "FC_AgeDays"(dtStart := #table[#idx].first_used_ts, dtEnd := #nowTs);
ELSE
    #ageDays := 0;
END_IF;

// Build status flags
#flags := 0;
IF #ageDays > #typeConfig.expiry_days THEN
    #flags := #flags OR 16#0001;  // Bit0: expired
END_IF;
IF #table[#idx].pt_variant = 2
   AND #table[#idx].usage_count >= #table[#idx].max_sections THEN
    #flags := #flags OR 16#0002;  // Bit1: overused
END_IF;
IF (#flags AND 16#0003) <> 0 THEN
    #flags := #flags OR 16#0004;  // Bit2: dispose_needed (expired OR overused)
END_IF;

// Response
#respCmd.pt_id := #table[#idx].pt_id;
#respCmd.pt_variant := #table[#idx].pt_variant;
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := UINT_TO_UDINT(#table[#idx].usage_count);
#respCmd.nPayload2 := UINT_TO_UDINT(#ageDays);
#respCmd.nPayload3 := #flags;
#respStr.sPayload1 := #table[#idx].birthlabel_string;
#respStr.sPayload2 := #table[#idx].batch_string;
```

---

## FC_Handle_LookupByLabel (cmd_id = 5)

Search a **single type table** for a PT record by birth label string. Returns **TRUE** if found (response populated), **FALSE** if not found (dispatcher tries next table).

The dispatcher calls this function once per type table until one returns TRUE, or returns LABEL_NOT_FOUND if all return FALSE.

```
FUNCTION "FC_Handle_LookupByLabel" : Bool
VAR_IN_OUT
    reqCmd  : "UDT_PT_Cmd";
    reqStr  : "UDT_PT_Cmd_Payload";
    respCmd : "UDT_PT_Cmd";
    respStr : "UDT_PT_Cmd_Payload";
    table   : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_TEMP
    i : Int;
    idx : Int;
    ageDays : UInt;
    nowTs : DTL;
    retval : Int;
END_VAR

#FC_Handle_LookupByLabel := FALSE;

// Search by birth label string (reqStr.sPayload1) in this table
#idx := 0;
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].birthlabel_string = #reqStr.sPayload1 THEN
        #idx := #i;
        EXIT;
    END_IF;
END_FOR;

IF #idx = 0 THEN
    RETURN;  // Not found in this table — caller tries next
END_IF;

// Found — calculate age
#retval := RD_SYS_T(#nowTs);
IF #table[#idx].first_used_ts.YEAR >= 2000 THEN
    #ageDays := "FC_AgeDays"(dtStart := #table[#idx].first_used_ts, dtEnd := #nowTs);
ELSE
    #ageDays := 0;
END_IF;

// Response
#respCmd.pt_id := #table[#idx].pt_id;
#respCmd.pt_variant := #table[#idx].pt_variant;
#respCmd.pt_type := #table[#idx].pt_type;
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := UINT_TO_UDINT(#table[#idx].usage_count);
#respCmd.nPayload2 := UINT_TO_UDINT(#ageDays);
#respCmd.nPayload3 := USINT_TO_UDINT(#table[#idx].pt_variant);
#respStr.sPayload1 := #table[#idx].batch_string;
#respStr.sPayload2 := #table[#idx].pt_type;

#FC_Handle_LookupByLabel := TRUE;
```

---

## FC_Handle_QueryByBatch (cmd_id = 6)

Check if a batch exists in the table and what variants (PTc/PTs) are present. Table is already type-specific.

```
FUNCTION "FC_Handle_QueryByBatch" : Void
VAR_IN_OUT
    reqCmd  : "UDT_PT_Cmd";
    reqStr  : "UDT_PT_Cmd_Payload";
    respCmd : "UDT_PT_Cmd";
    respStr : "UDT_PT_Cmd_Payload";
    table   : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_TEMP
    i : Int;
    ptcId : UDInt;
    ptsId : UDInt;
    flags : UDInt;
END_VAR

// Search for PTc and PTs by batch (reqStr.sPayload1)
#ptcId := 0;
#ptsId := 0;
#flags := 0;

FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0
       AND #table[#i].batch_string = #reqStr.sPayload1 THEN
        IF #table[#i].pt_variant = 1 THEN  // PTc
            #ptcId := #table[#i].pt_id;
            #flags := #flags OR 16#0001;   // Bit0: ptc_exists
            #respStr.sPayload1 := #table[#i].birthlabel_string;
        END_IF;
        IF #table[#i].pt_variant = 2 THEN  // PTs
            #ptsId := #table[#i].pt_id;
            #flags := #flags OR 16#0002;   // Bit1: pts_exists
            #respStr.sPayload2 := #table[#i].birthlabel_string;
        END_IF;
    END_IF;
END_FOR;

// Filter by requested variant
IF #reqCmd.pt_variant = 1 AND (#flags AND 16#0001) = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 3;  // BATCH_NOT_FOUND (no PTc)
    #respStr.sMessage := 'BATCH_NOT_FOUND';
    RETURN;
ELSIF #reqCmd.pt_variant = 2 AND (#flags AND 16#0002) = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 3;  // BATCH_NOT_FOUND (no PTs)
    #respStr.sMessage := 'BATCH_NOT_FOUND';
    RETURN;
ELSIF #flags = 0 THEN
    #respCmd.status := 2;
    #respCmd.error_code := 3;  // BATCH_NOT_FOUND
    #respStr.sMessage := 'BATCH_NOT_FOUND';
    RETURN;
END_IF;

// Response
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := #flags;
#respCmd.nPayload2 := #ptcId;
#respCmd.nPayload3 := #ptsId;
```

---

## FC_Handle_GetDetailSections (cmd_id = 8)

Get section data for a PTs without incrementing usage. Read-only query. Looks up by composite key (pt_variant=2 + batch_string).

```
FUNCTION "FC_Handle_GetDetailSections" : Void
VAR_IN_OUT
    reqCmd  : "UDT_PT_Cmd";
    reqStr  : "UDT_PT_Cmd_Payload";
    respCmd : "UDT_PT_Cmd";
    respStr : "UDT_PT_Cmd_Payload";
    table   : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_TEMP
    i : Int;
    idx : Int;
END_VAR

// Find by pt_variant=2 + batch_string (reqStr.sPayload1)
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

// (removed — redundant variant check; search above already filters by pt_variant=2)

// Response — read-only, no increment
#respCmd.pt_id := #table[#idx].pt_id;
#respCmd.pt_variant := #table[#idx].pt_variant;
#respCmd.status := 0;
#respCmd.error_code := 0;
#respCmd.nPayload1 := UINT_TO_UDINT(#table[#idx].current_section);
#respCmd.nPayload2 := UINT_TO_UDINT(#table[#idx].usage_count);
// nPayload3: start_sector in low word, max_sections in high word
#respCmd.nPayload3 := UINT_TO_UDINT(#table[#idx].start_sector)
                  OR SHL(IN := UINT_TO_UDINT(#table[#idx].max_sections), N := 16);
#respStr.sPayload1 := #table[#idx].birthlabel_string;
```
