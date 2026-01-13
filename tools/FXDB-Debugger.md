# FXDB - Debugger

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**FXDB.EXE (Ver.1.03)**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

1. [Debugger Overview](#chapter-1-debugger-overview)
2. [Debugger Usage](#chapter-2-debugger-usage)
3. [Command Notation](#chapter-3-command-notation)
4. [Debugger Commands](#chapter-4-debugger-commands)
5. [Macro Functions](#chapter-5-macro-functions)
6. [Debugger Messages](#chapter-6-debugger-messages)

---

## Chapter 1: Debugger Overview

This debugger is a tool for debugging programs created with the GMAKER Starter Kit programmer tools (C compiler FXCC.EXE, assembler FXAS.EXE, linker FXLK.EXE). This manual explains the usage of FXDB.EXE.

---

## Chapter 2: Debugger Usage

### 2.1 Startup Method

Start the debugger from the command line:

```
fxdb [switches] [@command_file] [command_input...]
```

#### Switches

| Switch | Description |
|--------|-------------|
| `-g` | Changes character input processing. Uses DOS input routines. Allows history drivers etc. to be used within the debugger |
| `-b` | Disables backup emulation |

#### Command File

A string beginning with `@` is recognized as a filename. Commands in the file are executed as debugger commands.

#### Command Line Input

Strings not beginning with `-` or `@` are executed as debugger commands at startup.

### 2.2 Environment Variables

#### PCFXBACKUP=\<filename\>

Specifies the file for SRAM backup emulation when using programs with filelib.a. Creates the file if it doesn't exist.
Default: `PCFXBACK.RAM` on floppy disk (32KB).

**Example:**
```
SET PCFXBACKUP=A:\FXGA\SRAM32K.RAM
```

#### PCFXCARD=\<filename\>[,"SIZE"]

Specifies the file for expansion card backup emulation. Creates the file if it doesn't exist. "SIZE" specifies the capacity when creating the file.

Available sizes:
- 32K, 64K, 128K, 256K, 512K, 1M, 2M, 4M, 8M

Default: `PCFXCARD.RAM` on floppy disk (128KB).

**Example:**
```
SET PCFXCARD=A:\FXGA\CARD64K.RAM,64K
```

### 2.3 Configuration File

The debugger loads `FXDBINIT` from the startup directory. This file can contain auto-execute commands, history, and aliases.

**Example:**
```
# FXDBINIT sample
autoexec
{
set hexout 1
set repeatmode 1
}
history
{
d    0
s
}
alias
{
ls   !ls
cat  !cat
}
```

### 2.4 Command Line Editing Keys

*Not available when started with -g option.*

| Key | Function |
|-----|----------|
| Up / CTRL+P / CTRL+W | Search history backwards |
| Down / CTRL+N / CTRL+R | Search history forwards |
| Left / CTRL+B | Move cursor one character left |
| Right / CTRL+F | Move cursor one character right |
| CTRL+A | Move cursor to beginning |
| CTRL+E | Move cursor to end |
| CTRL+D | Delete character at cursor |
| CTRL+H | Backspace |
| CTRL+K | Delete from cursor to end |
| CTRL+I / TAB | Command/symbol completion |

---

## Chapter 3: Command Notation

### 3.1 Expression Notation

Expressions can specify addresses at the assembler level.

#### Operators

| Operator | Description |
|----------|-------------|
| + | Addition |
| - | Subtraction |
| * | Multiplication |
| / | Division |
| % | Modulo |
| & | Logical AND |
| \| | Logical OR |
| ! | Logical NOT |
| ^ | Exclusive OR |

#### Address Expressions

| Format | Description | Example |
|--------|-------------|---------|
| Binary | Starts with `%` | %1010 |
| Octal | Starts with `\` | \72 |
| Decimal | Starts with `@` | @5270 |
| Hexadecimal | No prefix | 6a |
| Symbol | Starts with `.` or label name | .label |
| Internal variable | Starts with `#` | #lines |
| Register | Register name | gp |
| Current PC | Period only | . |
| Source line address | `file:line` format | foo.c:50 |

### 3.2 C Language Expression Notation

Use C language expression format:
- `123` - Decimal
- `0x123` - Hexadecimal
- `i` - Variable
- `*p` - Memory contents pointed to by pointer p

Variable scope depends on current program counter location, searched in order:
1. Variables declared in current block
2. Variables declared in current function
3. Static variables declared in current module
4. Globally declared variables

### 3.3 Operators in Expressions

#### Unary Operators

| Operator | Description |
|----------|-------------|
| ! | NOT operator |
| ~ | One's complement |
| + | Unary plus |
| - | Unary minus |
| ++ | Increment |
| -- | Decrement |
| * | Indirection |
| & | Address |
| (type) | Cast |
| sizeof | Size of |

#### Binary Operators

| Type | Operators |
|------|-----------|
| Arithmetic | * / \ % - |
| Shift | << >> |
| Relational | < > <= >= == != |
| Logical | & \| |
| Comma | , |

#### Ternary Operator
`?:` conditional operator

#### Assignment Operators
`=` `*=` `/=` `%=` `+=` `-=` `<<=` `>>=` `&=` `|=` `^=`

---

## Chapter 4: Debugger Commands

### 4.1 Command Syntax

```
<command_name> [<parameter>]
```

Size specifiers can be added after commands: `b` (byte), `h` (half-word), `w` (word).

Parameters in `[ ]` are optional.

`<range>` specifies address range:
```
<start> l<length>    or    <start> <end>
```

Multiple commands can be separated by `;` (semicolon).

### 4.2 Command Reference

#### Assembly and Disassembly

| Command | Description |
|---------|-------------|
| `a [address]` | One-line assembler - assembles V810 mnemonics to memory |
| `l [<range>]` | Disassemble specified range |

#### Breakpoints

| Command | Description |
|---------|-------------|
| `b` | Display all breakpoint information |
| `b <function>` | Set breakpoint at function |
| `b <file:line>` | Set breakpoint at source line |
| `b .` | Set breakpoint at current PC |
| `b <address>` | Set breakpoint at address |
| `b <bp>[@count]` | Set breakpoint with pass count |
| `bc <bp>` | Clear breakpoint (* for all) |
| `bd <bp>` | Disable breakpoint (* for all) |
| `be <bp>` | Enable breakpoint |
| `br <bp>` | Reset breakpoint counter |

#### Memory Operations

| Command | Description |
|---------|-------------|
| `d[size] [<range>]` | Dump memory |
| `e[size] [address] [data]` | Edit memory |
| `f[size] <range> <data>` | Fill memory with data |
| `m <range> <address>` | Move memory block |
| `ms[size] <range> <data>...` | Search memory for data |
| `w <name> <range>` | Write memory to file |

#### Execution Control

| Command | Description |
|---------|-------------|
| `g [start [,address]]` | Execute program (CTRL+B/C to stop) |
| `rg [start][,stop]` | Run program from __start or main |
| `s[=address][count]` | Step execute (subroutines as single step) |
| `t[=address][count]` | Trace execute (into subroutines) |
| `S` / `ss` / `U` / `us` | Step by C source line |
| `T` / `ts` | Trace by C source line |

#### Register Operations

| Command | Description |
|---------|-------------|
| `x` | Display marked registers |
| `x [register] [value]` | Set register value |
| `xa` | Display all registers |
| `ron <register>` | Mark register for display |
| `roff <register>` | Unmark register |
| `rst` | Reset target |

#### File Operations

| Command | Description |
|---------|-------------|
| `y <filename>` | Load debug file and symbols |
| `y@ <filename>` | Load symbol file only |
| `r <filename>` | Load executable data portion |
| `r@ <filename> [address]` | Load binary file to memory |

#### I/O Operations

| Command | Description |
|---------|-------------|
| `i[size] <address>` | Input from I/O port |
| `o[size] <address> <data>` | Output to I/O port |

#### Video RAM (HuC6270)

| Command | Description |
|---------|-------------|
| `vd <range>` | Dump HuC6270 RAM |
| `ve [address] [data]` | Edit HuC6270 RAM |
| `vf <range> <data>` | Fill HuC6270 RAM |
| `vg <range> <address>` | Transfer HuC6270 RAM to main memory |
| `vm <range> <address>` | Move within HuC6270 RAM |
| `vp <range> <address>` | Transfer main memory to HuC6270 RAM |
| `vy <filename> <address>` | Load file to HuC6270 RAM |

#### KRAM (HuC6272)

| Command | Description |
|---------|-------------|
| `kd [<range>]` | Dump HuC6272 RAM |
| `ke [address] [data]` | Edit HuC6272 RAM |
| `kf <range> <data>` | Fill HuC6272 RAM |
| `kg <range> <address>` | Transfer HuC6272 RAM to main memory |
| `km <range> <address>` | Move within HuC6272 RAM |
| `kp <range> <address>` | Transfer main memory to HuC6272 RAM |
| `ky <filename> <address>` | Load file to HuC6272 RAM |
| `kj` | Toggle Kanji display mode |

#### Texture Buffer (Packed Mode)

| Command | Description |
|---------|-------------|
| `pd [<range>]` | Dump texture buffer (packed) |
| `pe [<address>[data]]` | Edit texture buffer (packed) |
| `py <filename> [address]` | Load file to texture buffer (packed) |

#### Texture Buffer (Unpacked Mode)

| Command | Description |
|---------|-------------|
| `td [<range>]` | Dump texture buffer (unpacked) |
| `te [<address> [data]]` | Edit texture buffer (unpacked) |
| `tf <range> <data>` | Fill texture buffer (unpacked) |
| `ty <filename> [address]` | Load file to texture buffer (unpacked) |

#### Color Palette

| Command | Description |
|---------|-------------|
| `cd [<range>]` | Dump color palette memory |
| `ce [<address>][data]` | Edit color palette memory |
| `cf <range> <data>` | Fill color palette memory |

#### Source and Symbols

| Command | Description |
|---------|-------------|
| `v [line]` / `L [line]` | Display current source listing |
| `I[?,num]` | Switch current source file |
| `p [name]` | List symbols (wildcards supported) |

#### Expression Evaluation

| Command | Description |
|---------|-------------|
| `? <expression>` | Calculate expression |
| `c? <expression>` | Evaluate C language expression |
| `printf "format" [args]` | Print formatted output |

#### System Variables

| Command | Description |
|---------|-------------|
| `set [name] [value]` | Set system variable |
| `unset <name>` | Delete system variable |

**Built-in System Variables:**

| Variable | Description |
|----------|-------------|
| `printcode` | Non-zero: show machine code during disassembly |
| `savhis` | Non-zero: save history on exit (default: 1) |
| `repeatmode` | Non-zero: repeat last command on empty Enter (default: 1) |
| `hexout` | 1: hex operands, 2: hex displacement, 3: both |
| `regstyle` | Register display style (0: r-names, 1: special names, 2: alternate) |
| `rgadrs` | Start address for rg command |

#### History and Aliases

| Command | Description |
|---------|-------------|
| `h` | Display command history |
| `# [name [def]]` | Define command alias |
| `!!` | Execute previous command |

#### Redirection and Shell

| Command | Description |
|---------|-------------|
| `> [file]` | Redirect output to file |
| `>> [file]` | Append output to file |
| `< file` | Input commands from file |
| `@> <file>` | Record commands to file |
| `! [command]` | Execute shell command |

#### Control

| Command | Description |
|---------|-------------|
| `q` | Quit debugger |
| `echo <ON/OFF>` | Control debugger display |
| `y/n` | Pause command for confirmation |
| `\` | Repeat command until key press |
| `/\` | Repeat command with confirmation |
| `?` | Display command help |

---

## Chapter 5: Macro Functions

### 5.1 Macro Command Execution

Macros are executed like regular commands.

| Command | Description |
|---------|-------------|
| `macro <name>` | Define macro |
| `mlist [<name>]` | List macro(s) |
| `mdel <name>` | Delete macro |
| `mecho <on/off>` | Toggle macro echo |
| `endm` | End macro definition |

Arguments `&0`-`&9` are available within macros. `&*` expands to all arguments. `argc` contains argument count.

### 5.2 Control Statements

```c
while(<expr>) { }       // Conditional loop
if(<expr>) { } else { } // Conditional execution
break                   // Exit block
```

**Expression Operators:**

| Expression | Meaning |
|------------|---------|
| expr1==expr2 | True if equal |
| expr1!=expr2 | True if not equal |
| expr1>=expr2 | True if greater or equal |
| expr1>expr2 | True if greater |
| expr1<=expr2 | True if less or equal |
| expr1<expr2 | True if less |

### 5.3 Macro Examples

#### Watch Address Until Value Match

```
macro Watch
   b check_point
   while ( [&0] != &1 ) {
      g
   }
endm

Watch Address Data
```

#### Set Watch Point

```
macro ws
   if ( #argc > 0 ) {
      set waddr &0
      set wsave [#waddr] & ffff
      printf "watch point at %04x\n" #waddr
   } else {
      printf "usage:ws address\n"
   }
endm

ws address
```

#### Watch Trace

```
macro wt
   t
   if ( ([#waddr] & ff) != #wsave ) {
      printf "changed %x(%d) -> %x(%d) " #wsave #wsave [#waddr]&ff [#waddr]&ff
      set wsave [#waddr] & ff
   }
endm
```

---

## Chapter 6: Debugger Messages

### 6.1 Error Messages

| Message | Meaning |
|---------|---------|
| Bad parameter | Parameter specification error |
| Not enough memory | Insufficient memory |
| No source file | No source file loaded for source mode |
| ??: No such file or directory | File ?? not found |
| ?? is directory | ?? is a directory |
| Bus error in debugger | Debugger crashed |
| Segmentation fault in debugger | Debugger crashed |
| signal ?? | Signal ?? occurred |
| '??' is locked segment | Breakpoint set in trace-prohibited block |

### 6.2 V810 Messages

| Message | Meaning |
|---------|---------|
| opecode error | Illegal instruction executed |
| address error | Address error |
| key break | NMI sent |
| trace | Single step executed |
| soft break | trap 1xH instruction executed |
| zero divide | Division by zero |
| floating error | Floating point operation error |

---

## Copyright and Trademarks

- FXDB.EXE and FXDB.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
