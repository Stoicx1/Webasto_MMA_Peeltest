# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

TIA Portal SCL (Structured Control Language) project for extending the MMA production line peel testing functionality at Webasto.

**Process Documentation:** See `claude-summary-2026-02-05.md` for detailed process description.

## Key Peel Test Concepts

- **PTc (Peeltest completely)** - Full roof build, once per new glass batch
- **PTs (Peeltest per section)** - Sectioned testing, same roof reused across cycles
- **Batch tracking** - Last 7 batches per type (3 ACTIVE + 4 DISABLED), managed centrally in FAA1
- **Section management** - Random start sector, sequential usage, wrap-around logic

## Critical Stations

| Station | Role |
|---------|------|
| FA20 | Batch registration, birth label printing, PT creation |
| FA130 | PT entry to finish line, section assignment, usage tracking |
| FA131 | Virtual station for "last roof before PT" MES data |
| FA230-260 | Section-specific robot programs |
| FA330 | PT exit to NOK rack |

## MES Process Values

Key values PLC must read/write:

**FA20:**
- `Batchnumber` - Glass batch number from Hexin (VDA4994 label)
- `Class-ID` - Written on PT birth label, distinguishes PTc/PTs

**FA130:**
- `Start sector of PTs` - Random initial sector (must be identical in FA130 and FA131)
- `Number of usage of PTs` - Pass counter (must not exceed total sections for type)
- `Section of PT to be used` - Current active section (start + count - 1, wraps around)

**FA131:**
- `Last roof before peeltest or typechange or Red Rabbit?` - ok/nok flag
- `Type of next PT or roof or red rabbit` - Upcoming roof type
- `Class-ID of next roof` - TR1 from birth label
- `Section of next PT to be used` - Section number for the upcoming PTs

## TIA Portal SCL Conventions

### File Types
- `.scl` - SCL source files (Structured Control Language)
- `.db` - Data Block exports
- `.udt` - User-Defined Type exports
- `.xml` - TIA Portal XML exports

### Code Structure
SCL code typically follows IEC 61131-3 structured text conventions:
- **OB (Organization Blocks)** - Main program cycle, startup, interrupts
- **FB (Function Blocks)** - Reusable blocks with instance data
- **FC (Functions)** - Stateless functions
- **DB (Data Blocks)** - Global and instance data storage
- **UDT (User-Defined Types)** - Custom data structures

### Naming Conventions
- Function blocks: `FB_<Name>` (e.g., `FB_PeelTest`)
- Functions: `FC_<Name>` (e.g., `FC_Calculate`)
- Data blocks: `DB_<Name>` (e.g., `DB_TestResults`)
- UDTs: `UDT_<Name>` (e.g., `UDT_TestData`)
- Variables: use descriptive names with prefixes indicating scope/type

### SCL Syntax Notes
- Comments: `//` for single line, `(* *)` for multi-line
- Regions: `REGION <name> ... END_REGION` for code organization
- Arrays are 1-based by default in Siemens PLCs
- Use `#` prefix for local variables in FB/FC
- Use `"DBName".variable` for global DB access
