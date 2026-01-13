# FXLK - Linker

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**FXLK.EXE (Ver.1.03)**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

1. [Linker Overview](#chapter-1-linker-overview)
2. [Linker Output Files](#chapter-2-linker-output-files)
3. [Usage](#chapter-3-usage)
4. [Segment Specification](#chapter-4-segment-specification)
5. [Special Symbols](#chapter-5-special-symbols)
6. [Error Messages](#chapter-6-error-messages)

---

## Chapter 1: Linker Overview

This linker combines object files and outputs executable format files. When combining objects, it resolves external reference symbol information referenced between different files. It can also utilize library files, linking object files from library files as needed.

For details on linker output files, see [Chapter 2: Linker Output Files](#chapter-2-linker-output-files).

---

## Chapter 2: Linker Output Files

The linker produces standard output files and switch-specified output files.

### 2.1 Standard Output Files

The standard executable format file has the `.ex` extension. This file includes source code debugging information. To perform source code debugging, this file must be used.

If no executable filename is specified, the output is named after the first object file specified to the linker with `.ex` extension.

**Example:**
```
fxlk test1.o test2.o test3.o  ->  test1.ex
```

#### .ex File Structure

```
+---------------------------+
|      File Header          |
+---------------------------+
+---------------------------+
|    Segment Header 1       |
+---------------------------+
            .
            .
            .
+---------------------------+
|    Segment Header n       |
+---------------------------+
+---------------------------+
|        Raw Data 1         |
+---------------------------+
            .
            .
            .
+---------------------------+
|        Raw Data n         |
+---------------------------+
+---------------------------+
|     Command Data 1        |
+---------------------------+
            .
            .
            .
+---------------------------+
|     Command Data n        |
+---------------------------+
+---------------------------+
| Public Symbol Table       |
+---------------------------+
+---------------------------+
| Public Symbol String      |
+---------------------------+
+---------------------------+
| External Symbol String    |
+---------------------------+
+---------------------------+
| Debug Info Table          |
+---------------------------+
+---------------------------+
| Debug Info String         |
+---------------------------+
```

Segment headers, raw data, and command data each correspond to one segment.

### 2.2 Switch-Specified Output Files

The following 6 types of files can be output via switch specification. However, when specifying files (1)-(4), the standard executable file (.ex) is not output. Only one of these files can be specified at a time.

See [3.2 Startup Switches](#32-startup-switches) for switch details.

#### (1) .bx File - Binary Executable

```
+-------------------------------+
|  File Header (16 bytes)       |
+-------------------------------+
+-------------------------------+
|  Raw Data Length 1 (2 bytes)  |
+-------------------------------+
+-------------------------------+
|  Start Address 1 (4 bytes)    |
+-------------------------------+
+-------------------------------+
|        Raw Data 1             |
+-------------------------------+
            .
            .
            .
+-------------------------------+
|  Raw Data Length n (2 bytes)  |
+-------------------------------+
+-------------------------------+
|  Start Address n (4 bytes)    |
+-------------------------------+
+-------------------------------+
|        Raw Data n             |
+-------------------------------+
+-------------------------------+
|  End Mark (2 bytes)           |
+-------------------------------+
```

#### (2) .mx File - Motorola S-Format

Data records and end records in standard Motorola S-format with record type, byte count, start address, data, and checksum fields.

#### (3) .bin File - Binary (Raw Data Only)

Binary file containing only raw data.

#### (4) .hex File - Intel HEX Format

Intel HEX format file. Standard Intel HEX format for sizes up to 64K; special format for sizes exceeding 64K.

#### (5) .sym File - Symbol Information

Symbol information file.

#### (6) .map File - Map File

Text file containing segment information and symbol information for each object file and executable file.

---

## Chapter 3: Usage

### 3.1 Startup Method

To start FXLK, enter:
```
>FXLK [switches] filename
```

### 3.2 Startup Switches

#### (1) @filename
Specifies an indirect file containing switches and filenames.

**Example indirect file (linkfile):**
```
-o prog.ex
test_1.o
    .
    .
    .
test_n.o
```
Usage: `fxlk @linkfile`

#### (2) -S segment_count
Specifies maximum segment count (default: 64).

#### (3) -s filename
References symbol information from a file other than the linked object files.

**Example:**
```
fxlk -s symbol.ex test_1.o test_2.o
```

#### (4) -o filename
Specifies output executable filename.

#### (5) -l pathname
Specifies path for object files to link.

**Example:**
```
fxlk -l sample test.o  ->  sample\test.o
```

#### (6) -n
Suppresses source code debug information output.

#### (7) -p segment_name,address[,segment_size]
Specifies segment start address and size. See [Chapter 4](#chapter-4-segment-specification) for details.

#### (8) -m[filename]
Outputs map file. Default filename: `executable_name.map`

#### (9) -v
Verbose mode - displays segment addresses and lengths after linking.

#### (10) -M[filename]
Outputs Motorola S-format file. Default: `first_object_name.mx`

#### (11) -P[address]
Specifies start address for Motorola S-format (default: 0).

#### (12) -b[filename]
Outputs binary executable file. Default: `first_object_name.bx`

#### (13) -B[filename]
Outputs binary file. Default: `first_object_name.bin`

#### (14) -e mode
Performs operations on file instead of memory:
- `-e1`: Raw data on executable file
- `-e2`: Raw data and debug info on executable file
- `-e3`: Raw data and debug info on temporary file

#### (15) -y[filename]
Outputs symbol information file. Default: `executable_name.sym`

#### (16) -H[filename]
Outputs Intel HEX format file. Default: `first_object_name.hex`

#### (17) -r
Outputs relocatable object file.

#### (18) -I
Disables segment address overlap checking.

### 3.3 Using Library Files

The linker can use library files created with the librarian, linking registered object files as needed.

#### Specifying Library Files
Specify library files in command line or indirect file just like object files.

#### Specification Order
Normally, specify all object files before (to the left of) library files.

**Example:**
```
fxlk test1.o test2.o test3.o lib1.a lib2.a
```

If library files are specified first, the linker may not correctly search for necessary object files.

When library file objects reference other library file objects, specify the referencing (higher-level) library first.

---

## Chapter 4: Segment Specification

Specify segments at FXLK startup using one of two formats:

**Format 1:**
```
-p segment_name,start_address[,segment_size]
```

**Format 2:**
```
/segment_name:start_address[,ROM_address[,segment_size]]
```

- Addresses are 32-bit hexadecimal
- If ROM address is omitted, segment start address becomes ROM address
- If ROM address is `null`, the object is not output

**Example:**
```
/vector:7FE0,null
```

Use `+` to allocate multiple segments to consecutive addresses:
```
-p seg1+seg2+seg3,8000
/seg1+seg2+seg3:8000
```

This allocates seg1, seg2, seg3 consecutively starting at address 8000.

**Example:**
```
FXLK -B -pcseg+dseg,8000 -pbseg,100000 test.o
```

---

## Chapter 5: Special Symbols

### 5.1 Symbol Names

The linker outputs symbols containing start and end addresses for each segment.

| Segment | Start Address | End Address |
|---------|--------------|-------------|
| cseg | _Scseg | _Ecseg |
| dseg | _Sdseg | _Edseg |
| bseg | _Sbseg | _Ebseg |
| zseg | _Szseg | _Ezseg |
| gdseg | _Sgdseg | _Egdseg |
| gbseg | _Sgbseg | _Egbseg |

For user-defined segments, `_S` and `_E` are prepended to the segment name.

**Example:** Segment named "Text"
```
defseg Text,"text"
seg    Text
    .
    .
```
Produces symbols: `_SText` (start), `_EText` (end)

### 5.2 GP Register Relative Segments

Segments with GP register relative attribute have special address values set for their start/end symbols.

Symbols in these segments are accessed in the range -$8000 to $7FFF relative to the GP register base, so $8000 is added to each value.

When using `near` in C compiler, GP-relative code is generated. The startup.o sets GP register initial value to `#_Sgdseg`.

---

## Chapter 6: Error Messages

| Error Message | Meaning |
|--------------|---------|
| File not found | File not found |
| Illegal object file | Invalid object file |
| Unmatched segment type: ~ | Segment type mismatch |
| Multi definition (~) | Symbol multiply defined |
| Invalid segment origin (~) | Origin value set twice |
| Byte out of range | Byte range exceeded |
| Word out of range | Word range exceeded |
| Relative byte out of range | Relative byte offset exceeded |
| Relative word out of range | Relative word offset exceeded |
| Zero page out of range | Zero page range exceeded |
| Illegal expression | Invalid numeric expression |
| Illegal external expression | Invalid external expression |
| Illegal immediate size | Invalid immediate value |
| Not enough memory | Insufficient memory |
| Segment initialize error | Segment initialization error |
| Illegal segment defined ~ | Invalid segment defined |
| Duplicate segment defined | Segment defined twice |
| Illegal symbol defined (~) | Invalid symbol defined |
| Address overlapped: | Address overlap |
| Segment exceeds max length: | Segment exceeds specified maximum length |

---

## Copyright and Trademarks

- FXLK.EXE and FXLK.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
