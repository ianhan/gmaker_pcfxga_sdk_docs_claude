# HuC6271 Video Display Processor (Motion Decoder)

**PC-FXGA Authoring Software**
**GMAKER Starter Kit Plus (Ver.1.0)**
**Device: HuC6271 Documentation**

NEC Home Electronics, Ltd.
April 8, 1996

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 HuC6271 Overview](#11-huc6271-overview)
  - [1.2 HuC6271 Features](#12-huc6271-features)
- [Chapter 2: Internal Registers](#chapter-2-internal-registers)
  - [2.1 Internal Registers (1) Access](#21-internal-registers-1-access)
  - [2.2 Internal Registers (2) Access](#22-internal-registers-2-access)
  - [2.3 Reset Processing](#23-reset-processing)
- [Chapter 3: HuC6271 Basic Operation](#chapter-3-huc6271-basic-operation)
  - [3.1 Vertical Scroll and Split](#31-vertical-scroll-and-split)
  - [3.2 Horizontal Scroll and Wrap Mode](#32-horizontal-scroll-and-wrap-mode)
  - [3.3 Filter](#33-filter)
  - [3.4 HuC6271 Data Output Format](#34-huc6271-data-output-format)
  - [3.5 NRL Block](#35-nrl-block)
  - [3.6 Other Notes (Reference for Image Data Creation)](#36-other-notes-reference-for-image-data-creation)

---

## Chapter 1: Introduction

### 1.1 HuC6271 Overview

The HuC6271 receives compressed image data from the HuC6272 (Transfer Controller), decodes it in real-time, and outputs the decoded image data to the HuC6261 (Video Color Encoder).

The compressed image data can be:
- **DCT-encoded full-color natural motion images**: DCT (Discrete Cosine Transform) encoded data (DCT transformation, quantization, and Huffman compression encoding)
- **Run-length encoded color palette motion images**

### 1.2 HuC6271 Features

- **Real-time playback of full-color natural images (inverse DCT decoding) or color palette motion images (run-length decoding)** in 16-raster units

- **Inverse DCT Decoded Full-Color Natural Motion Images**:
  - Compression target: 256 dots x 240 rasters (per frame)
  - Colors: Approximately 16.77 million colors

- **Run-Length Decoded Color Palette Motion Images**:
  - Compression target: 256 dots x 240 rasters (per frame)
  - Run-length modes: 16/32/64/128 colors (color palette method)

- **Horizontal and Vertical Scroll Functions**:
  - Horizontal: 1-dot unit scrolling via scroll register setting
  - Vertical: 1-raster unit scrolling by controlling image compression data output timing on HuC6272 side

- **Display Screen Split Function**:
  1. Within one frame, 16-raster unit split playback of inverse DCT full-color images and run-length color palette images
  2. By controlling data output timing from HuC6272, create transparent sections between 16-raster playback images in 1-raster units

- **Block Filter Processing Function**: Reduces block noise that occurs when decoding highly compressed DCT-encoded full-color natural motion image data through filter processing

---

## Chapter 2: Internal Registers

The HuC6271 has two main types of internal registers:
1. **Internal Registers (1)**: Set directly by CPU write operations
2. **Internal Registers (2)**: Set by insertion data within compressed data

### 2.1 Internal Registers (1) Access

Each register is selected by terminals A1-A3.
**Note:** Internal registers (1) are write-only and cannot be read.

#### 2.1.1 Internal Register (1) List

| A0 | Reg No. | Register Name | Description |
|----|---------|---------------|-------------|
| 0 | R00 | SCX | Horizontal Scroll Register |
| 1 | R01 | SW | Optional Function Specification (SRT, CHR, FTS) |
| 0 | R02 | NRY | NRL Block YDC Component |
| 1 | R03 | NRU | NRL Block UDC Component |
| 0 | R04 | NRV | NRL Block VDC Component |
| 1 | R05 | HSR | Horizontal Sync Signal Adjustment |

#### 2.1.2 Internal Register (1) Functions

**(1) Scroll Register (SCX - R00)**

The Scroll Register is used for horizontal scrolling of playback images. This register value becomes the initial value of the readout counter from the next raster.

- **SCX**: Set 9-bit two's complement data
- Start address range: -256 to +255
- Takes effect from the next raster
- Cannot write to this register during reset period

**(2) Optional Function Specification SW Register (SRT, CHR, FTS - R01)**

This register determines data processing methods. Three types of processing are specified:

**SRT (Software Reset)**:
- 1: Reset released
- 0: Forces HuC6271 internal soft reset
- Takes effect from next raster
- Only this register can be written during reset period

**CHR (Wrap Mode)**:
- 1: Wrap mode (data wraps around)
- 0: No-wrap mode (areas without data become transparent)
- Takes effect from next raster
- Cannot write during reset period

**FTS (Filter Switch)**:
- 1: Filter processing ON
- 0: Filter processing OFF
- Takes effect for 16-raster block data sent from HuC6272 to HuC6271 thereafter
- Cannot write during reset period

**(3) NRL Block YDC Component Register (NRY - R02)**

Sets the Y component value to fill NRL blocks.

- **NRY**: Set (Y component value of YUV color - 128) for this system
- Two's complement data
- Takes effect for subsequent 16-raster block data
- Cannot write during reset period

**(4) NRL Block UDC Component Register (NRU - R03)**

Sets the U component value to fill NRL blocks.

- **NRU**: Set (U component value of YUV color - 128) for this system
- Two's complement data
- Takes effect for subsequent 16-raster block data
- Cannot write during reset period

**(5) NRL Block VDC Component Register (NRV - R04)**

Sets the V component value to fill NRL blocks.

- **NRV**: Set (V component value of YUV color - 128) for this system
- Two's complement data
- Takes effect for subsequent 16-raster block data
- Cannot write during reset period

**(6) Horizontal Sync Signal Adjustment Register (HSR - R05)**

Adjusts the timing of decoded image data output from HuC6271.

- Adjustment interval: 46ns units, range -128 to +127 units
- Set two's complement data (positive numbers move screen left)
- Takes effect from next raster
- Cannot write during reset period
- **Setting value for HuC6271/HuC6261 combination: 00H**

#### Important Notes on Internal Registers

- CPU can write to registers at any time except during reset (only SRT register writable during reset)
- All registers R00-R05 are cleared to zero when HuC6271 is reset
- Data loading to actual operation units is synchronized with horizontal sync signal (-HSYNC) falling edge
- If loading timing conflicts with CPU write, CPU write takes priority and loading may be delayed
- After writing to SRT register, wait at least 1 raster before accessing HuC6271
- Do not access addresses {A3,A2,A1,A0} = {1,1,0,0} through {1,1,1,1}

---

### 2.2 Internal Registers (2) Access

Internal registers (2) are accessed via insertion data within compressed data. Each register has a defined data format for access.

#### 2.2.1 Internal Register (2) List

| Register Name | Description |
|---------------|-------------|
| Inverse Quantization Table (-Q Table) | 8-bit x 128 structure (Y and C (U,V) versions) |
| Inverse Quantization Table Address (Y) | Address for Y component table |
| Inverse Quantization Table Address (C) | Address for C component table |
| QCx (Quantization Coefficient) | 4-bit coefficient for inverse quantization |

**-Q Table Address Map:**

| Address | Description |
|---------|-------------|
| 00H-3FH | Y component (64 entries) |
| 40H-7FH | C component (64 entries) |

#### 2.2.2 Internal Register (2) Functions

**(1) Inverse Quantization Table (-Q Table)**

Used for inverse quantization of signals after Huffman decoding. The table data is downloaded via full-color natural image compressed data. After download, the table becomes effective.

Two types exist:
- Y component table
- C (U, V) component table

Image quality can be varied in 16-raster units by changing table contents.

**(2) Quantization Coefficient QCx**

Used to multiply data read from the inverse quantization table by N/4 (N=0-15). The N value is QCx.

| QCx | Multiplier |
|-----|------------|
| 0000 | x0/4 (forced to 1) |
| 0001 | x1/4 |
| 0010 | x2/4 |
| 0011 | x3/4 |
| 0100 | x4/4 |
| 0101 | x5/4 |
| 0110 | x6/4 |
| 0111 | x7/4 |
| 1000 | x8/4 |
| 1001 | x9/4 |
| 1010 | x10/4 |
| 1011 | x11/4 |
| 1100 | x12/4 |
| 1101 | x13/4 |
| 1110 | x14/4 |
| 1111 | x15/4 |

**Notes:**
- Setting QCx=0 forces multiplication result to 1 (01H)
- For C component DC (address 40H), QCx=1 is used regardless of QCx setting
- QCx can be changed per block set (16x16 DOT) to vary compression ratio partially
- Smaller QCx values = lower compression ratio = clearer image quality
- QCx is placed once before each block set (Y1,Y2,Y3,Y4,U,V)
- NRL blocks bypass inverse quantization and go directly to inverse DCT

---

### 2.3 Reset Processing

#### 2.3.1 Reset

Two methods to reset HuC6271:

**(1) Hard Reset:**
Set HuC6271's -RESET pin to "L" level (including power-on). Hard reset is asynchronous and takes effect immediately.

**(2) Soft Reset:**
Set SRT=0 in internal register R01. Reset occurs at the next horizontal sync signal falling edge (synchronized to -HSYNC).

**Reset initializes:**
- SCX = 0: Scroll amount = 0
- CHR = 0: No-wrap mode
- FTS = 0: Filter function OFF
- SRT = 0: Reset state
- NRY = 0: NRL block Y component = 0 (+128)
- NRU = 0: NRL block U component = 0 (+128)
- NRV = 0: NRL block V component = 0 (+128)
- HSR = 0: Horizontal sync adjustment = 0

During reset, only reset release is possible; other register accesses and compressed image data from HuC6272 are not accepted. All images transferred to HuC6261 become transparent.

#### 2.3.2 Reset Release

To bring HuC6271 from reset to operating state, set SRT=1 in register R01. Reset is released at the next horizontal sync signal falling edge.

**Important:** Setting SRT=1 does not immediately enter operating state. Until the next -HSYNC falling edge, it remains in reset state, and accesses to registers other than SRT and compressed data from HuC6272 are not accepted.

---

## Chapter 3: HuC6271 Basic Operation

The HuC6271 operates when connected to two external memories (R-RAM) with 16-raster capacity each. The external memories are used alternately for decoded data writing or reading.

### Basic Operation Flow

1. HuC6271 decodes 16 rasters of compressed image data from HuC6272 within 16 rasters
2. Stores decoded data in one external memory
3. Simultaneously reads from the other external memory (if 16 rasters of decoded data available) and outputs to HuC6261 (displayed on screen)
4. After external memory read completes, memories are swapped (toggled)
5. Process repeats

**The HuC6271 operates in 16-raster units as its fundamental operation.**

### Timing Control

At the -HSYNC falling edge 16 rasters after detecting the first header data, the system checks if the next 16 rasters of image data are ready in external memory:

**(1) If 16 rasters of data writing to R-RAM is complete:**
- Initialize inverse DCT decoder and run-length decoder
- Toggle external memory and start displaying next 16 rasters

**(2) If 16 rasters of data writing to R-RAM is NOT complete:**
- Initialize inverse DCT decoder and run-length decoder
- Output INVALID signal to HuC6272 (screen becomes transparent from next raster)

**Note:** The 15th raster after header detection is used for full-color natural image block noise filter processing.

---

### 3.1 Vertical Scroll and Split

Image data display has no raster-direction display control functionality within HuC6271. Raster direction control depends on data reception timing.

For vertical scrolling or intentionally creating raster-unit gaps between image data (split images in the broad sense), the timing of data transfer from HuC6272 to HuC6271 must be precisely controlled at the raster level.

Refer to the HuC6272 manual for detailed explanation of data transfer to HuC6271.

---

### 3.2 Horizontal Scroll and Wrap Mode

**Horizontal Scroll:**
- Controlled by SCX register
- Range: -256 to +255 dots
- Takes effect from next raster

**Wrap Mode (CHR=1):**
- 1-raster data wraps around (beginning and end are connected)
- Areas outside display region show wrapped data

**No-Wrap Mode (CHR=0):**
- Areas outside display region become transparent

---

### 3.3 Filter

Block noise filter processing (FTS) reduces block artifacts that occur in highly compressed DCT-encoded full-color natural motion images.

- **FTS=1**: Filter processing ON
- **FTS=0**: Filter processing OFF

Takes effect for 16-raster block data sent thereafter from HuC6272.

---

### 3.4 HuC6271 Data Output Format

HuC6271 outputs decoded image data to HuC6261 for display. The output format is synchronized with horizontal sync signals.

---

### 3.5 NRL Block

NRL (No Run Length) blocks are used to fill areas with a single color specified by NRY, NRU, NRV registers. NRL blocks bypass inverse quantization and are sent directly to the inverse DCT unit.

---

### 3.6 Other Notes (Reference for Image Data Creation)

When creating image data:
- Consider 16-raster processing unit
- Account for data transfer timing requirements
- Plan for vertical scroll and split implementations
- Optimize compression ratio vs. quality trade-offs using QCx

---

*Document extracted from original NEC PC-FXGA GMAKER documentation*
