# Gate Array (uPD65641) Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**Device: Gate Array Explanation**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: Memory Control Unit (MMC) - Details](#chapter-1-memory-control-unit-mmc---details)
- [Chapter 2: Timer Control Unit (TMC)](#chapter-2-timer-control-unit-tmc)
  - [2.1 Timer Control Unit - Details](#21-timer-control-unit---details)
- [Chapter 3: Interrupt Control Unit (ITC)](#chapter-3-interrupt-control-unit-itc)
  - [3.1 Interrupt Control Unit - Details](#31-interrupt-control-unit---details)
- [Chapter 4: Expansion Bus Access Control Unit (EBC)](#chapter-4-expansion-bus-access-control-unit-ebc)
- [Chapter 5: K Port Control Unit (KPC)](#chapter-5-k-port-control-unit-kpc)
- [Address List (Memory Map)](#address-list-memory-map)
- [I/O Access Space - Details](#io-access-space---details)
- [Internal Registers](#internal-registers)

---

## Chapter 1: Memory Control Unit (MMC) - Details

### Configuration

1. MM Access Control Circuit
2. ROM Control Circuit

### Functions

#### 1. MM Access Control Circuit

**Address and Data Width:**
- Address: 00000000h - 00FFFFFFh (Maximum 16 Mbytes, but actual product specifications may differ)
- Data Width: 32 bits

**Access Time:**
- Fast Page Mode Used: 2 clocks (0 WAIT)
- Fast Page Mode Not Used: 5 clocks (3 WAIT)

**Access Mode Switching:**

DRAM access uses fast page mode by default, but fast page mode is disabled under the following conditions:
- When the row address misses (different row from previous access)
- When the RAS "L" width time specification is exceeded

#### 2. ROM Control Circuit

**Address and Data Width:**
- Address: F0000000h - FFFFFFFFh (MEM) (1 Mbyte images exist)
- Data Width: 16 bits

**Access Time:**
- 4 clocks (2 WAIT)

### Bit String Instructions Address Space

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

---

## Chapter 2: Timer Control Unit (TMC)

### Configuration

1. Timer Interrupt Control Circuit
2. Timer Counter Full Count Value

### 2.1 Timer Control Unit - Details

**Timer Features:**
- 16-bit programmable timer
- Down-counter operation
- Interrupt generation on underflow
- Auto-reload capability

**Timer Operation:**

1. Load the timer with initial value
2. Enable the timer
3. Counter decrements each clock cycle
4. On reaching zero:
   - Generate interrupt (if enabled)
   - Reload from preset value (if auto-reload mode)
   - Or stop (if one-shot mode)

**Timer Registers:**

| Register | Offset | Size | Description |
|----------|--------|------|-------------|
| T_COUNT | +00h | 16-bit | Current counter value |
| T_RELOAD | +02h | 16-bit | Reload value |
| T_CTRL | +04h | 16-bit | Control register |

**Control Register Bits:**
- Bit 0: Timer Enable
- Bit 1: Auto-reload Enable
- Bit 2: Interrupt Enable
- Bit 3: Interrupt Pending (read-only)

**Timer Counter Full Count:**
- Maximum count: 65535 (FFFFh)
- Minimum useful count: 1
- Count of 0 immediately triggers interrupt

---

## Chapter 3: Interrupt Control Unit (ITC)

### Configuration

1. Interrupt Request Handling Circuit
2. Interrupt Priority Encoder
3. Interrupt Mask Register
4. Interrupt Acknowledge Circuit

### 3.1 Interrupt Control Unit - Details

**Interrupt Sources:**

| IRQ | Priority | Source | Description |
|-----|----------|--------|-------------|
| IRQ0 | 0 (highest) | NMI | Non-maskable interrupt |
| IRQ1 | 1 | Timer | Timer underflow |
| IRQ2 | 2 | VDC0 | HuC6270 #0 interrupt |
| IRQ3 | 3 | VDC1 | HuC6270 #1 interrupt |
| IRQ4 | 4 | External | External device interrupt |
| IRQ5 | 5 | SCSI | CD-ROM SCSI interrupt |
| IRQ6 | 6 | ADPCM | Sound system interrupt |
| IRQ7 | 7 (lowest) | Pad | Controller port interrupt |

**Interrupt Handling:**

1. Device asserts interrupt request
2. ITC checks mask register
3. If unmasked, ITC asserts interrupt to CPU
4. CPU reads interrupt vector
5. CPU services interrupt
6. Software clears interrupt pending flag

**Interrupt Registers:**

| Register | Offset | Size | Description |
|----------|--------|------|-------------|
| IRQ_MASK | +00h | 16-bit | Interrupt mask (1=enabled) |
| IRQ_PEND | +02h | 16-bit | Interrupt pending flags |
| IRQ_ACK | +04h | 16-bit | Write to acknowledge interrupt |

**Mask Register:**
- Each bit corresponds to one interrupt source
- 1 = Interrupt enabled (not masked)
- 0 = Interrupt disabled (masked)

**Pending Register:**
- Shows which interrupts are waiting to be serviced
- Read-only
- Cleared by writing to ACK register

---

## Chapter 4: Expansion Bus Access Control Unit (EBC)

### Configuration

1. ISA Bus Interface
2. Address Decoder
3. Bus Arbitration Circuit

### Functions

**ISA Bus Interface:**
- Provides connection to PC's ISA expansion bus
- Handles address/data translation
- Manages bus timing

**Address Mapping:**
- PC-FXGA I/O addresses mapped to ISA I/O space
- Memory-mapped regions accessible through ISA memory space

**Bus Arbitration:**
- Manages access between CPU and ISA bus masters
- Provides wait states when necessary
- Handles DMA requests

**Access Timing:**
- I/O access: Standard ISA timing
- Memory access: Extended cycle for DRAM access

---

## Chapter 5: K Port Control Unit (KPC)

### Configuration

1. Keypad Interface Circuit
2. Scan Control Circuit
3. Data Shift Register

### Functions

**Keypad Interface:**
- Supports standard PC-FX controllers
- Multi-tap support for multiple controllers
- Mouse support

**Signature Detection:**

| Signature | Device Type |
|-----------|-------------|
| 0Fh | Standard Pad |
| 0Dh | Mouse |
| 00h | Multi-tap |
| FFh | Nothing connected |

**Scan Operation:**

1. Write scan start command
2. Hardware shifts in controller data
3. Read status for completion
4. Read data registers

**Data Format (Standard Pad):**

| Bit | Button |
|-----|--------|
| 0 | Button I |
| 1 | Button II |
| 2 | Button III |
| 3 | Button IV |
| 4 | Button V |
| 5 | Button VI |
| 6 | Select |
| 7 | Run |
| 8 | D-pad Up |
| 9 | D-pad Right |
| 10 | D-pad Down |
| 11 | D-pad Left |
| 12-15 | Signature |

---

## Address List (Memory Map)

### Memory Space

| Start Address | End Address | Size | Description |
|---------------|-------------|------|-------------|
| 00000000h | 00FFFFFFh | 16 MB | Main RAM (MRAM) |
| 80000000h | 80007FFFh | 32 KB | Backup SRAM |
| E0000000h | E0FFFFFFh | 16 MB | KRAM access |
| F0000000h | F00FFFFFh | 1 MB | System ROM |
| F8000000h | FFFFFFFFh | 128 MB | ROM images |

### DRAM Access

- Fast page mode for sequential access
- Row miss causes mode switch
- Refresh handled automatically

### ROM Access

- 16-bit data bus
- 2 wait states standard
- Contains IPL and fonts

---

## I/O Access Space - Details

### Device I/O Map

| Base Address | Device | Description |
|--------------|--------|-------------|
| 00000000h | HuC6270 #0 | First VDC |
| 00000004h | HuC6270 #1 | Second VDC |
| 00000400h | HuC6261 | Video Color Encoder |
| 00000C00h | HuC6272 | King (VDP) |
| 00001000h | HuC6273 | 3D Processor |
| 00001400h | HuC6230 | Sound Controller |

### System Control I/O

| Address | Register | Description |
|---------|----------|-------------|
| 00000500h | PADDATA | Controller data |
| 00000504h | PADCTRL | Controller control |
| 00000F00h | TIMER | Timer control/counter |
| 00000F04h | IRQMASK | Interrupt mask |
| 00000F06h | IRQPEND | Interrupt pending |
| 00000F08h | IRQACK | Interrupt acknowledge |

---

## Internal Registers

### Timer Registers

**T_CTRL (Timer Control) - Offset 00h**

| Bit | Name | Description |
|-----|------|-------------|
| 0 | ENABLE | Timer enable (1=running) |
| 1 | RELOAD | Auto-reload mode (1=auto) |
| 2 | IRQEN | Interrupt enable |
| 3 | IRQPND | Interrupt pending (read-only) |
| 4-15 | - | Reserved |

**T_COUNT (Timer Count) - Offset 02h**

| Bit | Name | Description |
|-----|------|-------------|
| 0-15 | COUNT | Current counter value |

**T_RELOAD (Timer Reload) - Offset 04h**

| Bit | Name | Description |
|-----|------|-------------|
| 0-15 | RELOAD | Value loaded on start/auto-reload |

### Interrupt Registers

**IRQ_MASK - Offset F04h**

| Bit | Source | Description |
|-----|--------|-------------|
| 0 | NMI | Non-maskable (always 1) |
| 1 | TIMER | Timer interrupt mask |
| 2 | VDC0 | HuC6270 #0 mask |
| 3 | VDC1 | HuC6270 #1 mask |
| 4 | EXT | External interrupt mask |
| 5 | SCSI | CD-ROM interrupt mask |
| 6 | ADPCM | Sound interrupt mask |
| 7 | PAD | Controller interrupt mask |

**IRQ_PEND - Offset F06h**

Same bit assignment as IRQ_MASK, shows pending interrupts.

**IRQ_ACK - Offset F08h**

Write bit pattern to acknowledge and clear pending interrupts.

### Keypad Registers

**PADCTRL - Offset 504h**

| Bit | Name | Description |
|-----|------|-------------|
| 0 | SCAN | Start scan (write 1) |
| 1 | BUSY | Scan in progress (read-only) |
| 2 | PORT | Port select (0/1) |
| 3-7 | - | Reserved |

**PADDATA - Offset 500h**

| Bit | Name | Description |
|-----|------|-------------|
| 0-15 | DATA | Controller button/direction data |
| 16-19 | SIG | Controller signature |
| 20-31 | - | Reserved |

---

*Copyright (C) 1995 NEC Home Electronics, Ltd.*
