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

**Constraint:** Only ONE pending request at a time. If a different type+variant pending is already active, CMD_REQUEST_NEW_PT is rejected (error 14, ERR_PENDING_ALREADY_ACTIVE). Same type+variant re-request is allowed (idempotent overwrite). HMI should inform operator: "Wait for current pending to be fulfilled."

**broken_pt_id is mandatory** — operator must scan the broken roof's label. If pt_id is 0 or not found, the request is rejected (error 2, PT_NOT_FOUND / SCAN_LABEL_FIRST).

**Disables (batch_state=2), not deletes.** The broken row is preserved for traceability. FC_RecalcBatchStates is deliberately NOT called — the disabled row stays DISABLED until the replacement CMD_CREATE triggers recalc. (Otherwise RecalcBatchStates could promote it back to ACTIVE if its batch is in the top 3.)

**Uses `broken_pt_id`**, NOT batch string. The broken PT's batch may differ from FA130's current Hexin batch (e.g., operator loads an old PTs roof, glass breaks). Both match and mismatch branches disable by pt_id first, then only the match branch stores the pending request.

**Replacement overwrite:** When the replacement CMD_CREATE_PTS arrives, it detects the disabled PTs row (same batch) and overwrites it in-place (no need for an empty slot).

```
Step 0: GUARD
  IF nPayload1 = 0 -> REJECT (error 2, SCAN_LABEL_FIRST)
  IF nPayload1 not found in table -> REJECT (error 2, PT_NOT_FOUND)
  IF pendingReq.active AND (different type OR variant) -> REJECT (error 14)

Step 1: DISABLE + PENDING CREATION
  FA130 operator presses "Request new PTs"
  FA130 -> CMD_REQUEST_NEW_PT
    reqCmd: pt_type="X244", pt_variant=2, nPayload1=43 [broken_pt_id, MANDATORY]
    reqStr: sPayload1="010194780" [FA130's current batch]
  FAA1: disable broken record (pt_id=43) -> batch_state=2 (NOT deleted)
  FAA1: RecalcBatchStates NOT called (row stays DISABLED until replacement)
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
  FAA1: finds DISABLED PTs for same batch -> overwrites slot with new PTs row -> OK
  FAA1: calls RecalcBatchStates (creation always recalcs)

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
1. Count distinct batches by `batch_string` (not by counting PTc rows — handles orphan PTs correctly): 7
2. batchCount >= 7 -> eviction needed
3. For each distinct batch, compute max(`batch_last_used_ts`) across all its rows
4. Find batch with lowest max-ts: batch 010186076 (max-ts=2025-12-03, from slots 7+8)
5. Clear all rows matching oldest batch: slots 7 and 8 → batch_state := 0 (EMPTY)
6. Create new PTc in freed slot 7
7. Call FC_RecalcBatchStates → sort 7 batches by timestamp, top 3 = ACTIVE, rest = DISABLED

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
      -> Re-send same request (same req_id, re-toggle)
      -> Reset timer
```

**Note:** Retries re-toggle, which causes a second toggle change at the server. Server-side dedup (see below) ensures duplicate req_ids skip processing, making retries harmless even for non-idempotent commands like CMD_UPDATE_SECTIONS.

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
| PT_NOT_FOUND | 'PT_NOT_FOUND' or 'SCAN_LABEL_FIRST' | Log warning, re-scan label, retry lookup. Also returned by CMD_REQUEST_NEW_PT when broken_pt_id is 0 (message: SCAN_LABEL_FIRST) or not in table (message: PT_NOT_FOUND). |
| PT_DISABLED | 'PT_DISABLED' | PTs belongs to a DISABLED batch (not among 3 newest). Operator must use an ACTIVE batch. Display info on HMI. |
| PENDING_ACTIVE | 'PENDING_ACTIVE' | A different type+variant pending request is already active. Wait for it to be fulfilled before requesting another. |

---

## Server-Side Dedup — Retry Idempotency

### Problem

The client re-toggles on every retry attempt. Since the server processes on `toggle <> lastToggle`, a retry creates a second toggle change — causing the server to process the same command again. For non-idempotent commands (CMD_UPDATE_SECTIONS), this double-increments `usage_count`, skipping a section or hitting PT_OVERUSED early.

Other commands have natural guards (PTC_ALREADY_EXISTS, PT_NOT_FOUND), but would return confusing errors on retry without dedup.

### Mechanism

FB_PT_Server stores `lastReqId_FA020` and `lastReqId_FA130` (UDInt, non-retentive). On each toggle change, the server checks the incoming `req_id` against the stored value **before** clearing the response area:

```
IF reqCmd.toggle <> lastToggle THEN
    lastToggle := reqCmd.toggle;

    // Dedup check — BEFORE response clearing
    IF reqCmd.req_id = lastReqId THEN
        GOTO ACK;     // Skip processing, response area still has previous result
    END_IF;
    lastReqId := reqCmd.req_id;

    // Clear response fields (only for NEW requests)
    respCmd.status := 0;
    ...process command...

    ACK:
    respCmd.req_id := reqCmd.req_id;
    respCmd.cmd_id := reqCmd.cmd_id;
    respCmd.toggle := reqCmd.toggle;   // ACK
END_IF;
```

