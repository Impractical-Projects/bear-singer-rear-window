# COBOL Programs Quick Reference Guide

This document provides a quick reference for all COBOL programs in the repository.

---

## Course #2 - Learning COBOL Programs

### Basic File Processing

| Program | Purpose | Key Features | Complexity |
|---------|---------|--------------|------------|
| **CBL0001** | Basic file I/O demonstration | Sequential read/write, simple record processing | ⭐ Beginner |
| **CBL0002** | File processing variations | Alternative approaches to file handling | ⭐ Beginner |
| **CBL0004** | Formatted output with headers | Report generation, date/time handling, headers | ⭐⭐ Beginner+ |

### Data Formatting and Display

| Program | Purpose | Key Features | Complexity |
|---------|---------|--------------|------------|
| **CBL0005** | Advanced formatting | Complex output formatting patterns | ⭐⭐ Intermediate |
| **CBL0006** | Data manipulation | Record transformation and editing | ⭐⭐ Intermediate |
| **CBL0007** | String handling | Text manipulation operations | ⭐⭐ Intermediate |

### Arithmetic and Calculations

| Program | Purpose | Key Features | Complexity |
|---------|---------|--------------|------------|
| **CBL0008** | Totaling and accumulation | COMPUTE, arithmetic operations, trailer records | ⭐⭐ Intermediate |
| **CBL0009** | More arithmetic operations | Additional calculation examples | ⭐⭐ Intermediate |
| **CBL0010** | COMP-3 usage demonstration | Packed-decimal format, efficient arithmetic | ⭐⭐ Intermediate |

### Additional Examples

| Program | Purpose | Key Features | Complexity |
|---------|---------|--------------|------------|
| **CBL0011** | Complex processing | Multiple operations combined | ⭐⭐⭐ Advanced |
| **CBL0012** | Advanced operations | Complex business logic | ⭐⭐⭐ Advanced |
| **CBL0013** | Minimal example | Simple demonstration | ⭐ Beginner |
| **CBL0014** | Minimal example | Simple demonstration | ⭐ Beginner |
| **CBL0033** | Specialized processing | Specific use case example | ⭐⭐ Intermediate |
| **CBL006A** | Variant processing | Alternative approach to CBL0006 | ⭐⭐ Intermediate |
| **CBLC1** | Consolidation example | Combining multiple concepts | ⭐⭐⭐ Advanced |
| **ADDAMT** | Amount calculation | Financial calculations | ⭐⭐ Intermediate |

---

## Course #3 - Advanced Topics

### Database Integration Programs

| Program | Purpose | SQL Operations | Complexity |
|---------|---------|----------------|------------|
| **CBLDB21** | List all accounts | CURSOR (SELECT *), FETCH loop | ⭐⭐⭐ Advanced |
| **CBLDB22** | Query by surname | 2 CURSORs, parameterized WHERE clause, file input | ⭐⭐⭐⭐ Expert |
| **CBLDB23** | Query by state | 2 CURSORs, parameterized WHERE on ADDRESS3 | ⭐⭐⭐⭐ Expert |

### Debugging Challenge

| Program | Issue | Solution | Learning Goal |
|---------|-------|----------|---------------|
| **CBL0106** | Array overflow bug | Index starts at 1, incremented after use | Identify off-by-one errors |
| **CBL0106C** | Fixed version | Index starts at 0, incremented before use, bounds checking | Defensive programming |

---

## Course #4 - Testing

| Program | Test Subject | Test Data | Expected Outcome |
|---------|--------------|-----------|------------------|
| **EMPPAY** | Employee payroll calculation | Embedded test data (19 hours @ $23.50) | Overtime & monthly pay calculations |
| **DEPTPAY** | Department salary averaging | Embedded test data (19 employees, $111,111.11 total) | Average salary per employee |

---

## Program Patterns and Templates

### Standard Sequential File Processing Pattern

