# FXAS.EXE - V810 Assembler Documentation

## PC-FXGA Authoring Software - GMAKER Starter Kit Plus (Ver.1.1)

**NEC Home Electronics, Ltd.**
**July 30, 1996**

---

## Table of Contents

- [Chapter 1: Assembler Overview](#chapter-1-assembler-overview)
  - [1.1 File Descriptions](#11-file-descriptions)
  - [1.2 Operation Overview](#12-operation-overview)
- [Chapter 2: Assembler Syntax](#chapter-2-assembler-syntax)
  - [2.1 Format](#21-format)
  - [2.2 Character Usage](#22-character-usage)
  - [2.3 Reserved Words](#23-reserved-words)
  - [2.4 Comments](#24-comments)
  - [2.5 Symbols](#25-symbols)
  - [2.6 Names](#26-names)
  - [2.7 Labels](#27-labels)
  - [2.8 Undefined External Names](#28-undefined-external-names)
  - [2.9 Numeric Constants](#29-numeric-constants)
  - [2.10 Expressions](#210-expressions)
  - [2.11 String Constants](#211-string-constants)
  - [2.12 Escape Characters](#212-escape-characters)
- [Chapter 3: V810 Addressing Modes](#chapter-3-v810-addressing-modes)
  - [3.1 Machine Instructions](#31-machine-instructions)
  - [3.2 Macro Instructions](#32-macro-instructions)
  - [3.3 Structured Macros](#33-structured-macros)
- [Chapter 4: Assembler Pseudo-Instructions](#chapter-4-assembler-pseudo-instructions)
  - [4.1 Section Definition](#41-section-definition)
  - [4.2 Location Counter Control](#42-location-counter-control)
  - [4.3 Symbol Declaration](#43-symbol-declaration)
  - [4.4 Symbol Value Definition](#44-symbol-value-definition)
  - [4.5 Data Definition, Area Reservation](#45-data-definition-area-reservation)
  - [4.6 Macros](#46-macros)
  - [4.7 Include](#47-include)
  - [4.8 Binary File Reading](#48-binary-file-reading)
  - [4.9 Conditional Assembly](#49-conditional-assembly)
  - [4.10 List Control](#410-list-control)
  - [4.11 Repetition](#411-repetition)
  - [4.12 Symbolic Debug](#412-symbolic-debug)
  - [4.13 Error Generation](#413-error-generation)
- [Chapter 5: Assembler Usage Format](#chapter-5-assembler-usage-format)
  - [5.1 Command Input Format](#51-command-input-format)
  - [5.2 Option Types and Functions](#52-option-types-and-functions)
  - [5.3 Help Message](#53-help-message)
- [Chapter 6: Instruction Expansion](#chapter-6-instruction-expansion)
- [Chapter 7: Error Messages](#chapter-7-error-messages)

---

## Chapter 1: Assembler Overview

This assembler is for the V810 processor.

It takes the following files as input and outputs a relocatable object file according to defined syntax rules:

**Source File**
A file written in assembly language. Broadly divided into CPU instructions and pseudo-instructions.

**Include File**
This is also a source file, but is used when defining symbols common to each program.

Through switches, an assembly list file is also output. The assembly list file consists of line numbers, addresses, objects, and source listings.

The relocatable object file can be input to a linker to generate an executable object file.

*For mnemonic details, please refer to the V810 Family User's Manual.*

### Instruction Notation Differences

There are some differences in instruction notation between this assembler and the NEC assembler.

**jmp Instruction:**

| This Assembler | NEC Assembler |
|----------------|---------------|
| jmp reg | jmp [reg] |

**Conditional Branch Instructions:**

| This Assembler | NEC Assembler |
|----------------|---------------|
| bgt | bgt |
| bge | bge |
| blt | blt |
| ble | ble |
| bhi | bh |
| bhs | bnl |
| blo | bl |
| bls | bnh |
| beq | be |
| bne | bne |
| bvs | bv |
| bvc | bnv |
| bmi | bn |
| bpl | bp |
| bcs | bc |
| bcc | bnc |
| beq | bz |
| bne | bnz |

*Both notations are acceptable.*

### 1.1 File Descriptions

**1) Assembler Source File Input**

Source files are created by editors or C compilers and usually have the following file format:
```
filename.s
```

**2) Relocatable Object File Output**

The object file output by running the assembler is usually in the following file format:
```
filename.o (or the specified filename)
```

**3) List File Output**

The list file output through startup options is usually in the following file format:
```
filename.prn (or the specified filename)
```

List file format:
```
#filename
line_number: section:address  macro_symbol(+)  source
```

Section indicates .text(1), .data(2), .bss(3) sections in the current version.
Macro symbol shows + during macro expansion.
When there is a new include file, the filename is displayed.

### 1.2 Operation Overview

```
                          Assembler
                         +---------+
Source File Name    -->  |  FXAS   |  -->  Object
(filename.s)             +---------+       (filename.o)
+-----------------+          |            +----------------------+
|  .include"h.h"  |          |            | File header          |
|  mov r10,r11    |          |            | Section header       |
|       .         |          |            | Object data          |
|  .word 1        |          |            |   .                  |
|       .         |          v            |   .                  |
+-----------------+     List File Output  +----------------------+
                        (filename.prn)
Include File
(arbitrary filename)
+-----------------+      +--------------------------------+
|  CR .equ $0D    |      | #filename                      |
|  NULL .equ 0    |      | line_no: address  source_list  |
|       .         |      |         .                      |
|       .         |      |         .                      |
+-----------------+      +--------------------------------+
```

---

## Chapter 2: Assembler Syntax

### 2.1 Format

Source programs are structured as follows. Multiple instructions cannot be written on one line. Whitespace is space or tab. A space must precede the mnemonic and operand.

One line is up to 255 characters.
```
+--------+    +------------+  +----------+    +---------+
| Label  |: W | Mnemonic   | W| Operand  |[ W| Comment |]
+--------+    +------------+  +----------+    +---------+
```
W indicates whitespace.

### 2.2 Character Usage

Character usage is free, but the following characters have special purposes:

| Character | Purpose |
|-----------|---------|
| , | Separator between operands |
| . | Decimal point or program counter value |
| # | Comment start or immediate value specification |
| + | Addition operator |
| - | Negative sign, subtraction operator |
| * | Multiplication operator or program counter value |
| / | Division operator |
| ( | Change operation order |
| ) | Change operation order |
| [ | Indirect address specification |
| ] | Indirect address specification |
| : | Label determination |
| ; | Line beginning and end comment |
| ' | Character constant start and end |
| " | String constant start and end |
| ! | Inversion |
| ^ | Exclusive OR |
| \| | Logical OR |
| & | Logical AND |
| % | Remainder or binary prefix |
| >> | Right shift |
| << | Left shift |

### 2.3 Reserved Words

**1) Special Register Names:**

epic, eipsw, fepc, fepsw, ecr, psw, pir, tkcw, chcw, adtre, icer

**2) Pseudo-Instructions:**

Pseudo-instructions can be used with the "." omitted.

.align, .allpub, .ascii, .bgnb, .bgnf, .binclude, .bss, .byte, .comm, .data, .db, .dbdef, .defs, .defseg, .dh, .ds, .dw, .else, .elseif, .end, .endb, .endf, .ends, .entry, .equ, .exitm, .extern, .extrn, .fail, .file, .globl, .hword, .ifb, .ifcon, .ifdef, .ifdif, .iff, .ifidn, .ifnb, .ifndef, .include, .lall, .lcomm, .list, .ln, .local, .nextern, .nextrn, .nlist, .public, .rept, .sall, .seg, .set, .sline, .space, .str, .struct, .strz, .text, .word, .zextern, .zextrn

**Equivalent Pseudo-Instructions:**

| Equivalent | Equivalent |
|------------|------------|
| .db = .byte | .space = .ds |
| .dh = .hword | .extern = .extrn |
| .dw = .word | .nextern = .nextrn |
| .ascii = .str | .zextern = .zextrn |

**3) Program Counter:**

. (period), * (asterisk)

### 2.4 Comments

Characters after ";" are treated as comments.
When writing from the beginning of a line, "#" can be used.

### 2.5 Symbols

Character strings made of the following characters. However, digits cannot be used at the beginning.

Uppercase letters, lowercase letters, digits, _ (underscore), ?, @, Shift-JIS kanji

*Labels starting with @ cannot be made public or extern. This is because they are used as local labels in sources generated by the C compiler.*

### 2.6 Names

Names are symbols defined by the .set, .equ, = pseudo-instructions.
Reserved words cannot be used for names.

### 2.7 Labels

Symbols for referencing the address where the label exists.
If starting from column 1, ":" after the label is not required, but if starting from other than column 1, ":" is required after the label.

Program counter relative labels that do not cause relocation are not output to the symbol table unless they are local labels with global specification. Also, writing two ":" after a label makes that label treated as global.

Mnemonic and pseudo-instruction reserved words other than cannot be specified for label names (register names, operator names, etc.).

**Examples:**
```
    label       ; At line beginning, ":" is not required
      label:    ; Starting from other than column 1, ":" is required
    label::     ; Treated as global declaration
```

### 2.8 Undefined External Names

Symbols used without ever being defined as labels are undefined external names.

They can be made external reference symbols by the -u switch.
Using undefined symbols without specifying the -u switch causes an error.

### 2.9 Numeric Constants

Numeric constants include decimal, hexadecimal, octal, and binary.

**1) Decimal**

Treated as decimal unless specified otherwise.
Specifiable range: -4294967295 to 4294967295

**2) Hexadecimal**

Starts with 0x, 0X, $ followed by digits or letters a-f or A-F.
Or starts with 0 followed by digits or letters a-f or A-F with h or H at the end.
Specifiable range: -$ffffffff to $ffffffff

Examples: `0xa5, $64, 0C9h`

**3) Octal**

Starts with 0o, 0O, \ followed by 0-7.
Or ends with q or Q after 0-7.
Specifiable range: -\37777777777 to \37777777777

Examples: `0o700, \644, 177Q`

**4) Floating Point**

Character string consisting of digits and decimal point.
Exponential notation is possible.
Specifiable range: -3.40282347E+38 to 3.40282347E+38

Examples: `1.1, 1.1E+1`

**5) Binary**

Starts with % followed by 0,1.
Or ends with b or B after 0,1.
Specifiable range: -%11111111111111111111111111111111 to %11111111111111111111111111111111

Examples: `%110, 111b`

Additionally, _ (underscore) can be used as a separator for decimal, hexadecimal, octal, and binary numbers.

Example: `0x1234_5678`

*Note: Numeric constants are judged as valid values from the end. Overflow does not occur, so be careful.*

Example:
```
    mov    #$123456789,rg0
               ↓
    mov    #$23456789,rg0  ; Interpreted as this
```

### 2.10 Expressions

**1) Operators**

The following operators can be used:

**Binary Operators:**

| Type | Operator | Operation | Notes |
|------|----------|-----------|-------|
| Bit operators | & | Bitwise AND | |
| | \| | Bitwise OR | |
| | ^ | Bitwise XOR | |
| Arithmetic | + | Addition | |
| | - | Subtraction | |
| | * | Multiplication | |
| | / | Division | |
| | % | Remainder | Requires spaces before/after |
| | mod | | |
| Shift | >> | Right shift | a>>b shifts a right by b bits |
| | lsr | | Same as above (a lsr b) |
| | << | Left shift | a<<b shifts a left by b bits |
| | lsl | | Same as above (a lsl b) |
| | asr | Arithmetic right shift | Right shift reflecting sign |
| Logical | \|\| | Logical OR | |
| | && | Logical AND | |

**Unary Operators:**

| Type | Operator | Operation | Notes |
|------|----------|-----------|-------|
| Arithmetic | + | Use value as-is | |
| | - | Sign inversion | |
| Bit | ! | Logical negation | |
| | ~ | Bit inversion | |
| | high | Upper 8 bits of 16 bits | |
| | low | Lower 8 bits of 16 bits | |
| | highw(hi) | Upper 16 bits of 32 bits | |
| | loww(lo) | Lower 16 bits of 32 bits | |
| | hi1 | Upper 16 bits + bit 15 value of 32 bits | |
| | sbyte | Error if value outside -128 to +127 | |
| | rev | Swap upper/lower 8 bits of 16 bits | |

**Comparison Operators:**

| Type | Operator | Operation |
|------|----------|-----------|
| Unsigned | ==, eq | Equal |
| | !=, ne | Not equal |
| | <=, le | Less than or equal |
| | <, lt | Less than |
| | >=, ge | Greater than or equal |
| | >, gt | Greater than |
| Signed | sle | Less than or equal |
| | slt | Less than |
| | sge | Greater than or equal |
| | sgt | Greater than |

**2) Priority**

Operator priority is as follows (high to low):

1. + (unary), - (unary), !, high, low, highw(hi), loww(lo), hi1, sbyte, rev, ~
2. *, /, %, mod, >>, lsr, <<, lsl, asr
3. +, -
4. ==, !=, <, <=, >, >=, slt, sle, sgt, sge
5. &
6. |, ^
7. &&
8. ||

**3) Operation Rules**

The following types are subject to operations:

| Type | Description |
|------|-------------|
| abs | Integer or name |
| rel | Label |
| ext | Undefined external name |

### 2.11 String Constants

Character strings enclosed in single quotes (') or double quotes (").
When reserving data, 4 or more characters can be written. When using as character constants in expressions, up to 4 characters. More causes an error.

Escape characters can also be used but can be disabled by the -e switch.

### 2.12 Escape Characters

The following escape characters are supported in strings ("") or character constants (''):

| Escape | Value | Meaning |
|--------|-------|---------|
| \a | 0x07 | Bell |
| \t | 0x09 | Tab |
| \n | 0x0a | Newline |
| \b | 0x08 | Backspace |
| \f | 0x0c | Form feed |
| \v | 0x0b | Vertical tab |
| \r | 0x0d | Carriage return |
| \\ | 0x5c | Backslash or yen mark |
| \" | 0x22 | Double quote |
| \' | 0x27 | Single quote |
| \xdd | | Hexadecimal specification |
| \ddd | | Octal specification |

---

## Chapter 3: V810 Addressing Modes

The following abbreviations are used to explain addressing modes:

| Abbreviation | Description |
|--------------|-------------|
| reg | Register |
| psw | System register |
| imm5 | 5-bit immediate value (prefix with #) |
| imm16 | 16-bit immediate value |
| imm32 | 32-bit immediate value |
| expr | Value including operators |
| disp9 | 9-bit displacement |
| disp16 | 16-bit displacement |
| disp26 | 26-bit displacement |
| label | Label |
| ext | External symbol |
| zp | Zero page symbol (values -$8000 to $7fff without #) |
| gps | gp register relative symbol |
| (reg) | Memory reference |
| (+reg) | Pre-increment |
| (-reg) | Pre-decrement |
| (reg+) | Post-increment |
| (reg-) | Post-decrement |
| [reg] | Memory reference |
| [label] | Indirect memory reference |
| reglist | Register list (rg0,rg1 or rg1-rg7, etc.) |

**Flag Symbols:**

| Flag | Description |
|------|-------------|
| S | Sign flag - True if negative |
| Z | Zero flag - True if zero |
| V | Overflow flag - True if overflow occurred |
| C | Carry flag - True if carry exists |

**Floating Point Operation Flags:**

| Flag | Description |
|------|-------------|
| R | Floating Reserved Operand - True if reserved operand exception |
| I | Floating Invalid - True if invalid operation |
| Z | Floating Zero Divide - True if division by zero |
| O | Floating Overflow - True if overflow |
| U | Floating Underflow - True if underflow |
| P | Floating Precision - True if precision loss |

**Flag Change Symbols:**

| Symbol | Meaning |
|--------|---------|
| - | No effect |
| * | Affected by state |
| 0 | Becomes 0 |

### 3.1 Machine Instructions

**Load/Store Instructions:**

| Instruction | Mnemonic | Operand | Flags SZVC |
|-------------|----------|---------|------------|
| Load | ld.b | disp16(reg),reg | ---- |
| | ld.h | | |
| | ld.w | | |
| Store | st.b | reg,disp16(reg) | ---- |
| | st.h | | |
| | st.w | | |

*ld.b, ld.h sign-extend 1 byte and 1 halfword values respectively when loading into register.*

**Arithmetic Instructions:**

| Instruction | Mnemonic | Operand | Flags |
|-------------|----------|---------|-------|
| Assign | mov | reg,reg | ---- |
| | | #imm5,reg | ---- |
| Add | add | reg,reg | **** |
| | | #imm5,reg | **** |
| | addi | #imm16,reg,reg | **** |
| | movea | | ---- |
| | movhi | #imm16,reg,reg | ---- |
| Subtract | sub | reg,reg | **** |
| Multiply | mul | reg,reg | ***- |
| | mulu | | ***- |
| Divide | div | reg,reg | ***- |
| | divu | | ***- |
| Compare | cmp | reg,reg | **** |
| | | #imm5,reg | **** |
| Flag | setf | #imm5,reg | ---- |

**Logical Instructions:**

| Instruction | Mnemonic | Operand | Flags |
|-------------|----------|---------|-------|
| AND | and | reg,reg | **0- |
| | andi | #imm16,reg,reg | |
| OR | or | reg,reg | **0- |
| | ori | #imm16,reg,reg | |
| XOR | xor | reg,reg | **0- |
| | xori | #imm16,reg,reg | |
| NOT | not | reg,reg | **0- |
| Left Shift | shl | reg,reg / #imm5,reg | **0- |
| Right Shift | shr | | **0- |
| Arithmetic Right Shift | sar | | **0- |

**I/O Instructions:**

| Instruction | Mnemonic | Operand | Flags |
|-------------|----------|---------|-------|
| Input | in.b | disp16(reg),reg | ---- |
| | in.h | | |
| | in.w | | |
| Output | out.b | reg,disp16(reg) | ---- |
| | out.h | | |
| | out.w | | |

**Branch Instructions:**

| Instruction | Mnemonic | Operand | Flags |
|-------------|----------|---------|-------|
| Unconditional | jmp | reg | ---- |
| | br | disp9 | |
| | jr | disp26 | |
| Call | jal | disp26 | ---- |
| Conditional | beq, bne, bhi, bhs, bls, blo, bgt, bge, ble, blt, bpl, bmi, bvs, bvc, bcs, bcc, bz, bnz, bl, bnl | disp9 | ---- |
| No-op | nop | none | ---- |

**Bit String Instructions:**

| Instruction | Mnemonic | Flags |
|-------------|----------|-------|
| | sch0bsu | -Z-- |
| | sch0bsd | -Z-- |
| | sch1bsu | -Z-- |
| | sch1bsd | -Z-- |
| | movbsu | ---- |
| | notbsu | ---- |
| | andbsu | ---- |
| | andnbsu | ---- |
| | orbsu | ---- |
| | ornbsu | ---- |
| | xorbsu | ---- |
| | xornbsu | ---- |

**Floating Point Instructions:**

| Instruction | Mnemonic | Operand | Flags SZVC | Flags RIZOIP |
|-------------|----------|---------|------------|--------------|
| Compare | cmpf.s | reg,reg | *Z0* | *----- |
| Float to Int | cvt.sw | | *Z0- | **---* |
| Truncate | trnc.sw | | *Z0- | **---* |
| Int to Float | cvt.ws | | *Z0* | -----* |
| Add | addf.s | | *Z0* | *--*** |
| Subtract | subf.s | | *Z0* | *--*** |
| Multiply | mulf.s | | *Z0* | *--*** |
| Divide | divf.s | | *Z0* | ****** |

**Special Instructions:**

| Instruction | Mnemonic | Operand | Flags |
|-------------|----------|---------|-------|
| Load to System Reg | ldsr | reg,psw | ---- |
| Store from System Reg | stsr | psw,reg | ---- |
| Interrupt | trap | imm5 | ---- |
| Compare Exchange | caxi | disp16(reg),reg | **** |
| Halt | halt | none | ---- |
| Return | reti | none | **** |
| | rts | | ---- |

### 3.2 Macro Instructions

See original document for detailed macro instruction tables including branch macros (jeq, jne, jhi, etc.), assignment macros (lea, mov.b/h/w/s, etc.), arithmetic macros (inc, dec, neg, etc.), special macros (push, pop), and flag macros (setfeq, setfne, etc.).

### 3.3 Structured Macros

Structured macros use at(r1) as a temporary work register.

**Conditionals:**

| Directive | Parameter |
|-----------|-----------|
| _if | cmpexp |
| _elseif | cmpexp |
| _else | |
| _endif | |

**cmpexp Components:**

| Component | Description |
|-----------|-------------|
| cmp | Comparison operator |
| reg | Register |
| imd | Immediate value |
| memory | Memory access (like $10(rg0)) |
| size | Comparison size (.b, .h, .w, .s, .ub, .uh) |
| label | Label |

**Comparison Operators:**

>, >=, <, <=, ==, !=, sgt (signed), sge, slt, sle

**Loops:**

| Directive | Description |
|-----------|-------------|
| _loop[size] | Loop with initializer |
| _endloop | End loop |
| _while | Loop while cmpexp is true |
| _endwhile | End while |
| _do | Do loop |
| _until | Loop while cmpexp is false |
| _break | Break from loop (optional cmpexp) |
| _continue | Continue to loop start (optional cmpexp) |

---

## Chapter 4: Assembler Pseudo-Instructions

### 4.1 Section Definition

**4.1.1 Section Definition with Origin Value**

1. `.text ["section_name"][,][origin_value]` - Assigns following to text section (instruction code)
2. `.data ["section_name"][,][origin_value]` - Assigns following to data section (initialized data)
3. `.bss ["section_name"][,][origin_value]` - Assigns following to bss section (uninitialized data). Only .lcomm can be used in this section.

Section names are truncated to 16 characters. Maximum 64 section names.

**4.1.2 Named Section Definition without Origin Value**

`.defseg <section_name>[,"section_class"]`

Section classes: text, data, bss, zero, offset

Examples:
```
.defseg seg1,"text"         ; text section (name: seg1)
.defseg seg2,"data"         ; data section (name: seg2)
.defseg seg3,"bss"          ; bss section (name: seg3)
.defseg seg4,"bss,zero"     ; bss:zero section (name: seg4)
.defseg seg5,"data,offset"  ; data:offset section (name: seg5)
```

`.seg <section_name>` - Specifies section for following code

### 4.2 Location Counter Control

`.align <expression>` - Aligns location counter to multiple of specified value (1-1024). Padding is filled with 0.

### 4.3 Symbol Declaration

1. `.globl <symbol>,<symbol>,...` - Makes symbols externally referenceable
2. `.extrn/.extern <symbol>,...` - Declares externally defined symbols
3. `.public/.entry <symbol>,...` - Declares symbols accessible from outside
4. `.allpub` - Makes all symbols externally accessible
5. `.comm <symbol>,<expression>` - Specifies common area
6. `.nextern/.nextrn <symbol>,...` - Declares symbols placed at $0-$FFFF
7. `.zextern/.zextrn [register] <symbol>,...` - Declares symbols placed at -$8000-$7FFF

### 4.4 Symbol Value Definition

1. `<symbol> .set <expression>` or `<symbol> = <expression>` - Definable (redefinable)
2. `<symbol> .equ <expression>` - Define symbol (not redefinable)
3. `<symbol> .defs <string>` - Define string symbol (redefinable)
4. `.struct` / `.ends` - Define offset table

### 4.5 Data Definition, Area Reservation

1. `.space/.ds <expression>` - Output zeros for expression value
2. `.byte/.db <expression>,...` - Assign to consecutive bytes
3. `.hword/.dh <expression>,...` - Assign to consecutive 2 bytes
4. `.word/.dw <expression>,...` - Assign to consecutive 4 bytes
5. `.str/.ascii <string>` - Assign string to consecutive bytes
6. `.strz <string>` - Assign string with automatic 0 terminator
7. `.lcomm symbol,size,alignment` - Define symbol in .bss section
8. `.end` - Indicates end of entire program

### 4.6 Macros

```
macro_name    .macro  [parameters,...]
              .local  [local_symbols,...]
              ... (statements)    ; macro body
              [.exitm]
              ... (statements)
              .endm
```

Parameters and local symbols replace word-by-word in statements. Use & to delimit partial word replacement or in strings.

### 4.7 Include

`.include filename` - Reads another source file. Can nest up to 16 times.

### 4.8 Binary File Reading

`.binclude filename` or `.include filename,b` - Reads binary file
`.binload "filename" [,offset[,size]]` - Reads binary data from file offset

### 4.9 Conditional Assembly

| Directive | Description |
|-----------|-------------|
| .if <expr> | Assemble if expr is true |
| .iff <expr> | Assemble if expr is false |
| .ifdef <symbol> | Assemble if symbol is defined |
| .ifndef <symbol> | Assemble if symbol is not defined |
| .else | Assemble if corresponding ifxx is false |
| .elseif <expr> | Assemble if previous false and expr true |
| .endif | End assembly control |
| .ifdif <str1>,<str2> | Assemble if strings differ |
| .ifidn <str1>,<str2> | Assemble if strings match |
| .ifb <string> | Assemble if string is empty |
| .ifnb <string> | Assemble if string exists |
| .ifcon <expr> | Assemble if expr is constant |

### 4.10 List Control

1. `.list` - Output listing until .nlist
2. `.nlist` - Don't output listing until .list
3. `.lall` - Output macro contents in listing
4. `.sall` - Don't output macro contents in listing

### 4.11 Repetition

```
.rept <expression>
...
.endm
```
Expands statements the specified number of times. Can nest up to 32 times with .macro.

### 4.12 Symbolic Debug

(For source code debugging of C compiler output)

1. `.file "<filename>"` - Output filename to object
2. `.ln <absolute_line_number>` - Output line number to object
3. `.bgnf function,type,class,tag,label` - Declare function entry
4. `.endf` - Declare function end
5. `.bgnb label` - Declare block entry
6. `.endb` - Declare block end
7. `.dbdef cmd_len,str_len,tag` - Set variable information

### 4.13 Error Generation

`.fail "error_string"` - Generate pseudo error

---

## Chapter 5: Assembler Usage Format

### 5.1 Command Input Format

```
fxas [options] filename
```

### 5.2 Option Types and Functions

| Option | Description |
|--------|-------------|
| -d<symbol> | Define symbol |
| -o <file> | Specify output file name (default: filename.o) |
| -p [file] | Generate assembly list file (default: filename.prn) |
| -i <path> | Specify include file path |
| -u | Treat undefined symbols as external references |
| -x | Output local symbol information to object |
| -e | Treat escape characters as regular characters |
| -z | Optimize branch instructions |
| -g | Output assembler source debug information |
| -S/-s | Input source code from stdin |

### 5.3 Help Message

The -? or -h switch displays the following help message:
```
FXAS Version 1.02 (C)1990-95 HUDSON SOFT
Usage: fxas [options] file
     -o file           output file name
     -i path           set include path
     -z                optimize jump
     -d symbol         define symbol
     -x                local symbol output
     -g                output debug status
     -e                string escape character skip
     -u                undefine symbol external
     -s                input from stdin
     -p[file]          output prn file
```

---

## Chapter 6: Instruction Expansion

This chapter explains the expansion of macro instructions.

### 6.1 Normal Instruction Expansion

**mov Instruction:**

`mov #imm16,reg` expands to movea instruction.
`mov #imm32,reg` expands to movhi, movea instructions.

Examples:
```
mov  #$7fff,rg0         ->  movea  #7fff,zero,rg0
mov  #$1fff0000,rg0     ->  movhi  #hi($1fff0000),zero,rg0
mov  #$7fffffff,rg0     ->  movhi  #hi1($7fffffff),zero,rg0
                            movea  #lo($7fffffff),rg0,rg0
```

**add Instruction:**

```
add #$7fff,rg0          ->  addi   #7fff,zero,rg0
add #$1fff0000,rg0      ->  addi   #hi($1fff0000),zero,rg0
add #$7fffffff,rg0      ->  movhi  #hi1($7fffffff),zero,at
                            movea  #lo($7fffffff),at,at
                            add    at,rg0
```

**cmp, div/divu/mul/mulu, and/or/xor Instructions:**

Similar expansion patterns using the assembler register (at) for values larger than immediate operand sizes.

### 6.2 Branch Macros

`jcond label` expands to reverse condition branch to next PC, then jr to label.

Example:
```
jeq label1    ->    bne    next_PC
                    jr     label1
                           <- next_PC
```

### 6.3 Assignment Macros

`lea label,reg` expands based on symbol type (zero page, gp relative, or 32-bit).

### 6.4 Arithmetic Macros, 6.5 Special Macros, 6.6 Flag Macros

See original document for detailed expansion rules.

---

## Chapter 7: Error Messages

See original Japanese document for complete error message listing.

---

## Copyright

**(C) 1990-95 HUDSON SOFT**
