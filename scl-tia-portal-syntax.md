# TIA Portal SCL Syntax Reference

**Collected during development — verified against TIA Portal V18+ / S7-1500**

---

## Function Return Values

Inside an FC body, assign the return value using `#FunctionName` (with `#` prefix, **no quotes**):

```scl
FUNCTION "FC_MyFunction" : Int
VAR_TEMP
    result : Int;
END_VAR

#result := 42;
#FC_MyFunction := #result;   // Correct
// "FC_MyFunction" := #result;  // WRONG — compile error: Invalid assignment
```

When **calling** a function, use quoted name:
```scl
#val := "FC_MyFunction"();
```

---

## RD_SYS_T — Read System Time

`RD_SYS_T` returns an Int (error code) and writes the current time into the DTL parameter:

```scl
VAR_TEMP
    nowTs : DTL;
    retval : Int;
END_VAR

#retval := RD_SYS_T(#nowTs);   // Correct — returns Int, writes DTL
// RD_SYS_T(CDT => #nowTs);    // Also valid — output parameter syntax
// #nowTs := RD_SYS_T();       // WRONG — not a value-returning DTL function
```

---

## DTL Type

Native 12-byte date/time type on S7-1500. Members:

| Member | Type | Range |
|--------|------|-------|
| YEAR | UInt | 1970..2554 |
| MONTH | USInt | 1..12 |
| DAY | USInt | 1..31 |
| WEEKDAY | USInt | 1..7 (Sun=1) |
| HOUR | USInt | 0..23 |
| MINUTE | USInt | 0..59 |
| SECOND | USInt | 0..59 |
| NANOSECOND | UDInt | 0..999999999 |

DTL literals:
```scl
#ts := DTL#2099-12-31-23:59:59.0;    // Sentinel (far future)
#ts := DTL#1970-01-01-00:00:00;       // Unset marker
```

DTL comparison works directly:
```scl
IF #tsA > #tsB THEN ...    // Newer
IF #tsA < #tsB THEN ...    // Older
```

---

## Type Conversions

Explicit conversion functions required — no implicit casting:

```scl
#udintVal := UINT_TO_UDINT(#uintVal);
#uintVal  := UDINT_TO_UINT(#udintVal);
#udintVal := USINT_TO_UDINT(#usintVal);
#udintVal := USINT_TO_UDINT(#dtl.MONTH);   // DTL members are USInt
```

Type-qualified literals:
```scl
#x := UDINT#365;
#y := UDINT#30;
#z := UINT#0;
```

---

## Variable Prefixes

| Prefix | Meaning |
|--------|---------|
| `#` | Local variable (VAR_TEMP, VAR_INPUT, VAR_IN_OUT, function name) |
| `"Name"` | Global symbol (DB, FC/FB call, UDT reference) |
| none | System constants, enum values |

Examples:
```scl
#localVar := 10;                          // Local temp
"DB_Global".someField := 5;              // Global DB access
"FC_MyFunc"(param := #localVar);         // Function call (quoted)
#FC_MyFunc := #result;                    // Return value (# prefix, no quotes)
```

---

## Named DB Member Access

S7 SCL cannot dynamically index named struct members. Use CASE routing:

```scl
CASE #typeIdx OF
    1: "FC_DoWork"(table := "DB_PT_Table"."BR244_X174-AL".rows);
    2: "FC_DoWork"(table := "DB_PT_Table"."BR244_X244-AL".rows);
    // ...
END_CASE;
```

---

## Bitwise Operations

```scl
#flags := #flags OR 16#0001;              // Set bit 0
#flags := #flags AND NOT 16#0001;         // Clear bit 0
IF (#flags AND 16#0001) <> 0 THEN ...    // Test bit 0
#shifted := SHL(IN := #val, N := 16);    // Shift left 16 bits
```

---

## String Types in Interfaces vs Storage

**FC/FB interface** (VAR_INPUT, VAR_OUTPUT, VAR_IN_OUT): use plain `String` — **no length spec allowed**:

```scl
FUNCTION "FC_Example" : Void
VAR_INPUT
    myText : String;          // Correct — no length
    // myText : String[100];  // WRONG — compile error: "Please remove the length specification"
END_VAR
```

**Storage locations** (STRUCT, VAR_TEMP, FB VAR): `String[N]` **required** — defines actual allocation:

```scl
TYPE "UDT_Example"
    STRUCT
        name : String[100];   // Correct — defines 102 bytes of storage
    END_STRUCT;
END_TYPE

VAR_TEMP
    buffer : String[100];     // Correct — stack allocation
END_VAR

// FB static VAR
VAR
    stored : String[100];     // Correct — instance DB storage
END_VAR
```

---

## String Literals

Single quotes for string values:
```scl
#respStr.sMessage := 'PT_NOT_FOUND';
```

---

## Function/FB Calls — Named Parameters Only

TIA Portal SCL requires **named parameters** — positional passing is not allowed:

```scl
"FC_RecalcBatchStates"(table := #table);       // Correct — named
// "FC_RecalcBatchStates"(#table);              // WRONG — "not matching num of params"

"FC_AgeDays"(dtStart := #ts1, dtEnd := #ts2);  // Correct — all params named
```

---

## FOR Loop

```scl
FOR #i := 1 TO 14 DO
    // body
END_FOR;
```

`EXIT` to break out of loop, `RETURN` to exit function.
