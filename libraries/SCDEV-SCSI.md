# SCDEV.A Documentation

## PC-FXGA Authoring Software - GMAKER Starter Kit Plus (Ver.1.0)

**NEC Home Electronics, Ltd.**
**April 8, 1996**

---

## Table of Contents

- Chapter 1: SCSI Library Overview
  - 1.1 SCSI Library Segments
  - 1.2 Usage
- Chapter 2: SCSI Library Functions
  - 2.1 Initialize SCSI Interface - `init_scsi`
  - 2.2 Reset SCSI Bus - `reset_scsi`
  - 2.3 Send Command to Target System - `scsi`
  - 2.4 DMA End Interrupt Handler for scsi, read28 - `scsi_dma_int`
  - 2.5 Phase Mismatch Interrupt Handler for scsi, read28 - `scsi_block_int`
  - 2.6 Connect to CD-ROM for read28 - `open_read28`
  - 2.7 Transfer Data from CD-ROM - `read28`
  - 2.8 Terminate read28 - `close_read28`
  - 2.9 Clear Memory Area with 0 - `bzero`

---

## Chapter 1: SCSI Library Overview

The SCSI library handles low-level communication procedures for sending commands to the target system and transferring data. It also supports DMA transfer, allowing data reception in the background. This can be used for continuous playback of image and audio data using HuC6271 and HuC6230.

### 1.1 SCSI Library Segments

The SCSI library is placed in the following segments:

| Attribute | Segment Name |
|-----------|--------------|
| Code section | scsi_code |
| Data section | scsi_data |
| BSS section | scsi_bss |
| Zero page section | None |

### 1.2 Usage

Call the required functions and link scdev.a at link time.

**Example:**
```
fxlk /cseg+scsi_code+dseg+scsi_data+bseg+scsi_bss src1.o src2.o scdev.a
```

---

## Chapter 2: SCSI Library Functions

### 2.1 Initialize SCSI Interface

**Name:** `init_scsi`

**Format:**
```c
#include <scsi.h>

void init_scsi(void);
```

**Assembler Format:**
```asm
include "scsi.sh"

call    init_scsi
```

**Description:**
Initializes the SCSI interface of HuC6272 and resets the SCSI bus. Also initializes the SCSI library work area and enables use of the SCSI library.

Call this before using `scsi` or `read28`. Execute this before enabling HuC6272 interrupts.

**See Also:**
- `int scsi(SCSI *scsi_cmd);`
- `void reset_scsi(void);`
- `int read28(unsigned long rbuf, int read_len);`

---

### 2.2 Reset SCSI Bus

**Name:** `reset_scsi`

**Format:**
```c
#include <scsi.h>

void reset_scsi(void);
```

**Assembler Format:**
```asm
include "scsi.sh"

call    reset_scsi
```

**Description:**
Outputs a reset signal to the SCSI bus.

**See Also:**
- `int scsi(SCSI *scsi_cmd);`
- `void init_scsi(void);`
- `int read28(unsigned long rbuf, int read_len);`

---

### 2.3 Send Command to Target System

**Name:** `scsi`

**Format:**
```c
#include <scsi.h>

int scsi(SCSI *scsi_cmd);
```

**Assembler Format:**
```asm
include "scsi.sh"

mov.w   #AddressOfStructSCSI,ra0
call    scsi
```

**Description:**
Sends a command to the target system and exchanges data. Set parameters in the SCSI structure and call `scsi`.

Returns -1 if reading with `read28` or read mode `READ_KRAM_DMA` is in progress, or if selection fails. Returns 0 if the command was sent successfully.

The SCSI structure is defined as follows:

```c
struct scsi_cmd {
    unsigned int istat;           /* initiator status */
    unsigned int tstat;           /* target status */
    unsigned int unit;            /* target unit no */
    unsigned int mess;            /* message */
    unsigned char *data;          /* address of data buffer */
    unsigned int count;           /* data count */
    unsigned int block;           /* block size */
    unsigned int mode;            /* read mode */
    unsigned char *cmd;           /* command data block */
};
typedef struct scsi_cmd SCSI;
```

**Fields:**

