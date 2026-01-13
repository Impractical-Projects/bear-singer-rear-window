# COBOL Codebase Analysis and Documentation

## Executive Summary

This repository contains a comprehensive COBOL Programming Course developed by the Open Mainframe Project, consisting of four courses ranging from beginner to advanced topics. The codebase includes 7 COBOL programs, supporting JCL (Job Control Language) files, and extensive course materials demonstrating various COBOL programming concepts on z/OS with DB2 database integration.

**Purpose**: Educational training materials for COBOL programming on mainframe systems  
**Target Environment**: z/OS 2.4 with Enterprise COBOL v6.3 and DB2 for z/OS 12  
**License**: CC-BY-4.0 (Creative Commons Attribution)

---

## Repository Structure

```
bear-singer-rear-window/
├── COBOL Programming Course #1 - Getting Started/
│   ├── Documentation and images
│   └── Introductory materials
├── COBOL Programming Course #2 - Learning COBOL/
│   ├── Labs/cbl/          (18 COBOL programs - .cobol extension)
│   ├── Labs/jcl/          (JCL scripts for compilation/execution)
│   ├── Labs/data/         (Test data files)
│   └── Labs/jclproc/      (Cataloged procedures)
├── COBOL Programming Course #3 - Advanced Topics/
│   ├── Labs/cbl/          (3 COBOL programs - DB2 integration)
│   ├── Labs/jcl/          (JCL for DB2 operations)
│   ├── Challenges/Debugging/cbl/  (2 debugging exercises)
│   └── Challenges/Debugging/jcl/
└── COBOL Programming Course #4 - Testing/
    └── Labs/cbl/          (2 COBOL testing examples)
```

---

## COBOL Programs Inventory

### Course #2 - Learning COBOL Programs (18 files in Labs/cbl/)

These programs demonstrate progressive COBOL concepts using a banking/financial domain:

1. **CBL0001.cobol** - Basic file I/O
2. **CBL0002.cobol** - File processing variations
3. **CBL0004.cobol** - Formatted output with headers
4. **CBL0005.cobol** - Advanced formatting
5. **CBL0006.cobol** - Data manipulation
6. **CBL0007.cobol** - String handling
7. **CBL0008.cobol** - Arithmetic operations (totaling)
8. **CBL0009.cobol** - More arithmetic
9. **CBL0010.cobol** - Computational data types (COMP-3)
10. **CBL0011.cobol** - Additional operations
11. **CBL0012.cobol** - Complex processing
12. **CBL0013.cobol** - Minimal example
13. **CBL0014.cobol** - Minimal example
14. **CBL0033.cobol** - Specialized processing
15. **CBL006A.cobol** - Variant processing
16. **CBLC1.cobol** - Consolidation example
17. **ADDAMT.cobol** - Amount calculation

### Course #3 - Advanced Topics Programs

#### Database Integration Programs (Labs/cbl/):

1. **CBLDB21.cbl** - List all customer accounts from DB2
2. **CBLDB22.cbl** - Query customers by surname with file input
3. **CBLDB23.cbl** - Query customers by state/address

#### Debugging Challenge Programs (Challenges/Debugging/cbl/):

1. **CBL0106.cbl** - Financial report with array overflow bug
2. **CBL0106C.cbl** - Corrected version with bounds checking

### Course #4 - Testing Programs (Labs/cbl/)

1. **EMPPAY.CBL** - Employee payroll calculation
2. **DEPTPAY.CBL** - Department salary averaging

---

## Program Flow Analysis

### Common Program Structure Pattern

Most COBOL programs in this codebase follow the standard COBOL division structure:

```
IDENTIFICATION DIVISION
    └── Program metadata (PROGRAM-ID, AUTHOR)
    
ENVIRONMENT DIVISION
    └── FILE-CONTROL
        └── SELECT statements (file assignments)
        
DATA DIVISION
    ├── FILE SECTION
    │   └── File record layouts (FD declarations)
    └── WORKING-STORAGE SECTION
        └── Variables, flags, headers, and work areas
        
PROCEDURE DIVISION
    └── Main program logic with paragraph organization
```

### Typical Execution Flow

```
OPEN-FILES
    ↓
WRITE-HEADERS (if report generation)
    ↓
READ-NEXT-RECORD / PROCESS-INPUT
    ↓
    ┌─────────────────┐
    │  PERFORM UNTIL  │
    │  (loop)         │
    │  - PROCESS-DATA │
    │  - CALC-TOTALS  │
    │  - WRITE-RECORD │
    │  - READ-RECORD  │
    └─────────────────┘
    ↓
WRITE-TRAILERS (if totals needed)
    ↓
CLOSE-STOP
    ↓
GOBACK
```

