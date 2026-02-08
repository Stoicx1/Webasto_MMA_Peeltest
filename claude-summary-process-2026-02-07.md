# MMA Peel Test — Process & Architecture Summary

**Date:** 2026-02-07
**Based on:** Peel_Tests_MMA - Prozess 2.3 (Ansgar Gerken) + design sessions

---

## Architecture

- **FAA1 PLC** holds centralized peel test tables (single source of truth)
- **FA020 PLC** communicates with FAA1 via command mailbox over dedicated coupler
- **FA130 PLC** communicates with FAA1 via command mailbox over separate dedicated coupler
- Both clients send **CMD_SYNC_BATCH** continuously to keep FAA1 informed of current batches
- FA130 can request PT creation; FA020 discovers pending requests via CMD_SYNC_BATCH response

---

## Birth Label & Serial Number

- MES generates and prints birth label at FA020 as part of normal production flow
- FA020 scans the printed label, extracts serial number + batch
- FA020 sends serial + batch to FAA1 via CMD_CREATE
- Birth label contains: serial, batch, type, PTc/PTs class-ID (TR1), date, material number
- DMC format: `(S)serial|(P)material|(H)batch|(D)date|(T)code|(TR1)class_id`

---

## Two Test Types

### PTc (Peeltest completely)
- Full roof build, identical to series production
- Required once per new glass batch
- Tests complete customer primer application (min 13cm)
- usage_count = 1 (single pass through finish line)
- No section management

### PTs (Peeltest per section)
- Roof divided into adjacent sections (~20-25cm x 8cm each)
- One section activated, primed, and glued per pass
- Same roof reused across multiple cycles
- Maximum usage: 8 weeks (56 days, configurable) OR all sections used
- Section count varies by type (15-40 sections; X244: 26-33)
- Random start sector assigned on creation, sequential usage with wrap-around

---

## Batch Management

- Last 7 batches stored per type in FAA1 table (3 ACTIVE + 4 DISABLED for traceability)
- When 8th batch arrives → FAA1 auto-evicts oldest (by max `batch_last_used_ts` across all rows of that batch)
- Eviction deletes BOTH PTc and PTs for the old batch
- PTs entry only created when PTc already exists for that batch
- Entries older than 56 days (configurable per type) are REJECTED on use (PT_EXPIRED); FA130 HMI prompts disposal, operator confirms, FA130 sends CMD_DELETE
- Max table size: 14 rows per type (7 batches x 2 variants), across 4 types (12 planned)

---

## Station Flow

### FA020 (Creation)
1. Glass arrives from Hexin with batch number (VDA4994 label)
2. MES prints birth label (normal production flow)
3. FA020 scans birth label → extracts serial, batch, type
4. FA020 checks CMD_SYNC_BATCH response: is `pt_request_active`? do batches match?
5. If PT needed: CMD_QUERY_BY_BATCH → CMD_CREATE_PTC (and/or CMD_CREATE_PTS)
6. FA30, FA40, FA70, FA80 process normally; FA90, FA100, FA105 bypassed
7. Rework flow: scan existing label → CMD_LOOKUP_BY_LABEL → recognize PTs → no new entry, no new label

### FA130 (Finish Line Entry)
1. Operator loads PT roof, scans birth label
2. CMD_LOOKUP_BY_LABEL → get pt_id
3. For PTs: CMD_UPDATE_SECTIONS → FAA1 increments usage, calculates section, validates age/usage
4. FA130 writes to MES: "Section of PT to be used", "Number of usage of PTs"
5. 39-roof counter managed locally (resets on shift start, type change, or PT completion)
6. FA130 includes `pt_request_active` flag in CMD_SYNC_BATCH when counter expires

### FA131 (Virtual Station)
- Triggered when FA130 detects next roof is PT or type change
- Uses data cached by FA130 from prior CMD_UPDATE_SECTIONS response
- Writes to MES: "Last roof before peeltest/typechange/RR?", "Type of next", "Class-ID of next", "Section of next PT"
- No mailbox commands — purely local data pass-through from FA130

### Finish Line Stations (FA230-260)
- Read MES process values written by FA130/FA131
- Load section-specific robot program based on "Section of PT to be used"
- FA260: unused PDLC bracket disposed
- FA300: skipped for PTs (table collision)
- FA316, FA320: no inspection for PT
- FA330: PT placed in NOK rack

---

## Section Management (FAA1 Logic)

```
On CMD_CREATE_PTS:
  start_sector = RANDOM(1..max_sections), excluding configured sectors
  usage_count = 0

On CMD_UPDATE_SECTIONS:
  IF age > expiry_days (configurable per type) → REJECT (ERR_PT_EXPIRED)
  IF usage_count >= max_sections → REJECT (ERR_PT_OVERUSED)
  usage_count += 1
  current_section = start_sector + usage_count - 1
  IF current_section > max_sections → current_section -= max_sections
  IF usage_count == max_sections → set LAST_SECTION flag
```

---

## Cross-PLC Batch Comparison

- Both FA020 and FA130 send CMD_SYNC_BATCH continuously with their current batch
- FAA1 stores: `batch_FA020` and `batch_FA130`
- On CMD_CREATE_PTC/PTS: FAA1 validates `batch_FA020 == batch_FA130`
- If mismatch → reject with ERR_BATCH_MISMATCH
- CMD_SYNC_BATCH response to FA020 includes FA130's batch (and vice versa)

---

## Pending Request Flow (Glass Breakage)

1. Glass breaks in FA105 → operator presses "Request new PTs/PTc" at FA130 HMI
2. FA130 sends CMD_REQUEST_NEW_PT to FAA1 (variant, type, broken_pt_id, FA130's current batch)
3. **Guard:** If a different type+variant pending is already active → reject (error 14). Same type+variant is allowed (idempotent overwrite).
4. **Delete broken PT** by pt_id (NOT by batch string) — handles case where broken PT's batch differs from current Hexin batch
5. FAA1 compares FA020 batch with FA130 batch:
   - Match → stores pending request (replacement will use current batch)
   - Mismatch → no pending created (FA020 can't produce FA130's batch)
6. FA020's next CMD_SYNC_BATCH response includes: `pending_request=1`, variant, type, batch
7. FA020 creates the PT (normal flow: MES prints label, scan, CMD_CREATE)
8. Pending auto-cleared when matching PTc/PTs created in table

---

## Handshake Protocol

```
CLIENT:                              FAA1:
1. Write all fields except TOGGLE
2. Toggle REQ_TOGGLE
                                     3. Detect REQ_TOGGLE changed
                                     4. Read request, process command
                                     5. Write all response fields except TOGGLE
                                     6. Set ACK_TOGGLE = REQ_TOGGLE
7. Detect ACK_TOGGLE == REQ_TOGGLE
8. Read response, verify req_id
9. Done — ready for next command

TIMEOUT: If no ACK after N cycles → retry or alarm
```

---

## Mailbox Structure Size

```
Per direction: Area 1 = 64 bytes (UDT_PT_Cmd), Area 2 = 253 bytes (UDT_PT_Cmd_Payload).
Total per coupler: 634 bytes/cycle (2 areas × 2 directions × ~159 avg bytes).
```

Requires PROFINET or S7 native coupler with 4 transfer areas per coupler.