```cobol
PROCEDURE DIVISION.
    OPEN-FILES.
        OPEN INPUT  ACCT-REC.
        OPEN OUTPUT PRINT-LINE.
    
    READ-NEXT-RECORD.
        PERFORM READ-RECORD
        PERFORM UNTIL LASTREC = 'Y'
            PERFORM PROCESS-RECORD
            PERFORM READ-RECORD
        END-PERFORM.
    
    CLOSE-STOP.
        CLOSE ACCT-REC.
        CLOSE PRINT-LINE.
        GOBACK.
    
    READ-RECORD.
        READ ACCT-REC
            AT END MOVE 'Y' TO LASTREC
        END-READ.
```

### DB2 Cursor Processing Pattern

```cobol
PROCEDURE DIVISION.
    LIST-ALL.
        EXEC SQL OPEN CUR1 END-EXEC.
        IF SQLCODE NOT = 0 THEN
            PERFORM SQL-ERROR-HANDLING
        END-IF
        
        EXEC SQL FETCH CUR1 INTO :CUSTOMER-RECORD END-EXEC.
        PERFORM PRINT-AND-GET1
            UNTIL SQLCODE IS NOT EQUAL TO ZERO.
        
        IF SQLCODE NOT = 100 THEN
            PERFORM SQL-ERROR-HANDLING
        END-IF
        
        EXEC SQL CLOSE CUR1 END-EXEC.
        IF SQLCODE NOT = 0 THEN
            PERFORM SQL-ERROR-HANDLING
        END-IF.
```

---

## Common Data Structures

### Account Record Structure (Standard)

```cobol
01  ACCT-FIELDS.
    05  ACCT-NO            PIC X(8).          * 8-char account ID
    05  ACCT-LIMIT         PIC S9(7)V99 COMP-3.  * Credit limit
    05  ACCT-BALANCE       PIC S9(7)V99 COMP-3.  * Current balance
    05  LAST-NAME          PIC X(20).         * Last name
    05  FIRST-NAME         PIC X(15).         * First name
    05  CLIENT-ADDR.                          * Address group
        10  STREET-ADDR    PIC X(25).
        10  CITY-COUNTY    PIC X(20).
        10  USA-STATE      PIC X(15).
    05  RESERVED           PIC X(7).
    05  COMMENTS           PIC X(50).
```

### Output Record Structure (Report)

```cobol
01  PRINT-REC.
    05  ACCT-NO-O          PIC X(8).
    05  FILLER             PIC X(02) VALUE SPACES.
    05  LAST-NAME-O        PIC X(20).
    05  FILLER             PIC X(02) VALUE SPACES.
    05  ACCT-LIMIT-O       PIC $$,$$$,$$9.99.  * Edited format
    05  FILLER             PIC X(02) VALUE SPACES.
    05  ACCT-BALANCE-O     PIC $$,$$$,$$9.99.  * Edited format
    05  FILLER             PIC X(02) VALUE SPACES.
```

---

## Key Business Rules Summary

### Account Processing
- **Account Numbers**: 8-character alphanumeric
- **Limits/Balances**: Maximum $9,999,999.99
- **Data Format**: COMP-3 (packed decimal) for efficiency

### Overlimit Detection
- **Rule**: Account is overlimit when BALANCE > LIMIT
- **Storage**: Array with bounds checking (max 20 accounts in fixed version)

### Employee Payroll (EMPPAY)
- **Overtime**: 25% for 40+ hours, 50% for 50+ hours
- **Monthly Bonus**: 50% for >150 hours/month
- **Weekly Pay**: Hours × Rate × (1 + OT Rate)
- **Monthly Pay**: Weekly × 4 × (1 + Reward)

### Department Salary (DEPTPAY)
- **Average**: Total Salaries ÷ Number of Employees

### Database Queries
- **Query All**: Input = `'*'` triggers SELECT * (no WHERE clause)
- **Query Specific**: Input value used in WHERE clause
- **Error Handling**: SQLCODE 0=success, 100=no data, other=error

---

## Data Type Reference

| PIC Clause | Type | Size | Usage | Example |
|------------|------|------|-------|---------|
| `X(n)` | Alphanumeric | n bytes | Names, IDs | `PIC X(20)` |
| `9(n)` | Numeric display | n bytes | Display numbers | `PIC 9(7)` |
| `S9(n)V99` | Signed decimal | n+2 digits | Amounts with sign | `PIC S9(7)V99` |
| `COMP-3` | Packed decimal | (n+1)/2 bytes | Efficient arithmetic | `PIC S9(7)V99 COMP-3` |
| `$$,$$$,$$9.99` | Edited numeric | Variable | Report output | Displays with $ and commas |

