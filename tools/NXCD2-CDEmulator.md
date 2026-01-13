# CD Emulator and Related Tools Documentation

## PC-FXGA Authoring Software - GMAKER Starter Kit Plus (Ver.1.1)

**NEC Home Electronics, Ltd.**
**July 30, 1996**

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 Features](#11-features)
  - [1.2 Operating Environment](#12-operating-environment)
  - [1.3 Software List](#13-software-list)
- [Chapter 2: Device Drivers](#chapter-2-device-drivers)
  - [2.1 TGFX.SYS](#21-tgfxsys)
  - [2.2 NXSBPCM.SYS](#22-nxsbpcmsys)
  - [2.3 NXEMPCM.SYS](#23-nxempcmsys)
- [Chapter 3: NXCD2.EXE](#chapter-3-nxcd2exe)
  - [3.1 Startup Method](#31-startup-method)
  - [3.2 Operating Screen Explanation](#32-operating-screen-explanation)
  - [3.3 Limitations](#33-limitations)
  - [3.4 For Better Emulation](#34-for-better-emulation)
  - [3.5 Notes](#35-notes)
- [Chapter 4: CDMAKE.EXE](#chapter-4-cdmakeexe)
  - [4.1 CDMAKE Overview](#41-cdmake-overview)
  - [4.2 Usage](#42-usage)
  - [4.3 Sector Layout Information (CDEM.INF) Explanation](#43-sector-layout-information-cdeminf-explanation)
  - [4.4 Notes](#44-notes)
  - [4.5 EMTOC.EXE](#45-emtocexe)
- [Appendix: CONFIG.CDE and AUTOEXEC.CDE Examples](#appendix-configcde-and-autoexeccde-examples)

---

## Chapter 1: Introduction

The CD Emulator (NXCD2.EXE) is a CD-ROM drive emulator for PC-FXGA. It stores sector layout information in a file (CDEM.CDE) and emulates a virtual CD-ROM.

The CD Emulator references this file in the current directory for emulation. It cannot start if the file does not exist. Also, if this file is updated while the CD Emulator is running, operation is not guaranteed.

This software is a CD-ROM drive emulator for IBM PC/AT compatible machines with PC-FXGA.

### 1.1 Features

The CD Emulator has the following features:

1. Emulation speed of 2x or higher (may vary depending on equipment)
2. Sector layout is completely flexible
3. Supports most SCSI commands for PC-FXGA CD-ROM drive (appears as PC-FXGA CD drive to user programs)
4. Data is stored on normal DOS file system
5. Supports background interrupt (int28h), can operate as background task (compatible with FXDB.EXE)
6. Supports CD AUDIO and DATA MODE-1

### 1.2 Operating Environment

The following system is required:
- IBM PC/AT compatible machine (PC-FXGA compatible model)
- EMS memory: 8MB or more

The following items need to be prepared:
- CTMMSYS.SYS: Used for CD-DA emulation
- SMARTDRV.EXE: Used for better environment
- SHARE.EXE: Used for better environment

### 1.3 Software List

| File | Description |
|------|-------------|
| NXCD2.EXE | CD Emulator main program |
| TGFX.SYS | SCSI interface driver for PC-FXGA |
| NXSBPCM.SYS | PCM Manager |
| NXEMPCM.SYS | Dummy PCM Manager |
| CDMAKE.EXE | Sector relocation information creation tool |
| EMTOC.EXE | Sector relocation information file dump |

---

## Chapter 2: Device Drivers

To operate the CD Emulator, the following device drivers must be installed.

### 2.1 TGFX.SYS

**Name:** SCSI Interface Driver for PC-FXGA

**Syntax:**
```
DEVICE=TGFX.SYS [switches]
```

**Function:**

A driver that provides SCSI interface with PC-FXGA. For data input/output, it uses the MS-DOS function IOCTL command. Provides memory input/output functions via SCSI interface.

**Switches:**

`/ID=x`
Specifies the SCSI ID. Default is 2.
Example:
```
DEVICE=TGFX.SYS /ID=2     ; ID number 2
```

`/PORT=xxx`
Sets the I/O port address of PC-FXGA.
Example:
```
DEVICE=TGFX.SYS /PORT=2a0
```

`/PAUSE`
This option pauses the system when loading TGFX.SYS at boot time so you can read the on-screen message. Press any key to resume processing after reading the message.

### 2.2 NXSBPCM.SYS

**Name:** PCM Manager for NXCD

**Syntax:**
```
DEVICE=NXSBPCM.SYS [switches]
```

**Function:**

This is the PCM manager for NXCD.EXE. It plays PCM files and enables CD-DA emulation.

**Switches:**

`/PAUSE`
This option pauses the system when loading NXSBPCM.SYS at boot time so you can read the on-screen message. Press any key to resume processing after reading the message.

**Notes:**

Before installing this driver, you must first install CTMMSYS.SYS that comes with your sound board. Also, NXEMPCM.SYS cannot be installed simultaneously.

### 2.3 NXEMPCM.SYS

**Name:** Dummy PCM Manager for NXCD

**Syntax:**
```
DEVICE=NXEMPCM.SYS
```

**Function:**

To run NXCD2.EXE, a PCM manager is required. If the operating environment cannot play PCM files (environment where CTMMSYS.SYS cannot be used), use this driver instead of NXSBPCM.SYS.

Requires 16 pages of EMS memory to run.

**Notes:**

Cannot be installed simultaneously with NXSBPCM.SYS. This driver is created on the premise that PCM playback will not be performed. Do not perform PCM playback with this driver installed. If you do, the CD Emulator may not operate normally.

---

## Chapter 3: NXCD2.EXE

This is the main program of the CD Emulator for PC-FXGA. Requires 14 pages of EMS memory to run.

### 3.1 Startup Method

After confirming device driver installation, start from the DOS command prompt. At this time, CDEM.CDE must exist in the current directory. The CDEM.CDE file stores sector layout information.

There are two ways to start the CD Emulator:

**1) Normal Use**

Method that displays emulation information on screen. Used when debugging the overall program flow.
```
NXCD2
```

**2) Resident Use**

Method that makes the CD Emulator resident and uses it simultaneously with the debugger. Used when debugging individual programs.
```
NXCD2 -Z
```

**Syntax:**
```
NXCD2 [switches]
```

**Switches:**

`/Z`
Makes NXCD2 resident.
Example: `NXCD2 /Z`
Once resident, you cannot monitor emulation information. Start NXCD2 again to monitor (it automatically enters monitor mode).

`/R`
Removes NXCD2 residency.
If you make other programs resident after making NXCD2 resident, you cannot remove residency, so be careful.

`/X`
Starts NXCD2 in detailed emulation mode.

`/Ffilename`
Specifies the sector relocation information file (CDEM.CDE) filename.

### 3.2 Operating Screen Explanation

When the CD Emulator starts normally, the virtual CD-ROM drive becomes operational. Only in this state can SCSI commands be accepted from PC-FXGA. When a SCSI command is received, it displays as shown below and processes each command.

```
D:\ESP\NXCD>nxcd2
CD Emulator :The next generation  (PC-FX:NEC CD-ROM DRIVE FX 1.0E)
Version 1.01 (C) 1994 ,1996 HUDSON SOFT

  SCSI DRIVER: DOS TGMSCSI 1.0         HOST ADAPTER: FX-GA ON BOARD
  CDDA DRIVER: DOS PCMMGR  1.0         CDDA ADAPTER: Sound Blaster 16

ESC key to return to DOS prompt

SCSI BUS RESET
CM:12 INQUIRY           LUN=0 [NEC     CD-ROM DRIVE:FX 1.0E ] [S:00 M:00]
CM:00 TEST UNIT READY    [S:02 M:00]
CM:03 NEC REQUEST SENCE 70 00 06 00 00 00 00 02 00 29  [S:00 M:00]
CM:00 TEST UNIT READY    [S:00 M:00]
...
```

**Symbol Explanation:**

For details on each symbol, refer to ANSI X3T9.2.

Phase codes:
| Code | Description |
|------|-------------|
| SE | Selection phase |
| CM | Command phase |
| MI | Message in phase |
| MO | Message out phase |
| DI | Data in phase |
| DO | Data out phase |
| ST | Status phase |
| BF | Bus free phase |
| AR | Arbitration phase |
| RS | Reselection phase |

Other codes:
| Code | Description |
|------|-------------|
| LEN: | Data length in hexadecimal |
| START: | Start position in hexadecimal |
| LEN= | Data length in decimal |
| TNO:xx | Track number (01-99, AA is lead-out) |
| X:xx | Index number (00-99) |
| A:mm"ss'ff | Absolute time |
| R:mm"ss'ff | Relative time |
| C | Subcode control |
| S | Subcode playback status |
| F | Command data format |

### 3.3 Limitations

Due to NXCD2 emulating hardware in software, it is not completely compatible with the actual CD-ROM drive (hereafter "actual unit"). Below are the limitations of emulation.

**1) Limitations affecting all command operations:**

- Operates as a CD Emulator for PC-FXGA (emulates behavior noted as PC-FXGA precautions in SCSI command documentation)
- Seek time when moving the pickup is not emulated
- Time from motor stopped state during idling to motor restart is not emulated
- Transfer speed during data transfer depends on the host machine's file system, so it differs from actual unit data transfer speed. Therefore, in environments where transfer speed is slower than the actual unit, video playback or CD-DA playback may be intermittent or slow
- Since actual unit functionality is emulated in software, hardware aspects like media ejected, media not set, motor stop time settings, etc. are not emulated. The emulator treats the drive as having no eject function
- Multi-session is not supported
- Operation is not guaranteed if the initiator performs improper phase control
- Timeout may occur in the selection phase, so applications need to consider this
- Pitch control is not supported. Therefore, page 2BH (pitch control parameter) is not supported
- Data transferred from each command (return status) with fixed 00 data (such as bytes 03-07, 12-15 of page 0EH (audio control parameter)) are treated as undefined values
- Maximum number of tracks is 98

**2) Limitations affecting audio playback-related command operations:**

- Subcode read during audio playback is emulated in software, so it differs from the actual unit
- Mute function is not supported

**3) Limitations affecting individual command operations:**

See the original Japanese document for detailed command-specific limitations for TEST UNIT READY, REZERO UNIT, REQUEST SENSE, MODE SELECT, MODE SENSE, START/STOP UNIT, READ TOC, PLAY AUDIO MSF, PLAY AUDIO TRACK INDEX, PLAY AUDIO TRACK RELATIVE, SET STOP TIME, and READ TOC[DE] commands.

### 3.4 For Better Emulation

- Always use SMARTDRV.EXE
- Using the -X option when starting NXCD2 displays each SCSI phase in detail. This reduces emulation speed, so if SCSI commands are issued frequently during CD-DA playback, CD-DA playback may not keep up
- We recommend using DOS DEFRAG command etc. on the drive storing data to keep sector layout contiguous
- Storing completed data (data/programs) and work-in-progress data on separate drives improves system operation efficiency

### 3.5 Notes

Do not use in the following ways. Operation cannot be guaranteed:

1. Changing user data files during emulation
2. Using under multi-task environment
3. Using while text editors etc. are resident

---

## Chapter 4: CDMAKE.EXE

Creates the sector layout information file.

### 4.1 CDMAKE Overview

CD-ROM, as its name suggests, stores computer data on CD. Unlike regular PROM, various data can be stored. The types of data that can be recorded are broadly divided into audio and data. A CD can divide one disc into multiple tracks. Only one type of data (audio or data) can be recorded on one track. One track can be divided into blocks managed by index numbers 0-99.

**1) When placing multiple audio tracks within an audio track:**

Simply arrange audio tracks in sequence.

**2) When placing multiple data tracks:**

Simply arrange data tracks in sequence.

**3) When mixing audio tracks and data tracks:**

This is somewhat complex. Since CD-ROM originally reuses audio discs, when recording data where audio is recorded, the data track needs to be sandwiched with special data (PRE GAP and POST GAP). Insert a PRE GAP data block at the start of the data track and POST GAP at the end. When multiple data tracks continue consecutively, only insert at the very beginning and end.

### 4.2 Usage

Creates sector layout information file for CD-ROM. Creates a relocation information file (CDEM.CDE) that can be used with NXCD2 from sector layout information (CDEM.INF) described in normal text file.

The text-based file is a simple file that only specifies data location (path) on DOS, track, and index. Complex PRE GAP and POST GAP insertion is processed automatically.

**Syntax:**
```
CDMAKE in_filename [out_filename]
```

When out_filename is omitted, a sector relocation information file is created with the filename CDEM.CDE. If CDEM.CDE already exists, the existing file is renamed to CDEM.OLD.

### 4.3 Sector Layout Information (CDEM.INF) Explanation

The text-based file is a simple file that only specifies data path (location) on DOS, track, and index. Complex PRE GAP and POST GAP insertion is processed automatically, so there is no need to describe it.

Below is an example of a CDEM.INF file:

```ini
[drives]
    A=C:\CDROM\     ; Assign actual PATH to virtual drive name
    B=C:\PCM\
    C=D:\BIN\
    BK=D:\BACKUP\
[tracks]            ; Describe track layout in this section
    start_track     ; Comments can be written after semicolon
    data_track1
    audio_opening
    audio_stage1
    audio_stage2
    audio_ending
[data.start_track]  ; Describe contents of each track
mode = audio
    B:message.pcm

[data.data_track1]
mode=1              ; CD-ROM mode-1
index = 1           ; Defaults to index = 1 if omitted
A:IPL.BIN
    $80 A:BOOT:BIN  ; Can specify length separately from actual file size

[data.audio_opening]
mode = audio
    B:opening.pcm   ; Audio track

[data.audio_stage1]
mode = audio
    B:stage1.pcm

[data.audio_stage2]
mode = audio
    B:stage2.pcm

[data.audio_ending]
mode = audio
index = 1
    BK:ending.pcm
index = 2
    BK:ending2.pcm
```

**Explanation:**

**1) DRIVES Section**

Assigns the drive and directory where files exist to single alphanumeric characters.

Example: If data exists in C:\ADCDSYS directory
```
A = C:\ADCDSYS
```
In this case, the character A is assigned to C:\ADCDSYS.

**2) TRACKS Section**

Defines the physical layout of tracks. Tracks specified here are defined in the data section.

**3) DATA Section**

Defines the contents of tracks. Define in the format [data.___]. You can define any name in the underline part. This name is also used to specify track layout in the TRACKS section. Alphanumeric characters (A-Z, 0-9) can be used for names. Lowercase and uppercase are not distinguished.

**Mode Definition:**

First, define the mode.

Syntax:
```
mode = 'mode'
```

Modes that can be specified:
| Mode | Description |
|------|-------------|
| mode = audio | Audio (2352/sector) |
| mode = 0 | Mode 0 data (2336/sector) |
| mode = 1 | Mode 1 data (2048/sector) |
| mode = 2 | Mode 2 data (2336/sector) |

For mode 2, the following specifications are possible:
| Form | Description |
|------|-------------|
| form = 1 | Mode 2 Form 1 (2048/sector) |
| form = 2 | Mode 2 Form 2 (2328/sector) |

**Data File Specification:**

When specifying filenames, the location where the file exists cannot be specified with absolute paths. Specify the path with characters defined in the DRIVES section.

The number of sectors used is calculated from file size, but if you specify $?? at the beginning, you can define the number of sectors used in hexadecimal. At this time, one sector size is calculated with the size specified by mode.

If you specify a value larger than the actual file size, the shortage is treated as continuing with 0 data. Specifying less than actual size causes excess to be ignored, but this is not recommended.

For audio data, normally do not specify.

**Index Definition for Data Tracks:**

If nothing is specifically set in the data section, data is treated as index number 1. When specifying, specify with 'index=n' (n takes values from 0 to 99). When specifying this number, it needs to be set to increase sequentially.

**Comments:**

Writing ; at the beginning of a line is possible. In this case, characters after it are treated as comments.

**About Audio Files:**

It is preferable for audio files for one track to be one file, but they can also be composed of multiple files.

### 4.4 Notes

**Error Checking Function:**

CDMAKE has an emulation definition file syntax checking function installed and notifies the cause when there are grammar errors. However, that check is not necessarily performed in accordance with CD-ROM specifications. If information that can be emulated is defined, it completes normally. This point requires attention.

The relocation information file created by CDMAKE does not strictly follow CD-ROM specifications. This is because strict adherence would make user program creation very difficult.

One track size needs to be 4 seconds or more, but since no check is performed, you need to consider this when creating (when actually creating a CD-ROM).

### 4.5 EMTOC.EXE

Visualizes the contents of the sector relocation information file. You can confirm how it will actually be laid out.

**Syntax:**
```
EMTOC [switches]
```

**Switches:**

`/M`
Displays in MSF (minutes, seconds, frames).

**Display Example:**

```
-----------------------------------------------------------------------
# 00000000  00000D25  0 TNO:1 X:1 00 [CD-DA ] D i:\game\message.bin
-----------------------------------------------------------------------
> 00000D25  0000004B  0 TNO:2 X:0 00 [CD-DA ] G gap
  00000D70  00000096  0 TNO:2 X:0 04 [MODE 1] G gap
# 00000E06  00004000  0 TNO:2 X:1 04 [MODE 1] D i:\game\program.bin
  00004E06  00000096  0 TNO:2 X:1 04 [MODE 1] G gap
-----------------------------------------------------------------------
...
```

**Explanation:**

```
# 00000000  00000D25  0 TNO:1 X:1 00 [CD-DA ] D i:\game\message.bin
```

| Field | Description |
|-------|-------------|
| 00000000 | Logical block address |
| 00000D25 | Data length |
| 0 | CD Emulator internal code (undefined) |
| TNO:1 | Track number |
| X:1 | Index number |
| 00 | CD Emulator internal code (undefined) |
| [CD-DA ] | Track type (Audio track, MODE1, MODE2, etc.) |
| D | Data type: D(ata), V(irtual file), G(ap), etc. |
| i:\game\message.bin | Filename |

---

## Appendix: CONFIG.CDE and AUTOEXEC.CDE Examples (for PC DOS J6.3/V)

**CONFIG.SYS Example:**

```
FILES=40
BUFFERS=40              ; Set generously
DOS=HIGH,UMB
STACK=9,256

COUNTRY=081,437,C:\DOS\COUNTRY.SYS
SHELL=C:\COMMAND.COM /E:500
DEVICE=C:\DOS\HIMEM.SYS
DEVICE=C:\DOS\EMM386.EXE /UMB /DPMI

DEVICE=C:\PLUGPLAY\DRIVERS\DOS\DWCFGMG.SYS
DEVICE=C:\SB16\DRV\VIBRA16.SYS /UNIT=0 /BLASTER=A:220 I:5 D:1 H:5
DEVICE=C:\SB16\DRV\CTMMSYS.SYS
DEVICE=C:\DOS\ANSI.SYS

DEVICE=A:\FXGA\SYS\PCFXPIO.SYS /A:2a3,2a5,2a7 /R:2a4,10
DEVICE=A:\FXGA\SYS\TGFX.SYS /PORT=2a0
DEVICE=A:\FXGA\SYS\NXSBPCM.SYS
SET HBINPATH=A:\FXGA\BIN
SET DOS16M=1
SET PCFXBACKUP=A:\FXGA\PCFXBACK.RAM
SET PCFXCARD=A:\FXGA\PCFXCARD.RAM,128K
```

**AUTOEXEC.CDE Example:**

```
@ECHO OFF
A:\DOS\SMARTDRV.EXE              ; Always use this
PATH A:\FXGA\BIN;A:\DOS

SET BLASTER=A220 I5 D1 H5 P330 T6
SET SOUND=C:\SB16
```

---

## Redistribution Conditions

TGFX.SYS and TGFX.TXT may be redistributed only if all of the following conditions are met:

1. The application must be PC-FXGA compatible and require this software
2. This software, including this file, must be distributed together with the application without modification
3. The application must display the copyright notice of the creator or organization

## Copyright and Trademarks

- NXCD2.EXE, NXCD.TXT, TGFX.SYS, TGFX.TXT, NXSBPCM.SYS, NXEMPCM.SYS, CDMAKE.EXE, and EMTOC.EXE (hereinafter "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft Co., Ltd. shall not be liable for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from inquiries.

- Please read the "Software Usage Conditions" carefully before using this software.

- The copyright of this software is owned by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Sound Blaster is a registered trademark of Creative Technology Ltd.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

**(C) 1996 HUDSON SOFT**
