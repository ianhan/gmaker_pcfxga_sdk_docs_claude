# TGFX.SYS Driver Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**TGFX.SYS (Ver.1.00) Documentation**

NEC Home Electronics Co., Ltd.
May 30, 1996

---

## Name

PC-FXGA SCSI Interface Driver

---

## Syntax

```
DEVICE=TGFX.SYS [switches]
```

Add the above command to your CONFIG.SYS file. It will be automatically configured during installation.

---

## Description

This is a driver that provides a SCSI interface with the PC-FXGA.

Data input/output uses the MS-DOS function IOCTL command.

It provides memory input/output functionality via the SCSI interface.

---

## Switches

### /ID=x
Specifies the SCSI ID. Default is 2.

**Example:**
```
DEVICE=TGFX.SYS /ID=2        # ID number 2
```

### /PORT=xxx
Sets the PC-FXGA I/O port address.

**Example:**
```
DEVICE=TGFX.SYS /PORT=2a0
```

### /PAUSE
This option pauses the system when TGFX.SYS is loaded at boot time, allowing you to read the on-screen messages.

Press any key to resume processing after reading the messages.

---

## Redistribution Conditions

TGFX.SYS and TGFX.TXT (hereinafter referred to as "this software") may be redistributed only if ALL of the following conditions are met:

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

(C)1996 HUDSON SOFT