**Key design point:** The dedup check goes BEFORE response clearing. On a duplicate, we skip clearing and skip processing — the response area still contains the valid result from the first execution.

### Why It Works

| Scenario | req_id match? | Result |
|----------|---------------|--------|
| Normal first request | No (differs from lastReqId) | Process normally, store req_id |
| Retry after server already processed | Yes (same as lastReqId) | Skip to ACK, previous response intact |
| Retry where request never arrived | No (server never saw it) | Process normally |
| After server restart | No (lastReqId resets to 0, client req_id ≥ 1) | Process normally |
| After client restart | No (client req_id resets, differs from lastReqId) | Process normally |

### Commands at Risk Without Dedup

| Command | Risk | Natural Guard? |
|---------|------|----------------|
| **CMD_UPDATE_SECTIONS** | **Critical** — double-increments usage_count | None |
| CMD_CREATE_PTC | Low — creates duplicate row | PTC_ALREADY_EXISTS |
| CMD_CREATE_PTS | Low — creates duplicate row | PTS_ALREADY_EXISTS |
| CMD_DELETE | Low — second delete fails | PT_NOT_FOUND |
| CMD_REQUEST_NEW_PT | Low — re-deletes, re-stores pending | Idempotent if same type+variant |
| CMD_SYNC_BATCH | None — read-only | N/A |
| CMD_QUERY_BY_BATCH | None — read-only | N/A |
| CMD_GET_DETAIL | None — read-only | N/A |

### Worked Example — Timeout + Retry + Dedup

```
Timeline:
=======================================================

Cycle 1 — FA130 sends CMD_UPDATE_SECTIONS:
  reqCmd.req_id = 42, reqCmd.toggle = TRUE
  Server: toggle changed (FALSE→TRUE)
    lastReqId_FA130 (0) ≠ 42 → NEW request
    lastReqId_FA130 := 42
    Process: usage_count 5→6, section=11
    Write response: status=0, section=11, usage=6
    Set respCmd.toggle := TRUE  (ACK)

Cycle 2 — ACK lost (coupler glitch), client times out:
  Client does NOT see respCmd.toggle match
  Timer expires → retry #1
  Client re-sends same req_id=42, re-toggles → toggle=FALSE

Cycle 3 — Server receives retry:
  toggle changed (TRUE→FALSE)
    lastReqId_FA130 (42) = 42 → DUPLICATE
    GOTO FA130_ACK (skip processing, skip response clearing)
    Response area still has: status=0, section=11, usage=6
    Set respCmd.toggle := FALSE  (re-ACK)

Cycle 4 — Client receives ACK:
  respCmd.toggle matches, req_id=42 matches
  → SUCCESS, reads section=11, usage=6
  → Correct result, no double-increment
```

### Alternative (No Server Change)

If server dedup is deemed too complex, set `i_MaxRetries := 0` for CMD_UPDATE_SECTIONS. On timeout, the client raises an alarm; the application uses CMD_GET_DETAIL_SECTIONS to read the current state and reconcile before deciding whether to re-send. This requires more application logic and a slower HMI flow, but avoids server changes.

---

## req_id Discipline — Retry vs. New Attempt

- **Timeout retry:** Re-send same req_id + same payload. Server dedup will re-ACK the previous response.
- **New logical attempt** (e.g., after PTC_NOT_EXISTS resolved by creating the PTc first): Send a **NEW** req_id. Otherwise server dedup returns the old error response.
- Client must increment req_id for each distinct logical request.

**Example:** FA020 sends CMD_CREATE_PTS (req_id=5) → error PTC_NOT_EXISTS. FA020 creates PTc (req_id=6) → OK. FA020 retries CMD_CREATE_PTS: must use req_id=7 (new attempt), NOT req_id=5 (which would dedup to the old PTC_NOT_EXISTS error).

---

## Zombie ACTIVE — Cosmetic Batch State Inconsistency

**Scenario:** CMD_DELETE or CMD_REQUEST_NEW_PT sets a row to DISABLED (batch_state=2). FC_RecalcBatchStates then runs (CMD_DELETE) or runs later (CMD_CREATE after CMD_REQUEST_NEW_PT) and may promote the disabled row back to ACTIVE if its batch is among the top 3 by timestamp.

**Why this is acceptable:**
- **Broken PTs:** Physical roof is destroyed, will never be scanned at FA130 again.
- **Disposed PTs (expired/overused):** Roof is in the trash, operator confirmed disposal.
- **Even if scanned:** CMD_UPDATE_SECTIONS checks age (PT_EXPIRED) and usage (PT_OVERUSED) — correctly rejects.
- **HMI display:** CMD_GET_DETAIL returns age_days and flags (expired/overused bits) — HMI shows correct status regardless of batch_state.

**Mitigation:** CMD_REQUEST_NEW_PT skips RecalcBatchStates (broken row stays DISABLED until replacement create triggers recalc). For CMD_DELETE, RecalcBatchStates still runs (keeps batch freshness ranking current); zombie is cosmetic only.

**Optional future enhancement:** Add `is_locked : Bool` to UDT_PT_TableRow. If is_locked=TRUE, FC_RecalcBatchStates forces DISABLED regardless of batch ranking. Eliminates zombie ACTIVE entirely but adds a field to the UDT.
