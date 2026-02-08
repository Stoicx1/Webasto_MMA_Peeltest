# MMA Peel Test Process Summary

**Source:** Peel_Tests_MMA - Prozess 2.3 - 2025-12-05.pptx
**Author:** Ansgar Gerken
**Summary Date:** 2026-02-05

---

## Overview

The Peel Test system is a destructive quality testing process for the MMA production line at Webasto. It validates adhesion quality of glued components on roof assemblies (PDLC and Basis types).

---

## Two Test Types

### PTc (Peeltest completely)
- Full roof build, identical to series production (no sections)
- Required once per new glass batch — first peeltest of a new batch must be PTc
- Tests complete customer primer application over the full roof

### PTs (Peeltest per section)
- Roof divided into adjacent sections (ca. 25cm x 8cm per section text; diagram shows 20 x 8cm bonding area)
- Only one section activated, primed, and glued per pass
- Each section must include minimum 13cm customer primer track for testing
- Same roof reused across multiple test cycles, as long as the same glass batch is used
- Maximum usage: 8 weeks (configurable) or until all sections used
- Sections should be used approximately evenly across the roof
- Section count varies by type (>15 sections; X244 concept: 26 areas, proposal: up to 33; max ca. 40 per type)
- Exact size, location, and number of sections per type is still to be determined (TBD)

---

## Components Tested

**Must be tested:**
- Stud
- Headliner Clip
- PDLC Fixation
- Duolock
- Prisms (only on demand, can be double-applied on cleaned surface)

**Never tested:**
- Duo Tec
- Dichtung (seal)
- Acoustic foam
- Spacer
- Cable clips
- LED Cover fixation stripe
- LED Cover adhesive spot

---

## Test Frequency & Triggers

### At Project Start
- Once per shift (independent of glass batch changes)
- After every type change

### Later in Project
- Frequency can be reduced (every n-th shift or every n work days, configurable per type)

### Automatic Request Conditions
- Within 39 roofs after shift start (if no PT has been done yet)
- Within 39 roofs after type change in FA20 (if no PT has been done yet)
- Counter of remaining machine cycles displayed at FA130 HMI
- Counter resets to 39 roofs when a new PT is requested
- Independent of glass batch changes

### Automatic PT Creation in FA20
- **PTc auto-created when:** Peeltest request pending AND new batch in FA20 (not yet in peeltest table) AND batch in FA20 = batch in FA130
- **PTs auto-created when:** Peeltest request pending AND batch already exists as PTc in table but not as PTs AND batch in FA20 = batch in FA130

### Glass Breakage Handling
- If PTc or PTs of the current batch breaks in FA105, shift leader presses "Request new PTs" or "Request new PTc" at FA130 HMI
- **If batch in FA20 ≠ batch in FA105:** The corresponding row in the peeltest table is deleted
- **If batch in FA20 = batch in FA105:** A new PTc/PTs is automatically created in FA20, and the 39-roof counter resets

---

## Batch Management

### Data Table Structure (per Type)
| Field | Description |
|-------|-------------|
| Typ | Roof type (X244, X174, H244) |
| Batchnummer | Glass batch number from Hexin (VDA4994 label) |
| Batch zuletzt verwendet | Timestamp for batch age tracking |
| Birthlabelnummer | Unique PT roof identifier |
| Dach zuerst verwendet | First usage date (for 8-week limit) |
| Häufigkeit Durchfahrt | PTs counter (finish line passes) |

### Rules
- Store last 7 batches per type (3 ACTIVE + 4 DISABLED for traceability; only new deliveries count, not rework)
- When 8th batch arrives, oldest (by max batch_last_used_ts) is evicted by FAA1 (both PTc and PTs rows)
- PTs entry only created when PTc already exists for that batch
- PTs entries older than 56 days (configurable per type) are REJECTED by FAA1 on CMD_UPDATE_SECTIONS (error PT_EXPIRED); FA130 HMI shows the birth label number with a confirmation prompt to dispose of the roof. Operator confirms, FA130 sends CMD_DELETE.
- PTs entries where the finish line pass counter reaches the maximum (type-dependent = total number of sections) are also REJECTED (error PT_OVERUSED); same disposal prompt flow applies.
- FAA1 does NOT auto-delete expired/overused entries — it rejects the request and leaves deletion to the client after operator confirmation.

---

## Station Process Flow

