# COBOL Codebase Architecture Diagrams

This document provides detailed architectural diagrams for the COBOL Programming Course codebase.

---

## System Architecture Overview

### High-Level System Context

```
                    ┌─────────────────────────────────────────┐
                    │                                         │
                    │   Open Mainframe Project                │
                    │   COBOL Programming Course              │
                    │                                         │
                    └──────────────┬──────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
                    ↓                             ↓
        ┌────────────────────┐        ┌────────────────────┐
        │  Learning Platform │        │  z/OS Environment  │
        │  - IBM Cloud       │        │  - Local Install   │
        │  - Coursera        │        │  - Enterprise      │
        └────────────────────┘        └────────────────────┘
                    │
                    ↓
        ┌──────────────────────────────────┐
        │                                  │
        │      TSO/ISPF Development        │
        │      Environment                 │
        │                                  │
        │  ┌────────────────────────────┐  │
        │  │  Editor (ISPF)             │  │
        │  │  - Edit source code        │  │
        │  │  - Browse datasets         │  │
        │  └────────────────────────────┘  │
        │                                  │
        │  ┌────────────────────────────┐  │
        │  │  Compiler/Linker           │  │
        │  │  - Enterprise COBOL v6.3   │  │
        │  │  - Link-editor             │  │
        │  └────────────────────────────┘  │
        │                                  │
        │  ┌────────────────────────────┐  │
        │  │  Execution Environment     │  │
        │  │  - JES2 job submission     │  │
        │  │  - Batch processing        │  │
        │  └────────────────────────────┘  │
        │                                  │
        └──────────────────────────────────┘
```

---

## Course Progression Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                 Course Learning Path                           │
└────────────────────────────────────────────────────────────────┘
                             │
                             ↓
      ┌──────────────────────────────────────────────┐
      │  Course #1: Getting Started                  │
      │  - Environment setup                         │
      │  - Basic COBOL concepts                      │
      │  - TSO/ISPF navigation                       │
      └──────────────────┬───────────────────────────┘
                         │
                         ↓
      ┌──────────────────────────────────────────────┐
      │  Course #2: Learning COBOL                   │
      │                                              │
      │  ┌────────────────────────────────────────┐  │
      │  │  18 Lab Programs                       │  │
      │  │                                        │  │
      │  │  CBL0001 → CBL0002 → CBL0004           │  │
      │  │     ↓         ↓         ↓              │  │
      │  │  Basic    File I/O   Formatting        │  │
      │  │                                        │  │
      │  │  CBL0008 → CBL0010                     │  │
      │  │     ↓         ↓                        │  │
      │  │  Arithmetic  COMP-3                    │  │
      │  │                                        │  │
      │  │  EMPPAY → DEPTPAY                      │  │
      │  │     ↓         ↓                        │  │
      │  │  Payroll   Department                  │  │
      │  └────────────────────────────────────────┘  │
      └──────────────────┬───────────────────────────┘
                         │
                         ↓
      ┌──────────────────────────────────────────────┐
      │  Course #3: Advanced Topics                  │
      │                                              │
      │  ┌────────────────────────────────────────┐  │
      │  │  Database Integration (3 programs)     │  │
      │  │                                        │  │
      │  │  CBLDB21: List all accounts           │  │
      │  │     ↓                                  │  │
      │  │  CBLDB22: Query by surname            │  │
      │  │     ↓                                  │  │
      │  │  CBLDB23: Query by state              │  │
      │  └────────────────────────────────────────┘  │
      │                                              │
      │  ┌────────────────────────────────────────┐  │
      │  │  Debugging Challenge (2 programs)      │  │
      │  │                                        │  │
      │  │  CBL0106:  Bug version                │  │
      │  │  CBL0106C: Fixed version              │  │
      │  └────────────────────────────────────────┘  │
      └──────────────────┬───────────────────────────┘
                         │
                         ↓
      ┌──────────────────────────────────────────────┐
      │  Course #4: Testing                          │
      │                                              │
      │  ┌────────────────────────────────────────┐  │
      │  │  Testing Examples (2 programs)         │  │
      │  │                                        │  │
      │  │  EMPPAY:  Employee payroll testing    │  │
      │  │  DEPTPAY: Department salary testing   │  │
      │  └────────────────────────────────────────┘  │
      └──────────────────────────────────────────────┘
