# Utility Functions

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## FC_ResolveTypeIndex

Maps a `pt_type` string to the corresponding table index (1..12) by linear search through typeConfig.

Returns **0** if the type is not found (caller should return ERR_INVALID_TYPE = 12).

```
FUNCTION "FC_ResolveTypeIndex" : Int
VAR_INPUT
    pt_type    : String;
    typeConfig : Array[1..12] of "UDT_PT_Config";
END_VAR
VAR_TEMP
    i : Int;
END_VAR

#FC_ResolveTypeIndex := 0;

FOR #i := 1 TO 12 DO
    IF #typeConfig[#i].type_name = #pt_type THEN
        #FC_ResolveTypeIndex := #i;
        RETURN;
    END_IF;
END_FOR;

// Not found — return 0
```

---

## FC_AgeDays

Calculates the approximate number of days between two DTL timestamps. Uses simplified month=30 day approximation — sufficient for 56-day expiry checks. Max error **±3 days, mixed direction** (both over- and underestimates). Overcounts when crossing short months (Feb) or year boundaries; undercounts when crossing 31-day months (Mar, Jul, Aug, Oct, Dec). Examples: Dec 1 → Jan 28 = 58 actual → 62 formula (+4 over); Mar 1 → Apr 1 = 31 actual → 30 formula (-1 under). For strict expiry enforcement, set `expiry_days` to `(desired_limit - 3)` as safety margin. The ±3 day error on a 56-day limit (~5%) is acceptable for peel testing where the limit is itself approximate.

```
FUNCTION "FC_AgeDays" : UInt
VAR_INPUT
    dtStart : DTL;
    dtEnd   : DTL;
END_VAR
VAR_TEMP
    startDays : UDInt;
    endDays   : UDInt;
    retVal    : UInt;
END_VAR

// Approximate day count (good enough for 56-day expiry check)
// Each year = 365 days, each month = 30 days
// Max error ±3 days, mixed direction — set expiry_days 3 below desired limit as safety margin
#startDays := UINT_TO_UDINT(#dtStart.YEAR) * UDINT#365
            + USINT_TO_UDINT(#dtStart.MONTH) * UDINT#30
            + USINT_TO_UDINT(#dtStart.DAY);
#endDays := UINT_TO_UDINT(#dtEnd.YEAR) * UDINT#365
          + USINT_TO_UDINT(#dtEnd.MONTH) * UDINT#30
          + USINT_TO_UDINT(#dtEnd.DAY);

#retVal := UINT#0;
IF #endDays > #startDays THEN
    #retVal := UDINT_TO_UINT(#endDays - #startDays);
END_IF;

#FC_AgeDays := #retVal;
```

---

## FC_RandomSector

Generates a pseudo-random start sector for a new PTs entry. Uses `"DB_PT_Temp".GlobalCycleCount` (UDInt, incremented every OB1 scan) as entropy source. Skips excluded sectors by incrementing with wrap-around.

**Prerequisite:** `"DB_PT_Temp".GlobalCycleCount : UDInt` must be incremented each OB1 cycle.

```
FUNCTION "FC_RandomSector" : UInt
VAR_INPUT
    maxSections     : UInt;
    excludedSectors : Array[1..5] of UInt;
    excludedCount   : USInt;
END_VAR
VAR_TEMP
    candidate : UInt;
    i : Int;
    attempts : Int;
    excluded : Bool;
END_VAR

// Seed from global cycle counter — MOD gives 0..(maxSections-1), +1 gives 1..maxSections
#candidate := UDINT_TO_UINT("DB_PT_Temp".GlobalCycleCount MOD UINT_TO_UDINT(#maxSections)) + 1;

// Try up to maxSections times to find a non-excluded sector
FOR #attempts := 1 TO UINT_TO_INT(#maxSections) DO
    // Check excluded list
    #excluded := FALSE;
    FOR #i := 1 TO USINT_TO_INT(#excludedCount) DO
        IF #excludedSectors[#i] = #candidate THEN
            #excluded := TRUE;
            EXIT;
        END_IF;
    END_FOR;

    IF NOT #excluded THEN
        #FC_RandomSector := #candidate;
        RETURN;
    END_IF;

    // Increment with wrap-around
    #candidate := #candidate + 1;
    IF #candidate > #maxSections THEN
        #candidate := 1;
    END_IF;
END_FOR;

// Fallback (should never happen — would mean all sectors excluded)
// Guard: FC_Handle_CreatePts should validate excludedCount < maxSections before calling
#FC_RandomSector := 1;
```