### FA20 (FEE - Creation)
- Receives batch number from Hexin (from VDA4994 label)
- Writes batch number as MES process value and into birth label / DMC
- Maintains peeltest table: 4 types x 7 batches each (3 ACTIVE + 4 DISABLED), with PTc and PTs rows
- Prints new PT birth label (for new PT only; **no** new label printed during rework re-entry)
- Cleans prism surface
- **PTc/PTs creation**: FA30, FA40, FA70, FA80 process the roof normally; FA90, FA100, FA105 are bypassed/passed through
- PT is processed without a production order — must not be counted for bag sequence in FA20 or FA130

### FA130 (FEE - Finish Line Entry)
- Displays peeltest request status at HMI (counter of remaining roofs until PT mandatory)
- Shows current batch number from FA105 at HMI
- Peeltest table can be displayed at FA130 HMI
- Shift leader can manually insert a PT roof at any time, but it must match the currently produced type at FA130; the batch from FA105 is used
- PT is fed through the buffer like a regular roof (FIFO, existing roofs are not skipped)
- FA130 checks if stations after FA40 are empty or have a different type; if so, HMI suggests performing a PT or Red Rabbit to utilize the changeover gap
- Stores MES process values:
  - `Start sector of PTs` (random if not yet set; certain sectors of certain types can be excluded from the random generator; **must be written identically in FA130 and FA131**)
  - `Number of usage of PTs` (counter: how often this PTs has been loaded into the buffer)
  - `Section of PT to be used` (calculated: start sector + usage count - 1; if result > total sections, subtract total sections = wrap-around)
- Validates PT roof age (56-day limit) and usage limits (counter vs. total sections)
- Rejects PT if counter > total number of sections for that type
- Prompts disposal of expired PT roofs (birth label number shown at HMI with confirmation)

### FA131 (Virtual Station - "Last Roof Before PT")
- FA131 is needed because the last roof before the PT is already in the buffer, but its MES data must still be updated
- **Step-by-step logic (executed in FA130):**
  1. FA130 stores the serial number of the current roof in PLC memory (not MES)
  2a. If the next roof is **not a PT and same type**: overwrite stored serial in PLC; write `Last roof before peeltest or typechange or Red Rabbit?` = **"nok"** to MES. No further process values written.
  2b. If the next roof is a **type change**: load stored serial as masterpart in virtual station FA131; write `Last roof before peeltest or typechange or Red Rabbit?` = **"ok"** to MES
  2c. If the next roof is a **PT**: same as 2b — load stored serial in FA131 as masterpart; write **"ok"**
  3. Recognition of type change vs. PT is done via TR1 number in the DMC of the birth label
- **MES process values written at FA131** (for the "last roof" and also for type change / Red Rabbit):
  - `Last roof before peeltest or typechange or Red Rabbit?` (ok/nok)
  - `Type of next PT or roof or red rabbit` (e.g. X244)
  - `Class-ID of next roof` (TR1 from birth label)
  - `Section of next PT to be used` (only when next is a PT)
- **Double-writing**: These process values are written to BOTH the "last roof before PT/typechange/RR" AND to the following roof (i.e. the PT or new type roof itself) in MES

### Finish Line Stations (FA230, FA240, FA250, FA260)
- Load specific program per section based on MES process value
- Each section gets unique program ensuring each section is used only once
- FA260: Unused PDLC bracket disposed directly
- FA300: Skipped for PTs (table collision risk); seal (Dichtung) does not need to be applied
- FA315: Worker uses non-queried templates (provided by Webasto) to position Duotec relative to existing components
- FA316, FA320: No inspection performed for PTc or PTs roofs
- FA250: No inspection performed for PTs roofs only (PTc is inspected normally at FA250)
- FA330: PT placed in NOK rack without processing; manual MES reporting at FA330 worker terminal
- FA330 has 8 production orders with individual material numbers: PTs and PTc = 2 per type

### Station Pre-Loading Logic (All FL Stations)
- After processing each roof, all FL stations check (before unload) whether the current serial = "Last roof before peeltest or typechange or RR"
- If the value is "ok", after unloading the "last roof" and before the next part arrives:
  1. Read MES process values: `Type of next PT/roof/RR`, `Class-ID of next roof`, `Section of next PT to be used`
  2. Load the correct robot program (different type, PTs, PTc, or Red Rabbit)
  3. Set up station if needed (e.g. FA260, FA290)
