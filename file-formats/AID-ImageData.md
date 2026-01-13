# AID File Format Specification

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**AID File Format Documentation**

NEC Home Electronics Co., Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: AID File Overview](#chapter-1-aid-file-overview)
- [Chapter 2: AID File Format](#chapter-2-aid-file-format)
  - [2.1 File Header](#21-file-header)
    - [2.1.1 acfilehdr_t Structure](#211-acfilehdr_t-structure)
    - [2.1.2 imagehdr_t Structure](#212-imagehdr_t-structure)
  - [2.2 Image Table](#22-image-table)
    - [2.2.1 imagetbl_t Structure](#221-imagetbl_t-structure)
- [Chapter 3: AID File Byte Alignment](#chapter-3-aid-file-byte-alignment)
  - [3.1 Endianness](#31-endianness)
  - [3.2 Alignment](#32-alignment)
- [Chapter 4: Data Types](#chapter-4-data-types)

---

## Chapter 1: AID File Overview

The AID file defines 2D image data used by the HuC6273.

AID files are provided in binary format and can be easily handled by FARL after loading into memory with simple procedures.

This document provides detailed information about the AID file structure.

---

## Chapter 2: AID File Format

The AID file consists of the following three types of structures:

1. **File Header** - File header (including Model Header)
2. **Image Table** - Placement table for managing sets of image data
3. **Image Data Block** - Image data

The following diagram shows the typical AID file structure:

```
+------------------+
|   File Header    |    64 bytes
+------------------+
|   Image table1   |    40 * n bytes
+------------------+
|   Image table2   |    40 * n bytes
+------------------+
|Image Data Block1 |    some bytes (64-bit aligned)
+------------------+
|Image Data Block2 |    some bytes (64-bit aligned)
+------------------+
|                  |
         :
```

### 2.1 File Header

The file header is a 64-byte binary structure containing common header information shared across AGD, AID, and ACD data files, as well as data specific to each file type.

The common header information consists of magic code, version information, comments, etc. The AID-specific information consists of image data name, data type, etc.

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
| `magic_code` | Identifier indicating AID file. Currently: AGD file = "AGD\0", AID file = "AID\0", ACD file = "ACD\0" |
| `version` | AID file format version. 4-byte string with 2-digit decimal, 1 alphabetic character, and \0 (NULL). Currently "20a\0" (2.0a). |
| `tool_name` | Name of the tool that created the AID file. 16-byte string, max 15 characters, padded with \0. |
| `comment` | Comment attached when creating the AID file. 16-byte string, max 15 characters, padded with \0. |
| `file_size` | Size of data stored in file (including tables). Equals total file size minus file header size. |
| `acparam` | Stores information specific to AGD/AID/ACD. |

The above 6 members are common to AGD/AID/ACD.

#### 2.1.2 imagehdr_t Structure

This structure is stored in the acparam area of acfilehdr_t and exists as part of it. Since pointer size varies by host, it's defined as fimagehdr_t for files and imagehdr_t for memory.

**File structure:**

```c
typedef struct { /* 16 bytes */
/* Aurora tools characteristic structure member <16 bytes> */
    CARD16  display_mode;       /* 48..49 */
    CARD16  colormap_type;      /* 50..51 */
    CARD16  colormap_id;        /* 52..53 */
    CARD16  imagetbl_cnt;       /* 54..55 */
    CARD32  imagetbl_addr;      /* 56..59 */
    CARD32  imagetbl_size;      /* 60..63 */
} fimagehdr_t;
```

**Memory structure:**

```c
typedef struct {
/* Aurora tools characteristic structure member */
    CARD16  display_mode;
    CARD16  colormap_type;
    CARD16  colormap_id;
    CARD16  imagetbl_cnt;
    void    *imagetbl_addr;
    CARD32  imagetbl_size;
} imagehdr_t;
```

| Field | Description |
|-------|-------------|
| `display_mode` | Display mode setting: `AC_DISP_MODE_NRM` = Normal mode, `AC_DISP_MODE_WDM` = Wide mode |
| `colormap_type` | Colormap type setting: `AC_CMAP_TYPE_INDEX9` (9-bit index), `AC_CMAP_TYPE_INDEX12` (12-bit index), `AC_CMAP_TYPE_I3C6` to `AC_CMAP_TYPE_I6C6` (various IC modes) |
| `colormap_id` | Colormap ID setting. Currently only default colormap is supported, so ID is always 1. `AC_DEFAULT_CMAP_ID` = 1 |
| `imagetbl_cnt` | Number of image tables directly linked to header. Maximum 65535. |
| `imagetbl_addr` | Byte offset from immediately after acfilehdr_t structure. In memory, becomes pointer to imagetbl_t structure. |
| `imagetbl_size` | Size of directly linked model tables. Equals sizeof(imagetbl_t) * imagetbl_cnt. |

### 2.2 Image Table

This structure enables hierarchical linking to hold model data hierarchically. Defined as fimagetbl_t for files and imagetbl_t for memory.

#### 2.2.1 imagetbl_t Structure

**File structure:**

```c
typedef struct { /* 40 bytes */
    CARD8   image_id;           /*  0..0  */
    CARD8   bank;               /*  1..1  */
    CARD8   image_format;       /*  2..2  */
    CARD8   reserved1[5];       /*  3..7  */
    CARD8   image_name[16];     /*  8..23  */
    CARD16  image_pos_x;        /* 24..25  */
    CARD16  image_pos_y;        /* 26..27  */
    CARD16  image_width;        /* 28..29  */
    CARD16  image_height;       /* 30..31  */
    CARD32  image_addr;         /* 32..35  */
    CARD32  image_size;         /* 36..39  */
} fimagetbl_t;
```

**Memory structure:**

```c
typedef struct {
    CARD8   image_id;
    CARD8   bank;
    CARD8   image_format;
    CARD8   reserved1[5];
    CARD8   image_name[16];
    CARD16  image_pos_x;
    CARD16  image_pos_y;
    CARD16  image_width;
    CARD16  image_height;
    void    *image_addr;
    CARD32  image_size;
} imagetbl_t;
```

| Field | Description |
|-------|-------------|
| `image_id` | Image data management ID number. Maximum 255. |
| `bank` | Texture buffer bank number where image data is stored. When targeting texture buffer, specifies the bank number. (ATT file contents take priority when operated via ATT file) |
| `image_format` | Image data format setting. See format definitions below. |
| `image_name` | Image data name. 16-byte string, max 15 characters, padded with \0. |
| `image_pos_x` | X address position within buffer where image data should be stored |
| `image_pos_y` | Y address position within buffer where image data should be stored |
| `image_width` | Horizontal size of image data (X direction) |
| `image_height` | Vertical size of image data (Y direction) |
| `image_addr` | Starting address of image data. Byte offset from after acfilehdr_t. In memory, becomes pointer to image data. |
| `image_size` | Size of image data in bytes |

#### Image Format Definitions

**For texture buffer data:**

| Format | Description |
|--------|-------------|
| `AID_IMG_FORMAT_INDEX9` | PACK mode 9-bit data. 9-bit data stored in half-word width area. Suitable for direct access writes to texture buffer. |
| `AID_IMG_FORMAT_INDEX12` | PACK mode 12-bit data. 12-bit data stored in half-word width area. For I=6,C=6 or 12-bit index color. Hardware supporting only 9-bit color treats this same as AID_IMG_UNPACK12. |
| `AID_IMG_FORMAT_INDEX16` | PACK mode 16-bit data. 16-bit data stored in half-word width area. Similar to INDEX12, but upper 4 bits can be used for overlay or random numbers when writing to frame buffer. |
| `AID_IMG_FORMAT_INDEX8` | PACK mode 8-bit data. 8-bit data stored in byte width area. Currently reserved only, not yet supported. |
| `AID_IMG_FORMAT_UNPACK12` | UNPACK mode 12-bit data. 12-bit data stored in half-word width area. Suitable for use with put texture image command. |
| `AID_IMG_FORMAT_YUV888` | Y,U,V 8-bit each, 24-bit data. Reserved for YUV color data, not yet supported. |
| `AID_IMG_FORMAT_YUV844` | Y,U,V 8,4,4-bit, 16-bit data. Reserved for YUV color data, not yet supported. |
| `AID_IMG_FORMAT_RGB888` | R,G,B 8-bit each, 24-bit data. Reserved for RGB color data, not yet supported. |
| `AID_IMG_FORMAT_RGB555` | R,G,B 5-bit each, 15-bit data. Reserved for RGB color data, not yet supported. |

**For display buffer (background) data:**

The same formats are available with `AID_BG_FORMAT_` prefix:
- `AID_BG_FORMAT_INDEX9`
- `AID_BG_FORMAT_INDEX12`
- `AID_BG_FORMAT_INDEX16`
- `AID_BG_FORMAT_INDEX8`
- `AID_BG_FORMAT_UNPACK12`
- `AID_BG_FORMAT_YUV888`
- `AID_BG_FORMAT_YUV844`
- `AID_BG_FORMAT_RGB888`
- `AID_BG_FORMAT_RGB555`

Note: Not all tools support all formats. Please refer to each tool's manual for supported formats.

---

## Chapter 3: AID File Byte Alignment

### 3.1 Endianness

AID files are provided in little-endian binary format. The MSB (Most Significant Bit) appears at the highest byte position, and the LSB (Least Significant Bit) appears at byte 0.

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

Data types used in AID files are defined in actype.h:

| Type | Description |
|------|-------------|
| `CARD8` | 8-bit unsigned integer |
| `CARD16` | 16-bit unsigned integer |
| `CARD32` | 32-bit unsigned integer |
| `CARD64` | 64-bit unsigned integer (not used in AID) |
| `CARDF32` | 32-bit IEEE floating-point (not used in AID) |

Note that definitions may vary depending on the compiler.

---

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
