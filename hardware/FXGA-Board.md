# PC-FXGA Board Overview Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.01)**
**PC-FXGA Device General Explanation**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 PC-FXGA Board Overview](#11-pc-fxga-board-overview)
  - [1.2 Main Functions](#12-main-functions)
- [Chapter 2: Operating Functions](#chapter-2-operating-functions)
  - [2.1 Memory Map](#21-memory-map-address-list)
  - [2.2 I/O Access Space](#22-io-access-space)
  - [2.3 Address List](#23-address-list)
  - [2.4 On-Board Register List](#24-on-board-register-list)
  - [2.5 Keypad Interface](#25-keypad-interface)
  - [2.6 Timer](#26-timer)
  - [2.7 Interrupt Controller](#27-interrupt-controller)
  - [2.8 Other On-Board Register Functions](#28-other-on-board-register-functions)
    - [2.8.1 Expansion Bus Reset Register](#281-expansion-bus-reset-register)
    - [2.8.2 HuC6270 Address Hold Register](#282-huc6270-address-hold-register)
    - [2.8.3 Backup Memory Access Permission Register](#283-backup-memory-access-permission-register)
    - [2.8.4 G/A (uPD65641) Version Detection Register](#284-ga-upd65641-version-detection-register)
  - [2.9 Bit String Instructions for Device Access](#29-bit-string-instructions-for-device-access)
  - [2.10 Write Buffer](#210-write-buffer)
  - [2.11 HuC6270 Interrupt Control](#211-huc6270-interrupt-control)
    - [2.11.1 Before Using VRAM-VRAM DMA](#2111-before-using-vram-vram-dma)
    - [2.11.2 HuC6270 Interrupt Control Sample Program](#2112-huc6270-interrupt-control-sample-program)

---

## Chapter 1: Introduction

### 1.1 PC-FXGA Board Overview

The PC-FXGA Board is equipped with the V810 CPU and HuC62 chipset. It consists of:
- **Basic section**: DRAM controller, IRQ controller, and other components on the Gate Array
- **Debugger support section**: Peripheral circuits

This provides an environment where the system can actually operate and be evaluated.

### 1.2 Main Functions

| Functional Unit | Contents | Notes |
|-----------------|----------|-------|
| **MPU** | V810 (uPD70732) | 21.477272 MHz RISC-type 32-bit MPU |
| **ROM** | EPROM 1 Mbytes | IPL, Kanji fonts, etc. |
| **Main Memory** | MRAM 2 Mbytes | For HuC6272 |
| **Gate Array** | G/A (uPD65641) | TIMER, MMC, IOC, ITC, etc. |
| **Peripheral Memory** | | |
| - KRAM | 1 Mbytes | For HuC6272 |
| - VRAM A | 128 Kbytes | For HuC6270 #0 |
| - VRAM B | 128 Kbytes | For HuC6270 #1 |
| - RRAM | 16 Kbytes | For HuC6271 |
| - Display Buffer #0 | 128 Kbytes | For HuC6273 |
| - Display Buffer #1 | 128 Kbytes | For HuC6273 |
| - Texture Buffer | 1 Mbytes | For HuC6273 |
| **Peripheral Devices** | | |
| - HuC6270 x2 | | Video Display Processor |
| - HuC6272 | | VDP, SCSI, Data Sequencer |
| - HuC6261 | | Video Color Encoder, Effector |
| - HuC6230 | | Sound Controller |
| - HuC6273 | | 3D Processor |

---

## Chapter 2: Operating Functions

### 2.1 Memory Map (Address List)

| Address Range | Size | Description |
|---------------|------|-------------|
| 00000000h - 00FFFFFFh | 16 MB | Main RAM (MRAM) |
| 80000000h - 80007FFFh | 32 KB | Backup RAM |
| E0000000h - E0FFFFFFh | 16 MB | KRAM |
| F0000000h - FFFFFFFFh | 16 MB | ROM |

**Note**: The actual implementation may differ from the full address space shown.

### 2.2 I/O Access Space

| Address | Device | Access |
|---------|--------|--------|
| 00000000h | HuC6270 #0 | R/W |
| 00000004h | HuC6270 #1 | R/W |
| 00000400h | HuC6261 | R/W |
| 00000C00h | HuC6272 | R/W |
| 00001000h | HuC6273 | R/W |
| 00001400h | HuC6230 | R/W |

### 2.3 Address List

#### Memory-Mapped I/O Addresses

| Address | Register | Description |
|---------|----------|-------------|
| 00000500h | Pad Data | Keypad input data |
| 00000504h | Pad Control | Keypad control register |
| 00000F00h | Timer | Timer counter/control |
| 00001400h | Sound | HuC6230 control |

### 2.4 On-Board Register List

| Register | Address | Size | Description |
|----------|---------|------|-------------|
| PADDATA | 500h | 32-bit | Keypad data input |
| PADCTRL | 504h | 32-bit | Keypad control |
| TIMER_CTL | F00h | 16-bit | Timer control |
| TIMER_CNT | F02h | 16-bit | Timer counter |
| IRQ_MASK | F04h | 16-bit | Interrupt mask |
| IRQ_STAT | F06h | 16-bit | Interrupt status |
| IRQ_PEND | F08h | 16-bit | Interrupt pending |

### 2.5 Keypad Interface

The keypad interface provides connection for standard PC-FX controllers:

**Signature Values:**
- Standard Pad: F (0Fh)
- Mouse: D (0Dh)
- Multitap: 0 (00h)

**Reading Pad Data:**
1. Write scan command to PADCTRL
2. Wait for scan complete
3. Read button states from PADDATA

**Button Mapping:**
| Bit | Button |
|-----|--------|
| 0 | I |
| 1 | II |
| 2 | III |
| 3 | IV |
| 4 | V |
| 5 | VI |
| 6 | Select |
| 7 | Run |
| 8 | Up |
| 9 | Right |
| 10 | Down |
| 11 | Left |

### 2.6 Timer

The timer provides periodic interrupts for game timing:

**Timer Features:**
- 16-bit down counter
- Programmable reload value
- Interrupt on zero
- Auto-reload or one-shot modes

**Timer Registers:**
- Control: Enable, mode select, interrupt enable
- Counter: Current count value
- Reload: Value loaded on start/auto-reload

**Usage:**
```
1. Set reload value
2. Set control (enable, mode)
3. Timer counts down
4. At zero: generate interrupt, reload (if auto mode)
```

### 2.7 Interrupt Controller

The interrupt controller manages multiple interrupt sources:

**Interrupt Sources:**
| Priority | Source | Description |
|----------|--------|-------------|
| 0 (highest) | NMI | Non-maskable interrupt |
| 1 | Timer | Timer underflow |
| 2 | VDC0 | HuC6270 #0 |
| 3 | VDC1 | HuC6270 #1 |
| 4 | External | External interrupt |
| 5 | CD-ROM | SCSI/CD interrupt |
| 6 | ADPCM | Sound interrupt |
| 7 (lowest) | Pad | Keypad interrupt |

**Registers:**
- **IRQ_MASK**: Enables/disables each interrupt source
- **IRQ_STAT**: Shows which interrupts are active
- **IRQ_PEND**: Shows pending (unacknowledged) interrupts

### 2.8 Other On-Board Register Functions

#### 2.8.1 Expansion Bus Reset Register

Allows software reset of expansion bus devices without full system reset.

#### 2.8.2 HuC6270 Address Hold Register

Maintains VDP address during DMA operations to allow CPU access.

#### 2.8.3 Backup Memory Access Permission Register

Controls access to battery-backed save RAM:
- Must enable before read/write
- Should disable after access to prevent corruption

#### 2.8.4 G/A (uPD65641) Version Detection Register

Returns gate array version for software compatibility checking.

### 2.9 Bit String Instructions for Device Access

The V810 provides bit string instructions for efficient data transfer:

**Bit String Address Space:**

| Memory Address | Device | Operation |
|----------------|--------|-----------|
| A0000000h - A3FFFFFFh | HuC6261 | Read |
| B0000000h - B3FFFFFFh | HuC6261 | Write |
| A4000000h - A7FFFFFFh | HuC6270 #0 | Read |
| B4000000h - B7FFFFFFh | HuC6270 #0 | Write |
| A8000000h - ABFFFFFFh | HuC6270 #1 | Read |
| B8000000h - BBFFFFFFh | HuC6270 #1 | Write |
| AC000000h - AFFFFFFFh | HuC6272 | Read |
| BC000000h - BFFFFFFFh | HuC6272 | Write |

### 2.10 Write Buffer

The write buffer improves performance by queuing writes:
- Allows CPU to continue while write completes
- Automatically handles DRAM timing
- Transparent to software

### 2.11 HuC6270 Interrupt Control

#### 2.11.1 Before Using VRAM-VRAM DMA

Before initiating VRAM-to-VRAM DMA transfers:
1. Ensure no pending VDC operations
2. Set up source and destination addresses
3. Set transfer length
4. Enable DMA interrupt if needed
5. Trigger DMA start

**Important**: DMA should be started during VBLANK to avoid display corruption.

#### 2.11.2 HuC6270 Interrupt Control Sample Program

```c
// VDC Interrupt Handler Example
void vdc_interrupt_handler(void)
{
    unsigned short status;

    // Read VDC status to acknowledge interrupt
    status = VDC_STATUS;

    if (status & VDC_VBLANK) {
        // Vertical blank interrupt
        // Safe to update VRAM, sprites, etc.
        vblank_flag = 1;
    }

    if (status & VDC_SCANLINE) {
        // Scanline interrupt (raster effect)
        // Can change scroll, palette, etc.
    }

    if (status & VDC_SPRITE_OVF) {
        // Sprite overflow occurred
        sprite_overflow = 1;
    }

    if (status & VDC_DMA_DONE) {
        // VRAM-VRAM DMA completed
        dma_complete = 1;
    }
}

// Setup example
void setup_vdc_interrupts(void)
{
    // Enable VBLANK and DMA complete interrupts
    VDC_CONTROL = VDC_INT_VBLANK | VDC_INT_DMA;

    // Enable VDC interrupt in system interrupt controller
    IRQ_MASK |= IRQ_VDC0;
}
```

---

## PC-FXGA Block Diagram

```
                    +-------------+
                    |   V810      |
                    |    MPU      |
                    +------+------+
                           |
        +------------------+------------------+
        |                  |                  |
   +----+----+       +-----+-----+      +-----+-----+
   |   ROM   |       |   MRAM    |      | Gate Array|
   | 1 Mbyte |       |  2 Mbytes |      | uPD65641  |
   +---------+       +-----------+      +-----+-----+
                                              |
        +---------------+---------------------+
        |               |               |
   +----+----+    +-----+-----+   +-----+-----+
   | HuC6272 |    | HuC6270x2 |   | HuC6261   |
   |  VDP    |    |    VDC    |   |  VCE      |
   +----+----+    +-----+-----+   +-----+-----+
        |               |               |
   +----+----+    +-----+-----+         |
   |  KRAM   |    |   VRAM    |         |
   | 1 Mbyte |    | 256 Kbyte |         |
   +---------+    +-----------+         |
                                        |
   +----+----+                    +-----+-----+
   | HuC6273 |                    | HuC6230   |
   |   3D    |                    |  Sound    |
   +----+----+                    +-----+-----+
        |                               |
   +----+----+                    Audio OUT
   | Texture |
   | Buffer  |
   | 1 Mbyte |
   +---------+

   +----------------+
   | Display Buffer |
   | 256 Kbytes     |
   +----------------+
        |
   Video OUT
```

**Note**: Components marked with a filled box are not supported in the GMAKER Starter Kit.

---

*Copyright (C) 1995-1996 NEC Home Electronics, Ltd.*
