# FXCC - C Compiler

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**C Compiler Related Tools**
**(fxcc.exe, fxcp.exe, fxc0.exe, fxc1.exe, fxas.exe: Ver.1.1)**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

1. [C Compiler Overview](#chapter-1-c-compiler-overview)
2. [Important Notes](#chapter-2-important-notes)
3. [C Compiler Operation](#chapter-3-c-compiler-operation)
4. [C Compiler Processing](#chapter-4-c-compiler-processing)
5. [Register Usage](#chapter-5-register-usage)
6. [Language Specifications](#chapter-6-language-specifications)
7. [C Compiler Usage](#chapter-7-c-compiler-usage)
8. [Error and Warning Messages](#chapter-8-error-and-warning-messages)

---

## Chapter 1: C Compiler Overview

This compiler reads programs written in C language and generates instruction code for the V810 processor.

This compiler conforms to the ANSI C standard but also supports special non-standard syntax and processing.

**Reference:**
"The C Programming Language, Second Edition - ANSI Standard"
By B.W. Kernighan / D.M. Ritchie

---

## Chapter 2: Important Notes

This compiler provides `_STARTUP.O` as a startup routine that initializes the stack pointer and GP register.

When developing programs using this compiler, always link with the specified `_STARTUP.O`.

Normally in C, external variables and static variables defined outside functions are guaranteed to be initialized to 0 when there is no explicit initialization. However, due to system configuration, programs that assume variables are initialized to 0, or programs that explicitly initialize these variables, must set up their own variable area initialization.

---

## Chapter 3: C Compiler Operation

The C compiler determines the specified filename (by extension) and switches, and performs compilation while controlling each phase.

Depending on the specified filename, compilation may not be performed; instead, the assembler (FXAS.EXE) or linker (FXLK.EXE) may be invoked to create object files or executable files.

Four types of files can be specified:

| Extension | Behavior |
|-----------|----------|
| `.c` (C source) | Compile, assemble, and link to create executable |
| `.s` (Assembler source) | Assemble and link to create executable |
| `.o` (Object file) | Link only to create executable |
| `.a` (Archive file) | Specify as library file during linking |

---

## Chapter 4: C Compiler Processing

The C compiler is conceptually divided into four phases: preprocessor, syntax analysis, code generation, and code optimization.

### Component Programs

| Program | Description |
|---------|-------------|
| FXCC.EXE | CC Driver |
| FXCP.EXE | Preprocessor |
| FXC0.EXE | Syntax analysis, Global code optimization, Code generation |
| FXC1.EXE | Local code optimization |

### 4.1 Preprocessor

Expands include files, performs macro substitution, and analyzes preprocessor directives. Outputs a preprocessor file (.p) with information needed for syntax analysis. Also performs error checking at the preprocessor level.

### 4.2 Syntax Analysis

Reads the preprocessor file and performs grammar checking. Outputs error/warning messages as needed while creating information for code generation. Processing continues until the preprocessor file is completely read.

### 4.3 Global Code Optimization

References information from syntax analysis and performs global optimization at the C expression level (transforms and edits information).

### 4.4 Code Generation

References syntax analysis information and outputs intermediate files for local code optimization (fxc1).

### 4.5 Local Code Optimization

Reads intermediate files from code generation and performs local optimization at the assembler code level (converts to shorter instructions, reduces register loads/stores, etc.).

Also performs branch instruction and pipeline optimization. Pipeline optimization is not performed without switch specification.

### 4.6 Processing Flow

```
CC Driver (FXCC.EXE)
    |
    +-- Preprocessor (FXCP.EXE)         test.c -> test.p
    |
    +-- Syntax Analysis
    |   |
    +-- Code Generation
    |   |
    +-- Global Code Optimization
    |   (FXC0.EXE)                      test.1 [test.2 with -g]
    |
    +-- Local Code Optimization
    |   (FXC1.EXE)                      test.s
    |
    +-- Assembly (FXAS.EXE)             test.o
    |
    +-- Link (FXLK.EXE)                 test.ex
```

---

## Chapter 5: Register Usage

| Register | Name | Purpose |
|----------|------|---------|
| zero | Zero Register | Always holds value 0 |
| at | Assembler Reserved | Used for instruction expansion |
| hsp | Handler Stack Pointer | Currently unused |
| sp | Stack Pointer | Holds stack frame address |
| gp | Global Pointer | Base address for accessing near symbols |
| tp | Text Pointer | Currently unused |
| ra0-ra3 | Function Argument Registers | Used for passing function arguments |
| rg0-rg9 | Work Registers | Used for computation (rg0 holds function return value) |
| rs0-rs9 | Register Variable Registers | Used for register-declared symbols |
| ut | Instruction Work Register | Holds division remainder |
| link | Link Register | Holds function return address |

**Note:** rs6-ut are reserved when using bit string instructions.

---

## Chapter 6: Language Specifications

### 6.1 Preprocessor Directives

#### Macro Definition
```c
#define macro_name [tokens]
#define macro_name(arg, arg, ...) tokens
#undef macro_name
```

#### Source Text Insertion
```c
#include <filename>
#include "filename"
```

#### Conditional Compilation
```c
#if expression
#ifdef macro_name
#ifndef macro_name
#else
#endif
#elif expression
```

#### Other Control Directives
```c
#line constant ["filename"]
#error error_message
#pragma
#asm
#endasm
```

### Pragma Directives

#### Function Alignment
```c
#pragma align (alignment_size)
```
Aligns the first function after this line to the specified boundary.

#### Optimization Control
```c
#pragma optimize (on/off -switch)
```

| Switch | Description |
|--------|-------------|
| `-c` | Copy propagation |
| `-d` | Dead-code elimination |
| `-p` | Pipeline optimization |
| `-r` | Register assignment for auto variables and function arguments |
| `-s` | Common subexpression elimination |
| `-v` | Dead variable elimination |

#### Segment Definition
```c
#pragma defseg (-switch, segment_name)
```

| Switch | Description |
|--------|-------------|
| `-C` | Code segment |
| `-D` | Data segment |
| `-B` | BSS segment |
| `-d` | GP-relative data segment |
| `-b` | GP-relative BSS segment |
| `-Z` | Zero page segment |

#### Segment Switching
```c
#pragma seg (segment_name)
```

### Inline Assembly
```c
#asm
    ; assembly code
#endasm
```

### 6.2 Data Types

#### Storage Class Specifiers
- auto, register, static, extern, typedef
- **Extended:** interrupt, zero, near, far

#### Type Specifiers
- void, char, short, int, long, float
- double (not currently supported)
- signed, unsigned, struct, union, enum
- const, volatile
- typedef symbols

### 6.3 Type Conversion

Type conversion follows ANSI standards. Operations and comparisons are always converted to int. Assignments convert to the type of the left-hand side.

### 6.4 Special Features

#### 6.4.1 Register Use Restriction
```c
regmsk register;
regmsk rs2;                    // Prohibit rs2
regmsk rs2, rg1, rg2;         // Prohibit multiple
regmsk rs2-rs6;               // Prohibit range
```

#### 6.4.2 Variable Register Assignment
```c
int a:rg8;                    // Assign variable 'a' to rg8
register int a:rg8;           // Explicit register assignment
```

#### 6.4.3 Register Save Specification
```c
regsave register;             // Save and restore registers in function/block
```

#### 6.4.4 Direct Register Notation

**General Registers:**

| System Name | Macro | NEC Name | Macro |
|-------------|-------|----------|-------|
| zero | _ZERO | r0 | _R0 |
| at | _AT | r1 | _R1 |
| sp | _SP | r3 | _R3 |
| gp | _GP | r4 | _R4 |
| ra0-ra3 | _RA0-_RA3 | r6-r9 | _R6-_R9 |
| rg0-rg9 | _RG0-_RG9 | r10-r19 | _R10-_R19 |
| rs0-rs9 | _RS0-_RS9 | r20-r29 | _R20-_R29 |
| ut | _UT | r30 | _R30 |
| link | _LINK | r31 | _R31 |

**Special Registers:**
`eipc`, `eipsw`, `fepc`, `fepsw`, `ecr`, `psw`, `pir`, `tkcw`, `chcw`, `adtre`

#### 6.4.5 I/O Port Access
```c
__INPORTB(value)    // in.b value(zero), reg
__INPORTH(value)    // in.h value(zero), reg
__INPORTW(value)    // in.w value(zero), reg
__OUTPORTB(value, data)  // out.b reg, value(zero)
__OUTPORTH(value, data)  // out.h reg, value(zero)
__OUTPORTW(value, data)  // out.w reg, value(zero)
```

#### 6.4.6 Interrupt Type Function
```c
void interrupt function_name()
{
    // Function body - uses reti instead of rts
}
```

#### 6.4.7 Zero Storage Class Modifier
Declares zero-register relative symbols accessed via zero register + signed 16-bit offset.
```c
zero int Eza;
static zero int Ezb;
extern zero int Ezc;
```

#### 6.4.8 Near Storage Class Modifier
Declares GP-register relative symbols accessed via GP register + signed 16-bit offset.
```c
near int Ena;
static near int Enb;
extern near int Enc;
```

#### 6.4.9 Far Storage Class Modifier
Explicitly declares 32-bit absolute address symbols.
```c
far int E1;
```

---

## Chapter 7: C Compiler Usage

### 7.1 Command Format
```
FXCC [switches] filename [filename...]
```

### 7.2 Option Switches

| Switch | Description |
|--------|-------------|
| `-B[dir]` | Specify subprogram directory path |
| `-c[file]` | Suppress linking, output object file |
| `-C` | Generate stack check code |
| `-Dmacro` | Define macro |
| `-e` | Output assembler source to stdout |
| `-E` | Output preprocessor file to stdout |
| `-fm` | Switch message output to stderr |
| `-g` | Generate source code debugger information |
| `-i size` | Function alignment |
| `-Ipath` | Specify include path |
| `-llib` | Specify library |
| `-ofile` | Specify output filename |
| `-O` | Optimize code (no pipeline) |
| `-O2` | Optimize code with pipeline optimization |
| `-P[file]` | Create preprocessor file only |
| `-q` | Compress identical strings |
| `-r` | Use NEC register notation in output |
| `-S[file]` | Create assembler source file only |
| `-u` | Treat char as unsigned char |
| `-Umacro` | Undefine macro |
| `-v` | Verbose mode |
| `-V` | Generate overflow check code |
| `-w` | Suppress warnings |
| `-Wlevel` | Specify warning level (1-3) |
| `-x` | Make global variables GP-relative |
| `-Xaddr` | Specify program start address (default: 0x8000) |
| `-y` | Common symbol output mode |
| `-zC/D/d/B/b/Z name` | Specify default segment names |
| `-AS"str"` | Pass switches to assembler |
| `-LK"str"` | Pass switches to linker |
| `@file` | Indirect file |

---

## Chapter 8: Error and Warning Messages

### 8.1 Fatal Errors

| Code | Message | Meaning |
|------|---------|---------|
| 0 | Too many identifiers | Too many identifiers |
| 1 | Not enough memory | Out of memory |
| 2 | Intermediate file error | Error during intermediate file output |
| 3 | End of file | Unclosed (), {}, "", or /**/ |
| 4 | Target file does not exist | Specified file not found |
| 5 | Register overflow | Expression too complex, ran out of work registers |
| 6 | Parser stack overflow | Statement too complex |
| 7 | Illegal use of pragma | Invalid pragma usage |
| 8 | Segment overflow | Too many segments |

### 8.2 Errors

| Code | Message | Meaning |
|------|---------|---------|
| 0 | Unknown character | Invalid character found |
| 4 | Undefined identifier in function | Undefined identifier used in function |
| 6 | Expression error | Expression evaluation error |
| 10 | Identifier duplicated | Duplicate identifier |
| 14 | Declaration error | Declaration error |
| 23 | Undefined label | Undefined label used |
| 29 | Constant expression required | Constant expression needed |
| 36 | Cannot initialize | Cannot initialize |
| 54 | Left value required | Left value required |
| 99 | Syntax error | Grammar error |

### 8.3 Warnings

| Code | Message | Meaning |
|------|---------|---------|
| 0 | Character constant exceeds max area | Character constant out of range |
| 1 | Function return value mismatch | Function return type mismatch |
| 2 | Argument type mismatch | Prototype argument type mismatch |
| 3 | Identifier too long | Identifier too long |
| 6 | Invalid type conversion | Invalid type conversion |
| 10 | Implicit declaration of function | Function implicitly declared |
| 11 | Function with no prototype list called | Function without prototype called |

---

## Copyright and Trademarks

- FXCC.EXE, FXCP.EXE, FXC0.EXE, FXC1.EXE, FXAS.EXE, and FXCC.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
