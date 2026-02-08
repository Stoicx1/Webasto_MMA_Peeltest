# Mechanisms & Worked Examples

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## Section Calculation — Worked Example

**Setup:** X244, max_sections=26, start_sector=5 (randomly assigned)

```
Pass  usage_count  raw=(5+usage-1)  >26?  section  last?
----  -----------  ---------------  ----  -------  -----
  1        1              5          no      5      no
  2        2              6          no      6      no
  3        3              7          no      7      no
  ...
 22       22             26          no     26      no
 23       23             27         YES      1      no    <- wraps!
 24       24             28         YES      2      no
 25       25             29         YES      3      no
 26       26             30         YES      4      YES   <- last section
 27       --             --          --     --      REJECTED (usage >= max)
```

**Formula:**
```
section = start_sector + usage_count - 1
IF section > max_sections THEN
    section = section - max_sections
END_IF
```

Every section (1..26) is used exactly once before rejection. The start is random, so sections are visited in a rotated order.

---

## CMD_SYNC_BATCH Mechanism

```
Timeline:
=======================================================

FA130 cycle N:
  -> CMD_SYNC_BATCH
     reqCmd.nPayload1.Bit0 = 1 [pt_request_active]
     reqStr.sPayload1 = "010194780" [batch]
  <- respCmd.status = 0
     respStr.sPayload1 = "010194780" [FA020's batch]

FAA1 stores:
  batch_FA130 = "010194780"
  ptRequestActive = TRUE

FA020 cycle N+1:
  -> CMD_SYNC_BATCH
     reqStr.sPayload1 = "010194780" [batch]
  <- respCmd.nPayload1 = 0x0001 [pt_request_active=1, pending=0]
     respStr.sPayload1 = "010194780" [FA130's batch]

FA020 logic:
  pt_request_active = TRUE
  batch_FA020 == batch_FA130 ("010194780" == "010194780") -> MATCH
  -> proceed to CMD_QUERY_BY_BATCH + CMD_CREATE_PTC/PTS
```

---

## Pending Request Lifecycle

```
Step 1: CREATION
  FA130 operator presses "Request new PTs"
  FA130 -> CMD_REQUEST_NEW_PT
    reqCmd: pt_type="X244", pt_variant=2, nPayload1=43 [broken_pt_id]
    reqStr: sPayload1="010194780" [batch]
  FAA1: batches match -> pendingReq = {active=TRUE, variant=2, batch="010194780"}

Step 2: DISCOVERY
  FA020 -> CMD_SYNC_BATCH
    reqStr: sPayload1="010194780" [batch]
  FAA1 -> response:
    respCmd: nPayload1.Bit1=1 [pending exists], nPayload2=2 [PTs]
    respCmd: pt_type="X244" [pending type]
  FA020 sees: "there's a pending PTs request"

Step 3: FULFILLMENT
  FA020: glass arrives, MES prints label, FA020 scans
  FA020 -> CMD_CREATE_PTS
    reqCmd: pt_type="X244", pt_variant=2
    reqStr: sPayload1="010194780" [batch], sPayload2="103FA03..." [birthlabel]
  FAA1: creates PTs row -> OK

Step 4: AUTO-CLEAR
  FAA1 checks: does PTs now exist for batch "010194780" + type "X244"?
  YES -> pendingReq.active := FALSE
  (pending auto-cleared, no explicit ACK needed)

Step 5: NEXT SYNC
  FA020 -> CMD_SYNC_BATCH
  FAA1 -> response: respCmd.nPayload1.Bit1=0 [no pending]
  FA020: back to normal
```

---

## 8th Batch Eviction — Step by Step

Each type table holds up to 14 rows (7 batches x 2 variants). When the 8th batch arrives, the oldest batch is evicted entirely.

**Before (ptTables[4] for type BR244_X244-AL, 7 batches present):**

| Slot | batch_state | pt_id | variant | batch | batch_last_used_ts | usage |
|------|-------------|-------|---------|-------|--------------------|-------|
| 1 | ACTIVE | 10 | PTc | 010186070 | 2025-12-15 10:25 | 1 |
| 2 | ACTIVE | 11 | PTs | 010186070 | 2025-12-15 10:25 | 6 |
| 3 | ACTIVE | 12 | PTc | 010186073 | 2025-12-18 10:25 | 1 |
| 4 | ACTIVE | 13 | PTs | 010186073 | 2025-12-18 10:25 | 5 |
| 5 | ACTIVE | 20 | PTc | 010186080 | 2025-12-20 10:25 | 1 |
| 6 | ACTIVE | 21 | PTs | 010186080 | 2025-12-20 10:25 | 3 |
| 7 | DISABLED | 14 | PTc | 010186076 | 2025-12-03 10:25 | 1 | <- OLDEST
| 8 | DISABLED | 15 | PTs | 010186076 | 2025-12-03 10:25 | 8 | <- OLDEST
| 9 | DISABLED | 16 | PTc | 010186078 | 2025-12-05 10:25 | 1 |
| 10 | DISABLED | 17 | PTs | 010186078 | 2025-12-05 10:25 | 4 |
| 11 | DISABLED | 18 | PTc | 010186079 | 2025-12-08 10:25 | 1 |
| 12 | DISABLED | 19 | PTs | 010186079 | 2025-12-08 10:25 | 7 |
| 13 | DISABLED | 22 | PTc | 010186081 | 2025-12-10 10:25 | 1 |
| 14 | DISABLED | 23 | PTs | 010186081 | 2025-12-10 10:25 | 2 |

**CMD_CREATE_PTC arrives:** batch="010186085" (8th batch)