**istat** - Returns initiator status:
- bit7: `INIT_OK` - Indicates command completed. If other bits are set, an error occurred.
- bit6: `INIT_TO` - Selection phase timed out waiting for target response.
- bit5: `INIT_DL` - Actual transfer amount doesn't match specified count.
- bit4: `INIT_BUSY` - Currently reading with `READ_KRAM_DMA` mode or using `read28`.
- bit3: `INIT_DMA` - DMA reading was interrupted because SCSI bus phase changed during `READ_KRAM_DMA`.

```c
#define INIT_OK 0x80            /* good */
#define INIT_TO 0x40            /* time out */
#define INIT_DL 0x20            /* bad data length */
#define INIT_BUSY 0x10          /* scsi controller busy */
#define INIT_DMA 0x08           /* DMA aborted */
```

**tstat** - Returns target status. See SCSI and "SCSI Command Documentation" manuals for details.
```c
#define TRGT_BUSY       0x8
#define TRGT_CM         0x4
#define TRGT_CC         0x2
#define TRGT_GOOD       0x0
```

**unit** - Specifies target ID bit. Usually ID 2, so specify 0x04.

**mess** - Returns message from target. Only Command Complete message is returned by `scsi`.

**data** - Specifies source or destination address for data transfer. For `READ_MRAM` mode, specify main memory address. For `READ_KRAM` or `READ_KRAM_DMA`, specify value for HuC6272 SCSI DMA start address register (REG.9).

**count** - Specifies transfer byte count. For `READ_MRAM` mode, specify byte count. For `READ_KRAM` or `READ_KRAM_DMA`, specify value for HuC6272 SCSI KRAM DMA byte counter register (REG.A). Due to system limitations, specify an even number of bytes.

**mode** - Specifies data transfer mode for reading:
- `READ_MRAM` - Transfer to MRAM. Does not return until transfer completes.
- `READ_KRAM` - Transfer to KRAM. Does not return until transfer completes.
- `READ_KRAM_DMA` - Transfer to KRAM. Transfer is asynchronous with program and returns immediately. `INIT_OK` is set in istat when complete. Call `scsi_dma_int` and `scsi_block_int` in interrupt handler.

**Difference between READ_KRAM and READ_KRAM_DMA:**

Both use DMA for SCSI to KRAM transfer, but they differ in when they return to the user program.

`READ_KRAM` returns after SCSI status phase, message phase processing completes and bus free phase is reached.

