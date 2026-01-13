# AGD File Format Specification

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**AGD File Format Documentation**

NEC Home Electronics Co., Ltd.
May 30, 1996

---

## Table of Contents

- [Chapter 1: AGD File Overview](#chapter-1-agd-file-overview)
- [Chapter 2: AGD File Format](#chapter-2-agd-file-format)
  - [2.1 File Header](#21-file-header)
    - [2.1.1 acfilehdr_t Structure](#211-acfilehdr_t-structure)
    - [2.1.2 modelhdr_t Structure](#212-modelhdr_t-structure)
  - [2.2 Model Table](#22-model-table)
    - [2.2.1 fmodeltbl_t Structure](#221-fmodeltbl_t-structure)
  - [2.3 Geometry Table](#23-geometry-table)
    - [2.3.1 fgeomtbl_t Structure](#231-fgeomtbl_t-structure)
  - [2.4 Geometry Data Block](#24-geometry-data-block)
- [Chapter 3: AGD File Byte Alignment](#chapter-3-agd-file-byte-alignment)
  - [3.1 Endianness](#31-endianness)
  - [3.2 Alignment](#32-alignment)
- [Chapter 4: Data Types](#chapter-4-data-types)
- [Appendix](#appendix)
  - [A.1 actype.h](#a1-actypeh)
  - [A.2 acfile.h](#a2-acfileh)
  - [A.3 agdfile.h](#a3-agdfileh)

---

## Chapter 1: AGD File Overview

The AGD file defines the Geometry type and its data for 3D model data handled by the HuC6273.

AGD files are provided in binary format and can be easily handled by FARL after loading into memory with simple procedures.

This document provides detailed information about the AGD file structure.

---

## Chapter 2: AGD File Format

The AGD file consists of the following four types of structures:

1. **File Header** - File header (including Model Header)
2. **Model Table** - Placement table for managing sets of Geometry Tables
3. **Geometry Table** - Placement table for geometry data contained in the model
4. **Geometry Data Block** - Geometric shape data

One model is defined per file using these descriptors.

The following diagram shows the typical AGD file structure:

```
+------------------+
|   File Header    |    64 bytes
+------------------+
|   Model table1   |    64 * n bytes
+------------------+
|   Model table2   |    64 * n bytes
+------------------+
| Geometry table1  |    64 * n bytes
+------------------+
| Geometry table2  |    64 * n bytes
+------------------+
| Geom Data Block1 |    some bytes (64-bit aligned)
+------------------+
| Geom Data Block2 |    some bytes (64-bit aligned)
+------------------+
|                  |
        :
```

### 2.1 File Header

The file header is a 64-byte binary structure containing common header information shared across AGD, AID, and ACD data files, as well as data specific to each file type.

The common header information consists of magic code, version information, comments, etc. The AGD-specific information consists of image data name, data type, etc.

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
| `magic_code` | Identifier indicating AGD file. Currently: AGD file = "AGD\0", AID file = "AID\0", ACD file = "ACD\0" |
| `version` | AGD file format version. 4-byte string with 2-digit decimal, 1 alphabetic character, and \0 (NULL). Currently "20a\0" (2.0a). |
| `tool_name` | Name of the tool that created the AGD file. 16-byte string, max 15 characters, padded with \0. |
| `comment` | Comment attached when creating the AGD file. 16-byte string, max 15 characters, padded with \0. |
| `file_size` | Size of data stored in file (including tables). Equals total file size minus file header size. |
| `acparam` | Stores information specific to AGD/AID/ACD. |

The above 6 members are common to AGD/AID/ACD.

#### 2.1.2 modelhdr_t Structure

This structure is stored in the acparam area of acfilehdr_t and exists as part of it. Since pointer size varies by host, it's defined as fmodelhdr_t for files and modelhdr_t for memory.

**File structure:**

```c
typedef struct { /* 16 bytes */
/* Aurora tools characteristic structure member <16 bytes> */
    CARD16  display_mode;       /* 48..49 */
    CARD16  colormap_type;      /* 50..51 */
    CARD16  colormap_id;        /* 52..53 */
    CARD16  modeltbl_cnt;       /* 54..55 */
    CARD32  modeltbl_addr;      /* 56..59 */
    CARD32  modeltbl_size;      /* 60..63 */
} fmodelhdr_t;
```

**Memory structure:**

```c
typedef struct {
/* Aurora tools characteristic structure member */
    CARD16  display_mode;
    CARD16  colormap_type;
    CARD16  colormap_id;
    CARD16  modeltbl_cnt;
    void    *modeltbl_addr;
    CARD32  modeltbl_size;
} modelhdr_t;
```

| Field | Description |
|-------|-------------|
| `display_mode` | Display mode setting. `AC_DISP_MODE_NRM` = Normal mode, `AC_DISP_MODE_WDM` = Wide mode |
| `colormap_type` | Colormap type setting: `AC_CMAP_TYPE_INDEX9` (9-bit index), `AC_CMAP_TYPE_INDEX12` (12-bit index), `AC_CMAP_TYPE_I3C6` to `AC_CMAP_TYPE_I6C6` (various IC modes) |
| `colormap_id` | Colormap ID setting. Currently only default colormap is supported, so ID is always 1. `AC_DEFAULT_CMAP_ID` = 1 |
| `modeltbl_cnt` | Number of image tables directly linked to header. Maximum 65535. |
| `modeltbl_addr` | Byte offset from immediately after acfilehdr_t structure. In memory, becomes pointer to modeltbl_t structure. |
| `modeltbl_size` | Size of directly linked model tables. Equals sizeof(modeltbl_t) * modeltbl_cnt. |

### 2.2 Model Table

This structure enables hierarchical linking to hold model data hierarchically. Defined as fmodeltbl_t for files and modeltbl_t for memory.

#### 2.2.1 fmodeltbl_t Structure

**File structure:**

```c
typedef struct { /* 64 bytes */
    CARD8   table_type;         /*  0..0  */
    CARD8   model_id;           /*  1..1  */
    CARD16  ngeometries;        /*  2..3  */
    CARD8   modelname[16];      /*  4..19 */
    CARDF32 scale[3];           /* 20..31 */
    CARDF32 bbox[6];            /* 32..55 */
    CARD32  geomtbl_addr;       /* 56..59 */
    CARD32  geomtbl_size;       /* 60..63 */
} fmodeltbl_t;
```

**Memory structure:**

```c
typedef struct {
    CARD8   table_type;
    CARD8   model_id;
    CARD16  ngeometries;
    CARD8   modelname[16];
    CARDF32 scale[3];
    CARDF32 bbox[6];
    void    *geomtbl_addr;
    CARD32  geomtbl_size;
} modeltbl_t;
```

| Field | Description |
|-------|-------------|
| `table_type` | Structure type flag. Indicates whether pointing to geomtbl_t or modeltbl_t structure. Can point to multiple modeltbl_t structures for hierarchical models. |
| `model_id` | Model data management ID number. Maximum 255. |
| `ngeometries` | Number of geometric shapes. Maximum 65535. When pointing to modeltbl_t, contains the count of referenced modeltbl_t structures. |
| `modelname` | Model name. 16-byte string, max 15 characters, padded with \0. |
| `scale` | Scaling values as floating-point: scale[0]=X, scale[1]=Y, scale[2]=Z coordinate scales |
| `bbox` | Bounding box values as floating-point: bbox[AGD_MAX_X/Y/Z]=max coordinates (0,1,2), bbox[AGD_MIN_X/Y/Z]=min coordinates (3,4,5). When pointing to modeltbl_t, contains max/min for all hierarchical data. |
| `geomtbl_addr` | Position of geomtbl_t or modeltbl_t structure. Byte offset from after acfilehdr_t. In memory, becomes pointer. |
| `geomtbl_size` | Size of directly linked geomtbl_t structures. Equals sizeof(fgeomtbl_t) * ngeometries (or sizeof(fmodeltbl_t) * ngeometries when pointing to modeltbl_t). |

### 2.3 Geometry Table

This structure points to actual geometry data.

#### 2.3.1 fgeomtbl_t Structure

**File structure:**

```c
typedef struct { /* 64 bytes */
    CARD8   geometry_type;      /*  0..0  */
    CARD8   geometry_id;        /*  1..1  */
    CARD8   texture_tag;        /*  2..2  */
    CARD8   reserved1;          /*  3..3  */
    CARDF32 bbox[6];            /*  4..27 */
    CARD32  data_type;          /* 28..31 */
    CARD32  nelements;          /* 32..35 */
    CARD32  vertices;           /* 36..39 */
    CARD32  vnormals;           /* 40..43 */
    CARD32  fnormals;           /* 44..47 */
    CARD32  vcolor;             /* 48..51 */
    CARD32  fcolor;             /* 52..55 */
    CARD32  gcolor;             /* 56..59 */
    CARD32  vtexi;              /* 60..63 */
} fgeomtbl_t;
```

**Memory structure:**

```c
typedef struct {
    CARD8   geometry_type;
    CARD8   geometry_id;
    CARD8   texture_tag;
    CARD8   reserved1;
    CARDF32 bbox[6];
    CARD32  data_type;
    CARD32  nelements;
    void    *vertices;
    void    *vnormals;
    void    *fnormals;
    void    *vcolor;
    void    *fcolor;
    void    *gcolor;
    void    *vtexi;
} geomtbl_t;
```

| Field | Description |
|-------|-------------|
| `geometry_type` | Geometry data shape type: `AGD_GEOM_TRISTRIP` (Triangle Strip), `AGD_GEOM_TRILIST` (Triangle List), `AGD_GEOM_POLYLINE` (Poly Line), `AGD_GEOM_LINELIST` (Line List), `AGD_GEOM_PNTLIST` (Point List) |
| `geometry_id` | Geometry data management ID number. Maximum 255. |
| `texture_tag` | Texture ID number described in ATT file. Set values >= 1. Maximum 255. |
| `bbox` | Geometry data bounding box. Same format as modeltbl_t bbox. |
| `data_type` | Geometry data type. Specifies fixed or floating-point for VERTEX/VNORM/FNORM/UV elements: `AGD_FLOAT_VERTEX/VNORM/FNORM/UV` for floating-point, `AGD_FIX_VERTEX/VNORM/FNORM/UV` for fixed-point, `AGD_FLOAT_ALL` or `AGD_FIX_ALL` for all data |
| `nelements` | Number of elements (triangles/lines/points) in geometry data |
| `vertices` | Starting address of vertex coordinate data. Byte offset from after acfilehdr_t. In memory, becomes pointer to coordinate data. |
| `vnormals` | Starting address of vertex normal data. 0 or NULL if unused. |
| `fnormals` | Starting address of face normal data. 0 or NULL if unused. |
| `vcolor` | Starting address of vertex color data. 0 or NULL if unused. |
| `fcolor` | Starting address of face color data. 0 or NULL if unused. |
| `gcolor` | Starting address of global color data. 0 or NULL if unused. |
| `vtexi` | Starting address of UV coordinate data. 0 or NULL if unused. |

### 2.4 Geometry Data Block

The Geometry Data Block is a collection of vertex data and normal data used by each geometry. Each data is used by FARL functions, etc.

Model data format must match the data format specified in data_type.

Each data's starting position is the address specified in each geometry table entry (byte offset from after acfilehdr_t), and size depends on nelements and data_type.

---

## Chapter 3: AGD File Byte Alignment

### 3.1 Endianness

AGD files are provided in little-endian binary format. The MSB appears at the highest byte position, and the LSB appears at byte 0.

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

Data types used in AGD files are defined in actype.h:

| Type | Description |
|------|-------------|
| `CARD8` | 8-bit unsigned integer |
| `CARD16` | 16-bit unsigned integer |
| `CARD32` | 32-bit unsigned integer |
| `CARD64` | 64-bit unsigned integer (not used in AGD) |
| `CARDF32` | 32-bit IEEE floating-point |

Note that definitions may vary depending on the compiler.

---

## Appendix

### A.1 actype.h

```c
/*  static char SccsId[] = "@(#)actype.h    1.2   7/19/95";
 *
 *      Copyright (c) KUBOTA Corporation,
 *      1994, 1995 All Rights Reserved
 *
 *  This software comprises unpublished confidential information of
 *  KUBOTA Corp. and may not be used, copied or made available to anyone,
 *  except in accordance with the license under which it is furnished.
 */

#ifndef __ACTYPE_H__
#define __ACTYPE_H__

/* Card size define */
#ifdef __VCC__
#define CARDF32 float
#define CARD32 unsigned int
#define CARD16 unsigned short
#define CARD8 unsigned char

#else
#if (defined(__osf__) && defined(__alpha))
typedef unsigned long   CARD64;
typedef unsigned int    CARD32;
typedef unsigned short  CARD16;
typedef unsigned char   CARD8;
typedef float           CARDF32;
#else
#ifdef __BORLANDC__
typedef unsigned long   CARD32;
typedef unsigned short  CARD16;
typedef unsigned char   CARD8;
typedef float           CARDF32;
#else
#ifdef __WATCOMC__
typedef unsigned int    CARD32;
typedef unsigned short  CARD16;
typedef unsigned char   CARD8;
typedef float           CARDF32;
#endif /* __WATCOM__ */
#endif /* __BORLANDC__ */
#endif /* __osf__ */

#ifndef u_char
typedef unsigned char u_char;
#endif
#ifndef u_short
typedef unsigned short u_short;
#endif
#ifndef u_int
typedef unsigned int u_int;
#endif

#endif /* __VCC__ */

#endif /* __ACTYPE_H__ */
```

### A.2 acfile.h

```c
/*  static char SccsId[] = "@(#)acfile.h    1.5   7/10/95";
 *
 *      Copyright (c) KUBOTA Corporation,
 *      1994, 1995 All Rights Reserved
 *
 *  This software comprises unpublished confidential information of
 *  KUBOTA Corp. and may not be used, copied or made available to anyone,
 *  except in accordance with the license under which it is furnished.
 */

#include "actype.h"

#ifndef _AURORA_DATA_FILE_HEADER_
#define _AURORA_DATA_FILE_HEADER_

/********************************************************
   ALL the DATA Blocks must be aligned on 64 bit.
**********************************************************/

#define AC_ALIGN64(a)   ((a%8)?((a/8)+8):(a))  /* 8 byte align */

/*------------------------------------------------------------------*/
#ifndef NULL
#define NULL    (0)
#endif

/*------------------------------------------------------------------*/
/* Magic code string <magic_code> */
#define AGD_MAGIC       "AGD"       /* 'A' 'G' 'D' '\0' */
#define AID_MAGIC       "AID"       /* 'A' 'I' 'D' '\0' */
#define ACD_MAGIC       "ACD"       /* 'A' 'C' 'D' '\0' */

/* Version code string <version> */
#define AC_VERSION_10a      "10a"       /* '1' '0' 'a' '\0' */
#define AC_VERSION_20a      "20a"       /* '2' '0' 'a' '\0' */

/* Display mode <display_mode> */
#define AC_DISP_MODE_NRM    (0)         /* 256x256 */
#define AC_DISP_MODE_WDM    (1 << 0)    /* 320x200 */

/* Colormap type <colormap_type> */
#define AC_CMAP_TYPE_INDEX9     0
#define AC_CMAP_TYPE_INDEX12    1
#define AC_CMAP_TYPE_I3C6       2
#define AC_CMAP_TYPE_I4C5       3
#define AC_CMAP_TYPE_I5C4       4
#define AC_CMAP_TYPE_I6C3       5
#define AC_CMAP_TYPE_I6C6       6

/* Colormap id <colormap_id> */
#define AC_DEFAULT_CMAP_ID      0

/* Color type definitions */
#define AC_COLOR_TYPE_INDEX9        0
#define AC_COLOR_TYPE_INDEX12       1
#define AC_COLOR_TYPE_INDEX16       2
#define AC_COLOR_TYPE_INDEX8        3
#define AC_COLOR_TYPE_YUV888        16
#define AC_COLOR_TYPE_YUV844        17
#define AC_COLOR_TYPE_RGB888        32
#define AC_COLOR_TYPE_RGB555        33

/*------------------------------------------------------------------*/
/*  Aurora Common Header File Format                */
/*------------------------------------------------------------------*/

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

/*------------------------------------------------------------------*/
/* Aurora Data file Type define         */
/*                                ++======== reserve    */
/*                ||++====== data type  */
/*                                ||||+--+== version #  */
#define ACFILETYPE_NONE     0x00000000
#define ACFILETYPE_AGD      0x00010000
#define ACFILETYPE_AID      0x00020000
#define ACFILETYPE_ACD      0x00030000
#define ACFILETYPE_BADFILE  0xffff0000

#define ACFILETYPE_10a      0x00001001  /* 10(hex)="10",01(hex)="a" */
#define ACFILETYPE_10b      0x00001002  /* 10(hex)="10",02(hex)="b" */
#define ACFILETYPE_10c      0x00001003  /*            :             */
#define ACFILETYPE_20a      0x00002001  /* 20(hex)="20",01(hex)="a" */
#define ACFILETYPE_20b      0x00002002  /* 20(hex)="20",02(hex)="b" */
#define ACFILETYPE_20c      0x00002003  /*            :             */
#define ACFILETYPE_BADVERSION   0xff00ffff

#define ACFILETYPE_ILLEGAL  0xffffffff  /* was -1 */
#define ACFILETYPE_ERROR    0xfffffffe  /* was -2 */

#define ACFILETYPE_CTRLMASK     0xff000000
#define ACFILETYPE_TYPEMASK     0x00ff0000
#define ACFILETYPE_VERSIONMASK  0x0000ffff

typedef CARD32  acfiletype_t;           /* signed 32bit integer */

#endif  /* _AURORA_DATA_FILE_HEADER_ */
```

### A.3 agdfile.h

```c
/*  static char SccsId[] = "@(#)agdfile.h   1.6   7/19/95";
 *
 *      Copyright (c) KUBOTA Corporation,
 *      1994, 1995 All Rights Reserved
 *
 *  This software comprises unpublished confidential information of
 *  KUBOTA Corp. and may not be used, copied or made available to anyone,
 *  except in accordance with the license under which it is furnished.
 */

#ifndef _AGD_FILE_HEADER__
#define _AGD_FILE_HEADER__

#if (defined(__osf__) && defined(__alpha))
#include    <values.h>
#else
#define MAXFLOAT      ((float)3.402e+38)
#endif

#include    "acfile.h"      /* Aurora Data file header */

/********************************************************************/

/* Table Type definitions <table_type> */
#define AGD_TBLTYPE_GEOMTBL 0
#define AGD_TBLTYPE_MODELTBL    1

/* Data Type definitions <data_type> */
#define AGD_SFT_FLOAT_VERTEX        0
#define AGD_SFT_FLOAT_VNORM     1
#define AGD_SFT_FLOAT_FNORM     2
#define AGD_SFT_FLOAT_UV        7

#define AGD_SFT_FIX_VERTEX      16
#define AGD_SFT_FIX_VNORM       17
#define AGD_SFT_FIX_FNORM       18
#define AGD_SFT_FIX_UV          23

#define AGD_FLOAT_VERTEX    (1<<AGD_SFT_FLOAT_VERTEX)
#define AGD_FLOAT_VNORM     (1<<AGD_SFT_FLOAT_VNORM)
#define AGD_FLOAT_FNORM     (1<<AGD_SFT_FLOAT_FNORM)
#define AGD_FLOAT_UV        (1<<AGD_SFT_FLOAT_UV)

#define AGD_FLOAT_ALL       ( AGD_FLOAT_VERTEX | \
                    AGD_FLOAT_VNORM | \
                    AGD_FLOAT_FNORM |\
                    AGD_FLOAT_UV )

#define AGD_FIX_VERTEX      (1<<AGD_SFT_FIX_VERTEX)
#define AGD_FIX_VNORM       (1<<AGD_SFT_FIX_VNORM)
#define AGD_FIX_FNORM       (1<<AGD_SFT_FIX_FNORM)
#define AGD_FIX_UV      (1<<AGD_SFT_FIX_UV)

#define AGD_FIX_ALL     ( AGD_FIX_VERTEX |\
                        AGD_FIX_VNORM | \
                    AGD_FIX_FNORM | \
                    AGD_FIX_UV )

/* Geometry Type definitions <geometry_type> */
#define AGD_GEOM_TRISTRIP   1
#define AGD_GEOM_TRILIST    2
#define AGD_GEOM_POLYLINE   3
#define AGD_GEOM_LINELIST   4
#define AGD_GEOM_PNTLIST    5

/* Bounding box definitions <bbox> */
#define AGD_MAX_X       0
#define AGD_MAX_Y       1
#define AGD_MAX_Z       2
#define AGD_MIN_X       3
#define AGD_MIN_Y       4
#define AGD_MIN_Z       5
#define AGD_MAX_FLOAT_PLUS  MAXFLOAT
#define AGD_MAX_FLOAT_MINUS (-MAXFLOAT)

#ifndef max
#define max(a,b)  ( ((a) > (b)) ? (a) : (b) )
#endif
#ifndef min
#define min(a,b)  ( ((a) < (b)) ? (a) : (b) )
#endif

/*******************
  for file image
 *******************/

/********************************************************************/
/* define type of file image structure */

typedef struct { /* 16 bytes */
/* Aurora tools characteristic structure member <16 bytes> */
    CARD16  display_mode;       /* 48..49 */
    CARD16  colormap_type;      /* 50..51 */
    CARD16  colormap_id;        /* 52..53 */
    CARD16  modeltbl_cnt;       /* 54..55 */
    CARD32  modeltbl_addr;      /* 56..59 */
    CARD32  modeltbl_size;      /* 60..63 */
} fmodelhdr_t;

typedef struct { /* 64 bytes */
    CARD8   table_type;         /*  0..0  */
    CARD8   model_id;           /*  1..1  */
    CARD16  ngeometries;        /*  2..3  */
    CARD8   modelname[16];      /*  4..19 */
    CARDF32 scale[3];           /* 20..31 */
    CARDF32 bbox[6];
    CARD32  geomtbl_addr;       /* 32..35 */
    CARD32  geomtbl_size;       /* 36..39 */
} fmodeltbl_t;

typedef struct { /* 64 bytes */
    CARD8   geometry_type;      /*  0..0  */
    CARD8   geometry_id;        /*  1..1  */
    CARD8   texture_tag;        /*  2..2  */
    CARD8   reserved1;          /*  3..3  */
    CARDF32 bbox[6];            /*  4..27 */
    CARD32  data_type;          /* 28..31 */
    CARD32  nelements;          /* 32..35 */
    CARD32  vertices;           /* 36..39 */
    CARD32  vnormals;           /* 40..43 */
    CARD32  fnormals;           /* 44..47 */
    CARD32  vcolor;             /* 48..51 */
    CARD32  fcolor;             /* 52..55 */
    CARD32  gcolor;             /* 56..59 */
    CARD32  vtexi;              /* 60..63 */
} fgeomtbl_t;

/********************************************************************/

/* define type of memory image structure */

typedef struct {
/* Aurora tools characteristic structure member */
    CARD16  display_mode;
    CARD16  colormap_type;
    CARD16  colormap_id;
    CARD16  modeltbl_cnt;
    void    *modeltbl_addr;
    CARD32  modeltbl_size;
} modelhdr_t;

typedef struct {
    CARD8   table_type;
    CARD8   model_id;
    CARD16  ngeometries;
    CARD8   modelname[16];
    CARDF32 scale[3];
    CARDF32 bbox[6];
    void    *geomtbl_addr;
    CARD32  geomtbl_size;
} modeltbl_t;

typedef struct {
    CARD8   geometry_type;
    CARD8   geometry_id;
    CARD8   texture_tag;
    CARD8   reserved1;
    CARDF32 bbox[6];
    CARD32  data_type;
    CARD32  nelements;
    void    *vertices;
    void    *vnormals;
    void    *fnormals;
    void    *vcolor;
    void    *fcolor;
    void    *gcolor;
    void    *vtexi;
} geomtbl_t;

#endif  /* _AGD_FILE_HEADER__ */
```

---

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