---

## Data Access Patterns

### 1. File-Based Data Access (Course #2 Programs)

**Input Files:**
- `ACCT-REC` - Customer account records (sequential file)
  - Assigned via JCL DDNAME: `ACCTREC`
  - Typical location: `&SYSUID..DATA`

**Output Files:**
- `PRINT-LINE` - Report output (sequential file)
  - Assigned via JCL DDNAME: `PRTLINE`

**Record Structure (ACCT-FIELDS):**
```cobol
01  ACCT-FIELDS.
    05  ACCT-NO            PIC X(8).         * Account number
    05  ACCT-LIMIT         PIC S9(7)V99 COMP-3.  * Credit limit
    05  ACCT-BALANCE       PIC S9(7)V99 COMP-3.  * Current balance
    05  LAST-NAME          PIC X(20).        * Customer last name
    05  FIRST-NAME         PIC X(15).        * Customer first name
    05  CLIENT-ADDR.
        10  STREET-ADDR    PIC X(25).
        10  CITY-COUNTY    PIC X(20).
        10  USA-STATE      PIC X(15).
    05  RESERVED           PIC X(7).
    05  COMMENTS           PIC X(50).
```

**Access Method**: Sequential READ operations with `AT END` condition handling

### 2. Database Access (Course #3 Programs)

**Database**: IBM DB2 for z/OS 12

