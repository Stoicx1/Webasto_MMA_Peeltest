# Client Handshake — FB_PT_Client

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

Both FA020 and FA130 run the same handshake state machine. Only the commands they send differ.

**Key change (multi-table restructure):** Commands that previously used `pt_id` for record lookups (DELETE, GET_DETAIL, UPDATE_SECTIONS, GET_DETAIL_SECTIONS) now use a composite key: `pt_type` (in reqCmd) + `pt_variant` (in reqCmd) + `batch_string` (in reqStr.sPayload1). The client must populate these fields instead of pt_id. The `pt_id` field is still present in responses for logging but is no longer used as a lookup key.

## Coupler Areas

Each client uses 4 coupler areas (2 per direction):

| Area | Direction | UDT | Content |
|------|-----------|-----|---------|
| ioReqCmd | Client→FAA1 | UDT_PT_Cmd | Request command fields (64 B) |
| ioReqStr | Client→FAA1 | UDT_PT_Cmd_Payload | Request string payloads (253 B) |
| ioRespCmd | FAA1→Client | UDT_PT_Cmd | Response command fields (64 B) |
| ioRespStr | FAA1→Client | UDT_PT_Cmd_Payload | Response string payloads (253 B) |

## State Diagram

```
                    +-----------+
                    |   IDLE    | <- default state
                    +-----+-----+
                          | Application sets cmd_id + payloads
                          v
                    +-----------+
                    |   SEND    | Write strings first, then cmd, toggle LAST
                    +-----+-----+
                          |
                          v
                    +-----------+
                    | WAIT_ACK  | Monitor ACK_TOGGLE, count timeout
                    +-----+-----+
                    /            \
            ACK matches       Timeout (N cycles)
                 |                    |
                 v                    v
           +-----------+       +-----------+
           |  PROCESS  |       |  RETRY    | Increment retry counter
           +-----+-----+       +-----+-----+
                 |                    |
                 |              retries < MAX?
                 |              /           \
                 |          yes              no
                 |           |                |
                 |           v                v
                 |     (go to SEND)    +-----------+
                 |                     |  ERROR    | Alarm, log
                 |                     +-----------+
                 v
           Copy response to application
           Go to IDLE
```

## SCL Pseudocode