```

---

## Component Architecture - File Processing Programs

```
┌──────────────────────────────────────────────────────────────┐
│            File Processing Architecture                      │
│            (Course #2 Programs)                              │
└──────────────────────────────────────────────────────────────┘

┌─────────────────────┐
│  z/OS Datasets      │
│                     │
│  &SYSUID..DATA      │◄────────────────┐
│  - Sequential       │                 │
│  - Account records  │                 │
│  - Fixed/Variable   │                 │
└──────────┬──────────┘                 │
           │                            │
           │ Batch Read                 │
           │                            │
           ↓                            │
┌─────────────────────────────────────────────┐
│  COBOL Program Components                   │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  IDENTIFICATION DIVISION               │ │
│  │  - PROGRAM-ID                          │ │
│  │  - AUTHOR                              │ │
│  └────────────────────────────────────────┘ │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  ENVIRONMENT DIVISION                  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ FILE-CONTROL                     │  │ │
│  │  │ SELECT ACCT-REC                  │  │ │
│  │  │   ASSIGN TO ACCTREC              │  │ │
│  │  │ SELECT PRINT-LINE                │  │ │
│  │  │   ASSIGN TO PRTLINE              │  │ │
│  │  └──────────────────────────────────┘  │ │
│  └────────────────────────────────────────┘ │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  DATA DIVISION                         │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ FILE SECTION                     │  │ │
│  │  │ - ACCT-FIELDS (Input)            │  │ │
│  │  │ - PRINT-REC (Output)             │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ WORKING-STORAGE SECTION          │  │ │
│  │  │ - FLAGS (LASTREC)                │  │ │
│  │  │ - ACCUMULATORS                   │  │ │
│  │  │ - HEADERS/TRAILERS               │  │ │
│  │  │ - DATE/TIME                      │  │ │
│  │  └──────────────────────────────────┘  │ │
│  └────────────────────────────────────────┘ │
│                                             │
│  ┌────────────────────────────────────────┐ │
│  │  PROCEDURE DIVISION                    │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ OPEN-FILES                       │  │ │
│  │  │   Open input and output          │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ WRITE-HEADERS                    │  │ │
│  │  │   Format report header           │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ READ-NEXT-RECORD                 │  │ │
│  │  │   ┌────────────────────────────┐ │  │ │
│  │  │   │ Main Loop                  │ │  │ │
│  │  │   │ PERFORM UNTIL EOF          │ │  │ │
│  │  │   │   - READ-RECORD            │ │  │ │
│  │  │   │   - PROCESS-DATA           │ │  │ │
│  │  │   │   - COMPUTE-TOTALS         │ │  │ │
│  │  │   │   - WRITE-RECORD           │ │  │ │
│  │  │   └────────────────────────────┘ │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ WRITE-TRAILERS                   │  │ │
│  │  │   Write totals                   │  │ │
│  │  └──────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────┐  │ │
│  │  │ CLOSE-STOP                       │  │ │
│  │  │   Close files, GOBACK            │  │ │
│  │  └──────────────────────────────────┘  │ │
│  └────────────────────────────────────────┘ │
└──────────────┬──────────────────────────────┘
               │
               │ Batch Write
               │
               ↓
┌─────────────────────┐
│  Output Dataset     │
│                     │
│  Spool/PRTLINE      │
│  - Report format    │
│  - Headers/Trailers │
│  - Formatted data   │
└─────────────────────┘
```

---

## DB2 Integration Architecture

See the COBOL-CODEBASE-ANALYSIS.md document for detailed DB2 integration flow diagrams.

---

## Document Information

**Version**: 1.0  
**Created**: 2026-01-13  
**Purpose**: Visual architecture documentation for COBOL Programming Course  
**Related**: COBOL-CODEBASE-ANALYSIS.md (main documentation)