`READ_KRAM_DMA` returns immediately after SCSI DMA is started when SCSI bus enters data-in phase. (User program's HuC6272 interrupt handler must call `scsi_dma_int` and `scsi_block_int` for DMA end processing and phase transition processing.)

**cmd** - Specifies pointer to CDB (Command Descriptor Block). See SCSI and "SCSI Command Documentation" manuals for CDB details.

**Notes:**
- This is a non-arbitration system due to system limitations. No target functionality.
- Disconnect/Reconnect is not supported.
- Command link feature is not supported. Always set link bit to 0.
- Extended messages are not supported. Only Command Complete message is received from target.
- Data-in works with both MRAM and KRAM, but data-out only works from MRAM.
- Error handling should be done by the application. Execute request sense when check condition occurs.
- For SCSI, refer to standards like JISX6051, ISO9316, and SCSI reference books.
- For vendor-unique commands, see "SCSI Command Documentation" manual.
- Set `scsi_dma_int` and `scsi_block_int` in interrupt handler before calling this function.

**Example:**
```c
#include <scsi.h>

SCSI sccmd;
unsigned char cdb[12];

main()
{
    SCSI *scc;

    /* Issue TEST UNIT command */
    scc = &sccmd;
    bzero(scc, sizeof(SCSI));
    bzero(cdb, sizeof(cdb));
    scc->unit = CD_ID;
    scc->cmd = cdb;
    scsi(scc);
}
```

---

### 2.4 DMA End Interrupt Handler for scsi, read28

**Name:** `scsi_dma_int`

**Format:**
```c
#include <scsi.h>

int scsi_dma_int(void);
```

**Assembler Format:**
```asm
include "scsi.sh"

call    scsi_dma_int
```

**Description:**
Executes post-processing for interrupt-driven DMA transfer when `READ_KRAM_DMA` is specified in `scsi` read mode, or when using `read28`. For other causes, it only clears the interrupt. Call this in the interrupt handler when HuC6272 interrupt status SCDMA.I (bit13) is on.

Returns `DMA_SCSI` when data was read with `scsi`'s `READ_KRAM_DMA`. Returns `DMA_READ28` when read with `read28`. Returns `DMA_OTHER` (-1) for other causes.

**See Also:**
- `int scsi(SCSI *scsi_cmd);`
- `int read28(unsigned long rbuf, int read_len);`

**Example:**
```c
#include <system.h>
#include <v93.h>
#include <scsi.h>

/* Interrupt handler */
void king_intjob(){
    if (__INPORTH(IO_KING_SRL) & 0x2000){
        /* KING interrupt status SCDMA.I (bit13) is on */

        int stat;

        stat = scsi_dma_int();
        switch (stat) {
        case DMA_SCSI:    /* Read with scsi() READ_KRAM_DMAINT */
            :
            break;
        case DMA_READ28:  /* Read with read28() */
            :
            break;
        case DMA_OTHER:   /* Other cause */
            :
            break;
        default:
            :
            break;
        }
    }
}
```

---

### 2.5 Phase Mismatch Interrupt Handler for scsi, read28

**Name:** `scsi_block_int`

**Format:**
```c
#include <scsi.h>

int scsi_block_int(void);
```

**Assembler Format:**
```asm
include "scsi.sh"

call    scsi_block_int
```

**Description:**
Executes post-processing for phase mismatch interrupts when `READ_KRAM_INT` is specified in `scsi` read mode, or when using `read28`. For other causes, it only clears the interrupt. Call this in the interrupt handler when HuC6272 interrupt status SCSIBK.I (bit14) is on.

This interrupt handler detects SCSI bus phase changes when trouble occurs on the CD-ROM during DMA data reading, preventing hang-ups.

Returns `PMM_DMA_SCSI` when reading data with `scsi`'s `READ_KRAM_DMA`. Returns `PMM_DMA_READ28` when reading with `read28`. Returns `PMM_OTHER` (-1) for other causes.

**See Also:**
- `int scsi(SCSI *scsi_cmd);`
- `int read28(unsigned long rbuf, int read_len);`

---

### 2.6 Connect to CD-ROM for read28

**Name:** `open_read28`

**Format:**
```c
#include <scsi.h>

int open_read28(READ28 *rprm);
```

**Assembler Format:**
```asm
include "scsi.sh"

mov.w   #AddressOfStructREAD28,ra0
call    open_read28
```

**Description:**
Connects to the CD-ROM according to the contents of rprm.

The READ28 structure is defined as follows:

```c
struct read28_prm {
    int stat;                /* function status */
    unsigned int id_bit;     /* target unit id bit */
    long block;              /* start block */
    int blklen;              /* block length */
    int scsi_stat;           /* scsi status phase value */
};
typedef struct read28_prm READ28;
```

**Fields:**

**stat** - Returns status:
- `READ28_END` - All reading completed.
- `READ28_IDLE` - Waiting for read instruction.
- `READ28_READ` - Reading in progress.
- `READ28_BUSY` - SCSI controller is in use. `open_read28` already called or `scsi` is reading with `READ_KRAM_INT`.
- `READ28_NOT_CONNECT` - Selection failed.
- `READ28_BREAK` - Interrupted due to some error.
- `READ28_ABORT` - Interrupted after outputting abort message.

**id_bit** - Specifies target ID.

**block** - Specifies start block.

**blklen** - Specifies block count.

**scsi_stat** - Target status is set here.

Returns 0 on success. Returns -1 on failure with cause set in `rprm->stat`.

**Notes:**
- Maximum block count is 0xffff since READ EXTEND command is used.
- Set `scsi_dma_int` and `scsi_block_int` in interrupt handler before calling this function.

**See Also:**
- `int read28(unsigned long rbuf, int read_len);`
- `int close_read28(void);`
- `int scsi_dma_int(void);`
- `int scsi_block_int(void);`

---

### 2.7 Transfer Data from CD-ROM

**Name:** `read28`

**Format:**
```c
#include <scsi.h>

int read28(unsigned long rbuf, int read_len);
```

**Assembler Format:**
```asm
include "scsi.sh"

mov.w   #ReadBuf,ra0
mov.w   #ReadLen,ra1
call    read28
```

**Description:**
Reads the number of bytes specified by `read_len` from the CD-ROM into the KRAM buffer specified by `rbuf`. This function is used to read large amounts of data in chunks with a single connection. Set `scsi_dma_int` and `scsi_block_int` in the interrupt handler before calling this function.

Returns the transfer byte count instructed to the DMA controller on success. Returns 0 if reading has reached the end. Returns -1 on failure.

Data reading may not be complete when this function returns. `READ28_IDLE` or `READ28_END` is set in `rprm->stat` when buffer data becomes valid. `READ28_READ` is set during reading. The difference between `READ28_IDLE` and `READ28_END` is that `READ28_END` indicates no more data to read.

If a read error or other trouble occurs on the CD-ROM during reading, `READ28_BREAK` is set in `rprm->stat` and `read28` is aborted. If `TRGT_CC` is set in `rprm->scsi_stat`, issue request sense to investigate the error cause.

**Notes:**
- `read_len` is specified in bytes but is converted to 2-byte units due to hardware limitations. Fractions are rounded up.
- Set `scsi_dma_int` and `scsi_block_int` in interrupt handler before calling this function.

**See Also:**
- `void init_scsi(void);`
- `int open_read28(READ28 *rprm);`
- `int close_read28(void);`
- `int scsi_dma_int(void);`
- `int scsi_block_int(void);`

**Example:**
```c
#include <system.h>
#include <scsi.h>

READ28 re;

main()
{
    init_scsi();

    re.id_bit = CD_ID;  /* ID 2 (0b0000_0100) */
    re.block = 0xaac5;  /* Transfer start block */
    re.blklen = 256;    /* Total transfer block count */
    if(open_read28(&re)){ /* Connect to target */
        /* Error handling */
        :
    }else{
        for(i = 0;i < 32;i++){
            if(break_f) break;
            read28((i & 1)?0x10000:0,0x4000); /* 16KB transfer instruction */
            while(re.stat == READ28_READ);
            if(re.stat == READ28_BREAK){
                if(re.scsi_stat == TRGT_CC){
                    /* Error handling */
                }
                break;
            }
            /* Continuous playback display processing, etc. */
        }
        close_read28();
    }
}
```

---

### 2.8 Terminate read28

**Name:** `close_read28`

**Format:**
```c
#include <scsi.h>

int close_read28(void);
```

**Assembler Format:**
```asm
include "scsi.sh"

call    close_read28
```

**Description:**
Terminates `read28`. If reading has not completed to the end, puts the bus in attention state, sends ABORT message to target, and forcibly terminates the command.

Returns -1 if `open_read28` has not been called. Returns 0 on success. Sets `READ28_ABORT` in `READ28 *rprm->stat` when ABORT message was sent.

**Notes:**
- Set `scsi_dma_int` and `scsi_block_int` in interrupt handler before calling this function.

**See Also:**
- `int read28(unsigned long rbuf, int read_len);`
- `int open_read28(READ28 *rprm);`

---

### 2.9 Clear Memory Area with 0

**Name:** `bzero`

**Format:**
```c
#include <scsi.h>

void bzero(void *buf, int len);
```

**Assembler Format:**
```asm
include "scsi.sh"

mov.w   #Buf,ra0
mov.w   #Len,ra1
call    bzero
```

**Description:**
Clears a memory area with data 0.

`buf` specifies the start of the memory area to clear. `len` specifies the length to clear in bytes.

Use this to initialize the SCSI structure or command data block.

**Example:**
```c
#include <scsi.h>

SCSI sccmd;
unsigned char cdb[12];

main()
{
    SCSI *scc;

    /* Issue TEST UNIT command */
    scc = &sccmd;
    bzero(scc, sizeof(SCSI));
    bzero(cdb, sizeof(cdb));
    scc->unit = CD_ID;
    scc->cmd = cdb;
    scsi(scc);
}
```

---

## Copyright and Trademarks

- SCDEV.A and SCDEV.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft Co., Ltd. shall not be liable for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from inquiries.

- Please read the "Software Usage Conditions" carefully before using this software.

- The copyright of this software is owned by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

**(C) 1996 HUDSON SOFT**
