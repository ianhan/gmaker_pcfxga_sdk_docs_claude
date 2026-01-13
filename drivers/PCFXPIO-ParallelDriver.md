# PCFXPIO.SYS Driver Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**PCFXPIO.SYS (Ver.1.00) Documentation**

NEC Home Electronics Co., Ltd.
May 30, 1996

---

## Name

PCFXPIO.SYS - PC-FXGA Parallel Interface Driver

---

## Syntax

```
DEVICE = PCFXPIO.SYS [switches]
```

Add the above command to your CONFIG.SYS file. It will be automatically configured during installation.

---

## Description

This is a driver that provides a parallel interface with the PC-FXGA.

Data input/output uses the MS-DOS function IOCTL command.

It provides various memory input/output functions, program execution, interruption, and other features needed for applications other than the debugger.

This driver is required to run applications that use the PC-FXGA parallel interface (such as AGDDISP.EXE, BMP2AID.EXE, AIDMERGE.EXE, MIXPLAY.EXE, etc.).

---

## Switches

### I/O Port Address Settings

#### /A:\<ppia\>
Sets the input port address.
The address is the PC-FXGA I/O port address + 3.

#### /B:\<ppib\>
Sets the output port address.
The address is the PC-FXGA I/O port address + 5.

#### /C:\<ppic\>
Sets the control port address.
The address is the PC-FXGA I/O port address + 7.

#### /W:\<delay\>
Sets the port delay.
Default value is 10h.

#### /R:\<addr,[bit]\>
Sets the reset port address and reset bit.
The address is the PC-FXGA I/O port address + 4.
The reset bit is 10h.

### Example

If the PC-FXGA I/O port address is 2A0h:

```
DEVICE=PCFXPIO.SYS /A:2a3,2a5,2a7 /R:2a4,10
```
or
```
DEVICE=PCFXPIO.SYS /A:2a3 /B:2A5 /C:2A7 /W:10 /R:2a4,10
```

---

## Redistribution Conditions

PCFXPIO.SYS and PCFXPIO.TXT (hereinafter referred to as "this software") may be redistributed only if ALL of the following conditions are met:

1. The application must be PC-FXGA compatible and require this software.
2. This software, including this file, must be distributed together with the application without modification.
3. The application must display the copyright notice of the creator or organization.

---

## Copyright and Trademarks

- This software is part of the PC-FXGA software development tools. Do not use this software for any purpose other than PC-FX or PC-FXGA software development.

- Hudson Soft assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft does not directly answer questions about the operation, technical content, or other inquiries regarding this software. Please refrain from making inquiries.

- Before using this software, please read the "Software Terms of Use" carefully.

- The copyright of this software is held by Hudson Soft Co., Ltd.

---

## Trademark Notices

- MS-DOS is a registered trademark of Microsoft Corporation in the United States.
- Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

---

(C)1995,1996 HUDSON SOFT
