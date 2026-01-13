# MIXPLAY - MIX File Player

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**MIXPLAY.EXE (Ver.1.01)**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Name

MIXPLAY.EXE - MIX File Player

## Syntax

```
mixplay [switches] [MIX_filename...]
```

## Switches

### -b binary_filename

Specifies the binary file to use as the PC-FXGA side program. The PC-FXGA side program must be a binary file starting at address $8000, with execution starting from $8000 as well.

If this switch is specified multiple times, the last `-b` switch takes effect.

If this switch is not specified, `MIXPLAY.BIN` in the same directory as the executed `MIXPLAY.EXE` is used. If not found there, `MIXPLAY.BIN` in the current directory is used.

### -d

Toggles debug mode on/off. When debug mode is on, the following are displayed:
- SCSI commands instructed by PC-FXGA
- Command execution status
- Messages sent during message in/message out phases

If this switch is specified multiple times, an odd number of specifications turns it on, an even number turns it off.

If this switch is not specified, debug mode is off.

## MIX Filename

Specifies the MIX file(s) to play. When multiple files are specified, they are played consecutively in the specified order.

If no MIX filename is specified, a brief usage description is displayed.

## Function

Plays MIX files created with the Windows MpConv2 tool using the PC-FXGA.

- Playback stops when the transfer rate cannot keep up
- Note: Transfer rates may significantly decrease depending on host machine performance
- Multiple MIX files can be played consecutively

## Supported Formats

| Parameter | Supported Values |
|-----------|-----------------|
| FPS | 1, 2, 3, 6, 12, 15, 20, 30 |
| Audio Output | Mono, Stereo |
| Audio Frequency | 3.9KHz, 7.9KHz, 15.8KHz, 31.6KHz |

## Operation

- Press the host machine's [ESC] key or the controller's [RUN] button to skip to the next MIX file
- When playing the last MIX file, playback ends

## System Requirements

To run MIXPLAY.EXE:
- `PCFXPIO.SYS` must be installed
- `TGFX.SYS` must be installed
- PC-FXGA side program file `MIXPLAY.BIN` is required (can be changed by user specification)

---

## Redistribution Conditions

MIXPLAY.EXE, MIXPLAY.BIN, and MIXPLAY.TXT (hereinafter referred to as "this software") may be redistributed only when ALL of the following conditions are met:

1. The application is compatible with PC-FXGA and requires this software
2. This software, including this file, is distributed unmodified together with the application
3. The application must include the creator's (individual or organization) copyright notice

---

## Copyright and Trademarks

- This software is part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Windows is a trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1996 HUDSON SOFT