```
FUNCTION_BLOCK "FB_PT_Client"
VAR_INPUT
    i_Execute    : Bool;          // Rising edge = send command
    i_ReqCmd     : "UDT_PT_Cmd";      // Application-prepared command fields
    i_ReqStr     : "UDT_PT_Cmd_Payload";  // Application-prepared string payloads
    i_TimeoutMs  : UDInt := 2000; // Timeout in ms
    i_MaxRetries : USInt := 3;
END_VAR
VAR_OUTPUT
    o_Done       : Bool;
    o_Busy       : Bool;
    o_Error      : Bool;
    o_RespCmd    : "UDT_PT_Cmd";      // Response command fields
    o_RespStr    : "UDT_PT_Cmd_Payload";  // Response string payloads
END_VAR
VAR
    state        : Int;           // 0=IDLE, 1=SEND, 2=WAIT, 3=DONE, 4=ERROR
    lastToggle   : Bool;
    retryCount   : USInt;
    waitTimer    : TON;           // Real-time timeout (replaces cycle-count approach)
    reqToggle    : Bool;
END_VAR
VAR_IN_OUT
    ioReqCmd     : "UDT_PT_Cmd";      // Coupler send area 1 (cmd)
    ioReqStr     : "UDT_PT_Cmd_Payload";  // Coupler send area 2 (strings)
    ioRespCmd    : "UDT_PT_Cmd";      // Coupler receive area 1 (cmd)
    ioRespStr    : "UDT_PT_Cmd_Payload";  // Coupler receive area 2 (strings)
END_VAR

// --- State machine ---
CASE #state OF

    0: // IDLE
        #o_Done := FALSE;
        #o_Busy := FALSE;
        #o_Error := FALSE;
        IF #i_Execute AND NOT #lastToggle THEN
            #state := 1;
            #retryCount := 0;
            #lastToggle := TRUE;
        END_IF;
        #lastToggle := #i_Execute;

    1: // SEND — write request to coupler areas (toggle-last order)
        #o_Busy := TRUE;

        // Step 1: Write Area 2 (strings) FIRST
        #ioReqStr.sPayload1 := #i_ReqStr.sPayload1;
        #ioReqStr.sPayload2 := #i_ReqStr.sPayload2;
        #ioReqStr.sMessage  := #i_ReqStr.sMessage;

        // Step 2: Write Area 1 fields EXCEPT toggle
        #ioReqCmd.client_id   := #i_ReqCmd.client_id;
        #ioReqCmd.req_id      := #i_ReqCmd.req_id;
        #ioReqCmd.cmd_id      := #i_ReqCmd.cmd_id;
        #ioReqCmd.pt_variant  := #i_ReqCmd.pt_variant;
        #ioReqCmd.pt_id       := #i_ReqCmd.pt_id;
        #ioReqCmd.status      := 0;
        #ioReqCmd.error_code  := 0;
        #ioReqCmd.flags       := #i_ReqCmd.flags;
        #ioReqCmd.nPayload1   := #i_ReqCmd.nPayload1;
        #ioReqCmd.nPayload2   := #i_ReqCmd.nPayload2;
        #ioReqCmd.nPayload3   := #i_ReqCmd.nPayload3;
        #ioReqCmd.pt_type     := #i_ReqCmd.pt_type;

        // Step 3: Toggle LAST (atomicity guard)
        #reqToggle := NOT #reqToggle;
        #ioReqCmd.toggle := #reqToggle;

        // Reset timeout timer (will start running in WAIT_ACK state)
        #waitTimer(IN := FALSE, PT := UDINT_TO_TIME(#i_TimeoutMs));
        #state := 2;

    2: // WAIT_ACK — poll for ACK_TOGGLE match
        // Run TON timer (real-time, not cycle-count)
        #waitTimer(IN := TRUE, PT := UDINT_TO_TIME(#i_TimeoutMs));

        IF #ioRespCmd.toggle = #reqToggle
           AND #ioRespCmd.req_id = #i_ReqCmd.req_id THEN
            // Response received and matches — snapshot both areas
            #o_RespCmd := #ioRespCmd;
            #o_RespStr := #ioRespStr;
            #o_Done := TRUE;
            #o_Busy := FALSE;
            #state := 0; // back to IDLE
        ELSIF #waitTimer.Q THEN
            // Real timeout reached
            #retryCount := #retryCount + 1;
            IF #retryCount < #i_MaxRetries THEN
                #state := 1; // retry SEND (timer will be reset there)
            ELSE
                #o_Error := TRUE;
                #o_Busy := FALSE;
                #state := 0; // back to IDLE with error
            END_IF;
        END_IF;
        // else: keep waiting

END_CASE;
```

## Handshake Write Order — Two-Area Safety

PN/PN coupler transfers all areas atomically per PROFINET cycle. Belt-and-suspenders write order:

```
CLIENT SEND:                         SERVER RECEIVE:
1. Write Area 2 (strings)           1. Detect toggle changed in Area 1
2. Write Area 1 fields (no toggle)  2. Snapshot both areas to local vars
3. Toggle .toggle LAST               3. Process using local snapshots
                                     4. Write response Area 2 (strings)
                                     5. Write response Area 1 (no toggle)
                                     6. Set resp.toggle = req.toggle LAST
```

## Handshake Timing — Cycle by Cycle

```
Cycle  Client toggle  FAA1 toggle  State
-----  -------------  -----------  -----
  1    FALSE          FALSE        IDLE (synced)
  2    FALSE          FALSE        Client prepares request
  3    TRUE  <- set   FALSE        Client sent (strings, then cmd, then toggle)
  4    TRUE           FALSE        FAA1 reads request (both areas)
  5    TRUE           TRUE <- set  FAA1 processed, ACK sent (strings, then cmd, then toggle)
  6    TRUE           TRUE         Client reads response (both areas) -> DONE
  7    TRUE           TRUE         IDLE (synced at TRUE)
  8    TRUE           TRUE         Client prepares next request
  9    FALSE <- set   TRUE         Client sent, waiting
 10    FALSE          FALSE <- set FAA1 processed, ACK sent
 11    FALSE          FALSE        Client reads response -> DONE
 ...
```

Toggle alternates: FALSE->TRUE->FALSE->TRUE. Each toggle = one command round-trip.
Minimum latency: 2-3 PLC cycles per command (send cycle + process cycle + read cycle).