**FAA1 logic:**
1. Count distinct batches: 7 (count PTc rows with batch_state <> 0)
2. batchCount >= 7 -> eviction needed
3. Find oldest `batch_last_used_ts`: slots 7+8 (batch 010186076, ts=2025-12-03)
4. Clear all rows matching oldest batch: slots 7 and 8 → batch_state := 0 (EMPTY)
5. Create new PTc in freed slot 7
6. Call FC_RecalcBatchStates → sort 7 batches by timestamp, top 3 = ACTIVE, rest = DISABLED

**After:**

| Slot | batch_state | pt_id | variant | batch | batch_last_used_ts | usage |
|------|-------------|-------|---------|-------|--------------------|-------|
| 1 | ACTIVE | 10 | PTc | 010186070 | 2025-12-15 10:25 | 1 |
| 2 | ACTIVE | 11 | PTs | 010186070 | 2025-12-15 10:25 | 6 |
| 3 | ACTIVE | 12 | PTc | 010186073 | 2025-12-18 10:25 | 1 |
| 4 | ACTIVE | 13 | PTs | 010186073 | 2025-12-18 10:25 | 5 |
| 5 | ACTIVE | 20 | PTc | 010186080 | 2025-12-20 10:25 | 1 |
| 6 | ACTIVE | 21 | PTs | 010186080 | 2025-12-20 10:25 | 3 |
| 7 | ACTIVE | 50 | PTc | 010186085 | 2026-01-12 10:25 | 1 | <- NEW
| 8 | EMPTY | -- | --- | --------- | ---- (empty) ---- | - |
| 9 | DISABLED | 16 | PTc | 010186078 | 2025-12-05 10:25 | 1 |
| 10 | DISABLED | 17 | PTs | 010186078 | 2025-12-05 10:25 | 4 |
| 11 | DISABLED | 18 | PTc | 010186079 | 2025-12-08 10:25 | 1 |
| 12 | DISABLED | 19 | PTs | 010186079 | 2025-12-08 10:25 | 7 |
| 13 | DISABLED | 22 | PTc | 010186081 | 2025-12-10 10:25 | 1 |
| 14 | DISABLED | 23 | PTs | 010186081 | 2025-12-10 10:25 | 2 |

---

## Batch State Recalculation

`FC_RecalcBatchStates` runs after every table mutation. It determines which batches are ACTIVE (usable at FA130) and which are DISABLED (kept for traceability only).

**Algorithm:**
1. Collect distinct batch strings from non-empty rows (batch_state <> 0)
2. For each distinct batch, take the max `batch_last_used_ts` across both variants (PTc + PTs)
3. Sort batches by timestamp descending (newest first) using bubble sort
4. Assign: top 3 batches → batch_state = 1 (ACTIVE), rest → batch_state = 2 (DISABLED)

**Example (from table above after creation):**

```
Distinct batches sorted by max(batch_last_used_ts):
  1. 010186085  ts=2026-01-12 → ACTIVE
  2. 010186080  ts=2025-12-20 → ACTIVE
  3. 010186073  ts=2025-12-18 → ACTIVE
  4. 010186070  ts=2025-12-15 → DISABLED
  5. 010186081  ts=2025-12-10 → DISABLED
  6. 010186079  ts=2025-12-08 → DISABLED
  7. 010186078  ts=2025-12-05 → DISABLED
```

**Effect on CMD_UPDATE_SECTIONS:**
- ACTIVE PTs → section increment proceeds normally
- DISABLED PTs → error 13 (PT_DISABLED), operator must use an ACTIVE batch

---

## Error Handling Patterns

### Client-Side Timeout & Retry

```
MAX_RETRIES = 3
TIMEOUT_MS  = 2000

Send request (strings first, then cmd, toggle last)
Start timer
LOOP:
  IF ACK received (respCmd.toggle matches) AND respCmd.req_id matches:
    -> SUCCESS, snapshot both respCmd + respStr
  IF timer > TIMEOUT_MS:
    retries += 1
    IF retries >= MAX_RETRIES:
      -> ALARM "FAA1 communication lost"
      -> Set local error flag
    ELSE:
      -> Re-send same request (same req_id)
      -> Reset timer
```

### Server-Side Status Codes

```
status = 0 (OK):    Command succeeded. Read payload for results.
status = 1 (BUSY):  FAA1 is processing another command. Retry in next cycle.
status = 2 (ERR):   Command failed. Check error_code + respStr.sMessage for reason.
                     Client decides: retry, alarm, or skip.
```

### Error Recovery Matrix

| error_code | sMessage | Client action |
|------------|----------|---------------|
| BATCH_MISMATCH | 'BATCH_MISMATCH' | Wait for batches to sync (CMD_SYNC_BATCH will resolve) |
| PTC_ALREADY_EXISTS | 'PTC_ALREADY_EXISTS' | Skip creation, use existing (CMD_QUERY_BY_BATCH to get pt_id) |
| PTS_ALREADY_EXISTS | 'PTS_ALREADY_EXISTS' | Skip creation, use existing |
| PTC_NOT_EXISTS | 'PTC_NOT_EXISTS' | Create PTc first, then retry PTs |
| PT_EXPIRED | 'PT_EXPIRED' | Display disposal message on HMI, send CMD_DELETE after confirm |
| PT_OVERUSED | 'PT_OVERUSED' | Display disposal message on HMI, send CMD_DELETE after confirm |
| PT_NOT_FOUND | 'PT_NOT_FOUND' | Log warning, re-scan label, retry lookup |
| PT_DISABLED | 'PT_DISABLED' | PTs belongs to a DISABLED batch (not among 3 newest). Operator must use an ACTIVE batch. Display info on HMI. |
