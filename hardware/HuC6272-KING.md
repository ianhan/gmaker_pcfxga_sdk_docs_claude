# HuC6272 (KING) Technical Documentation - Part 1

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver. 1.0)
### Device: HuC6272 Documentation

**NEC Home Electronics Corporation**
**November 10, 1995**

---

## Table of Contents

### [Chapter 1: Introduction](#chapter-1-introduction)
- [1.1 HuC6272 Overview](#11-huc6272-overview)
- [1.2 HuC6272 Features](#12-huc6272-features)
- [1.3 KRAM (HuC6272 Memory) Memory Map](#13-kram-huc6272-memory-memory-map)

### [Chapter 2: Operating Functions](#chapter-2-operating-functions)
- [2.1 System Clock](#21-system-clock)
- [2.2 Data Transfer Control](#22-data-transfer-control)
- [2.3 Internal Registers](#23-internal-registers)
  - [2.3.1 Accessing Internal Registers](#231-accessing-internal-registers)
  - [2.3.2 Register List](#232-register-list)
  - [2.3.3 Register Access Notes](#233-register-access-notes)
  - [2.3.4 Register Initial Values](#234-register-initial-values)
  - [2.3.5 Internal Register Details](#235-internal-register-details)

### [Chapter 3: Function Description](#chapter-3-function-description)
- [3.1 CPU Interface Section](#31-cpu-interface-section)
  - [3.1.1 Master Bus Interface Specifications](#311-master-bus-interface-specifications)
  - [3.1.2 KRAM Access from CPU](#312-kram-access-from-cpu)
  - [3.1.3 KRAM Access Related Registers](#313-kram-access-related-registers)
- [3.2 K-BUS Control Section](#32-k-bus-control-section)
  - [3.2.1 Overview](#321-overview)
  - [3.2.2 K-BUS Priority](#322-k-bus-priority)
  - [3.2.3 Refresh Control](#323-refresh-control)
- [3.3 SCSI Interface Section](#33-scsi-interface-section)
  - [3.3.1 SCSI Interface Overview](#331-scsi-interface-overview)
  - [3.3.2 SCSI Related Registers](#332-scsi-related-registers)
  - [3.3.3 SCSI Interrupts](#333-scsi-interrupts)
  - [3.3.4 DMA Data Transfer from SCSI to KRAM](#334-dma-data-transfer-from-scsi-to-kram)
  - [3.3.5 SCSI Data Storage Method in KRAM](#335-scsi-data-storage-method-in-kram)
  - [3.3.6 Pseudo DMA Mode](#336-pseudo-dma-mode)
  - [3.3.7 Subcode Reading](#337-subcode-reading)
- [3.4 HuC6271 Data Transfer Section](#34-huc6271-data-transfer-section)
  - [3.4.1 HuC6271 Related Registers](#341-huc6271-related-registers)
  - [3.4.2 HuC6271 Compressed Image Data Transfer Control](#342-huc6271-compressed-image-data-transfer-control)
- [3.5 HuC6230 ADPCM Data Transfer Section](#35-huc6230-adpcm-data-transfer-section)
  - [3.5.1 Overview](#351-overview)
  - [3.5.2 ADPCM Playback](#352-adpcm-playback)
  - [3.5.3 HuC6230 Related Registers](#353-huc6230-related-registers)
  - [3.5.4 Data Transfer from KRAM to HuC6230 Chip](#354-data-transfer-from-kram-to-huc6230-chip)
  - [3.5.5 HuC6230 ADPCM Data Storage Format in KRAM](#355-huc6230-adpcm-data-storage-format-in-kram)
- [3.6 BG Plane Processing Section](#36-bg-plane-processing-section)
  - [3.6.1 BG Plane Processing Operation](#361-bg-plane-processing-operation)
  - [3.6.2 BG Plane Processing Related Registers](#362-bg-plane-processing-related-registers)
  - [3.6.3 BG Plane Operation Modes](#363-bg-plane-operation-modes)
  - [3.6.4 BG Plane Display Data](#364-bg-plane-display-data)
  - [3.6.5 BG Plane Special Processing](#365-bg-plane-special-processing)
  - [3.6.6 Register Reconfiguration During BG Plane Display](#366-register-reconfiguration-during-bg-plane-display)
  - [3.6.7 Microprogram](#367-microprogram)
  - [3.6.8 Single Plane Microprogram Example](#368-single-plane-microprogram-example)
  - [3.6.9 Multiple Plane Microprogram Example](#369-multiple-plane-microprogram-example)

### [Reference](#reference)
- [a) Maximum Simultaneous BG Planes](#a-maximum-simultaneous-bg-planes)
- [b) KRAM BG Image Access Basic Format and Compressed Data Format](#b-kram-bg-image-access-basic-format-and-compressed-data-format)
- [c) Affine Transformation](#c-affine-transformation)
- [d) BG Plane Coordinate Structure](#d-bg-plane-coordinate-structure)
- [e) BG BAT/CG Data Structure](#e-bg-batcg-data-structure)

---

## Chapter 1: Introduction

### 1.1 HuC6272 Overview

This chip handles data transfer control and natural image background (BG) playback processing for natural image backgrounds, natural motion video, and audio in the PC-FXGA system. It controls all transfers of image and audio data from CD-ROM to each LSI, with particular emphasis on BG plane processing.

The HuC6272 has a built-in SCSI controller for data acquisition from CD-ROM. The acquired data is stored in HuC6272 RAM (KRAM). Since KRAM uses DRAM, the HuC6272 has a built-in DRAM controller.

The stored data is sent to the HuC6271 LSI, HuC6230 LSI, and HuC6261 LSI, with the transmission timing generated within the HuC6272. The HuC6272 also controls efficient KRAM access for data transfer to these various LSIs.

Additionally, it performs various processing (overlay, scrolling, rotation/scaling/enlargement) for special playback of natural image backgrounds sent to the HuC6261 LSI.

### 1.2 HuC6272 Features

#### Natural Image Background (BG) Display

- **Display**: 256x240 dots, 1 field at 1/60 second playback
- **BG Planes**: Maximum 4 planes, each plane has main and sub-plane (BG1, 2, 3 sub-planes are same as main plane)
- **Color Modes**: 4 colors, 16 colors, 256 colors, 64K colors, 16M colors
- **Image Composition Formats**:
  - Internal Dot Sequential
  - External Block Sequential
  - External Dot Sequential
- **Configurable Screen Sizes**:
  - BG0 plane: 8x8 dots to 1024x1024 dots
  - BG1-3 planes: 8x8 dots to 512x512 dots
- **Out-of-Area Display**: Main plane out-of-area can show sub-plane wrap-around display (transparent when not selected)
- **Rotation/Scaling**: Affine transformation processing built-in, rotation processing available for 1 plane (BG0 only)
- **Scrolling**:
  - BG0: Coordinate system 2048x2048, scroll range -1024 to 1023 dots
  - BG1-3: Coordinate system 1024x1024, scroll range -512 to 511 dots
- **Vertical Split Display**: BG plane vertical split display capability
- **Priority Overlay**: Priority judgment-based overlay function for each BG plane

#### Microprogram-Based BG Data Read Sequence

- User-modifiable microprogram

#### Natural Motion Video Data Transfer

- Vertical scroll function for motion video
- Vertical split display capability for motion video

#### Sound Data Transfer

- ADPCM data independent 2-channel buffer control (ring buffer, sequential buffer)
- ADPCM sampling frequencies: 31.49KHz / 15.73KHz / 7.87KHz / 3.93KHz

#### SCSI Interface

- Initiator mode capability

#### DRAM Control

- Refresh function

#### CPU Interface

- BUSY control for CPU

### 1.3 KRAM (HuC6272 Memory) Memory Map

Set the KRAM mode register according to the hardware configuration to select either 1Mbit DRAM or 4Mbit DRAM.

#### 4M Mode Memory Map

The 4M mode provides access to multiple 64K WORD blocks organized in banks:

- **A Bank (A/B = 0)**: Pages 0-3, each containing 64K WORD blocks
- **B Bank (A/B = 1)**: Pages 0-3, each containing 64K WORD blocks

Address ranges:
- 00000H - 0FFFFH: 64K WORD (Page 0)
- 10000H - 1FFFFH: 64K WORD (continues within same bank)

#### 1M Mode Memory Map

In 1M mode, all KRAM space automatically becomes page 0.

#### KRAM Access Notes

1. SCSI and CPU KRAM access can only access either A bank or B bank based on register settings. However, data transfer from HuC6272 to HuC6271/HuC6230 and background image processing data access can access both A and B banks simultaneously.

2. Address increment/decrement for SCSI, HuC6230, HuC6271, BG transfer, and CPU-KRAM cannot cross between A bank and B bank.

3. Address increment/decrement for SCSI, HuC6230, HuC6271, BG transfer, and CPU-KRAM cannot cross pages.

4. Within the same page, address transitions from 0FFFFH to 10000H or 1FFFFH to 00000H are possible.

5. Page settings can be configured independently for each transfer function: SCSI, HuC6230, HuC6271, BG transfer, CPU-KRAM write, and CPU-KRAM read.

6. In 1M mode, all KRAM space automatically becomes page 0.

---

## Chapter 2: Operating Functions

### 2.1 System Clock

The HuC6272 generates necessary timing from display screen control signals (VSYNC, HSYNC, DCK) sent from the HuC6261 and the OSC. It supports interlace display mode and generates appropriate system clocks based on the even/odd field identification signal from the HuC6261.

The generated system clock drives the master sequential counter within the HuC6272 and controls the background image data access microprogram.

#### (1) Reset Specifications

During reset, all register access is invalid.

#### (2) Reset Release Specifications

- Hardware reset release (-RESET = LOW to HIGH)
- OSC and -HSYNC must be at specified input timing
- -HSYNC and DCK must be at specified input timing
- (Reset release is synchronized to DCK, so actual release occurs up to 2 DCK after -RESET = HIGH)

#### (3) HuC6272 Initialization

Once hardware reset is released, all register access becomes possible. However, since HuC6272 automatically refreshes KRAM (8 DCK cycles), CPU will receive BUSY control if it tries to access KRAM within up to 10 DCK periods after -RESET = HIGH.

### 2.2 Data Transfer Control

#### SCSI to KRAM

BG image, HuC6271 image, and HuC6230 ADPCM data are acquired from external SCSI devices via the SCSI interface and stored in KRAM. Each data block is DMA transferred to specific addresses in KRAM. The CPU specifies the destination address and data amount for each data block.

#### KRAM to HuC6230 ADPCM

The HuC6272 controls transfer of 2 channels of HuC6230 ADPCM data. ADPCM data is transferred from HuC6272 to HuC6230 during blanking periods. Transfer timing varies based on the data sampling rate. The CPU must set the transfer period for each output data in the HuC6272.

The HuC6230 ADPCM data storage location in KRAM is specified by start and end addresses. The HuC6272 configures a ring buffer in this range and outputs data at the specified period. For continuous audio playback, the CPU must read subsequent ADPCM data into KRAM.

#### KRAM to HuC6271

Motion video data is transferred from HuC6272 to HuC6271 during video display. HuC6271 data transfer is mainly performed during blanking periods.

The HuC6272 sequentially outputs data from the HuC6271 data start address in KRAM set by the CPU. The CPU instructs the transfer start raster considering vertical scroll amount.

HuC6271 image data transfer must be completed 16 rasters before the desired display, as the HuC6271 has a 16-raster internal processing period. Since the HuC6271 has no raster information, the HuC6272 calculates timing and starts transfer 16 rasters before.

#### KRAM to BG to HuC6261

All natural image background (BG) processing is performed within the HuC6272. Image data for 4 BG planes is read from KRAM into the HuC6272 during horizontal display. This read sequence is determined by a microprogram loadable from the CPU. Normally, 8 dots x 4 planes of data is transferred from KRAM to the HuC6272 BG processing section during each 8-dot display period.

The CPU sets the KRAM read start address for each of the 4 BG planes per image. The HuC6272 generates read addresses for each BG data per display pixel. For rotation planes, inverse affine transformation processing generates addresses, and the read data undergoes horizontal scroll processing before being transferred to the HuC6261.

#### CPU to Registers

HuC6272 internal registers are basically freely accessible from the CPU. However, some registers are used for processing that operates independently and asynchronously from the CPU, so free CPU access is restricted. These register groups are accessed while monitoring HuC6272 internal status.

#### CPU to KRAM

CPU data writes to KRAM can use two methods: finding times when KRAM access is not occurring, or monopolizing KRAM access rights. To monopolize, stop data transfer to BG, HuC6230, and HuC6271.

The BUSY bit in the status register is set until the HuC6272 completes KRAM writing.

#### CPU from KRAM

Similar to CPU to KRAM. When CPU KRAM read is executed, the HuC6272 finds times when KRAM access is not occurring and starts KRAM access. The HuC6272 generates a BUSY signal to the CPU until reading is complete.

Since the BUSY signal is handled in hardware, if long CPU stops are problematic, monitor the access state before reading, or stop other device processing before access.

### 2.3 Internal Registers

#### 2.3.1 Accessing Internal Registers

The HuC6272 has various internal registers. By accessing these from the CPU, the various functions of the HuC6272 are realized.

##### (1) Directly CPU-Accessible Registers

The following registers can be directly accessed from the CPU when both chip enable and A2 pins are at "L" level:

- a: Address Register (Write)
- b: Status Register (Read)

##### (2) Registers Accessible via Address Register

All other registers are accessed by setting the register number in the address register, then setting chip enable to "L" and A2 to "H" level.

Note: The address register contents do not change unless rewritten.

**Table: Internal Register Access**

| A2 Pin | Access | Write | Read |
|--------|--------|-------|------|
| 0 | Write to Address Register | Status Register Read |
| 1 | Write to register indicated by Address Register | Read from register indicated by Address Register |

#### 2.3.2 Register List

**Legend:**
- vld (write reg): Timing when register setting becomes valid - I: Immediate, H: HSYNC trigger
- vld (read reg): Read register operation - N: Normal, W: Temporary WAIT inserted

##### (1) Directly CPU-Accessible Registers

| Register | vld | Bits | Function |
|----------|-----|------|----------|
| Address Register | W | D0-D6 | Register address |
| Status Register | R | D8-D15 | Status, D16-D23: Current SCSI, D24-D31: Subcode |

##### (2) Registers Accessible via Address Register

| No. | R/W | vld | Function |
|-----|-----|-----|----------|
| 0 | W | I | SCSI OUTPUT Data (DB7-DB0) |
| 0 | R | N | SCSI Current Data (DB7-DB0) |
| 1 | W/R | I | SCSI Initiator Command (RST, ACK, SEL, ATN, BUS) |
| 2 | W/R | I | SCSI Mode (DMA, SED) |
| 3 | W/R | I | SCSI Target Command (MSG, C/D, I/O) |
| 4 | R | N | SCSI Current Bus Status (RST, BSY, REQ, MSG, C/D, I/O, SEL) |
| 5 | W | I | SCSI Start DMA Send |
| 5 | R | N | SCSI Bus & Status |
| 6 | R | N | SCSI INPUT Data |
| 7 | W | I | SCSI Start DMA Initiator Receive |
| 7 | R | N | SCSI Reset Interrupt |
| 8 | W | I | CD-ROM Subcode Control (INT, EN) |
| 8 | R | W | CD-ROM Subcode Data (SCOR, Q, R, S, T, U, V, W) |
| 9 | W/R | I | SCSI DMA Start Address (A16, A/B, A15-A0) |
| A | W/R | I | SCSI DMA Byte Counter |
| B | W | I | SCSI DMA Enable (C/S, INT, EN) |
| B | R | I | SCSI DMA Monitor (END) |
| C | W | I | CPU KRAM Read Address |
| C | R | I | CPU KRAM Current Read Address |
| D | W | W | CPU KRAM Write Address |
| D | R | W | CPU KRAM Data |
| E | W/R | W | CPU KRAM R/W Data |
| F | W/R | I | KRAM Page (RAP, SOP, BGP, SCP) |
| 10 | W | I | BG Plane Format Setting |
| 12 | W | H | BG Plane Priority (RSW, BG3-0 priority) |
| 13 | W | I | Microprogram Load Address |
| 14 | W | I | Microprogram Data |
| 15 | W | I | Microprogram Control (MPSW) |
| 16 | W | I | Sub-plane Wrap Display Setting |
| 20 | W | H | BG0 Main Plane BAT Address |
| 21 | W | H | BG0 Main Plane CG Address |
| 22 | W | H | BG0 Sub-plane BAT Address |
| 23 | W | H | BG0 Sub-plane CG Address |
| 24 | W | H | BG1 Main/Sub Plane BAT Address |
| 25 | W | H | BG1 Main/Sub Plane CG Address |
| 28 | W | H | BG2 Main/Sub Plane BAT Address |
| 29 | W | H | BG2 Main/Sub Plane CG Address |
| 2A | W | H | BG3 Main/Sub Plane BAT Address |
| 2B | W | H | BG3 Main/Sub Plane CG Address |
| 2C | W | I | BG0 Size |
| 2D | W | I | BG1 Size |
| 2E | W | I | BG2 Size |
| 2F | W | I | BG3 Size |
| 30 | W | H | BG0 Horizontal Scroll |
| 31 | W | H | BG0 Vertical Scroll |
| 32 | W | H | BG1 Horizontal Scroll |
| 33 | W | H | BG1 Vertical Scroll |
| 34 | W | H | BG2 Horizontal Scroll |
| 35 | W | H | BG2 Vertical Scroll |
| 36 | W | H | BG3 Horizontal Scroll |
| 37 | W | H | BG3 Vertical Scroll |
| 38 | W | H | Affine Coefficient A |
| 39 | W | H | Affine Coefficient B |
| 3A | W | H | Affine Coefficient C |
| 3B | W | H | Affine Coefficient D |
| 3C | W | H | Affine Coefficient Center X |
| 3D | W | H | Affine Coefficient Center Y |
| 40 | W | I | HuC6271 Transfer Control |
| 41 | W | I | HuC6271 Data Start Address |
| 42 | W | I | HuC6271 Transfer Start Raster |
| 43 | W | I | HuC6271 Transfer Block Count |
| 44 | W | I | HuC6271 Raster Monitor |
| 50 | W | I | HuC6230 Playback Mode |
| 51 | W | I | HuC6230 Buffer Control #1 |
| 52 | W | I | HuC6230 Buffer Control #2 |
| 53 | R | W | HuC6230 Status |
| 58 | W | I | HuC6230 #1 Start Address |
| 59 | W | I | HuC6230 #1 End Address |
| 5A | W | I | HuC6230 #1 Half Address |
| 5C | W | I | HuC6230 #2 Start Address |
| 5D | W | I | HuC6230 #2 End Address |
| 5E | W | I | HuC6230 #2 Half Address |
| 61 | W/R | I | KRAM Mode |

#### 2.3.3 Register Access Notes

- HuC6272 registers are based on 16-bit access. Some registers exceed 16 bits; for these, lower 16 bits and upper 16 bits can be accessed independently.
- "Immediate valid" means the register setting becomes valid within 3 DCK (dot clocks) after CPU write pulse.
- Upper word (D16-D31) access is prohibited for registers without defined upper word.
- Register access is prohibited during reset.
- After RESET release, HuC6272 performs KRAM initialization for 10 DCK periods. Commands using KRAM during this period will receive BUSY control.

#### 2.3.4 Register Initial Values

After hardware reset, all register settings are "0" except for:

- REG 00H READ SCSI Current Data DB0-7: Undefined (depends on external pull-up/down resistors)
- REG 05H READ SCSI Bus & Status D3 (PHASE): "1"
- REG 07H READ SCSI Reset Interrupt D0-7: "FFH"
- REG 0AH READ SCSI DMA Byte Counter D0-17: "3FFFFH"

---

## Chapter 2.3.5: Internal Register Details

### (1) Address Register (WRITE)

| Bits | 31-24 | 23-16 | 15-8 | 7-0 |
|------|-------|-------|------|-----|
| Field | - | - | - | Register Address |

The address register is a write-only register for specifying the HuC6272 internal register address. To write or read internal registers R00-RXX, first write the register number to the address register.

**Register Address Bits:**
- D6-D0: RA6-RA0 (Register Address)

### (2) Status Register (READ)

| Bits | 31-24 | 23-16 | 15-8 | 7-0 |
|------|-------|-------|------|-----|
| Field | Subcode | Current SCSI | Status | Register Address |

The status register shows the internal state of HuC6272.

**Status Bits (D8-D15):**

1. **Interrupt Status** (latched when interrupt occurs):
   - **SCSIBK.I (D15)**: SCSI Block Interrupt - Occurs on SCSI bus reset or bus phase mismatch. Cleared by reading SCSI Reset Interrupt Register (REG.7).
   - **SCDMA.I (D14)**: SCSI DMA END Interrupt - Cleared by reading SCSI DMA Enable Register (REG.B).
   - **SBCODE.I (D13)**: CD-ROM Subcode Interrupt - Cleared by reading Subcode (BIT31-24) or Subcode Data Register (REG.8).
   - **LUSTER.I (D12)**: HuC6271 Raster Monitor Interrupt - Occurs within 2 DCK after -HSYNC. Cleared by resetting RINT bit (REG.40: BIT1) and re-reading this status.
   - **SOUND.I (D11)**: Sound Buffer Interrupt - Cleared by reading HuC6230 Status Register (REG.53).

2. **Non-Interrupt Status:**
   - **BUSY (D8)**: When this bit is set, CPU KRAM access will receive BUSY control. Set when waiting for KRAM write.

**Current SCSI (D16-D23):**
Same content as SCSI Current Bus Status Register (REG.05):
- D23: -RST
- D22: -BSY
- D21: -REQ
- D20: -MSG
- D19: -C/D
- D18: -I/O
- D17: -SEL

**Subcode (D24-D31):**
Same content as CD-ROM Subcode Register (REG.08):
- D31: SCOR
- D30: Q
- D29: R
- D28: S
- D27: T
- D26: U
- D25: V
- D24: W

### (3) SCSI Current Data Register (REG.0 READ)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | -DB7 | -DB6 | -DB5 | -DB4 | -DB3 | -DB2 | -DB1 | -DB0 |

Shows current SCSI bus state. Used for data input during programmed transfer.

### (4) SCSI OUTPUT Data Register (REG.0 WRITE)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | -DB7 | -DB6 | -DB5 | -DB4 | -DB3 | -DB2 | -DB1 | -DB0 |

Used for data writes to SCSI bus. Used for data output during programmed transfer.

### (5) SCSI Initiator COMMAND Register (REG.1 READ/WRITE)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | ASSERT -RST | - | - | - | ASSERT -ACK | ASSERT -SEL | ASSERT -ATN | ASSERT DATA BUS |

Write register for asserting the 5 control lines that the initiator should control on the SCSI bus and the data bus, and a register for monitoring their state.

### (6) SCSI MODE Register (REG.2 WRITE/READ)

| Bits | D7-D2 | D1 | D0 |
|------|-------|----|----|
| Field | - | DMA MODE | SED |

- **DMA MODE**: Set to "1" when using the SCSI control section in normal DMA mode.
- **SED**: Used when using sequential DMA mode (set to "0" in normal DMA mode).

Sequential DMA sets the SCSI device transfer byte count (m) larger than the HuC6272 (REG.A) transfer byte count (n), allowing transfer of n+1 bytes onwards by omitting status/message/command phases after n byte transfer. This improves transfer performance from slow SCSI devices like CD-ROM.

Sequential DMA cannot be used with pseudo DMA. Setting this bit to 1 forcibly negates the -ACK signal, so do not use outside the specified sequence.

### (7) SCSI Target COMMAND Register (REG.3 READ/WRITE)

| Bits | D7-D3 | D2 | D1 | D0 |
|------|-------|----|----|-----|
| Field | - | ASSERT -MSG | ASSERT -C/D | ASSERT -I/O |

Controls and monitors the 3 control lines that control phase match on the SCSI bus. After selecting the target, when -MSG, -C/D, -I/O (BIT4-2) in SCSI Current Bus Status change, write the same values to this register.

### (8) SCSI Current BUS STATUS Register (REG.4 READ)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | -RST | -BSY | -REQ | -MSG | -C/D | -I/O | -SEL | - |

Shows current SCSI control line states. Same content as Status Register upper word BIT7-1.

### (9) SCSI BUS AND STATUS Register (REG.5 READ)

| Bits | Function |
|------|----------|
| D7 | DMA REQUEST |
| D6 | - |
| D5 | INT REQ ACT |
| D4 | PHASE MATCH |
| D3 | - |
| D2 | - |
| D1 | ATN |
| D0 | ACK |
| D23-D16 | DB7-DB0 (for pseudo DMA SCSI to CPU transfer) |

D0-D7: Monitor current SCSI control lines and read various status.
D16-D23: Read data for SCSI to CPU transfer in pseudo DMA. Same content as SCSI INPUT Data Register (REG.6).

### (10) SCSI START DMA SEND (REG.5 WRITE)

D0-D7: Writing to this register in DMA mode starts DMA output to SCSI bus.
D16-D23: Write data for CPU to SCSI transfer in pseudo DMA.

### (11) SCSI INPUT Data Register (REG.6 READ)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | -DB7 | -DB6 | -DB5 | -DB4 | -DB3 | -DB2 | -DB1 | -DB0 |

Input register for SCSI data bus latched data. Same content as SCSI BUS AND STATUS Register (REG.5) upper word.

### (12) SCSI START DMA Initiator Receive (REG.7 WRITE)

Writing to this register in initiator mode DMA mode starts data acquisition from SCSI bus to DMA.

### (13) SCSI Reset Interrupt (REG.7 READ)

Dummy read of this register resets the interrupt request in the Bus & Status register.

### (14) Subcode Control Register (REG.8 WRITE)

| Bits | D1 | D0 |
|------|----|----|
| Field | SUB INT | SUBC EBL |

- **SUBC EBL = 1**: Start subcode acquisition
- **SUBC EBL = 0**: Stop acquisition
- **SUB INT = 1**: Enable subcode interrupt

### (15) CD-ROM Subcode Data Register (REG.8 READ)

| Bits | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 |
|------|----|----|----|----|----|----|----|----|
| Field | SCOR | Q | R | S | T | U | V | W |

This register is separate from SCSI but is a special register for CD-ROM drive connection, latching CD-ROM subcode data. This register is updated to the next data if not read within the specified time.

### (16) SCSI DMA Start Address Register (REG.9 WRITE/READ)

| Bits | Description |
|------|-------------|
| D17 | A/B (Bank Select) |
| D16 | A16 |
| D15-D0 | A15-A0 (Address) |

Specifies the KRAM start address for SCSI DMA transfer.

---

*[Continued in C6272_2.md]*


---


# HuC6272 (KING) Technical Documentation - Part 2

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver. 1.0)
### Device: HuC6272 Documentation (Continued)

**NEC Home Electronics Corporation**
**November 10, 1995**

---

## Chapter 3: Function Description

### 3.1 CPU Interface Section

#### 3.1.1 Master Bus Interface Specifications

- HuC6272 is enabled through independent chip select signals
- 16-bit data bus width for CPU access

#### 3.1.2 KRAM Access from CPU

The CPU can randomly access KRAM from the master bus by controlling the KRAM address register and KRAM data register through HuC6272 I/O registers.

**Read Operation:**
1. Set the read start address in the KRAM read address register
2. Read from the KRAM data read register
3. HuC6272 begins KRAM access and activates the -BUSY signal during this time

**Write Operation:**
1. Set the write start address in the KRAM write address register
2. Write data to the KRAM data write register
3. If the previous KRAM access has not completed, the -BUSY signal is output
4. HuC6272 begins KRAM access immediately if previous access is complete, or after completion if not

**Auto-Increment Feature:**
- After data read/write, the KRAM address register automatically increments
- Auto-increment can be disabled using the KRAM mode register (REG.01)
- When auto-increment is disabled, access addresses remain at the initially set address

**Block Transfer:**
Since the KRAM data write register and KRAM data read register share the same register address, block transfers within KRAM can be easily performed by:
1. Setting different addresses in the KRAM write address register and KRAM read address register
2. Repeatedly reading from and writing to the KRAM data read/write register

#### 3.1.3 KRAM Access Related Registers

| Register | Function |
|----------|----------|
| REG.00 | KRAM Write Address Register |
| REG.01 | KRAM Mode Register |
| REG.02 | KRAM Read Address Register |
| REG.03 | KRAM Data R/W Register |

---

### 3.2 K-BUS Control Section

#### 3.2.1 Overview

KRAM stores various types of data, and there is potential for simultaneous requests for:
- Read access
- Data transfer with SCSI
- KRAM access from CPU

#### 3.2.2 K-BUS Priority

The K-BUS access priority is as follows:

**During Display Period:**
```
BG > HuC6271 > SCSI > CPU
```

**During Blanking Period:**
```
REF > ADPCM > HuC6271 > SCSI > CPU
```

**Priority Legend:**
| Priority | Description |
|----------|-------------|
| BG | BG image data read from KRAM to HuC6272 |
| HuC6271 | HuC6271 compressed image data read from KRAM to HuC6272 |
| SCSI | SCSI data write from HuC6272 to KRAM |
| ADPCM | HuC6230 ADPCM compressed data read from KRAM to HuC6272 |
| REF | KRAM refresh |
| CPU | KRAM access from CPU |

**When KRAM Access Requests are Generated:**
- **HuC6271**: Generated during HuC6271 data transfer period when HuC6271 is ready to receive
- **SCSI**: Generated by SCSI DMA controller in HuC6272 during SCSI data-in phase DMA transfer
- **ADPCM**: Generated by ADPCM controller block in HuC6272 when HuC6272 transfers data to HuC6230 at sampling frequency-determined data transfer times
- **REF**: Generated by KRAM refresh control section in HuC6272 at times determined by KRAM refresh cycle
- **CPU**: Generated by M-BUS I/F control section in HuC6272 when CPU accesses KRAM data register

#### 3.2.3 Refresh Control

HuC6272 refreshes KRAM 5 times per horizontal blanking period.

---

### 3.3 SCSI Interface Section

#### 3.3.1 SCSI Interface Overview

##### (1) SCSI Interface Features

- Asynchronous 1.5 MB/sec transfer rate
- Single-ended type: Control lines are LOW-active open drain
- Supports DMA transfer function from SCSI bus to KRAM

##### (2) SCSI Interface Control

The CPU can control the SCSI interface through the SCSI control registers in HuC6272.

**Register Characteristics:**
- All registers use only the lower 8 bits of the 16-bit width

**Transfer Phases:**
| Phase | Transfer Mode |
|-------|--------------|
| SCSI Command Phase | Program transfer |
| Data Transfer Phase | DMA transfer mode (SCSI → KRAM) |
| Data Transfer Phase | Pseudo DMA transfer mode (SCSI ↔ CPU) |

**Important Notes:**
- Data count from SCSI in data transfer phase must always be set to an even number of bytes

#### 3.3.2 SCSI Related Registers

| Register | Function |
|----------|----------|
| REG.00-0B | SCSI Control Registers |
| REG.02 | SCSI Mode Register (DMA bit, S.DMA bit) |
| REG.03 | SCSI Target Command Register |
| REG.07 | SCSI Start DMA Initiator Receive Register |
| REG.09 | SCSI DMA Start Address Register |
| REG.0A | SCSI DMA Byte Counter |
| REG.0B | SCSI DMA Enable Register (DMA EBL, DMA INT, DMA END bits) |

#### 3.3.3 SCSI Interrupts

SCSI generates interrupts for the following reasons:
- SCSI bus reset

#### 3.3.4 DMA Data Transfer from SCSI to KRAM

Using the SCSI DMA (SCSI to KRAM) transfer function in HuC6272, data can be transferred from SCSI bus to KRAM without CPU intervention using the following procedure:

**DMA Transfer Procedure:**

1. **Select target**, then issue data read command (including transfer byte count) to target via SCSI command, entering Data-In phase

2. **Set SCSI Target Command Register** (REG.03) to 01H
   - Note: This register must be re-set to match the phase when target phase changes

3. **Set SCSI DMA Start Address Register** (REG.09) with destination KRAM address

4. **Set SCSI DMA Byte Counter** (REG.0A) with transfer byte count (2 to 128K bytes)

5. **Set DMA bit** in SCSI Mode Register to "1" (REG.02:BIT1)

6. **Set DMA EBL bit** in SCSI DMA Enable Register to "1" (REG.0B:BIT0)
   - If using DMA end interrupt, also set DMA INT bit to "1" in the same register

7. **Dummy write** to SCSI START DMA Initiator Receive Register (REG.07)
   - HuC6272 writes 1 word to KRAM at SCSI DMA address after receiving 2 bytes from SCSI
   - SCSI DMA address counter increments
   - Process repeats: read 2 bytes from SCSI, write 1 word to KRAM
   - HuC6272 decrements SCSI DMA byte counter after receiving each byte from SCSI

8. **DMA transfer ends** when SCSI DMA byte counter count transfer completes
   - DMA EBL bit in SCSI DMA Enable Register automatically resets to 0
   - If using DMA end interrupt: -IRQ signal is generated and DMA END bit is set to 1 in SCSI DMA Enable Register
   - -IRQ signal and DMA END bit are reset by reading SCSI DMA Enable Register
   - Read this register before starting next DMA transfer

9. **Post-DMA processing** differs for Normal DMA and Sequential DMA:

**A) Normal DMA:**
When transfer byte count set to target in step 1 equals byte count set in DMA Byte Counter (REG.0A) in step 4:
- Set DMA bit (REG.02:BIT1) to "0" in SCSI Mode Register
- Set SCSI Target Command Register (REG.03) to 00H
- To perform DMA transfer again, start from step 1

**B) Sequential DMA:**
When transfer byte count set to target in step 1 is greater than byte count set in DMA Byte Counter (REG.0A) in step 4:
- Set S.DMA bit (REG.02:BIT0) to "1" in SCSI Mode Register
- Set DMA bit (REG.02:BIT1) to "0" in SCSI Mode Register
- Set S.DMA bit (REG.02:BIT0) to "0" in SCSI Mode Register
- Execute step 3 onwards to DMA transfer remaining data

**Note:** Using Sequential DMA allows partial omission of status/message reception, target reselection, and command issuance.

#### 3.3.5 SCSI Data Storage Method in KRAM

HuC6272 writes SCSI data (8-bit units) to KRAM in 1-word (16-bit) units. Data is written to KRAM in LOW byte, HIGH byte order.

Data received from SCSI in order 1, 2, 3, 4, 5, 6 is stored in KRAM as follows:

```
KRAM (16-bit):
Address n:   [Byte 2][Byte 1]  (HIGH byte, LOW byte)
Address n+1: [Byte 4][Byte 3]
Address n+2: [Byte 6][Byte 5]
```

**Important:** SCSI data transfer must always transfer an even number of bytes.

#### 3.3.6 Pseudo DMA Mode

This mode reduces the overhead of CPU monitoring/asserting handshake signals while reading/writing data during SCSI-CPU data transfer.

**Transfer Procedure:**

1. After selecting target, issue data write command (including transfer byte count) to target via SCSI command, entering Data-In phase

2. Set SCSI Target Command Register (REG.03) to 01H
   - Note: Re-set to match phase when target phase changes

3. Set SCSI MOD Register DMA mode bit (REG.02:BIT1)
   - Reset SCSI DMA Enable Register DMA EBL bit (REG.0B:BIT0)

**SCSI → CPU Transfer:**
4. Dummy read Start DMA Initiator REG
5. (No operation)
7. Read data from Bus & Status REG H-word

**CPU → SCSI Transfer:**
4. Set Assert Data Bus bit
5. Dummy write Start DMA Send REG
7. Write data to Start DMA Send REG H-word

8. Decrement CPU transfer byte counter
10. Reset DMA mode bit (REG.02:BIT1)
11. For CPU→SCSI, also reset Assert Data Bus bit (REG.01:BIT0)
13. Set SCSI Target Command Register (REG.03) to 00H (bus free)

---

### 3.4 HuC6271 Data Transfer Section

#### 3.4.1 HuC6271 Related Registers

| Register | Function |
|----------|----------|
| REG.40 | HuC6271 Transfer Control Register |
| REG.41 | HuC6271 Data Start Address Register |
| REG.42 | Transfer Start Raster Register |
| REG.43 | Transfer Block Count Register |

**Register Access Notes:**
- I*: Basically immediate, but during block transfer, becomes effective after transfer

#### 3.4.2 HuC6271 Compressed Image Data Transfer Control

HuC6271 decodes MPEG1-based compressed image data and displays on screen. When displaying 240-line images in one field, data is divided into 15 blocks of 16 lines each for transfer.

**Transfer Timing:**
- Data transfer for 16 lines of HuC6271 image from HuC6272 starts 16 lines before the display position
- Since HuC6271 has no raster information, HuC6272 calculates timing and starts transfer 16 lines ahead
- HuC6271 synchronizes image display with the 16th HSYNC after HuC6272 starts data transfer
- (Actually, HuC6271 displays image synchronized with 16th HSYNC after detecting header at beginning of compressed image)

**Register Settings:**

**HuC6271 Transfer Control Register (REG.40):**
- Permits HuC6271 data transfer
- Transfer does not start without permission
- Setting to non-permitted during transfer stops HuC6272 transfer processing at that point

**Start Address Register (REG.41):**
- Sets KRAM start address where HuC6271 data is stored
- HuC6272 starts transfer from this KRAM address
- Auto-increments address during block transfer
- Start Address Register contents are loaded when starting transfer again

**Transfer Start Raster Register (REG.42):**
- Specifies timing for HuC6272 to start data transfer to HuC6271
- Set raster number

**Transfer Block Count Register (REG.43):**
- Specifies number of transfer blocks where 1 block = 16 lines of data for HuC6271

**Register Behavior:**
- If settings are not changed, same image displays in next frame
- Settings take effect immediately, but if block transfer to HuC6271 is in progress, become effective after that transfer

**Scrolling:**
- **Upward scroll**: Change Start Address Register for each frame to scroll upward
- **Downward scroll**: Use only Transfer Start Raster Register
  - Example: To scroll 23 lines down, add 23 to normal playback value in Transfer Start Raster Register

**Split Playback:**
Split playback displays 2 or more times within one field at different times.
- Normal playback: 15 blocks
- Split playback: Set desired block count, create non-transfer area, then resume with several more blocks

**Example:** Display 5 blocks from raster 8, then 5 blocks from raster 168:
1. Set raster 8 and block count 5 one field in advance
2. HuC6272 automatically transfers to HuC6271 during raster 8-87
3. CPU sets raster 168 and block count 5 after raster 9
4. HuC6272 constantly monitors next transfer start raster after HuC6271 transfer ends (after raster 88)

**Dummy Data for HuC6271 Data Transfer:**
When transferring HuC6271 compressed image data, insert 3 words of "0000H" dummy data at the end of each block (16 lines of data).

---

### 3.5 HuC6230 ADPCM Data Transfer Section

#### 3.5.1 Overview

HuC6230 is controlled by CPU through HuC6272's sound registers and HuC6230's registers.

#### 3.5.2 ADPCM Playback

**Memory Configuration:**
- ADPCM data memory uses continuous addresses in KRAM enclosed by Start Address Register (REG.58, 5C) and End Address Register (REG.59, 5D)
- Can be used in either Sequential Buffer Mode or Ring Buffer Mode (specified by RNG bit in Buffer Control Register REG.51, 52)

**Playback Operation:**
1. When HuC6230 Playback Mode Register READ EN bit (BIT1, 0) is set, HuC6272 transfers ADPCM data from KRAM address given by Start Address Register to HuC6230 at the sampling frequency set in that register

2. When HuC6272 transfers data at address indicated by HuC6230 Half Address Register (REG.5A, 5E) or HuC6230 End Address, HuC6272 generates interrupt and sets HALF or END bit respectively in HuC6230 Status Register

**End Address Behavior:**

| RING BUF | Behavior |
|----------|----------|
| 0 | Generate interrupt, set HuC6230 END bit in Status Register, end playback, RESET READ EN |
| 1 | Generate interrupt, set HuC6230 END bit in Status Register, return to start address and continue playback |

**Dual Channel Playback:**
HuC6272 has 2 sets of HuC6230 ADPCM data playback registers (#1, #2). Starting playback on both register sets simultaneously enables 2-channel playback.

#### 3.5.3 HuC6230 Related Registers

| Register | Function |
|----------|----------|
| REG.50 | HuC6230 Playback Mode Register |
| REG.51 | Buffer Control #1 |
| REG.52 | Buffer Control #2 |
| REG.58 | Start Address Register #1 |
| REG.59 | End Address Register #1 |
| REG.5A | Half Address Register #1 |
| REG.5C | Start Address Register #2 |
| REG.5D | End Address Register #2 |
| REG.5E | Half Address Register #2 |

#### 3.5.4 Data Transfer from KRAM to HuC6230 Chip

Data transfer from KRAM to HuC6230 is performed automatically by HuC6272 according to register settings.

**Transfer Timing:**
- Transfer occurs at horizontal sync timing
- K-R bus is 8-bit width, but HuC6230 data is always transferred in 16-bit units

**Transfer Intervals:**
- **1 channel**: Determined by sampling frequency
- **2 channels**: Determined by sampling frequency (interleaved)

**Transfer Setup:**
1. Set KRAM HuC6230 buffer area and other settings in HuC6272's HuC6230 registers
2. Set sampling clock and other settings in HuC6230's control registers
3. Start playback

#### 3.5.5 HuC6230 ADPCM Data Storage Format in KRAM

- HuC6230 data stored in KRAM is 16-bit
- Storage order follows specific format (LOW byte first)

---

### 3.6 BG Plane Processing Section

#### 3.6.1 BG Plane Processing Operation

**Coordinate Processing:**
- From source coordinate values, BG main/sub screen BAT address, BG main/sub screen CG address, BG plane format settings, and BG main/sub screen size registers, calculate CG data KRAM address (for external block/dot sequential, reference BAT data) and read CG data
- If source coordinate value exceeds source image (main/sub screen) range determined by size register, perform out-of-range processing:
  - In transparent mode: treat as transparent data
  - In wrap mode: read CG data from that BG plane's sub-screen

**Microprogram Control:**
CG data KRAM access method and timing vary by BG plane operation format and rotation mode. HuC6272 uses microprogram control to enable programming of this access timing.

#### 3.6.2 BG Plane Processing Related Registers

| Register | Function |
|----------|----------|
| REG.10 | BG Plane Format Setting Register |
| REG.12 | BG Plane Priority Setting Register |
| REG.13 | Microprogram Load Address Register |
| REG.14 | Microprogram Data Register |
| REG.15 | Microprogram Control Register |
| REG.16 | Sub-screen Wrap Display Setting Register |
| REG.20-29 | BG Main/Sub Screen BAT/CG Address Registers |
| REG.2C-2F | BG Main/Sub Screen Size Registers |
| REG.30-37 | BG Scroll Registers (Horizontal/Vertical) |
| REG.38-3B | BG Affine Transformation Coefficient Registers |
| REG.3C-3D | BG Affine Transformation Center Coordinate Registers |

#### 3.6.3 BG Plane Operation Modes

BG plane operation formats are set using the BG Plane Format Setting Register (REG.10) and microprogram as described in section 3.6.7.

**BG Plane Format Setting Register and Microprogram, BG Plane Priority Setting Register must be configured without contradiction.**

The BG plane operation formats and register setting values configurable in HuC6272 are shown in the BG Plane Operation Format and Register Setting Values table.

For details on each operation format, see Reference b) KRAM BG Image Access Basic Format and Compressed Data Format.

#### 3.6.4 BG Plane Display Data

##### 1) BG Plane Display Data, CG Data KRAM Address Setting

Set KRAM storage addresses for each BG screen BAT data and CG data using:
- BG Main/Sub Screen BAT Address Registers (REG.20, 22, 24, 26, 28)
- BG Main/Sub Screen CG Address Registers (REG.21, 23, 25, 27, 29)

**Note:** For internal dot sequential planes, BAT address register setting is not required.

##### 2) BG Plane Size Setting

Set display data (source image) size for each BG plane using BG Main/Sub Screen Size Registers (REG.2C, 2D, 2E, 2F).

**Size Specification:**
- Size is horizontal and vertical dot count
- Set exponent n, m from calculation 2^n horizontal, 2^m vertical
- Setting range: BG0 plane 3-10, other planes 3-9
- Example: 256x256 dot source image → n=8, m=8

##### 3) BG Plane Scrolling

HuC6272 can scroll each BG plane horizontally and vertically by changing settings in:
- BG Main/Sub Screen Horizontal Scroll Registers (REG.30, 32, 34, 36)
- BG Main/Sub Screen Vertical Scroll Registers (REG.31, 33, 35, 37)

**Scroll Direction:**
- Positive value in horizontal scroll register → BG plane scrolls left
- Positive value in vertical scroll register → BG plane scrolls up

**Timing:**
- Register settings become effective after next HSYNC
- Scroll values can be changed per raster line

##### 4) BG Plane Priority Setting

Set priority for each BG plane using BG Plane Priority Setting Register (REG.12).

**Important:** BG Plane Priority Setting Register and BG Plane Format Setting Register (REG.10), microprogram contents must be configured without contradiction.

##### 5) Out-of-Range Display Mode Setting

Using Sub-screen Wrap Display Setting Register (REG.16), HuC6272 can set out-of-range display mode for main screen during scrolling or rotation for each BG plane.

##### 6) BG0 Plane Rotation/Scaling Display

To display BG0 plane with rotation/scaling:

1. Set appropriate values in:
   - BG Affine Transformation Coefficient Registers (REG.38-3B)
   - BG Affine Transformation Center Coordinate Registers (REG.3C, 3D)
2. Set rotation switch (bit12) to 1 in BG Plane Priority Register (REG.12)
3. Set BG0 plane microprogram for rotation plane as shown in 3.6.7 4)-(D)
4. Set enable switch (bit0) to 1 in Microprogram Control Register (REG.15)

Result: BG0 plane displays with rotation/scaling

#### 3.6.6 Register Reconfiguration During BG Plane Display

When reconfiguring microprogram contents:
1. Set MPSW to 0 in Microprogram Control Register
2. Make changes
3. Set MPSW to 1 after completion

**Note:** Image may be disrupted while MPSW is 0.

#### 3.6.7 Microprogram

The microprogram describes the procedure for reading 8 horizontal dots of pixel data (CG data) from KRAM (which has 2 banks A and B) within a basic cycle (8 dot clocks) when horizontal scroll value is 0.

**Microprogram Execution:**
- HuC6272's BG plane processing section follows this microprogram description
- Within 1 dot cycle, simultaneously accesses 2 KRAM banks independently
- Within basic cycle, reads 8 dots of pixel data for all planes
- After priority processing, outputs color mode and plane number to HuC6261
- HuC6272's BG plane processing section repeats this basic cycle

**Microprogram Format:**
- bit4-0: Specify which BG plane the KRAM data (specified by bit4-0) belongs to

#### 3.6.8 Single Plane Microprogram Example

**Microprogram Setup Procedure:**
1. Clear MPSW (REG.15:bit0) in Microprogram Control Register
2. Write operation format setting values for each BG plane to BG Plane Format Setting Register (REG.10)
3. Reset Microprogram Load Address Register (REG.13)
4. Write 16 microprogram data to Microprogram Data Register
5. Set MPSW (REG.15:bit0) in Microprogram Control Register

**Important Notes:**
- Microprogram description must not contradict BG Plane Format Setting Register and BG Plane Priority Setting Register contents
- A-bank microprogram accesses A-bank KRAM; B-bank microprogram accesses B-bank KRAM
- Microprogram load position (A/B bank) also defines KRAM bank position (A/B) of BAT or CG data that microprogram instructs to access

**HuC6272's BG plane processing section follows this microprogram description, independently accessing 2 KRAM banks simultaneously within 1 dot cycle.**

##### Internal Dot Sequential

Describe CG data (with offset) read from KRAM the number of times determined by color mode.

CG data access count is determined by word count of 8 horizontal dots of CG data (since KRAM is 16-bit width). Offset value indicates which word of that data.

##### External Block Sequential

1. First, describe BAT data read from KRAM once
2. The BAT data determines KRAM address for 8 horizontal dots

CG data access count is determined by word count of 8 horizontal dots of CG data (since KRAM is 16-bit width). Offset value indicates which word of 8 horizontal dot CG data determined by BAT data.

##### External Dot Sequential

Describe BAT data read from KRAM and BAT-reference CG data (with offset) read the required number of times for 8 horizontal dot display.

Since KRAM is 16-bit width, access count for each data is determined by word count for each 8 horizontal dots. Offset value indicates which word of CG data determined by single BAT data.

#### 3.6.9 Multiple Plane Microprogram Example

**Note:** Even with correct rotation plane microprogram settings, display will not be normal if BG Plane Priority Setting Register contents contradict.

---

*[Continued in C6272_3.md]*


---


# HuC6272 (KING) Technical Documentation - Part 3

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver. 1.0)
### Device: HuC6272 Documentation (Reference Materials)

**NEC Home Electronics Corporation**
**November 10, 1995**

---

## Reference Materials

### a) Maximum Simultaneous BG Planes

#### I. With Rotation Plane

1. **External Block Rotation Plane** (4-color, 16-color, 256-color, or 64K-color): 1 plane

2. **External Dot 64K-color Rotation Plane**: 1 plane

3. **Internal Dot Rotation Plane** (4-color, 16-color, 256-color, or 64K-color): 1 plane combined with external block sequential or internal dot sequential non-rotation planes (4-color, 16-color, 256-color, 64K-color)

**Important:** As long as conditions a) and b) described in section 2.3.5 Internal Register Details (24) [Displayable BG Plane Combinations] are satisfied, each plane format can be either external block sequential or internal dot sequential.

**Notes:**
- Both rotation planes (4-color, 16-color, 256-color, or 64K-color) and non-rotation planes (16M-color) can only scroll in even-numbered units
- When performing chroma key processing, both rotation and non-rotation planes require chroma key data in even-dot units

#### II. Without Rotation Plane

1. **External Dot** (16M-color or 64K-color): 1 plane

2. Combinations of **external block sequential** or **internal dot sequential non-rotation planes** (4-color, 16-color, 256-color, 64K-color, 16M-color)

**Important:** As long as conditions a) and b) described in section [3.6.3.3) BG Plane Operation Format Combinations] are satisfied, each plane format can be either external block sequential or internal dot sequential.

---

### b) KRAM BG Image Access Basic Format and Compressed Data Format

There are 3 basic operation formats for displaying one screen:
1. Internal Dot Sequential
2. External Block Sequential
3. External Dot Sequential

Each operation format has multiple sub-formats depending on display color count.

#### (1) Internal Dot Sequential

An operation format where CG addresses are automatically generated by HuC6272 without reading from BAT. Therefore, CG must be stored at continuous addresses within KRAM.

##### Internal Dot Sequential Formats by Color Mode

| No. | Colors | Data Format | Memory Capacity | KRAM Access Format (1 screen) | KRAM Data Format |
|-----|--------|-------------|-----------------|------------------------------|------------------|
| 1 | 16M | YUV888 | 64K words | Normal: 0 words BAT, 64K words CG | YY UV YY UV pattern |
| 2 | 64K | YUV844 | 64K words | Normal: 0 words BAT, 64K words CG | Y Y Y Y / UV UV pattern |
| 3 | 256 | PLT No. 8bit | 32K words | Normal: 0 words BAT, 32K words CG | P P pattern |
| 4 | 16 | PLT No. 4bit | 16K words | Normal: 0 words BAT, 16K words CG | PPPP pattern |
| 5 | 4 | PLT No. 2bit | 8K words | Normal: 0 words BAT, 8K words CG | PPPPPPPP pattern |

**Legend:**
- PLT No.: Color palette number
- C: CG data
- Y, U, V: Y, U, V data
- P: Color palette data
- Memory capacity unit: words
- KRAM Bank A, B data width: 16 bits (1 word) each
- Data format YUV888 U, V: Horizontal 1/2 subsampling
- Empty boxes indicate idle cycles on K-BUS
- Listed memory capacities are for 256x256 BG plane

#### (2) External Block Sequential

An operation format that reads BAT stored in KRAM in block units (8x8 dots) and accesses CG. HuC6272 automatically generates CG addresses within the block. This corresponds to the BAT and CG relationship of HuC6270.

##### External Block Sequential Formats by Color Mode

| No. | Colors | Data Format | Memory Capacity | KRAM Access Format (1 screen) |
|-----|--------|-------------|-----------------|------------------------------|
| 1 | 16M | YUV888 | Min 64K / Max 64K | BAT + CG pattern |
| 2 | 64M | YUV844 | Min 64K / Max 64K | BAT + Y UV pattern |
| 3 | 256 | PLT No. 8bit | Min 32K / Max 32K | BAT + PP pattern |
| 4 | 16 | PLT No. 4bit | Min 16K / Max 16K | BAT + PP pattern |
| 5 | 4 | PLT No. 2bit | Min 16K / Max 16K | BAT + PPPP pattern |

**Legend:**
- PLT No.: Color palette number
- B: BAT
- C: CG
- Y, U, V: Y, U, V data
- P: Color palette data
- Memory capacity unit: words
- KRAM Bank A, B data width: 16 bits (1 word) each
- Data format YUV888 U, V: Horizontal 1/2 subsampling
- Empty boxes indicate idle cycles on K-BUS
- Listed memory capacities are for 256x256 BG plane

#### (3) External Dot Sequential

An operation format that reads BAT stored in KRAM in 1-dot or 2-dot units and accesses CG.

##### External Dot Sequential Formats by Color Mode

| No. | Colors | Data Format | Memory Capacity | KRAM Access Format (1 screen) |
|-----|--------|-------------|-----------------|------------------------------|
| 1 | 16M | YUV888 | Min 2 / Max 64K, 32K | BAT + YY UV pattern |
| 2 | 64K | YUV844 | Min 1 / Max 64K, 64K | BAT + Y UV pattern |

**Legend:**
- B: BAT
- C: CG
- Y, U, V: Y, U, V data
- Memory capacity unit: words
- KRAM Bank 0, 1 data width: 16 bits (1 word) each
- Data format YUV888 U, V: Horizontal 1/2 subsampling
- Empty boxes indicate idle cycles on K-BUS
- Listed memory capacities are for 256x256 BG plane

---

### c) Affine Transformation (Inverse Transformation)

Affine transformation is processing that scales and rotates around center point (X0, Y0).

HuC6272 realizes scaling and rotation of the original image through inverse affine transformation.

#### Transformation Formula

```
X1 = A*(X2-X0) - B*(Y2-Y0) + X0
Y1 = C*(X2-X0) + D*(Y2-Y0) + Y0
```

Where:
- **(X0, Y0)**: Center coordinates of rotation
- **(X1, Y1)**: Coordinates after inverse transformation
- **(X2, Y2)**: Coordinates before inverse transformation
- **A**: cos(theta) * alpha
- **B**: -sin(theta) * alpha
- **C**: sin(theta) * beta
- **D**: cos(theta) * beta
- **alpha**: X-direction reduction ratio (alpha=2 reduces to 1/2)
- **beta**: Y-direction reduction ratio
- **theta**: Counter-clockwise rotation angle

#### Affine Transformation Example

**Example:** Scroll the display area XS dots in X direction on source coordinates, then rotate the source image 90 degrees counter-clockwise around coordinates (X0, Y0):

| Register | Setting |
|----------|---------|
| Affine Transformation Center Coordinate Register X0 | X0 = X0 |
| Affine Transformation Center Coordinate Register Y0 | Y0 = Y0 |
| Affine Transformation Coefficient Register A | A = 1 * cos(90deg) = 0 |
| Affine Transformation Coefficient Register B | B = -1 * sin(90deg) = -1 |
| Affine Transformation Coefficient Register C | C = 1 * sin(90deg) = 1 |
| Affine Transformation Coefficient Register D | D = 1 * cos(90deg) = 0 |
| BG0 Horizontal Scroll Register | BSX = XS |
| BG0 Vertical Scroll Register | BSY = YS = 0 |

**Actual HuC6272 Processing:**
HuC6272 calculates KRAM address for the source image from display coordinate system (post-transformation coordinates) for each dot. Therefore, if either X or Y component of source image coordinates (X1, Y1) exceeds the area determined by BG main screen size, it becomes out-of-range processing.

---

### d) BG Plane Coordinate Structure

The BG plane coordinate system defines:
- Source image coordinates in KRAM
- Display coordinates on screen
- Relationship between scrolling/rotation and coordinate transformation

---

### e) BG BAT/CG Data Structure

#### BAT (Block Attribute Table) Data Format

BAT data contains:
- CG character number/address reference
- Palette information
- Attribute flags

#### CG (Character Generator) Data Format

CG data format varies by color mode:

| Color Mode | Bits per Pixel | Data Organization |
|------------|---------------|-------------------|
| 4-color | 2 bpp | 4 pixels per byte |
| 16-color | 4 bpp | 2 pixels per byte |
| 256-color | 8 bpp | 1 pixel per byte |
| 64K-color | 16 bpp (YUV844) | 1 pixel per word |
| 16M-color | 24 bpp (YUV888) | 1.5 words per pixel |

---

## Summary

The HuC6272 "KING" chip is a sophisticated Video Display Processor and Data Transfer Sequencer for the PC-FXGA system, featuring:

### Key Capabilities

1. **BG Plane Processing**
   - Up to 4 simultaneous BG planes
   - Multiple color modes (4/16/256/64K/16M colors)
   - 3 operation formats (Internal Dot Sequential, External Block Sequential, External Dot Sequential)
   - Rotation and scaling via affine transformation (BG0 plane)
   - Programmable microprogram for flexible KRAM access

2. **Data Transfer**
   - SCSI interface with DMA to KRAM (1.5 MB/sec)
   - HuC6271 motion video decoder support
   - HuC6230 ADPCM audio support
   - K-BUS priority management

3. **Memory Management**
   - KRAM (1M/4M DRAM modes)
   - Dual-bank architecture (A/B)
   - Automatic refresh control
   - CPU random access support

4. **Integration**
   - Interfaces with HuC6261 (video output)
   - Interfaces with HuC6271 (MPEG decoder)
   - Interfaces with HuC6230 (ADPCM audio)
   - Master bus CPU interface

---

*End of HuC6272 Technical Documentation*
