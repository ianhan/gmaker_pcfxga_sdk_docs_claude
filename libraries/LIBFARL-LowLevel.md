# LIBFARL.A - FARL Low-Level HuC6273 Library Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**LIBFARL.A Documentation**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

- [Chapter 1: FARL Overview](#chapter-1-farl-overview)
  - [1.1 Function and Macro Names](#11-function-and-macro-names)
  - [1.2 Segments](#12-segments)
- [Chapter 2: FARL Function Summary](#chapter-2-farl-function-summary)
  - [2.1 Basic Functions](#21-basic-functions)
  - [2.2 Command Functions](#22-command-functions)
  - [2.3 Utility Functions](#23-utility-functions)
  - [2.4 Sprite Functions](#24-sprite-functions)
  - [2.5 CMT Functions](#25-cmt-functions)
- [Chapter 3: FarlInit() Register Initialization](#chapter-3-farlinit-register-initialization)

---

## Chapter 1: FARL Overview

This library contains basic functions for directly operating the HuC6273. Most functions are written emphasizing speed and simplicity, so they do not check passed parameters. Therefore, be careful not to set values outside the range.

### 1.1 Function and Macro Names

Basically, names follow this pattern:
- Functions: `FarlXxxxXxxx()`
- Macros: `FARL_XXXXXXXX`

### 1.2 Segments

The following segments are defined. Set them during linking:

```c
#pragma defseg (-C, farl_code)
#pragma defseg (-D, farl_data)
#pragma defseg (-Z, farl_zero)
#pragma defseg (-B, farl_bss)
```

---

## Chapter 2: FARL Function Summary

### 2.1 Basic Functions

Basic function group for accessing HuC6273.

#### 2.1.1 Initialize HuC6273 - FarlInit

**Format:**
```c
#include <farl.h>
int FarlInit()
```

**Parameters:** None

**Description:**
Must be called first when using FARL. Resets HuC6273, initializes registers, and clears Display buffer and Z buffer. See Chapter 3 for register initialization values.

**Note:** FarlGetConf() can be used independently without calling FarlInit().

**Return Value:**
- 0: HuC6273 exists
- -1: HuC6273 does not exist

---

#### 2.1.2 Reset HuC6273 - FarlReset

**Format:**
```c
#include <farl.h>
void FarlReset(int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `sw` | FARL_STATUS_CONTROL_HRST: Hard reset. All registers initialized to power-on initial values |
| | FARL_STATUS_CONTROL_SRST: Soft restart. FIFO is cleared and HuC6273 is restarted. All configurable register contents remain unchanged. |

**Description:**
Resets or restarts HuC6273.

**Return Value:** None

---

#### 2.1.3 Set Memory Map Register - FarlSetMemReg

**Format:**
```c
#include <farl.h>
void FarlSetMemReg(unsigned int addr, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `addr` | Register address |
| `data` | Data to write |

**Description:**
For register address (addr) and data to write (data), refer to HuC6273 manual and farl.h. Note that some memory map registers cannot be written.

**Return Value:** None

---

#### 2.1.4 Read Memory Map Register - FarlGetMemReg

**Format:**
```c
#include <farl.h>
unsigned short FarlGetMemReg(int addr)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `addr` | Register address |

**Description:**
For register address (addr), refer to HuC6273 manual and farl.h. Note that some memory map registers cannot be read.

**Return Value:** Value read from memory map register.

---

#### 2.1.5 Set TE Register - FarlSetTEReg

**Format:**
```c
#include <farl.h>
void FarlSetTEReg(int regid, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `regid` | Register ID |
| `data` | Value to set |

**Description:**
For register ID (regid) and data (data) meanings, refer to HuC6273 manual and farl.h. Note that individual register write functions are faster.

**Return Value:** None

---

#### 2.1.6 Read TE Register - FarlGetTEReg

**Format:**
```c
#include <farl.h>
unsigned short FarlGetTEReg(int regid, int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `regid` | Register ID |
| `sw` | FARL_NOBLK: Send request only, return without waiting for readback completion |
| | FARL_BLK: Wait until readback completes and return value |

**Description:**
For register ID (regid), refer to HuC6273 manual and farl.h. If sw is FARL_NONBLK, only the request is sent without waiting for readback completion. In that case, there is no return value. Poll the RBDONE bit in Interrupt status register or read from Read back register after being notified of readback completion by interrupt.

**Return Value:** (when sw==FARL_BLK) Value from TE register.

---

#### 2.1.7 Set PE Register - FarlSetPEReg

**Format:**
```c
#include <farl.h>
void FarlSetPEReg(int regid, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `regid` | Register ID |
| `data` | Value to set to PE register |

**Return Value:** None

---

#### 2.1.8 Read PE Register - FarlGetPEReg

**Format:**
```c
#include <farl.h>
unsigned short FarlGetPEReg(int regid, int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `regid` | Register ID |
| `sw` | FARL_NOBLK: Send request only, return without waiting |
| | FARL_BLK: Wait until readback completes |

**Return Value:** (when sw==FARL_BLK) PE register value.

---

#### 2.1.9 Write to Texture Buffer (Pack mode) - FarlWriteTxt

**Format:**
```c
#include <farl.h>
void FarlWriteTxt(unsigned short addr, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `addr` | Address from bank start (0x0000-0xfffe) |
| `data` | Write data (16bit) |

**Description:**
Writes data to Texture buffer as 16bit data in Pack mode (16bit access mode). Address is specified from the start of the bank set in CMT bank select register. addr must be even (word boundary). This function is mainly used to write 16bit data such as CMT and SCT.

**Return Value:** None

---

#### 2.1.10 Write to Texture Buffer (Unpack mode) - FarlWriteTxtUnpk

**Format:**
```c
#include <farl.h>
void FarlWriteTxtUnpk(unsigned short addr, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `addr` | Bank start address (0x0000-0xfffe) |
| `data` | Write data (9bit) |

**Description:**
Writes data to Texture buffer as 9bit data in Unpack mode (9bit access mode).

**Return Value:** None

---

#### 2.1.11-12 Write to Texture Buffer XY - FarlWriteTxtXY, FarlWriteTxtXYUnpk

**Format:**
```c
#include <farl.h>
void FarlWriteTxtXY(unsigned short x, unsigned short y, unsigned short data)
void FarlWriteTxtXYUnpk(unsigned short x, unsigned short y, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `x` | X coordinate from bank start (0-255) |
| `y` | Y coordinate from bank start (0-255) |
| `data` | Write data (16bit for XY, 9bit for XYUnpk) |

**Description:**
Writes data to Texture buffer. FarlWriteTxtXYUnpk is mainly used to write texel data.

**Return Value:** None

---

#### 2.1.13-16 Write to FIFO - FarlWriteFifo Functions

**Formats:**
```c
#include <farl.h>
void FarlWriteFifoH(unsigned short data)           // 16bit single
void FarlWriteFifoW(unsigned int data)             // 32bit single
void FarlWriteFifoHA(unsigned short *data, int num) // 16bit array
void FarlWriteFifoWA(unsigned int *data, int num)   // 32bit array
```

**Description:**
Writes data to FIFO. For 32bit writes, lower 16 bits are written first, then upper 16 bits. Functions check for FIFO space before writing, so FIFO will not overflow even with continuous calls.

**Return Value:** None

---

#### 2.1.17 Set Overlay LUT - FarlSetLut

**Format:**
```c
#include <farl.h>
void FarlSetLut(int num, unsigned short data)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `num` | LUT number (1-3) |
| `data` | Write data |

**Return Value:** None

---

#### 2.1.18 Read Overlay LUT - FarlGetLut

**Format:**
```c
#include <farl.h>
unsigned short FarlGetLut(int num, int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `num` | LUT number (1-3) |
| `sw` | FARL_NOBLK or FARL_BLK |

**Return Value:** (when sw==FARL_BLK) Value read from LUT.

---

#### 2.1.19 Set Light Vector - FarlSetLight

**Format:**
```c
#include <farl.h>
void FarlSetLight(int num, unsigned short x, unsigned short y, unsigned short z)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `num` | Light number (FARL_SET_LIGHT1 or FARL_SET_LIGHT2) |
| `x, y, z` | Light vector <1.0.15> |

**Description:**
Sets value x, y, z (<1.0.15> format) to the TE light vector specified by light number (num). Light vector must be normalized to length 1.

**Return Value:** None

---

### 2.2 Command Functions

#### 2.2.1 Read from Display/Z Buffer - FarlReadPixelDZ

**Format:**
```c
#include <farl.h>
unsigned short FarlReadPixelDZ(unsigned short x, unsigned short y, int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `x` | Display buffer/Z buffer X coordinate (0-255 or 0-319) |
| `y` | Display buffer/Z buffer Y coordinate (0-239 or 0-199) |
| `sw` | FARL_NOBLK or FARL_BLK |

**Description:**
Reads data from Display buffer/Z buffer. Which buffer to read from depends on PE target register setting.

**Return Value:** (when sw==FARL_BLK) Value read from Display buffer/Z buffer.

---

#### 2.2.2 Read from Texture Buffer - FarlReadPixelTxt

**Format:**
```c
#include <farl.h>
unsigned short FarlReadPixelTxt(unsigned short x, unsigned short y, int sw)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `x` | Texture buffer X coordinate (0-255) |
| `y` | Texture buffer Y coordinate (0-255) |
| `sw` | FARL_NOBLK or FARL_BLK |

**Description:**
Reads data from Texture buffer. Bank to read from depends on PE texture select register setting.

**Return Value:** (when sw==FARL_BLK) Value read from Texture buffer.

---

#### 2.2.3 Set TE Object Matrix - FarlSetTEObjMatrix

**Format:**
```c
#include <farl.h>
void FarlSetTEObjMatrix(unsigned short m[4][4])
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `m` | Matrix data to set |

**Description:**
Sets m[4][4] to TE object matrix. Data format is <1.8.7>.

**Return Value:** None

---

#### 2.2.4 Set TE Normal Matrix - FarlSetTENrmMatrix

**Format:**
```c
#include <farl.h>
void FarlSetTENrmMatrix(unsigned short m[3][3])
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `m` | Matrix data to set |

**Description:**
Sets m[3][3] to TE normal matrix. Data format is <1.0.15>.

**Return Value:** None

---

#### 2.2.5-6 Set TE Light Vectors - FarlSetLight1, FarlSetLight2

**Format:**
```c
#include <farl.h>
void FarlSetLight1(unsigned short x, unsigned short y, unsigned short z)
void FarlSetLight2(unsigned short x, unsigned short y, unsigned short z)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `x, y, z` | Light vector <1.0.15> |

**Description:**
Sets values x, y, z to TE light1/light2 vector. x, y, z are <1.0.15> format. Vector must be normalized to length 1. Set as a vector pointing toward the light source.

```
<Light Source>    <--------    Vector
```

**Return Value:** None

---

#### 2.2.7 Set TE Light Coefficient - FarlSetLightCoef

**Format:**
```c
#include <farl.h>
void FarlSetLightCoef(unsigned short coef[5])
```

**Description:**
Sets TE light coefficient register.

**Return Value:** None

---

#### 2.2.8-30 Various Register Set Functions

The library provides functions to set various HuC6273 registers:

| Function | Description |
|----------|-------------|
| FarlSetTEControlReg | Set TE control register |
| FarlSetWindowClipReg | Set TE window clip register |
| FarlSetWindowScaleReg | Set TE window scale register |
| FarlSetTEMeshPatternReg | Set TE mesh pattern register |
| FarlSetSrcMatrix | Set TE source matrix register (4x4) |
| FarlSetSrcMatrix3x3 | Set TE source matrix register (3x3) |
| FarlSetSrcMatrix3x1 | Set TE source matrix register (3x1) |
| FarlSetSrcMatrix6 | Set TE source matrix register (6) |
| FarlSetUVOffsetReg | Set TE UV offset register |
| FarlSetDefColorReg | Set TE default color register |
| FarlSetPETextureReg | Set PE texture select register |
| FarlSetPETargetReg | Set PE target register |
| FarlSetPEMaskReg | Set PE mask register |
| FarlSetPEControlReg | Set PE control register |
| FarlSetPEClearZReg | Set PE clear Z value register |
| FarlSetPEFrameCtrlReg | Set PE frame control register |
| FarlSetPEClearColorReg | Set PE clear color value register |
| FarlSetPEICMaskReg | Set PE IC mask register |
| FarlSetPEFlashICReg | Set PE flash IC value register |
| FarlSetPEClearTextureReg | Set PE clear texture select register |
| FarlSetPEClearMaskReg | Set PE clear mask register |
| FarlSetPECwtXOffReg | Set PE CWT X offset register |
| FarlSetPECwtYOffReg | Set PE CWT Y offset register |

---

#### 2.2.31 Fill Buffer Command - FarlFillBuffer

**Description:**
Issues Fill buffer command to HuC6273.

---

#### 2.2.32 Vertex Test Command - FarlVertexTest

**Description:**
Issues Vertex test command to HuC6273.

---

#### 2.2.33 TE Sync Command - FarlTESync

**Description:**
Issues TE sync command to HuC6273.

---

#### 2.2.34-46 Matrix Operations

| Function | Description |
|----------|-------------|
| FarlMul3x1V1015 | Vector and matrix multiplication (1.8.7) |
| FarlMul4x4M1015 | 4x4 matrix multiplication (1.0.15) |
| FarlMul3x3M1015 | 3x3 matrix multiplication (1.0.15) |
| FarlMul4x4M187 | 4x4 matrix multiplication (1.8.7) |
| FarlMul3x3M187 | 3x3 matrix multiplication (1.8.7) |
| FarlCopyDstToSrc | Copy matrix (DST->SRC/4x4) |
| FarlCopyDstToObj | Copy matrix (DST->OBJ/4x4) |
| FarlCopyDstToNrm | Copy matrix (DST->NRM/3x3) |
| FarlCopyDstToRst | Copy matrix (DST->RST/16) |
| FarlCopySrcToRst | Copy matrix (SRC->RST/6) |
| FarlCopyRstToSrc | Copy matrix (RST->SRC/4x4) |
| FarlCopyDstToLgt1 | Copy light vector (DST->LGT1/3) |
| FarlCopyDstToLgt2 | Copy light vector (DST->LGT2/3) |

---

#### 2.2.47-49 Set Overlay LUT - FarlSetLut1, FarlSetLut2, FarlSetLut3

**Description:**
Set individual overlay LUT registers.

---

#### 2.2.50-54 Drawing Functions

| Function | Description |
|----------|-------------|
| FarlTriangleStrip | Draw Triangle strip |
| FarlTriangleList | Draw Triangle list |
| FarlPolyLine | Draw Poly line |
| FarlLineList | Draw Line list |
| FarlPointList | Draw Point list |

---

#### 2.2.55-57 Image Download Functions

| Function | Description |
|----------|-------------|
| FarlPutImage | Download image |
| FarlPutDZImage | Download image (with Z) |
| FarlPutTextureImage | Download texture |

---

### 2.3 Utility Functions

#### 2.3.1-5 Dump Functions

| Function | Description |
|----------|-------------|
| FarlDumpTriangleStrip | Dump Triangle strip command |
| FarlDumpTriangleList | Dump Triangle list command |
| FarlDumpPolyLine | Dump Poly line command |
| FarlDumpLineList | Dump Line list command |
| FarlDumpPointList | Dump Point list command |

---

#### 2.3.6-10 Get Size Functions

| Function | Description |
|----------|-------------|
| FarlGetTriangleStripSize | Get Triangle strip command size |
| FarlGetTriangleListSize | Get Triangle list command size |
| FarlGetPolyLineSize | Get Poly line command size |
| FarlGetLineListSize | Get Line list command size |
| FarlGetPointListSize | Get Point list command size |

---

#### 2.3.11-12 Fixed Point Multiplication

**Format:**
```c
#include <farl.h>
fix1015 FarlFixMul1015(fix1015 a, fix1015 b)
fix187 FarlFixMul187(fix187 a, fix187 b)
```

**Description:**
Multiplies fixed-point data.

---

#### 2.3.13-14 Set Unit Matrix

**Format:**
```c
#include <farl.h>
void FarlSetUnitMatrix1015(fix1015 m[3][3])
void FarlSetUnitMatrix187(fix187 m[4][4])
```

**Description:**
Sets unit matrix to SRC.

---

#### 2.3.15-26 Rotation Matrix Operations

Functions for calculating rotation matrices around X, Y, Z axes in both <1.0.15> and <1.8.7> formats, with both angle and sin/cos specification.

| Function | Description |
|----------|-------------|
| FarlRotateX3x3M1015 | X-axis rotation (1.0.15, angle) |
| FarlRotateY3x3M1015 | Y-axis rotation (1.0.15, angle) |
| FarlRotateZ3x3M1015 | Z-axis rotation (1.0.15, angle) |
| FarlRotateX4x4M187 | X-axis rotation (1.8.7, angle) |
| FarlRotateY4x4M187 | Y-axis rotation (1.8.7, angle) |
| FarlRotateZ4x4M187 | Z-axis rotation (1.8.7, angle) |
| FarlRotateXSC3x3M1015 | X-axis rotation (1.0.15, sin/cos) |
| FarlRotateYSC3x3M1015 | Y-axis rotation (1.0.15, sin/cos) |
| FarlRotateZSC3x3M1015 | Z-axis rotation (1.0.15, sin/cos) |
| FarlRotateXSC4x4M187 | X-axis rotation (1.8.7, sin/cos) |
| FarlRotateYSC4x4M187 | Y-axis rotation (1.8.7, sin/cos) |
| FarlRotateZSC4x4M187 | Z-axis rotation (1.8.7, sin/cos) |

---

#### 2.3.27-29 Other Matrix Operations

| Function | Description |
|----------|-------------|
| FarlTranslate4x4M187 | Translation matrix operation (1.8.7) |
| FarlScale4x4M187 | Scale matrix operation (1.8.7) |
| FarlPerseZ4x4M187 | Perspective matrix operation (1.8.7) |

---

#### 2.3.30-33 Buffer Swap Functions

| Function | Description |
|----------|-------------|
| FarlSwapWindow | Swap Display buffer |
| FarlDummySwap | Dummy swap |
| FarlValidateSwap | Validate swap |
| FarlSwapWindowH | H-Blank swap |

---

#### 2.3.34-40 Port I/O Functions

| Function | Description |
|----------|-------------|
| FarlOutportB | Write 8bit (Byte) data |
| FarlOutportH | Write 16bit (Halfword) data |
| FarlOutportW | Write 32bit (Word) data |
| FarlInportB | Read 8bit (Byte) data |
| FarlInportH | Read 16bit (Halfword) data |
| FarlInportW | Read 32bit (Word) data |
| FarlGetConf | Read Config register |

---

#### 2.3.41-44 Floating Point Conversion

| Function | Description |
|----------|-------------|
| FarlFix187 | Convert float to fixed-point (1.8.7) |
| FarlFix1015 | Convert float to fixed-point (1.0.15) |
| FarlFloat187 | Convert fixed-point (1.8.7) to float |
| FarlFloat1015 | Convert fixed-point (1.0.15) to float |

---

#### 2.3.45 Normalize Vector - FarlNormalizeVector

**Description:**
Normalizes fixed-point vector (1.0.15).

---

#### 2.3.46-49 Trigonometric Functions

| Function | Description |
|----------|-------------|
| FarlGetSin187 | Get sin value (1.8.7) |
| FarlGetSin1015 | Get sin value (1.0.15) |
| FarlGetCos187 | Get cos value (1.8.7) |
| FarlGetCos1015 | Get cos value (1.0.15) |

---

#### 2.3.50-68 Matrix Copy and Get Functions

Various functions for copying matrices and getting rotation/translation/scale matrices.

---

### 2.4 Sprite Functions

#### 2.4.1 Set Sprite Control Table - FarlSetSpControlTbl

**Description:**
Sets Sprite control table.

---

#### 2.4.2 Set Sprite Parameter Table - FarlSetSpParamTbl

**Description:**
Sets Sprite parameter table.

---

#### 2.4.3 Set Sprite Window Clip Register - FarlSetSpWinClipReg

**Description:**
Sets Sprite window clip register.

---

#### 2.4.4 Start Sprite - FarlSpriteGo

**Description:**
Starts sprite processing.

---

#### 2.4.5-6 Wait for Sprite Completion - FarlSpbsySpin, FarlWaitSpdone

**Description:**
Waits for sprite processing to complete.

---

#### 2.4.7 Clear SPDONE Bit - FarlClearSpdone

**Description:**
Clears the SPDONE bit.

---

### 2.5 CMT Functions

#### 2.5.1 Set Command Macro Table - FarlSetCmt

**Description:**
Sets Command macro table.

---

#### 2.5.2 Start Command Macro - FarlCmtGo

**Description:**
Starts command macro processing.

---

#### 2.5.3-4 Wait for CMT - FarlCmbsySpin, FarlCmpndSpin

**Description:**
Waits for command macro processing to complete or for pending space.

---

#### 2.5.5 Wait for CMT Done - FarlWaitCmdone

**Description:**
Waits for command macro processing to complete.

---

#### 2.5.6 Clear CMDONE Bit - FarlClearCmdone

**Description:**
Clears the CMDONE bit.

---

## Chapter 3: FarlInit() Register Initialization

When FarlInit() is called, it initializes HuC6273 registers to specific default values. Refer to the original Japanese documentation for the complete list of initialization values for each register.

---

## Copyright and Trademarks

- LIBFARL.A and LIBFARL.TXT (hereinafter "this software") are part of the PC-FXGA software development tools. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from making inquiries.

- When using this software, please read the "Software Terms of Use" carefully.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