- During the PT itself, all stations verify that the current Class-ID matches the expected Class-ID; if not, load/set up accordingly
- After the PT program completes, the same "last roof before PT" check restarts for the next cycle
- This pre-loading avoids additive wait times and utilizes the FA40 type change gap for FL reprogramming

---

## Identification & Labels

### Birth Label Contents
- At the beginning, PTs and PTc are a normal glass with "Frittencode" (frit code)
- Batch number (010194780) — from Hexin via interface
- Serial number (unique roof ID)
- PTc or PTs indicator
- Registration date in FA020 (so expired roofs can be sorted out manually)
- Class ID (distinguishes PTc/PTs)
- Material number

**Example label format:**
```
BR244 - X244-AL – PTc
Batchnr: 010194780
Materialnummer: yyyy
103FA030125061099019
dd.mm.yyyy hh:mm:ss
```

### DMC Format
```
DMC: (S)103FA030125061099019|(P)1791475A|(H)010194780|(D)20250610|(T)134010|(TR1)TBD
```
- `1T` = Data Identifier for batch number

---

## Type Variants

| Type | Subtypes |
|------|----------|
| X244 | PDLC, Basis Fuyao |
| X174 | PDLC, Basis Fuyao |
| H244 | PDLC, Basis Fuyao |

**Note:** Spare parts (Ersatzteile) are built like regular roofs but under a new material number. They require no Peeltest and no Red Rabbit.

**Note:** The PPTX states "4 Basis Typen" (Slides 9, 19) but the tables only list 3. This may be an inconsistency in the source.

### Basis Peeltest Rules
- Basis roofs also undergo peeltests; the process flow is fully identical to PDLC
- If feasible (max. 100€ additional cost), both PDLC brackets should NOT be used for Basis peeltests
- The described process applies equally to PDLC and Basis (except PDLC bracket handling)

---

## Rework / Prism Re-Application (Optional in Offer)

1. After finish line return, prisms are removed at rework station
2. PTs roofs can be re-fed via rework rack into the Hexin line for prism re-application at FA40 (never auto-requested)
3. PTs roofs are fed via rework rack into FA20
4. On birth label scan in FA20, system recognizes PTs — no order assignment, current order is ignored
5. PTs roof must NOT be counted for bag sequence
6. Prism surface is cleaned normally in FA20
7. **No new PT birth label is printed** during rework re-entry
8. FA30, FA40, FA70, FA80 process the roof like a series roof
9. FA90, FA100, FA105 are bypassed/passed through

---

## Section Positioning Rules

- Each section: minimum 13cm customer primer track
- Primer tested at natural position
- Primer and components in a section don't need to be spatially connected
- Both locations must be activated and primed
- Additional 3cm lead-in/lead-out zone for primer and activator sponge
- FA260 components must be mountable without gripper collision
- If Duolock position differs, Stud/Headliner/PDLC spacing must differ for template design
- Black print crosses must remain free
- Use regular component positions where sections overlap with them
- Feedback parties for section positioning: Montage, Quality (Customer?), Matheus
- For offer calculation: minimum 15 sections per type, further sections optional, max ca. 40 per type

---

## Key PLC Implementation Notes

1. PTc and PTs are defined as **variants**. PLC must evaluate: `Type` + `Variant` + `PTs counter` to start the correct program
2. Class ID (TR1) in DMC on the birth label determines PTc vs PTs processing at all stations
3. Station programs loaded based on MES process values before next part arrives (pre-loading logic)
4. Component check performed at FL entry — mismatch triggers "start matching order" prompt
5. Seal (Dichtung) application not required for PTs (FA300 skipped)
6. Type change timing gap from FA40 used for FL station reprogramming — wait times do not add up
7. PT runs without production order — must not be counted for bag sequence in FA20 or FA130
8. `Start sector of PTs` must be written identically in FA130 and FA131
9. Serial number of current roof stored in PLC (not MES) at FA130 for "last roof before PT" detection

## PPTX Source Typos (for Reference)

The source PPTX contains the following typos (not errors in logic):
- "Bithlabel" → Birthlabel (Slides 13, 14, 15)
- "irgnoriert" → ignoriert (Slide 14)
- "Bagsequense" → Bagsequence (Slide 14; correctly spelled in Slide 12)
- "detailiert" → detailliert (Slide 15)