---

## File/Dataset Naming Conventions

| Logical Name | DDNAME | Dataset | Purpose |
|--------------|--------|---------|---------|
| ACCT-REC | ACCTREC | `&SYSUID..DATA` | Input account records |
| PRINT-LINE | PRTLINE | SYSOUT | Output reports |
| RECIN | RECIN | `&SYSUID..DATA` | Input parameters (DB2 programs) |
| CARDIN | CARDIN | `&SYSUID..DATA` | Card input (DB2 programs) |
| REPOUT | REPORT | SYSOUT | DB2 query results |

---

## Error Codes Reference

### File I/O Status Codes
- `00` - Successful completion
- `10` - End of file
- `30` - Permanent error
- `35` - File not found

### SQL Return Codes
- `0` - Successful execution
- `100` - No data found (normal end of result set)
- `+100` - Row not found or end of data
- `-803` - Duplicate key violation
- `-904` - Resource unavailable
- `-911` - Deadlock or timeout

### Program Return Codes
- `0` - Successful completion
- `4` - Warning
- `8` - Error
- `12` - Severe error
- `16` - Critical error
- `1000` - SQL error (custom convention in these programs)

---

## Compilation and Execution

### Standard COBOL Compilation
```jcl
//COMPILE  EXEC IGYWCL,MBR=programname
```

### DB2 COBOL Compilation
```jcl
//COMPILE  EXEC DB2CBL,MBR=programname,PARM=('SQL,CODEPAGE(1047)')
//BIND.SYSTSIN  DD *
 DSN SYSTEM(DBCG)
 BIND PLAN(&SYSUID) PKLIST(&SYSUID..*) MEMBER(programname)
      ACT(REP) ISO(CS) ENCODING(EBCDIC)
/*
```

### Execution
```jcl
//EXECUTE  EXEC PGM=programname
//STEPLIB  DD DISP=SHR,DSN=&SYSUID..LOAD
//ACCTREC  DD DISP=SHR,DSN=&SYSUID..DATA
//PRTLINE  DD SYSOUT=*
```

---

## Common Verbs and Operations

| Verb | Purpose | Example |
|------|---------|---------|
| `MOVE` | Copy data | `MOVE ACCT-NO TO ACCT-NO-O` |
| `READ` | Read file record | `READ ACCT-REC AT END ...` |
| `WRITE` | Write file record | `WRITE PRINT-REC` |
| `OPEN` | Open file | `OPEN INPUT ACCT-REC` |
| `CLOSE` | Close file | `CLOSE ACCT-REC` |
| `PERFORM` | Execute paragraph | `PERFORM READ-RECORD` |
| `COMPUTE` | Arithmetic | `COMPUTE TOTAL = A + B` |
| `ADD` | Addition | `ADD 1 TO COUNTER` |
| `IF` | Conditional | `IF BALANCE > LIMIT` |
| `DISPLAY` | Console output | `DISPLAY 'Error occurred'` |
| `GOBACK` | Return to caller | `GOBACK` |
| `STOP RUN` | Terminate program | `STOP RUN` |

---

## Useful Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `CURRENT-DATE` | Get system date/time | `MOVE FUNCTION CURRENT-DATE TO WS-DATE` |
| `TRIM` | Remove trailing spaces | `FUNCTION TRIM(field, TRAILING)` |
| `UPPER-CASE` | Convert to uppercase | `FUNCTION UPPER-CASE(field)` |
| `LENGTH` | Get field length | `FUNCTION LENGTH(field)` |

---

## Document Information

**Version**: 1.0  
**Created**: 2026-01-13  
**Purpose**: Quick reference for COBOL programs in the course  
**Related Documents**:
- COBOL-CODEBASE-ANALYSIS.md (detailed analysis)
- diagrams/ARCHITECTURE.md (visual diagrams)