**Distribution note:** Excluded sectors "slide" to the next non-excluded sector via increment, causing overrepresentation. Example: excluded=[1,2,3] → sector 4 gets 4x probability. This is acceptable for peel test sector assignment (not security-critical). The purpose is to avoid specific physical positions, not to achieve perfect uniformity.

**Fallback guard:** If all sectors are excluded (misconfiguration), the fallback returns sector 1 silently. To prevent this, FC_Handle_CreatePts should validate `excludedCount < maxSections` before calling FC_RandomSector.

---

## FC_RecalcBatchStates

Recalculates `batch_state` for all non-empty rows in a single type table (Array[1..14]).

**Algorithm:**
1. Collect distinct batch strings from non-empty rows (batch_state <> 0)
2. For each distinct batch, record the max `batch_last_used_ts` across its rows (PTc + PTs)
3. Bubble-sort distinct batches by timestamp descending (newest first)
4. Mark top 3 batches as ACTIVE (batch_state := 1), rest as DISABLED (batch_state := 2)

Called after: CMD_CREATE_PTC, CMD_CREATE_PTS, CMD_DELETE, CMD_UPDATE_SECTIONS.
**NOT** called after: CMD_REQUEST_NEW_PT (broken row must stay DISABLED until replacement CMD_CREATE triggers recalc).

```
FUNCTION "FC_RecalcBatchStates" : Void
VAR_IN_OUT
    table : Array[1..14] of "UDT_PT_TableRow";
END_VAR
VAR_TEMP
    i : Int;
    j : Int;
    k : Int;
    batchCount : Int;
    // Collect up to 7 distinct batches (max 7 batches per type table)
    batches    : Array[1..7] of String[100];
    batchTs    : Array[1..7] of DTL;
    found      : Bool;
    // Bubble sort temps
    tmpStr     : String[100];
    tmpTs      : DTL;
END_VAR

// Step 1: Collect distinct batches and their max timestamps
#batchCount := 0;

FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0 THEN
        // Check if this batch is already collected
        #found := FALSE;
        FOR #j := 1 TO #batchCount DO
            IF #batches[#j] = #table[#i].batch_string THEN
                #found := TRUE;
                // Update max timestamp
                IF #table[#i].batch_last_used_ts > #batchTs[#j] THEN
                    #batchTs[#j] := #table[#i].batch_last_used_ts;
                END_IF;
                EXIT;
            END_IF;
        END_FOR;
        IF NOT #found AND #batchCount < 7 THEN
            #batchCount := #batchCount + 1;
            #batches[#batchCount] := #table[#i].batch_string;
            #batchTs[#batchCount] := #table[#i].batch_last_used_ts;
        END_IF;
    END_IF;
END_FOR;

// Step 2: Bubble sort by timestamp descending (newest first)
FOR #i := 1 TO #batchCount - 1 DO
    FOR #j := 1 TO #batchCount - #i DO
        IF #batchTs[#j] < #batchTs[#j + 1] THEN
            // Swap
            #tmpTs := #batchTs[#j];
            #batchTs[#j] := #batchTs[#j + 1];
            #batchTs[#j + 1] := #tmpTs;
            #tmpStr := #batches[#j];
            #batches[#j] := #batches[#j + 1];
            #batches[#j + 1] := #tmpStr;
        END_IF;
    END_FOR;
END_FOR;

// Step 3: Assign batch states — top 3 = ACTIVE, rest = DISABLED
FOR #i := 1 TO 14 DO
    IF #table[#i].batch_state <> 0 THEN
        // Find this row's batch in sorted list
        FOR #k := 1 TO #batchCount DO
            IF #batches[#k] = #table[#i].batch_string THEN
                IF #k <= 3 THEN
                    #table[#i].batch_state := 1;  // ACTIVE
                ELSE
                    #table[#i].batch_state := 2;  // DISABLED
                END_IF;
                EXIT;
            END_IF;
        END_FOR;
    END_IF;
END_FOR;
```
