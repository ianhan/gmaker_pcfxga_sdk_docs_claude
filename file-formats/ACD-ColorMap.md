# ACD File Format Specification

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**ACD File Format Documentation**

NEC Home Electronics Co., Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: ACD File Overview](#chapter-1-acd-file-overview)
- [Chapter 2: ACD File Format](#chapter-2-acd-file-format)
  - [2.1 File Header](#21-file-header)
    - [2.1.1 acfilehdr_t Structure](#211-acfilehdr_t-structure)
    - [2.1.2 colormaphdr_t Structure](#212-colormaphdr_t-structure)
  - [2.2 Colormap Table](#22-colormap-table)
    - [2.2.1 colormaptbl_t Structure](#221-colormaptbl_t-structure)
- [Chapter 3: ACD File Byte Alignment](#chapter-3-acd-file-byte-alignment)
  - [3.1 Endianness](#31-endianness)
  - [3.2 Alignment](#32-alignment)
- [Chapter 4: Data Types](#chapter-4-data-types)

---

## Chapter 1: ACD File Overview

The ACD file defines colormap data used by the HuC6273.

ACD files are provided in binary format and can be easily handled by FARL after loading into memory with simple procedures.

This document provides detailed information about the ACD file structure.

---

## Chapter 2: ACD File Format

The ACD file consists of the following three types of structures:

1. **File Header** - File header
2. **Colormap Table** - Placement table for managing colormap data sets
3. **Colormap Data Block** - Colormap data

The following diagram shows the typical ACD file structure:

```
+--------------------+
|   File Header      |  64 bytes
+--------------------+
|  Colormap table1   |  40 * n bytes
+--------------------+
|  Colormap table2   |  40 * n bytes
+--------------------+
|Colormap Data Block1|  some bytes (64-bit aligned)
+--------------------+
|Colormap Data Block2|  some bytes (64-bit aligned)
+--------------------+
|                    |
          :
```

### 2.1 File Header

The file header is a 64-byte binary structure containing common header information shared across AGD, AID, and ACD data files, as well as data specific to each file type.

The common header information consists of magic code, version information, comments, etc. The ACD-specific information consists of image data name, data type, etc.

The structure definition is shown below.

#### 2.1.1 acfilehdr_t Structure

```c
typedef struct { /* 64 bytes */
/* Aurora common file header structure member  <48 bytes> */
    CARD8   magic_code[4];      /*  0..3 */
    CARD8   version[4];         /*  4..7 */
    CARD8   tool_name[16];      /*  8..23 */
    CARD8   comment[16];        /* 24..39 */
    CARD32  file_size;          /* 40..43 */
    CARD32  reserved0;          /* 44..47 */
/* Aurora tools characteristic structure member <16 bytes> */
    CARD8   acparam[16];        /* 48..63 */
} acfilehdr_t;
```

| Field | Description |
|-------|-------------|
| `magic_code` | Identifier indicating ACD file. Currently defined as follows: AGD file = "AGD\0", AID file = "AID\0", ACD file = "ACD\0" |
| `version` | ACD file format version. Represented as a 4-byte string consisting of a 2-digit decimal number, 1 alphabetic character, and \0 (NULL). Each digit represents release number, version, and minor version. Currently "20a\0" (2.0a). |
| `tool_name` | Name of the tool that created the ACD file. 16-byte string with \0 (NULL) required at the 16th byte, allowing a maximum of 15 characters. Pad with \0 if shorter. |
| `comment` | Comment attached when creating the ACD file. 16-byte string with \0 (NULL) required at the 16th byte, allowing a maximum of 15 characters. Pad with \0 if shorter or no comment. |
| `file_size` | Size of data stored in the file (including tables). Equals the total file size minus the file header size. |
| `acparam` | Stores information specific to AGD/AID/ACD. |

The above 6 members are common to AGD/AID/ACD.

#### 2.1.2 colormaphdr_t Structure

This structure is stored in the acparam area of the acfilehdr_t structure and exists as part of the acfilehdr_t structure. Since pointer size varies by host, this structure is defined as fcolormaphdr_t for files and colormaphdr_t for memory.

**File structure:**

```c
typedef struct { /* 16 bytes */
/* Aurora tools characteristic structure member <16 bytes> */
    CARD16  display_mode;       /* 48..49 */
    CARD16  reserved1;          /* 50..51 */
    CARD16  reserved2;          /* 52..53 */
    CARD16  colortbl_cnt;       /* 54..55 */
    CARD32  colortbl_addr;      /* 56..59 */
    CARD32  colortbl_size;      /* 60..63 */
} fcolormaphdr_t;
```

**Memory structure:**

```c
typedef struct {
/* Aurora tools characteristic structure member */
    CARD16  display_mode;
    CARD16  reserved1;
    CARD16  reserved2;
    CARD16  colortbl_cnt;
    void    *colortbl_addr;
    CARD32  colortbl_size;
} colormaphdr_t;
```

| Field | Description |
|-------|-------------|
| `display_mode` | Display mode setting. `AC_DISP_MODE_NRM` = Normal mode, `AC_DISP_MODE_WDM` = Wide mode. Has no meaning in ACD files. |
| `colortbl_cnt` | Number of image tables directly linked to the header. Since model tables have a hierarchical structure, this does not contain the total number of model tables. Maximum is 65535 directly linked model tables. |
| `colortbl_addr` | Byte offset from immediately after the acfilehdr_t structure. Usually points to immediately after this colormaphdr_t structure. When expanded as a memory structure, it stores the actual address and becomes a pointer to the colortbl_t structure. |
| `colortbl_size` | Size of model tables directly linked to the header. Equals sizeof(colortbl_t) * colortbl_cnt. |

### 2.2 Colormap Table

This structure enables hierarchical linking to hold model data hierarchically. Since pointer size varies by host, this structure is defined as fcolormaptbl_t for files and colormaptbl_t for memory.

#### 2.2.1 colormaptbl_t Structure

**File structure:**

```c
typedef struct { /* 40 bytes */
    CARD8   color_type;         /*  0..0  */
    CARD8   reserved1;          /*  1..1  */
    CARD16  colormap_type;      /*  2..3  */
    CARD16  colormap_id;        /*  4..5  */
    CARD8   reserved2[16];      /*  6..21 */
    CARD16  ncolors;            /* 22..23 */
    CARD16  C_offset;           /* 24..25 */
    CARD16  I_offset;           /* 26..27 */
    CARD16  C_size;             /* 28..29 */
    CARD16  I_size;             /* 30..31 */
    CARD32  colormap_addr;      /* 32..35 */
    CARD32  colormap_size;      /* 36..39 */
} fcolormaptbl_t;
```

**Memory structure:**

```c
typedef struct {
    CARD8   color_type;
    CARD8   reserved1;
    CARD16  colormap_type;
    CARD16  colormap_id;
    CARD8   reserved2[16];
    CARD16  ncolors;
    CARD16  C_offset;
    CARD16  I_offset;
    CARD16  C_size;
    CARD16  I_size;
    void    *colormap_addr;
    CARD32  colormap_size;
} colormaptbl_t;
```

| Field | Description |
|-------|-------------|
| `color_type` | Colormap data format. Specifies data format such as YUV or RGB and bit definitions. Values: `ACD_COLOR_TYPE_YUV888` (Y,U,V 8-bit each, 24-bit), `ACD_COLOR_TYPE_YUV844` (Y,U,V 8,4,4-bit, 16-bit), `ACD_COLOR_TYPE_RGB888` (R,G,B 8-bit each, 24-bit), `ACD_COLOR_TYPE_RGB555` (R,G,B 5-bit each, 15-bit) |
| `colormap_type` | Colormap type. Values: `AC_CMAP_TYPE_INDEX9` (9-bit index mode), `AC_CMAP_TYPE_INDEX12` (12-bit index mode), `AC_CMAP_TYPE_I3C6` (I=3bit,C=6bit IC mode), `AC_CMAP_TYPE_I4C5` (I=4bit,C=5bit IC mode), `AC_CMAP_TYPE_I5C4` (I=5bit,C=4bit IC mode), `AC_CMAP_TYPE_I6C3` (I=6bit,C=3bit IC mode), `AC_CMAP_TYPE_I6C6` (I=6bit,C=6bit IC mode) |
| `ncolors` | Number of color entries held by the colormap data |
| `C_offset` | Starting C coordinate value where this colormap data will be installed based on IC mode |
| `I_offset` | Starting I coordinate value where this colormap data will be installed based on IC mode. Has no meaning in index mode. |
| `C_size` | C coordinate width where this colormap data will be installed based on IC mode |
| `I_size` | I coordinate width where this colormap data will be installed based on IC mode. Has no meaning in index mode. |
| `colormap_addr` | Starting address of colormap data. Expressed as byte offset from immediately after acfilehdr_t structure. When expanded as memory structure, stores actual address and becomes a pointer to image data. |
| `colormap_size` | Size of colormap data in bytes |

---

## Chapter 3: ACD File Byte Alignment

### 3.1 Endianness

ACD files are provided in little-endian binary format. The MSB (Most Significant Bit) of a data item appears at the highest byte position, and the LSB (Least Significant Bit) appears at byte 0.

For 32-bit data (4 bytes):

```
    MSB(31bit)                          LSB(0bit)
     +--------+--------+--------+--------+
     |7  ..  0|7  ..  0|7  ..  0|7  ..  0|
     +--------+--------+--------+--------+
          3        2        1        0 (byte)
```

Data value 12345678 (hex) appears as bytes 78, 56, 34, 12 in order.

### 3.2 Alignment

Headers, tables, and data must start at 64-bit aligned positions.

For example, if data is 6 bytes, the following data must start with 2 bytes of padding:

**Bad example:**
```
addr. +0 +1 +2 +3 +4 +5 +6 +7
0000  <-- 1st data ---> <----
0008  --- 2nd data ------> <-
0010  --- 3rd data ---> <----
```

**Good example:**
```
addr. +0 +1 +2 +3 +4 +5 +6 +7
0000  <-- 1st data ---> 00 00
0008  <-- 2nd data ----------
0010  -> 00 00 00 00 00 00 00
0018  <-- 3rd data ------> 00
```

---

## Chapter 4: Data Types

Data types used in ACD files are defined in actype.h. The data type definitions are as follows:

| Type | Description |
|------|-------------|
| `CARD8` | 8-bit unsigned integer |
| `CARD16` | 16-bit unsigned integer |
| `CARD32` | 32-bit unsigned integer |
| `CARD64` | 64-bit unsigned integer (not used in ACD) |
| `CARDF32` | 32-bit IEEE floating-point (not used in ACD) |

Note that definitions may vary depending on the compiler.

---

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