**Table**: `Z#####T` (Account table - ##### replaced with user ID)

**Schema:**
```sql
ACCTNO     CHAR(8)  NOT NULL
LIMIT      DECIMAL(9,2)
BALANCE    DECIMAL(9,2)
SURNAME    CHAR(20) NOT NULL
FIRSTN     CHAR(15) NOT NULL
ADDRESS1   CHAR(25) NOT NULL
ADDRESS2   CHAR(20) NOT NULL
ADDRESS3   CHAR(15) NOT NULL
RESERVED   CHAR(7)  NOT NULL
COMMENTS   CHAR(50) NOT NULL
```

**SQL Operations Used:**
- `DECLARE CURSOR` - Define result sets
- `OPEN CURSOR` - Activate cursor
- `FETCH` - Retrieve rows
- `CLOSE CURSOR` - Release cursor

**Cursor Patterns:**

1. **CUR1** - Select all records:
   ```cobol
   EXEC SQL DECLARE CUR1 CURSOR FOR
       SELECT * FROM Z#####T
   END-EXEC.
   ```

2. **CUR2** - Parameterized query (by surname):
   ```cobol
   EXEC SQL DECLARE CUR2 CURSOR FOR
       SELECT * FROM Z#####T
       WHERE SURNAME = :LNAME
   END-EXEC.
   ```

3. **CUR2** - Parameterized query (by state):
   ```cobol
   EXEC SQL DECLARE CUR2 CURSOR FOR
       SELECT * FROM Z#####T
       WHERE ADDRESS3 = :STATE
   END-EXEC.
   ```

**SQL Error Handling:**
- SQLCA (SQL Communication Area) included via `EXEC SQL INCLUDE SQLCA`
- SQLCODE checked after each operation (0 = success, 100 = no data, other = error)
- `DSNTIAR` called for error message formatting
- Program terminates with RETURN-CODE 1000 on critical errors

---

## Program Dependencies

### Compilation Dependencies

**Course #2 Programs:**
- COBOL Compiler: Enterprise COBOL v6.3
- No external program calls (standalone programs)
- JCL Procedures: Standard COBOL compile/link/execute

**Course #3 DB2 Programs:**
- COBOL Compiler: Enterprise COBOL v6.3
- DB2 Precompiler required
- DB2 Bind process required
- JCL Procedures:
  - `DB2CBL` - Compile, link-edit, and DB2 binding
  - `DB2JCL` - Execute SQL statements via JCL
  - `DSNUPROC` - DB2 online utility (IBM-supplied)

**External Dependencies:**
- `DSNTIAR` - DB2 error message formatting routine (IBM-supplied)

### Data Dependencies

**File Dependencies:**
- Programs require pre-existing datasets:
  - `&SYSUID..CBL` - COBOL source code
  - `&SYSUID..DATA` - Input data files
  - `&SYSUID..LOAD` - Load modules
  - `&SYSUID..DBRMLIB` - DB2 Database Request Modules

**Database Dependencies:**
- DB2 subsystem (DBCG in examples)
- Table `Z#####T` must exist and be populated
- DB2 plan binding with appropriate authority

### Program Relationships

```
┌─────────────────────────────────────────────┐
│          Learning Progression               │
└─────────────────────────────────────────────┘
         │
         ├─→ Basic File I/O (CBL0001)
         │         ↓
         ├─→ Formatted Output (CBL0004)
         │         ↓
         ├─→ Arithmetic Operations (CBL0008-0010)
         │         ↓
         ├─→ Advanced Processing (CBL0011-0012)
         │
         ├─→ DB2 Integration (CBLDB21-23)
         │         ↓
         ├─→ Error Handling & Debugging (CBL0106/C)
         │         ↓
         └─→ Testing Examples (EMPPAY, DEPTPAY)
```

**Note**: Programs are independent; they do not call each other. Each is a complete executable demonstrating specific concepts.

---

## Business Rules Documentation

### 1. Account Management Rules (Learning COBOL Programs)

**Account Record Processing:**
- Account numbers are 8-character alphanumeric identifiers
- Credit limits and balances use packed-decimal (COMP-3) format for efficiency
- Maximum values: 9,999,999.99 for both limit and balance

**Totaling Rules (CBL0008, CBL0010):**
- All account limits are summed to produce total limit exposure
- All account balances are summed to produce total outstanding balance
- Computations use COMP-3 for arithmetic efficiency
- Display format: `$$$,$$$,$$9.99` (floating dollar sign)

**State Filtering Rules (CBL0106):**
- Virginia residents are counted separately
- Comparison: `IF USA-STATE = 'Virginia'`

### 2. Overlimit Account Detection (CBL0106, CBL0106C)

**Business Rule:**
- An account is "overlimit" when: `ACCT-BALANCE > ACCT-LIMIT`
- Overlimit accounts must be tracked and reported

**Implementation Defect (CBL0106):**
```cobol
* Bug: Array size is 5 but index starts at 1 and is incremented
* AFTER checking overlimit condition, causing potential overflow
01 OVERLIMIT.
   03 FILLER OCCURS 5 TIMES.
      ...
      
IS-OVERLIMIT.
    IF ACCT-LIMIT < ACCT-BALANCE THEN
        MOVE ... TO OL-ACCT-LIMIT(SUB1)    * SUB1 could be > 5
        ...
    END-IF.
    ADD 1 TO SUB1.    * Incremented even if not overlimit
```

**Corrected Implementation (CBL0106C):**
```cobol
* Fix: Array size increased to 20, index incremented BEFORE use,
* and bounds checking added
01 OVERLIMIT.
   03 FILLER OCCURS 20 TIMES.
   
05 OVERLIMIT-MAX PIC S9(4) COMP VALUE 20.

IS-OVERLIMIT.
    IF ACCT-LIMIT < ACCT-BALANCE THEN
        ADD 1 TO SUB1    * Increment first
        IF SUB1 > OVERLIMIT-MAX THEN
            DISPLAY 'OVERFLOW TABLE OVERLIMIT'
            MOVE 1000 TO RETURN-CODE
            STOP RUN
        END-IF
        MOVE ... TO OL-ACCT-LIMIT(SUB1)    * Safe access
```

### 3. Database Query Rules (Advanced Topics)

**CBLDB21 - List All Customers:**
- Retrieves all records from account table
- No filtering criteria
- Sequential cursor processing

**CBLDB22 - Surname Query:**
- Input: File containing surnames (one per record)
- Special value: `'*'` triggers full table retrieval
- Exact match on SURNAME field
- Multiple input records processed sequentially

**CBLDB23 - State-Based Query:**
- Input: File containing state codes
- Special value: `'*'` triggers full table retrieval
- Exact match on ADDRESS3 (state) field
- Use case: Regional reporting

**SQL Error Handling Rules:**
- SQLCODE = 0: Successful operation
- SQLCODE = 100: No data found (expected at end of result set)
- SQLCODE ≠ 0 and ≠ 100: Error condition
  - Error message retrieved via DSNTIAR
  - Program terminates with RETURN-CODE 1000
  - Error location displayed with operation name

### 4. Employee Payroll Rules (EMPPAY)

**Overtime Rate Calculation:**
```cobol
IF EMP-HOURS >= 40
    MOVE .25 TO EMP-OT-RATE    * 25% overtime
ELSE IF EMP-HOURS >= 50
    MOVE .50 TO EMP-OT-RATE    * 50% overtime
ELSE
    MOVE ZERO TO EMP-OT-RATE
```

**Weekly Pay Calculation:**
```cobol
EMP-PAY-WEEK = (EMP-HOURS * EMP-HOURLY-RATE) * (1 + EMP-OT-RATE)
```

**Monthly Reward Calculation:**
```cobol
IF EMP-HOURS > 150
    MOVE .50 TO EMP-REWARD    * 50% bonus
ELSE
    MOVE ZERO TO EMP-REWARD
    
EMP-PAY-MONTH = (EMP-PAY-WEEK * 4) * (1 + EMP-REWARD)
```

**Note**: The overtime logic appears to have a flaw - the conditions should likely use AND logic rather than sequential IF-ELSE, as currently hours >= 50 would never trigger the 50% rate.

### 5. Department Salary Rules (DEPTPAY)

**Average Salary Calculation:**
```cobol
DEPT-AVG-SALARY = DEPT-TOTAL-SALARIES / DEPT-NBR-EMPS
```

**Business Context:**
- Tracks department-level salary information
- Calculates average salary per employee
- Used for departmental budget analysis

---

## Data Flow Diagrams

### Diagram 1: File-Based Processing (Course #2 Programs)

```
┌───────────────┐
│   Input File  │
│  (ACCTREC)    │
│  Sequential   │
│  Account Data │
└───────┬───────┘
        │
        │ READ (sequential)
        ↓
┌─────────────────────────────┐
│   COBOL Program             │
│   ┌─────────────────────┐   │
│   │  Open Files         │   │
│   └──────┬──────────────┘   │
│          ↓                  │
│   ┌─────────────────────┐   │
│   │  Write Headers      │   │
│   └──────┬──────────────┘   │
│          ↓                  │
│   ┌─────────────────────┐   │
│   │  Read Record        │   │
│   └──────┬──────────────┘   │
│          ↓                  │
│   ┌─────────────────────┐   │
│   │  PERFORM UNTIL EOF  │   │
│   │  ┌───────────────┐  │   │
│   │  │ Process Data  │  │   │
│   │  │ Calculate     │  │   │
│   │  │ Format Output │  │   │
│   │  │ Write Record  │  │   │
│   │  │ Read Next     │  │   │
│   │  └───────────────┘  │   │
│   └──────┬──────────────┘   │
│          ↓                  │
│   ┌─────────────────────┐   │
│   │  Write Trailers     │   │
│   └──────┬──────────────┘   │
│          ↓                  │
│   ┌─────────────────────┐   │
│   │  Close Files        │   │
│   └─────────────────────┘   │
└──────────┬──────────────────┘
           │
           │ WRITE
           ↓
┌───────────────────┐
│   Output File     │
│   (PRTLINE)       │
│   Formatted       │
│   Report          │
└───────────────────┘
```

### Diagram 2: DB2 Database Processing (Course #3 Programs)

```
┌──────────────────┐         ┌───────────────────┐
│   Input File     │         │   DB2 Database    │
│   (CARDIN/RECIN) │         │   ┌─────────────┐ │
│   - Surnames     │         │   │ Z#####T     │ │
│   - States       │         │   │ (Accounts)  │ │
│   - "*" for all  │         │   └─────────────┘ │
└────────┬─────────┘         └──────────┬────────┘
         │                              │
         │ READ                         │
         ↓                              │
┌───────────────────────────────────────┼──────────┐
│   COBOL Program with Embedded SQL     │          │
│   ┌──────────────────────┐            │          │
│   │  Open Files          │            │          │
│   └───────┬──────────────┘            │          │
│           ↓                           │          │
│   ┌──────────────────────┐            │          │
│   │  Read Input Record   │            │          │
│   └───────┬──────────────┘            │          │
│           ↓                           │          │
│   ┌──────────────────────┐            │          │
│   │  IF input = '*'      │            │          │
│   │    ELSE filter query │            │          │
│   └───────┬──────────────┘            │          │
│           ↓                           │          │
│   ┌──────────────────────┐      OPEN CURSOR      │
│   │  OPEN CURSOR CUR1/2  │────────────┘          │
│   └───────┬──────────────┘                       │
│           ↓                FETCH (repeating)     │
│   ┌──────────────────────┐◄──────────────────────┘
│   │  FETCH INTO          │
│   │  :CUSTOMER-RECORD    │
│   └───────┬──────────────┘
│           ↓
│   ┌──────────────────────┐
│   │  PERFORM UNTIL       │
│   │  SQLCODE <> 0        │
│   │  ┌────────────────┐  │
│   │  │ Format Output  │  │
│   │  │ Write Record   │  │
│   │  │ Fetch Next     │  │
│   │  └────────────────┘  │
│   └───────┬──────────────┘
│           ↓                CLOSE CURSOR
│   ┌──────────────────────┐────────────┐
│   │  CLOSE CURSOR        │            │
│   └───────┬──────────────┘            │
│           ↓                           │
│   ┌──────────────────────┐            │
│   │  Process Next Input  │            │
│   │  or Close Files      │            │
│   └──────────────────────┘            │
└────────────┬──────────────────────────┘
             │
             │ WRITE
             ↓
┌─────────────────────┐
│   Output File       │
│   (REPOUT)          │
│   Query Results     │
└─────────────────────┘
```

### Diagram 3: SQL Error Handling Flow

```
┌────────────────────┐
│  Execute SQL       │
│  Operation         │
│  (OPEN/FETCH/      │
│   CLOSE)           │
└─────────┬──────────┘
          │
          ↓
   ┌──────────────┐
   │ Check SQLCODE│
   └──────┬───────┘
          │
    ┌─────┴─────┐
    ↓           ↓
┌────────┐  ┌─────────────┐
│ = 0    │  │ <> 0        │
│Success │  │ Error/NoData│
└────┬───┘  └──────┬──────┘
     │             │
     │      ┌──────┴──────┐
     │      ↓             ↓
     │  ┌────────┐   ┌────────────┐
     │  │ = 100  │   │ Other      │
     │  │No Data │   │Real Error  │
     │  │(EOF)   │   └──────┬─────┘
     │  └────┬───┘          │
     │       │              │
     │       │              ↓
     │       │      ┌───────────────────┐
     │       │      │ DISPLAY Error Msg │
     │       │      │ CALL DSNTIAR      │
     │       │      │ Format & Display  │
     │       │      │ Error Details     │
     │       │      └─────────┬─────────┘
     │       │                │
     │       │                ↓
     │       │      ┌───────────────────┐
     │       │      │ MOVE 1000 TO      │
     │       │      │ RETURN-CODE       │
     │       │      │ STOP RUN          │
     │       │      └───────────────────┘
     │       │
     ↓       ↓
┌────────────────┐
│  Continue      │
│  Processing    │
└────────────────┘
```

---

## Architecture Overview

### System Context

```
┌─────────────────────────────────────────────────────────────┐
│                     z/OS Mainframe Environment              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                    TSO/ISPF Session                    │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐ │  │
│  │  │   Editor     │  │   Compiler   │  │   Debugger  │ │  │
│  │  │   (ISPF)     │  │  (COBOL v6.3)│  │             │ │  │
│  │  └──────────────┘  └──────────────┘  └─────────────┘ │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │               Job Execution Subsystem                  │  │
│  │  ┌──────────┐     ┌──────────┐     ┌──────────────┐  │  │
│  │  │   JES2   │────▶│  COBOL   │────▶│   Load       │  │  │
│  │  │ (Submit) │     │ Programs │     │   Libraries  │  │  │
│  │  └──────────┘     └──────────┘     └──────────────┘  │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 Data Management                        │  │
│  │  ┌──────────────────┐        ┌───────────────────┐    │  │
│  │  │  Sequential      │        │   DB2 for z/OS    │    │  │
│  │  │  Datasets        │        │   v12             │    │  │
│  │  │  (&SYSUID..DATA) │        │   - Tables        │    │  │
│  │  │  - VSAM          │        │   - SQL Interface │    │  │
│  │  │  - PS            │        │   - SQLCA         │    │  │
│  │  └──────────────────┘        └───────────────────┘    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Component Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    COBOL Training System                     │
└──────────────────────────────────────────────────────────────┘
                            │
      ┌─────────────────────┼─────────────────────┐
      │                     │                     │
      ↓                     ↓                     ↓
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  Course #2  │      │  Course #3  │      │  Course #4  │
│  Learning   │      │  Advanced   │      │  Testing    │
│  COBOL      │      │  Topics     │      │             │
└──────┬──────┘      └──────┬──────┘      └──────┬──────┘
       │                    │                     │
       │                    │                     │
┌──────┴──────┐      ┌──────┴──────┐      ┌──────┴──────┐
│             │      │             │      │             │
│ 18 Programs │      │ 5 Programs  │      │ 2 Programs  │
│             │      │             │      │             │
│ • Basic I/O │      │ • DB2       │      │ • Payroll   │
│ • Formatted │      │   Integration│     │ • Dept      │
│   Reports   │      │ • Cursors   │      │   Salary    │
│ • Arithmetic│      │ • SQL Error │      │             │
│ • COMP-3    │      │   Handling  │      │             │
│             │      │ • Debugging │      │             │
└─────┬───────┘      └──────┬──────┘      └──────┬──────┘
      │                     │                     │
      └─────────────────────┼─────────────────────┘
                            │
                            ↓
                 ┌────────────────────┐
                 │   Common Elements  │
                 ├────────────────────┤
                 │ • COBOL Standard   │
                 │   Structure        │
                 │ • File I/O         │
                 │ • Data Formatting  │
                 │ • Error Handling   │
                 │ • Sequential Proc. │
                 └────────────────────┘
```

### JCL Processing Flow

```
┌──────────────────────────────────────────────────────────┐
│                    JCL Job Submission                    │
└───────────────────────┬──────────────────────────────────┘
                        │
                        ↓
              ┌──────────────────┐
              │   JES2 (Job      │
              │   Entry System)  │
              └─────────┬────────┘
                        │
          ┌─────────────┴─────────────┐
          │                           │
          ↓                           ↓
┌──────────────────┐       ┌──────────────────┐
│  Compile Step    │       │  Execute Step    │
│  (PROC: DB2CBL)  │       │  (PROC: IGYWCL)  │
├──────────────────┤       ├──────────────────┤
│ 1. Precompile    │       │ 1. Allocate      │
│    (DB2 only)    │       │    Datasets      │
│ 2. COBOL Compile │       │ 2. Load Program  │
│ 3. Link-Edit     │       │ 3. Execute       │
│ 4. DBRM (DB2)    │       │ 4. Write Output  │
│ 5. Bind Plan     │       │ 5. Deallocate    │
│    (DB2 only)    │       │                  │
└─────────┬────────┘       └────────┬─────────┘
          │                         │
          │  Load Module            │
          │  (&SYSUID..LOAD)        │
          └────────┬────────────────┘
                   │
                   ↓
         ┌──────────────────┐
         │   Job Output     │
         │   - SYSOUT       │
         │   - Reports      │
         │   - Return Codes │
         └──────────────────┘
```

---

## Key Technical Patterns

### 1. Standard Paragraph Organization

```cobol
PROCEDURE DIVISION.
    OPEN-FILES.         * File initialization
    WRITE-HEADERS.      * Report headers (optional)
    READ-NEXT-RECORD.   * Main processing loop
    WRITE-TRAILERS.     * Report footers (optional)
    CLOSE-STOP.         * Cleanup and termination
```

### 2. Loop Control Pattern

```cobol
* Initialize
PERFORM READ-RECORD

* Main loop
PERFORM UNTIL LASTREC = 'Y'
    PERFORM PROCESS-RECORD
    PERFORM READ-RECORD
END-PERFORM
```

### 3. DB2 Cursor Pattern

```cobol
* Declare cursor
EXEC SQL DECLARE CUR1 CURSOR FOR
    SELECT * FROM TABLE
END-EXEC.

* Open cursor
EXEC SQL OPEN CUR1 END-EXEC.
IF SQLCODE NOT = 0 THEN
    PERFORM SQL-ERROR-HANDLING
END-IF

* Fetch first record
EXEC SQL FETCH CUR1 INTO :CUSTOMER-RECORD END-EXEC.

* Loop through results
PERFORM UNTIL SQLCODE IS NOT EQUAL TO ZERO
    PERFORM PROCESS-RECORD
    EXEC SQL FETCH CUR1 INTO :CUSTOMER-RECORD END-EXEC
END-PERFORM

* Check for errors (100 = normal end)
IF SQLCODE NOT = 100 THEN
    PERFORM SQL-ERROR-HANDLING
END-IF

* Close cursor
EXEC SQL CLOSE CUR1 END-EXEC.
IF SQLCODE NOT = 0 THEN
    PERFORM SQL-ERROR-HANDLING
END-IF
```

### 4. Error Handling Pattern

```cobol
SQL-ERROR-HANDLING.
    DISPLAY 'ERROR AT ' FUNCTION TRIM(UD-ERROR-MESSAGE, TRAILING)
    CALL 'DSNTIAR' USING SQLCA ERROR-MESSAGE ERROR-TEXT-LEN.
    PERFORM VARYING ERROR-INDEX FROM 1 BY 1
              UNTIL ERROR-INDEX > ERROR-TEXT-HBOUND
                 OR ERROR-TEXT(ERROR-INDEX) = SPACES
       DISPLAY FUNCTION TRIM(ERROR-TEXT(ERROR-INDEX), TRAILING)
    END-PERFORM
    IF SQLCODE NOT = 0 AND SQLCODE NOT = 100
       MOVE 1000 TO RETURN-CODE
       STOP RUN
    END-IF.
```

### 5. Data Movement and Formatting

```cobol
* Packed decimal to display format
MOVE ACCT-LIMIT TO ACCT-LIMIT-O.  * Automatic conversion
                                   * COMP-3 → $$,$$$,$$9.99

* Working storage accumulation
COMPUTE TLIMIT = TLIMIT + ACCT-LIMIT END-COMPUTE
COMPUTE TBALANCE = TBALANCE + ACCT-BALANCE END-COMPUTE
```

---

## Data Structures

### Primary Data Record (Account Information)

```cobol
* Input format (packed decimal for efficiency)
01  ACCT-FIELDS.
    05  ACCT-NO            PIC X(8).            * 8 bytes
    05  ACCT-LIMIT         PIC S9(7)V99 COMP-3. * 5 bytes
    05  ACCT-BALANCE       PIC S9(7)V99 COMP-3. * 5 bytes
    05  LAST-NAME          PIC X(20).           * 20 bytes
    05  FIRST-NAME         PIC X(15).           * 15 bytes
    05  CLIENT-ADDR.                            * 60 bytes
        10  STREET-ADDR    PIC X(25).
        10  CITY-COUNTY    PIC X(20).
        10  USA-STATE      PIC X(15).
    05  RESERVED           PIC X(7).            * 7 bytes
    05  COMMENTS           PIC X(50).           * 50 bytes
* Total: 170 bytes

* Output format (display format with editing)
01  PRINT-REC.
    05  ACCT-NO-O          PIC X(8).
    05  FILLER             PIC X(02) VALUE SPACES.
    05  LAST-NAME-O        PIC X(20).
    05  FILLER             PIC X(02) VALUE SPACES.
    05  ACCT-LIMIT-O       PIC $$,$$$,$$9.99.  * Floating $
    05  FILLER             PIC X(02) VALUE SPACES.
    05  ACCT-BALANCE-O     PIC $$,$$$,$$9.99.
    05  FILLER             PIC X(02) VALUE SPACES.
```

### Working Storage Patterns

```cobol
* Flags and switches
01  FLAGS.
    05  LASTREC           PIC X VALUE SPACE.
        88  NOMORE-INPUT  VALUE 'N'.

* Date/time structure
01  WS-CURRENT-DATE-DATA.
    05  WS-CURRENT-DATE.
        10  WS-CURRENT-YEAR         PIC 9(04).
        10  WS-CURRENT-MONTH        PIC 9(02).
        10  WS-CURRENT-DAY          PIC 9(02).
    05  WS-CURRENT-TIME.
        10  WS-CURRENT-HOURS        PIC 9(02).
        10  WS-CURRENT-MINUTE       PIC 9(02).
        10  WS-CURRENT-SECOND       PIC 9(02).
        10  WS-CURRENT-MILLISECONDS PIC 9(02).

* Accumulator structure
01  TLIMIT-TBALANCE.
    05  TLIMIT              PIC S9(9)V99 COMP-3 VALUE ZERO.
    05  TBALANCE            PIC S9(9)V99 COMP-3 VALUE ZERO.

* Array structure (overlimit tracking)
01  OVERLIMIT.
    03  FILLER OCCURS 20 TIMES.
        05  OL-ACCT-NO            PIC X(8).
        05  OL-ACCT-LIMIT         PIC S9(7)V99 COMP-3.
        05  OL-ACCT-BALANCE       PIC S9(7)V99 COMP-3.
        05  OL-LASTNAME           PIC X(20).
        05  OL-FIRSTNAME          PIC X(15).
```

---

## Environment Configuration

### Required z/OS Datasets

```
&SYSUID..CBL        - COBOL source members (PDS/E)
&SYSUID..JCL        - JCL members (PDS/E)
&SYSUID..DATA       - Input data files (PS or PDS)
&SYSUID..LOAD       - Load modules (PDS/E)
&SYSUID..DBRMLIB    - DB2 Database Request Modules (PDS/E)
```

### DB2 Configuration

```
Subsystem:     DBCG (or site-specific)
Table naming:  Z#####T (##### = user ID)
Plan naming:   &SYSUID (bind to user's plan)
Authorization: SELECT authority required
Encoding:      EBCDIC
Isolation:     CS (Cursor Stability)
```

### Compilation Parameters

**Standard COBOL:**
```
LANGUAGE(COBOL)
LIB
NODYNAM
MAP
DATA(31)
RENT
```

**DB2 COBOL:**
```
SQL                  * Enable SQL precompiler
CODEPAGE(1047)       * EBCDIC code page
```

---

## Testing Approach

### Course #4 Testing Examples

**EMPPAY.CBL - Employee Payroll Test:**
- Purpose: Validate payroll calculation logic
- Test data embedded in program:
  - Employee: Millard Fillmore
  - Hours: 19
  - Hourly rate: $23.50
- Expected outputs:
  - Overtime rate calculation
  - Weekly pay calculation
  - Monthly pay calculation

**DEPTPAY.CBL - Department Salary Test:**
- Purpose: Validate department averaging
- Test data embedded in program:
  - Department: FINANCE
  - Location: SOUTHWEST
  - Manager: Millard Fillmore
  - Employees: 19
  - Total salaries: $111,111.11
- Expected output:
  - Average salary: $5,848.48

**Note**: Both programs include embedded test data, demonstrating unit testing approach with hardcoded values rather than external data files.

### Debug Challenge (CBL0106 vs CBL0106C)

**Purpose**: Teach debugging skills through comparison
- **CBL0106**: Contains array overflow bug
- **CBL0106C**: Corrected version with bounds checking

**Learning objectives:**
1. Identify off-by-one errors
2. Understand array indexing
3. Implement defensive programming
4. Add bounds checking
5. Handle overflow conditions gracefully

---

## Common Pitfalls and Lessons

### 1. Array Indexing (CBL0106 Bug)
**Problem**: Index incremented after data storage, starting at 1
**Solution**: Initialize at 0, increment before use, add bounds checking

### 2. SQLCODE Handling
**Problem**: Not checking SQLCODE after every SQL operation
**Solution**: Always check SQLCODE; distinguish between 0, 100, and errors

### 3. COMP-3 Usage
**Lesson**: Use packed-decimal (COMP-3) for arithmetic efficiency
- More compact than display format
- Faster arithmetic operations
- Required for large numeric values

### 4. File Status Checking
**Pattern**: Always handle AT END condition for sequential files
```cobol
READ ACCT-REC
    AT END MOVE 'Y' TO LASTREC
END-READ
```

### 5. Cursor Management
**Critical**: Always close cursors to release resources
```cobol
EXEC SQL CLOSE CUR1 END-EXEC.
IF SQLCODE NOT = 0 THEN
    PERFORM SQL-ERROR-HANDLING
END-IF
```

---

## Future Considerations

### Potential Enhancements

1. **Error Logging**: Add file-based error logging instead of DISPLAY
2. **Parameterization**: Move hardcoded values to configuration files
3. **Performance**: Add DB2 index recommendations for query optimization
4. **Security**: Implement SQL injection prevention (parameterized queries are already used)
5. **Monitoring**: Add performance timing and record count reporting
6. **Modularization**: Create callable sub-programs for common functions

### Scalability Notes

- **File Processing**: Sequential processing limits throughput; consider batch processing enhancements
- **DB2 Queries**: Current cursor approach works for moderate result sets; large sets may need pagination
- **Array Limits**: Fixed-size arrays (e.g., OVERLIMIT) need monitoring as data volume grows
- **Report Generation**: Current in-line formatting could be externalized to report generator

### Maintenance Guidelines

1. **Documentation**: Keep inline comments synchronized with code changes
2. **Testing**: Add test cases before modifying business logic
3. **Version Control**: Track all program changes with author and date
4. **JCL Updates**: Test JCL changes in development environment first
5. **DB2 Changes**: Coordinate table schema changes with DBAs

---

## Glossary

**COMP-3**: Packed-decimal format; efficient storage and arithmetic  
**CURSOR**: DB2 construct for row-by-row result set processing  
**DBRM**: Database Request Module; DB2 SQL extracted during precompile  
**FD**: File Description; defines file structure in FILE SECTION  
**GOBACK**: Return control to caller or operating system  
**JCL**: Job Control Language; z/OS batch job specification  
**PERFORM**: Execute a paragraph or inline statements  
**PIC**: Picture clause; defines data type and format  
**SQLCA**: SQL Communication Area; DB2 status information  
**SQLCODE**: Return code from DB2 operation (0=success, 100=no data)  
**VSAM**: Virtual Storage Access Method; z/OS file organization  
**z/OS**: IBM mainframe operating system  

---

## Document Metadata

**Document Version**: 1.0  
**Created**: 2026-01-13  
**Purpose**: Codebase analysis for COBOL Programming Course repository  
**Scope**: All COBOL programs, data structures, and processing flows  
**Audience**: Developers, maintainers, students, and reviewers  

**Repository**: Impractical-Projects/bear-singer-rear-window  
**License**: CC-BY-4.0  
**Copyright**: Contributors to the COBOL Programming Course  

---

## References

- COBOL Programming Course #1 - Getting Started
- COBOL Programming Course #2 - Learning COBOL
- COBOL Programming Course #3 - Advanced Topics
- COBOL Programming Course #4 - Testing
- IBM Enterprise COBOL for z/OS Documentation
- IBM DB2 for z/OS Documentation
- Open Mainframe Project: https://www.openmainframeproject.org/
