# Command Handlers — Batch Sync (Heartbeat Channel)

**Date:** 2026-02-07 | **Status:** Design reference — no implementation yet
**Part of:** [Code Design Index](../claude-summary-code-2026-02-07.md)

---

## FC_Handle_SyncBatch_FA020 (cmd_id = 10, from FA020)

Stores FA020's batch, returns FA130's batch + pt_request_active flag + pending request info.

```
FUNCTION "FC_Handle_SyncBatch_FA020" : Void
VAR_IN_OUT
    reqCmd          : "UDT_PT_Cmd";
    reqStr          : "UDT_PT_Cmd_Payload";
    respCmd         : "UDT_PT_Cmd";
    respStr         : "UDT_PT_Cmd_Payload";
    batch_FA020     : String;
    batch_FA130     : String;
    type_FA020      : String;
    ptRequestActive : Bool;
    pendingReq      : "UDT_PT_PendingRequest";
END_VAR

// Store FA020's current batch and type
#batch_FA020 := #reqStr.sPayload1;
#type_FA020 := #reqCmd.pt_type;

// Build response with FA130 state
#respCmd.status := 0;

// nPayload1 flags:
//   Bit0 = pt_request_active (from FA130's 39-roof counter)
//   Bit1 = pending_request_exists
#respCmd.nPayload1 := 0;
IF #ptRequestActive THEN
    #respCmd.nPayload1 := #respCmd.nPayload1 OR 16#0001;
END_IF;
IF #pendingReq.active THEN
    #respCmd.nPayload1 := #respCmd.nPayload1 OR 16#0002;
    #respCmd.nPayload2 := USINT_TO_UDINT(#pendingReq.pt_variant);
    #respCmd.pt_type := #pendingReq.pt_type;
    #respStr.sPayload2 := #pendingReq.batch_string;  // Pending batch for FA020 to match
END_IF;

// Always return FA130's batch so FA020 can see it
#respStr.sPayload1 := #batch_FA130;
```

---

## FC_Handle_SyncBatch_FA130 (cmd_id = 10, from FA130)

Stores FA130's batch and pt_request_active flag, returns FA020's batch.

```
FUNCTION "FC_Handle_SyncBatch_FA130" : Void
VAR_IN_OUT
    reqCmd          : "UDT_PT_Cmd";
    reqStr          : "UDT_PT_Cmd_Payload";
    respCmd         : "UDT_PT_Cmd";
    respStr         : "UDT_PT_Cmd_Payload";
    batch_FA130     : String;
    batch_FA020     : String;
    type_FA130      : String;
    ptRequestActive : Bool;
END_VAR

// Store FA130's current batch and type
#batch_FA130 := #reqStr.sPayload1;
#type_FA130 := #reqCmd.pt_type;

// Store pt_request_active flag (Bit0 of nPayload1)
#ptRequestActive := (#reqCmd.nPayload1 AND 16#0001) <> 0;

// Response: return FA020's batch
#respCmd.status := 0;
#respStr.sPayload1 := #batch_FA020;
```
