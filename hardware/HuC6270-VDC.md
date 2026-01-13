# HuC6270 Video Display Controller (VDC)

**PC-FXGA Authoring Software**
**GMAKER Starter Kit Plus (Ver.1.1)**
**Device: HuC6270 Documentation**

NEC Home Electronics, Ltd.
July 30, 1996

---

## Table of Contents

- [Chapter 1: Overview](#chapter-1-overview)
  - [1.1 Features](#11-features)
- [Chapter 2: Operational Functions](#chapter-2-operational-functions)
  - [2.1 Internal Registers](#21-internal-registers)
  - [2.2 Display Functions](#22-display-functions)
  - [2.3 Background Display Functions](#23-background-display-functions)
  - [2.4 Sprite Functions](#24-sprite-functions)
  - [2.5 CPU Interface (VRAM Access Methods)](#25-cpu-interface-vram-access-methods)

---

## Chapter 1: Overview

The HuC6270 is a CMOS Video Display Controller (VDC) that integrates the following on a single chip:
- Externally synchronizable sync signal generation circuit
- 16-bit address calculation circuit for externally connected Video RAM (VRAM)
- Sprite Attribute Table Buffer (SATB) that defines the content of display sprites
- Shift registers and priority circuits for displaying background and sprites on the CRT screen

It has advanced functionality including:
- Read/write capability for VRAM containing background and sprite information from the CPU
- DMA transfers between HuC6270 internal memory and VRAM

### 1.1 Features

- **Screen Overlay (Display Method)**: Background + Sprites
- **Screen Configuration**:
  - Background: 8x8 dot pattern size, 16 colors out of 256 (character cycle)
  - Sprites: 16x16 dot pattern size, 16 colors out of 256
- **Pattern Definition**: Defined in external VRAM (Video RAM)
- **Digital Color Image Output**: 9-bit parallel (TTL compatible)
- **Dual Functionality Support**:
  - Transfers data from CPU to VRAM
  - Transfers color image data (color pattern data) to display IC

---

## Chapter 2: Operational Functions

### 2.1 Internal Registers

#### 2.1.1 Internal Register Access

The HuC6270 has various internal control registers, and accessing them via read/write from the CPU enables the powerful functions of the HuC6270.

**Directly Accessible Registers:**
For HuC6270 #0:
- I/O access address: 0000_0400H
- Memory access address: 8000_0400H

For HuC6270 #1:
- I/O access address: 0000_0500H
- Memory access address: 8000_0500H

The following registers are accessed directly:
- a. Address Register (AR)
- b. Status Register (SR)

For other registers, specify the register number in the Address Register first, then access via:
- HuC6270 #0: I/O 0000_0404H, Memory 8000_0404H
- HuC6270 #1: I/O 0000_0504H, Memory 8000_0504H

#### 2.1.2 Internal Register List

| Reg No. | Symbol | Register Name | R/W |
|---------|--------|---------------|-----|
| - | AR | Address Register | W |
| - | SR | Status Register | R |
| R00 | MAWR | Memory Address Write Register | W |
| R01 | MARR | Memory Address Read Register | W |
| R02 | VWR | VRAM Data Write Register | W |
| R02 | VRR | VRAM Data Read Register | R |
| R05 | CR | Control Register | W |
| R06 | RCR | Raster Detection Register | W |
| R07 | BXR | BG X Scroll Register | W |
| R08 | BYR | BG Y Scroll Register | W |
| R09 | MWR | Memory Width Register | W |
| R0A | HSR | Horizontal Sync Register | W |
| R0B | HDR | Horizontal Display Register | W |
| R0C | VPR | Vertical Sync Register | W |
| R0D | VDW | Vertical Display Register | W |
| R0E | VCR | Vertical Display End Position Register | W |
| R0F | DCR | DMA Control Register | W |
| R10 | SOUR | DMA Source Address Register | W |
| R11 | DESR | DMA Destination Address Register | W |
| R12 | LENR | DMA Block Length Register | W |
| R13 | DVSSR | DMA VRAM-SATB Source Address Register | W |

#### 2.1.3 Internal Register Functions

**(1) Address Register (AR)**

The Address Register is a write-only register used to specify internal registers R00-R13.
To write or read R00-R13, first write the register number to AR.

**Note:** Setting AR=04 is prohibited. Setting AR to 04 may cause abnormal operation.

**(2) Status Register (SR)**

The Status Register indicates the internal state of the HuC6270.

| Bit | Symbol | Description |
|-----|--------|-------------|
| 0 | CR | Collision Detection |
| 1 | OR | Overflow Detection |
| 2 | RR | Raster Detection |
| 3 | DS | DMA Transfer (VRAM-SATB) End Detection |
| 4 | DV | DMA Transfer (VRAM-VRAM) End Detection |
| 5 | VD | Vertical Blanking Period Detection |
| 6 | BSY | Busy |

When an interrupt cause permitted by the Control Register (CR) and DMA Control Register (DCR) occurs, the corresponding bit in the Status Register is set and the interrupt (IRQ) becomes active. Status contents are automatically cleared by reading the status (except BSY).

- **CR (Collision Detection)**: Indicates that sprite #0 collided with any of sprites #1-#63
- **OR (Overflow Detection)**: Set in the following cases:
  1. Attempting to display 17 or more sprites on one raster line
  2. Cannot capture hit sprite data during horizontal blanking
  3. Cannot capture all hit sprite data due to sprites with CGX set in SAT
- **RR (Raster Detection)**: Indicates the raster counter matches the Raster Detection Register value
- **DS (DMA VRAM-SATB End)**: Indicates VRAM-SATB transfer completed
- **DV (DMA VRAM-VRAM End)**: Indicates VRAM-VRAM transfer completed
- **VD (Vertical Blanking)**: Indicates entry into vertical blanking period
- **BSY**: Indicates VRAM is being read/written based on CPU access (does not generate IRQ)

**(3) Memory Address Write Register (MAWR - R00)**

Sets the starting address for CPU writes to VRAM.

**(4) Memory Address Read Register (MARR - R01)**

Sets the starting address for CPU reads from VRAM. Writing the upper byte initiates reading from VRAM; the data is placed in the VRAM Data Read Register. The register auto-increments after reading.

**(5) VRAM Data Write Register (VWR - R02)**

Register for writing data from CPU to VRAM. When the upper byte is written, HuC6270 begins writing to VRAM and increments MAWR upon completion.

**(6) VRAM Data Read Register (VRR - R02)**

Used for transferring data from VRAM to CPU. Data read from VRAM (per MARR address) is stored here. Reading the upper byte initiates the next address read.

**Note:** While writing or reading VRAM, do not reconfigure the VCE clock divider ratio (in the direction of lowering frequency).

**(7) Control Register (CR - R05)**

Sets the HuC6270 operating mode.

| Bits | Symbol | Description |
|------|--------|-------------|
| 0-3 | IE | Interrupt Enable |
| 4-5 | EX | External Sync |
| 6 | SB | Sprite Blanking |
| 7 | BB | Background Blanking |
| 8-9 | TE | DISP Output Select |
| 10 | DR | Dynamic RAM Refresh |
| 11-12 | IW | Increment Width Select |

**IE (Interrupt Enable)**:
| Bit | Symbol | Description |
|-----|--------|-------------|
| 0 | CC | Collision Detection |
| 1 | OC | Overflow Detection |
| 2 | RC | Raster Detection |
| 3 | VC | Vertical Blanking Detection |

**EX (External Sync)**:
| Bit 5 | Bit 4 | Description |
|-------|-------|-------------|
| 0 | 0 | VSYNC, HSYNC are inputs, synchronized to external signals |
| 0 | 1 | VSYNC is input, HSYNC is output |
| 1 | 0 | Not available |
| 1 | 1 | VSYNC, HSYNC are outputs |

**Note:** For this system, only "00" should be set. Other settings may cause malfunction.

**SB (Sprite Blanking)**:
- 0: Sprites hidden
- 1: Sprites displayed

**BB (Background Blanking)**:
- 0: Background hidden
- 1: Background displayed

When SB=BB=0, burst mode starts from the next frame:
1. VRAM access for display stops, allowing CPU VRAM access
2. VRAM-VRAM DMA becomes possible at all times
3. VD0-VD7 output "L" level, SPBG outputs "H" level

Burst mode is released on the next frame when SB=1 or BB=1.

**(8) Raster Detection Register (RCR - R06)**

Sets which raster line triggers an interrupt. The internal raster counter is set to "64" one raster before display start and increments by 1 each raster.

**(9) BG X Scroll Register (BXR - R07)**

Used for horizontal scrolling of the background. Changes take effect from the next raster line.

**(10) BG Y Scroll Register (BYR - R08)**

Used for vertical scrolling of the background. Changes during display take effect as BYR+1 from the next raster line.

**(11) Memory Width Register (MWR - R09)**

Sets memory configuration including:
- CM: Character/sprite mode
- SCREEN: Virtual screen size
- SM: Sprite mode
- VM: VRAM dot width

**(12) Horizontal Sync Register (HSR - R0A)**

Sets horizontal synchronization timing:
- HSW: Horizontal Sync Width
- HDS: Horizontal Display Start

**(13) Horizontal Display Register (HDR - R0B)**

Sets horizontal display parameters:
- HDW: Horizontal Display Width
- HDE: Horizontal Display End

**(14) Vertical Sync Register (VPR - R0C)**

Sets vertical synchronization timing:
- VSW: Vertical Sync Width
- VDS: Vertical Display Start

**(15) Vertical Display Register (VDW - R0D)**

Sets vertical display width.

**(16) Vertical Display End Position Register (VCR - R0E)**

Sets vertical display end position.

**(17) DMA Control Register (DCR - R0F)**

Controls DMA operations:
- DSC: DMA Source Control
- DVC: DMA VRAM Control
- S/D: Source/Destination increment direction
- DSR: DMA Status

**(18) DMA Source Address Register (SOUR - R10)**

Sets the source address for DMA transfers.

**(19) DMA Destination Address Register (DESR - R11)**

Sets the destination address for DMA transfers.

**(20) DMA Block Length Register (LENR - R12)**

Sets the transfer block length for DMA.

**(21) DMA VRAM-SATB Source Address Register (DVSSR - R13)**

Sets the source address for VRAM to SATB DMA transfers.

---

### 2.2 Display Functions

#### 2.2.1 Display Screen Definition

The display area is defined by the horizontal and vertical display registers.

#### 2.2.2 Scroll Control

Scrolling is controlled via the BXR and BYR registers for horizontal and vertical scrolling respectively.

---

### 2.3 Background Display Functions

#### 2.3.1 Background Display

Background graphics are displayed using tiles (characters) from the Character Generator (CG).

#### 2.3.2 Background Attribute Table (BAT)

The BAT contains tile indices and attribute information for the background layer.

#### 2.3.3 Character Generator (CG)

Stores the pattern data for background tiles.

#### 2.3.4 Background Display Control

Background display can be enabled/disabled via the BB bit in the Control Register.

#### 2.3.5 Background Video Output

Background pixel data is output through the video bus.

#### 2.3.6 Border Color During Blanking

During blanking periods, border color is displayed.

---

### 2.4 Sprite Functions

#### 2.4.1 Sprite Display

Sprites are displayed using the Sprite Generator (SG) data with attributes from the SATB.

#### 2.4.2 Sprite Attribute Table Buffer (SATB)

The SATB stores attributes for up to 64 sprites:
- Y position
- X position
- Pattern index
- Attributes (palette, priority, flip flags)

#### 2.4.3 Sprite Generator (SG)

Stores the pattern data for sprites.

#### 2.4.4 Sprite Video Output

Sprite pixel data is prioritized with background and output through the video bus.

---

### 2.5 CPU Interface (VRAM Access Methods)

The CPU accesses VRAM through:
1. Setting the address register (MAWR or MARR)
2. Reading/writing the data register (VRR or VWR)

Auto-increment is controlled by the IW field in the Control Register.

---

*Document extracted from original NEC PC-FXGA GMAKER documentation*
