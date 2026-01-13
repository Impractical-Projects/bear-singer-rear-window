# Edge Cases and Boundaries Documentation

## Overview

This document identifies and documents critical boundaries, edge cases, and data flow constraints across all COBOL programs in the repository. Understanding these boundaries is essential for testing, validation, and preventing runtime errors.

**Document Purpose**: Document boundaries and edge cases for review  
**Status**: Review-ready  
**Last Updated**: 2026-01-13  
**Code Changes**: None (documentation only)

---

## Table of Contents

1. [Data Type Boundaries](#data-type-boundaries)
2. [Array and Table Limits](#array-and-table-limits)
3. [Arithmetic Boundaries](#arithmetic-boundaries)
4. [File Processing Boundaries](#file-processing-boundaries)
5. [Database Query Boundaries](#database-query-boundaries)
6. [Logic Boundary Conditions](#logic-boundary-conditions)
7. [Resource and System Limits](#resource-and-system-limits)

---

## Data Type Boundaries

### COMP-3 (Packed Decimal) Fields

**Definition**: `PIC S9(7)V99 COMP-3`  
**Used in**: ACCT-LIMIT, ACCT-BALANCE (all Course #2 programs)

#### Physical Characteristics
- **Storage**: 5 bytes (packed BCD format)
- **Digits**: 7 integer digits + 2 decimal places
- **Signed**: Yes (S = signed)

#### Boundaries

| Boundary | Value | Binary Representation | Notes |
|----------|-------|----------------------|-------|
| **Maximum Positive** | +9,999,999.99 | 0x999999999C | Largest credit limit/balance |
| **Minimum Negative** | -9,999,999.99 | 0x999999999D | Largest negative balance |
| **Zero** | 0.00 | 0x000000000C | Neutral value |
| **Smallest Positive** | +0.01 | 0x000000001C | One cent |
| **Largest Negative** | -0.01 | 0x000000001D | Negative one cent |

#### Edge Cases to Test

```cobol
* Test Case 1: Maximum positive value
MOVE 9999999.99 TO ACCT-LIMIT
Expected: Display as "$9,999,999.99"

* Test Case 2: Overflow attempt (would cause ABEND)
MOVE 10000000.00 TO ACCT-LIMIT        * ⚠️ EXCEEDS LIMIT
Expected: Overflow error, possible ABEND SOC7

* Test Case 3: Negative balance (overdraft)
MOVE -5000.00 TO ACCT-BALANCE
Expected: Valid, displays as "    -$5,000.00"

* Test Case 4: Zero values
MOVE 0.00 TO ACCT-LIMIT
MOVE 0.00 TO ACCT-BALANCE
Expected: Both display as "$0.00"

* Test Case 5: Precision (two decimal places)
MOVE 123.456 TO ACCT-BALANCE          * 3 decimal places input
Expected: Truncated or rounded to 123.46 (2 decimals)
```

#### Arithmetic Overflow Scenarios

**CBL0008/CBL0010 Accumulation**:
```cobol
01  TLIMIT   PIC S9(9)V99 COMP-3.      * Max: 999,999,999.99
```

**Edge Case**:
```
Given: TLIMIT = 950,000,000.00
When: Adding account with ACCT-LIMIT = 60,000,000.00
Then: Sum = 1,010,000,000.00
But: Maximum is 999,999,999.99
Result: ⚠️ OVERFLOW - SOC7 ABEND or wraparound
```

**⚠️ No overflow protection exists in current programs**

---

### Alphanumeric Fields

#### ACCT-NO (Account Number)

**Definition**: `PIC X(8)`

| Boundary | Value | Valid? | Notes |
|----------|-------|--------|-------|
| **Empty** | "        " (8 spaces) | ❓ | No validation prevents this |
| **Partial** | "123     " (5 chars + 3 spaces) | ❓ | No length validation |
| **Maximum** | "12345678" | ✅ | Full 8 characters |
| **Overflow** | "123456789" (9 chars) | ❌ | Truncated to 8, data loss |
| **Special chars** | "ABC-1234" | ✅ | Alphanumeric allows all |
| **Numeric only** | "12345678" | ✅ | Valid, but no enforcement |

#### Name Fields

**LAST-NAME**: `PIC X(20)`  
**FIRST-NAME**: `PIC X(15)`

| Edge Case | Example | Behavior |
|-----------|---------|----------|
| **Single character** | "X" (19 spaces) | Valid, right-padded with spaces |
| **Maximum length** | "VanDerBeekJohnson" (20 chars) | Fully used |
| **Overflow** | "VanDerBeekJohnsonIII" (23 chars) | ⚠️ Truncated to 20, data loss |
| **Empty** | "                    " (20 spaces) | No validation prevents |
| **Special chars** | "O'Brien-Smith" | Valid, allows hyphens/apostrophes |

---

### USA-STATE Field

**Definition**: `PIC X(15)`  
**Used in**: Virginia check (CBL0106), State query (CBLDB23)

#### Special Values

| Value | Program | Usage |
|-------|---------|-------|
| "Virginia" | CBL0106/C | Specific state check (line 189/198) |
| "California" | CBLDB23 | Example query value |
| "*" | CBLDB23 | Wildcard - retrieve all records |
| "" (empty) | N/A | ❓ No validation, undefined behavior |

#### Boundary Tests

```cobol
* Test Case 1: Exact match "Virginia"
IF USA-STATE = 'Virginia'              * Case-sensitive!
Expected: TRUE only if exact match (capital V)

* Test Case 2: Case variation
USA-STATE = "virginia" (lowercase)
Expected: FALSE - COBOL is case-sensitive

* Test Case 3: Partial match
USA-STATE = "Virgin" (6 chars + 9 spaces)
Expected: FALSE - not equal to "Virginia"

* Test Case 4: Overflow
USA-STATE = "VirginiaCommonwealth" (20 chars)
Expected: Truncated to "VirginiaCommonw" (15 chars)
Result: Does not match "Virginia"
```

---

## Array and Table Limits

### OVERLIMIT Array (CBL0106 vs CBL0106C)

#### CBL0106.cbl (Buggy Version)

**Definition**: Line 51-58
```cobol
01 OVERLIMIT.
   03 FILLER OCCURS 5 TIMES.           * ⚠️ Only 5 elements!
       05  OL-ACCT-NO            PIC X(8).
       05  OL-ACCT-LIMIT         PIC S9(7)V99 COMP-3.
       05  OL-ACCT-BALANCE       PIC S9(7)V99 COMP-3.
       05  OL-LASTNAME           PIC X(20).
       05  OL-FIRSTNAME          PIC X(15).
```

**Element Size**: 56 bytes per element  
**Total Size**: 5 × 56 = 280 bytes

**Boundaries**:

| Subscript | Valid? | Result |
|-----------|--------|--------|
| 0 | ❌ | Invalid, COBOL arrays start at 1 |
| 1 | ✅ | Valid, first element |
| 2-5 | ✅ | Valid elements |
| 6 | ❌ | **Buffer overflow** - undefined behavior |
| 7+ | ❌ | **Serious overflow** - memory corruption |

**Edge Cases**:
```
Scenario 1: Exactly 5 overlimit accounts
Result: Works (barely) - all 5 slots filled

Scenario 2: 6 overlimit accounts
Result: ⚠️ SUB1 becomes 6
        Accessing OVERLIMIT(6) = BUFFER OVERFLOW
        May ABEND or corrupt adjacent memory

Scenario 3: 10 overlimit accounts
Result: ⚠️ Catastrophic overflow
        Writing to memory beyond array bounds
        Potential SOC4 (protection exception) ABEND
```

#### CBL0106C.cbl (Fixed Version)

**Definition**: Line 53-60
```cobol
01 OVERLIMIT.
   03 FILLER OCCURS 20 TIMES.          * ✅ 20 elements
       05  OL-ACCT-NO            PIC X(8).
       05  OL-ACCT-LIMIT         PIC S9(7)V99 COMP-3.
       05  OL-ACCT-BALANCE       PIC S9(7)V99 COMP-3.
       05  OL-LASTNAME           PIC X(20).
       05  OL-FIRSTNAME          PIC X(15).

05 OVERLIMIT-MAX PIC S9(4) COMP VALUE 20.    * ✅ Bounds check constant
```

**Total Size**: 20 × 56 = 1,120 bytes

**Boundaries with Protection**:

| Subscript | Bounds Check | Result |
|-----------|--------------|--------|
| 0 | SUB1 = 0 at start | Valid initial state |
| 1-20 | IF SUB1 > 20 (FALSE) | ✅ Valid, data stored |
| 21 | IF SUB1 > 20 (TRUE) | ✅ **Graceful failure**: Display error, RETURN-CODE=1000, STOP RUN |
| 22+ | Never reached | Protected by check at 21 |

**Edge Cases**:
```
Scenario 1: Exactly 20 overlimit accounts
Result: ✅ All 20 slots filled, SUB1 = 20, program succeeds

Scenario 2: 21 overlimit accounts
Result: ✅ First 20 stored, 21st triggers:
        DISPLAY 'OVERFLOW TABLE OVERLIMIT'
        MOVE 1000 TO RETURN-CODE
        STOP RUN
        (Graceful termination, no corruption)

Scenario 3: 0 overlimit accounts
Result: ✅ SUB1 remains 0
        IF SUB1 = 0 displays "No Accounts Overlimit"
```

---

### ERROR-TEXT Array (DB2 Programs)

**Used in**: CBLDB21, CBLDB22, CBLDB23

**Definition**:
```cobol
01  ERROR-TEXT-LEN PIC S9(9) COMP VALUE +960.
01  ERROR-MESSAGE.
    05  ERROR-TEXT PIC X(120) OCCURS 8 TIMES.
```

**Boundaries**:
- **Array Size**: 8 elements
- **Element Size**: 120 bytes each
- **Total Size**: 960 bytes
- **Accessed via**: ERROR-INDEX FROM 1 BY 1 UNTIL ERROR-INDEX > 8

**Edge Cases**:
```
Normal case: DSNTIAR returns 1-3 lines of error text
Edge case: DSNTIAR returns 8 lines (fills entire array)
Overflow: DSNTIAR could theoretically return >8 lines
Protection: Loop checks ERROR-TEXT(ERROR-INDEX) = SPACES to stop early
```

---

## Arithmetic Boundaries

### Division by Zero Risk

#### DEPTPAY.CBL - Department Salary Averaging

**Location**: AVERAGE-SALARY paragraph

```cobol
COMPUTE DEPT-AVG-SALARY = DEPT-TOTAL-SALARIES / DEPT-NBR-EMPS
```

**Boundary Condition**:

| DEPT-NBR-EMPS | DEPT-TOTAL-SALARIES | Result |
|---------------|---------------------|--------|
| 19 | 111,111.11 | 5,848.48 ✅ (normal) |
| 1 | 50,000.00 | 50,000.00 ✅ (valid edge case) |
| **0** | **0.00** | **⚠️ DIVISION BY ZERO SOC7 ABEND** |
| **0** | **100.00** | **⚠️ DIVISION BY ZERO SOC7 ABEND** |

**No protection exists** - program assumes DEPT-NBR-EMPS is always > 0

**Should Add**:
```cobol
IF DEPT-NBR-EMPS = 0 THEN
    MOVE 0 TO DEPT-AVG-SALARY
    DISPLAY 'Warning: Department has no employees'
ELSE
    COMPUTE DEPT-AVG-SALARY = DEPT-TOTAL-SALARIES / DEPT-NBR-EMPS
END-IF
```

---

### COMPUTE Overflow

**CBL0008 Accumulation**:
```cobol
COMPUTE TLIMIT = TLIMIT + ACCT-LIMIT END-COMPUTE
```

**Scenario**:
```
Initial: TLIMIT = 990,000,000.00
Adding: ACCT-LIMIT = 20,000,000.00
Result: 1,010,000,000.00
But: TLIMIT is PIC S9(9)V99 COMP-3 (max 999,999,999.99)
Outcome: ⚠️ OVERFLOW - SOC7 ABEND or undefined
```

**No overflow detection** in any accumulation logic.

---

### Multiplication Overflow

**EMPPAY.CBL - Weekly Pay Calculation**:
```cobol
COMPUTE EMP-PAY-WEEK = (EMP-HOURS * EMP-HOURLY-RATE) * (1 + EMP-OT-RATE)
```

**EMP-PAY-WEEK**: `PIC 9(7)V99` (max 9,999,999.99)

**Edge Cases**:

| EMP-HOURS | EMP-HOURLY-RATE | EMP-OT-RATE | Calculation | Result |
|-----------|-----------------|-------------|-------------|--------|
| 40 | 23.50 | 0.25 | 40 × 23.50 × 1.25 = 1,175.00 | ✅ Valid |
| 999 | 999.99 | 0.50 | 999 × 999.99 × 1.50 = 1,498,350.15 | ⚠️ Overflow (>9,999,999.99) |
| 168 | 500.00 | 0.50 | 168 × 500 × 1.50 = 126,000.00 | ✅ Valid |

**EMP-PAY-MONTH**: `PIC 9(7)V99` (max 9,999,999.99)

```cobol
COMPUTE EMP-PAY-MONTH = (EMP-PAY-WEEK * 4) * (1 + EMP-REWARD)
```

**Overflow Example**:
```
EMP-PAY-WEEK = 2,000,000.00 (already high)
Calculation: 2,000,000 × 4 × 1.50 = 12,000,000.00
Result: ⚠️ Exceeds 9,999,999.99 - OVERFLOW
```

---

## File Processing Boundaries

### Record Length Constraints

**ACCT-REC Record**: Total 170 bytes

**Field Layout**:
```cobol
05  ACCT-NO            PIC X(8).         * Bytes 1-8
05  ACCT-LIMIT         PIC S9(7)V99 COMP-3.  * Bytes 9-13 (5 bytes)
05  ACCT-BALANCE       PIC S9(7)V99 COMP-3.  * Bytes 14-18 (5 bytes)
05  LAST-NAME          PIC X(20).        * Bytes 19-38
05  FIRST-NAME         PIC X(15).        * Bytes 39-53
05  STREET-ADDR        PIC X(25).        * Bytes 54-78
05  CITY-COUNTY        PIC X(20).        * Bytes 79-98
05  USA-STATE          PIC X(15).        * Bytes 99-113
05  RESERVED           PIC X(7).         * Bytes 114-120
05  COMMENTS           PIC X(50).        * Bytes 121-170
```

**Boundary Conditions**:

| Condition | Impact |
|-----------|--------|
| File record < 170 bytes | ⚠️ Read may fail or fields contain garbage |
| File record = 170 bytes | ✅ Correct |
| File record > 170 bytes | ⚠️ Extra data ignored, potential data loss |
| Empty file (0 records) | ✅ Handled via AT END (LASTREC = 'Y') |
| Single record | ✅ Valid - processes 1 record |
| 1,000,000 records | ✅ Sequential processing, no limit |

---

### File System Boundaries

**JCL Dataset Allocation**:
```jcl
//ACCTREC  DD DISP=SHR,DSN=&SYSUID..DATA
```

**Boundaries**:

| Resource | Limit | Impact |
|----------|-------|--------|
| **File not found** | N/A | ⚠️ JCL error, job fails (no file status check in program) |
| **No read permission** | N/A | ⚠️ S013 ABEND (authorization failure) |
| **Dataset in use** | DISP=SHR allows concurrent readers | ✅ Multiple jobs can read |
| **End of volume** | DASD space exhausted | ⚠️ Output file write fails, SOC4 or IEC161I |

**⚠️ No FILE STATUS checking** - all errors handled by JCL/OS, not program.

---

## Database Query Boundaries

### SQLCODE Values

**Standard Return Codes**:

| SQLCODE | Meaning | Program Behavior |
|---------|---------|------------------|
| **0** | Success | ✅ Continue processing |
| **+100** | No data found / EOF | ✅ Normal loop termination |
| **-803** | Duplicate key violation | ❌ Error - terminate with RC=1000 |
| **-904** | Resource unavailable | ❌ Error - terminate with RC=1000 |
| **-911** | Deadlock or timeout | ❌ Error - terminate with RC=1000 |
| **-913** | Deadlock detected | ❌ Error - terminate with RC=1000 |

**Boundary Check** (from all DB2 programs):
```cobol
IF SQLCODE NOT = 0 AND SQLCODE NOT = 100 THEN
    MOVE 1000 TO RETURN-CODE
    STOP RUN
END-IF
```

**Edge Cases**:
- SQLCODE = 0: Success, continue
- SQLCODE = +100: Normal EOF, close cursor
- SQLCODE = +100 after OPEN: Empty result set (valid)
- SQLCODE < 0: Error, display message and terminate

---

### Cursor Result Set Size

**CBLDB21 - SELECT * Query**:

| Result Set Size | Behavior | Performance |
|-----------------|----------|-------------|
| 0 records | SQLCODE=100 immediately, no loop | Fast |
| 1 record | Fetch once, then SQLCODE=100 | Fast |
| 1,000 records | Fetch 1,000 times sequentially | Moderate |
| 100,000 records | Fetch 100,000 times sequentially | Slow |
| 1,000,000 records | ⚠️ Very long runtime, but will complete | Very slow |

**No pagination or LIMIT clause** - processes entire result set.

---

### Parameterized Query Boundaries

**CBLDB22 - Surname Query**:
```cobol
EXEC SQL DECLARE CUR2 CURSOR FOR
    SELECT * FROM Z#####T
    WHERE SURNAME = :LNAME
END-EXEC.
```

**LNAME Boundaries**:

| LNAME Value | Behavior |
|-------------|----------|
| "Smith" | Retrieves all SURNAME = "Smith" (exact match) |
| "smith" | ❓ Case-sensitive (depends on DB2 collation) |
| "Sm" | No match unless SURNAME = "Sm           " (exact 20 chars) |
| "Smith            " (20 spaces) | Match if SURNAME has trailing spaces |
| "" (empty string) | Match records where SURNAME = empty |
| "*" | ✅ Special case - triggers SELECT * (no WHERE) |
| "Smith' OR '1'='1" | ✅ **SQL Injection Protected** - treated as literal string |

---

## Logic Boundary Conditions

### EMPPAY.CBL - Overtime Rate Logic

**Code**: Lines 32-37
```cobol
IF  EMP-HOURS >= 40
    MOVE .25 TO  EMP-OT-RATE
ELSE IF EMP-HOURS >= 50
    MOVE .50 TO EMP-OT-RATE
ELSE
    MOVE ZERO TO EMP-OT-RATE.
```

**Boundary Table**:

| EMP-HOURS | Condition Path | EMP-OT-RATE | Expected | Status |
|-----------|----------------|-------------|----------|--------|
| 0 | Else | 0.00 | 0.00 | ✅ |
| 1-39 | Else | 0.00 | 0.00 | ✅ |
| **40** (boundary) | IF >= 40 (TRUE) | **0.25** | 0.25 | ✅ |
| 41-49 | IF >= 40 (TRUE) | 0.25 | 0.25 | ✅ |
| **50** (boundary) | IF >= 40 (TRUE) | **0.25** | **0.50** | ❌ **BUG** |
| 51-999 | IF >= 40 (TRUE) | 0.25 | 0.50 | ❌ **BUG** |

**Critical Boundary**: 50 hours is where logic fails

---

### EMPPAY.CBL - Monthly Reward Logic

**Code**: Lines 42-45
```cobol
IF  EMP-HOURS > 150
    MOVE .50 TO  EMP-REWARD
ELSE
    MOVE ZERO TO EMP-REWARD.
```

**Boundary Table**:

| EMP-HOURS | Condition | EMP-REWARD | Notes |
|-----------|-----------|------------|-------|
| 0-149 | FALSE | 0.00 | No bonus |
| **150** (boundary) | **FALSE** (150 is NOT > 150) | **0.00** | **No bonus at exactly 150** |
| 151+ | TRUE | 0.50 | 50% bonus |

**Critical Boundary**: Exactly 150 hours gets no bonus (> not >=)

---

### CBL0106/C - Virginia State Check

**Code**: CBL0106 Line 189, CBL0106C Line 198
```cobol
IF USA-STATE = 'Virginia' THEN
    ADD 1 TO VIRGINIA-CLIENTS
END-IF.
```

**Boundary Conditions**:

| USA-STATE Value | Comparison | Match? | Count Incremented? |
|-----------------|------------|--------|-------------------|
| "Virginia" (exact) | = 'Virginia' | ✅ YES | ✅ Yes |
| "virginia" (lowercase) | = 'Virginia' | ❌ NO | No (case-sensitive) |
| "VIRGINIA" (uppercase) | = 'Virginia' | ❌ NO | No (case-sensitive) |
| "Virginia       " (with trailing spaces) | = 'Virginia' | ❓ Depends on padding | Possibly yes |
| "VA" | = 'Virginia' | ❌ NO | No |
| "Virgin" | = 'Virginia' | ❌ NO | No |

**Case Sensitivity**: COBOL comparisons are **case-sensitive** by default.

---

## Resource and System Limits

### JCL Region Size

**Typical JCL**:
```jcl
//JOBNAME  JOB  (ACCT),'PROGRAMMER',REGION=4M
```

**Memory Boundaries**:

| Region Size | Program Size | Arrays | Status |
|-------------|--------------|--------|--------|
| 1M | Small programs | None | ✅ Sufficient |
| 2M | Medium programs | OVERLIMIT(5) | ✅ Sufficient |
| 4M | Large programs | OVERLIMIT(20) | ✅ Sufficient |
| < 1M | Any | Any | ⚠️ May fail with SOC4 |

---

### DB2 Connection Limits

**CBLDB21/22/23 Resource Usage**:

| Resource | Limit | Impact |
|----------|-------|--------|
| **Cursors** | 2 per program (CUR1, CUR2) | ✅ Well within limits |
| **DB2 threads** | 1 per program execution | ✅ Released at STOP RUN |
| **Result set memory** | Depends on row count | ⚠️ Large result sets slow |
| **Lock timeout** | DB2 IRLM setting | ⚠️ Concurrent access may timeout |

---

### VSAM/Sequential File Limits

**Dataset Organization**:

| Type | Max Records | Max Size | Access Method |
|------|-------------|----------|---------------|
| **PS (Physical Sequential)** | Unlimited* | Volume capacity | Sequential only |
| **VSAM KSDS** | Billions | Volume capacity | Keyed/sequential |
| **VSAM ESDS** | Unlimited* | Volume capacity | Sequential only |

*Practical limits based on DASD capacity and program runtime

**ACCT-REC Processing**:
- **Record Size**: 170 bytes
- **10,000 records**: 1.7 MB (fast)
- **1,000,000 records**: 170 MB (moderate)
- **10,000,000 records**: 1.7 GB (slow but feasible)

---

## Testing Boundary Conditions

### Recommended Test Matrix

| Boundary Type | Test Values | Expected Outcome |
|---------------|-------------|------------------|
| **Numeric minimum** | 0, -0.01, minimum COMP-3 | Valid or error |
| **Numeric maximum** | 9,999,999.99, 10,000,000.00 | Valid or overflow |
| **Array lower bound** | Index 0, 1 | Error or valid |
| **Array upper bound** | Index max, max+1 | Valid or overflow |
| **String empty** | "", spaces | Valid or error |
| **String max length** | Exactly field size | Valid |
| **String overflow** | Field size + 1 | Truncation |
| **Division edge** | Divisor = 0, 1 | Error or valid |
| **Conditional boundary** | hours = 39, 40, 41, 49, 50, 51 | Verify correct branch |
| **File empty** | 0 records | Handled gracefully |
| **File single** | 1 record | Processed correctly |
| **DB2 empty result** | SQLCODE = 100 immediately | Loop not entered |
| **SQL error** | SQLCODE < 0 | Display error, RC=1000 |

---

## Document Metadata

**Version**: 1.0  
**Created**: 2026-01-13  
**Purpose**: Document edge cases and boundaries for testing  
**Programs Analyzed**: All 28 COBOL programs  
**Approach**: Boundary analysis, no code changes  
**Status**: Review-ready ✅

---

## Related Documents

- [TEST-CASES.md](./TEST-CASES.md) - Comprehensive test cases
- [BEHAVIORAL-ANALYSIS.md](./BEHAVIORAL-ANALYSIS.md) - Similar logic differences
- [COBOL-CODEBASE-ANALYSIS.md](./COBOL-CODEBASE-ANALYSIS.md) - Full analysis
- [QUICK-REFERENCE.md](./QUICK-REFERENCE.md) - Quick lookup
- [DOCUMENTATION-INDEX.md](./DOCUMENTATION-INDEX.md) - Documentation index
