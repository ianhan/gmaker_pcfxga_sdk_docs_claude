# AGD2AGC - AGD to AGC File Converter

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**AGD2AGC.EXE (Ver.1.01)**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Name

AGD2AGC - AGD to AGC File Converter

## Syntax

```
AGD2AGC [switches] AGD_filename [AGC_filename [ATT_filename]]
```

## Function

Converts AGD files to command packet format AGC files.

AGC files have the packet data size in the first 4 bytes, followed by the data.

## Switches

### Output Format Switches

| Switch | Description |
|--------|-------------|
| `-x` or `-binary` | Output as binary file |
| `-a` or `-ascii` | Output as text file. Format is hexadecimal with `0x` prefix |
| `-b` or `-byte` | Output in byte units when outputting text file |
| `-h` or `-half` | Output in half-word units when outputting text file |
| `-w` or `-word` | Output in word units when outputting text file |
| `-C` | Output in C language array data format |
| `-S` | Output in assembler data definition format |

### Texture and Polygon Switches

| Switch | Description |
|--------|-------------|
| `-banksel` | Output texture bank selection code before polygon drawing commands with texture mapping |
| `-nobanksel` | Do not output texture bank selection code before polygon drawing commands using texture mapping |
| `-defcolor` | Output default color setting code before polygon drawing commands using default color |
| `-nodefcolor` | Do not output default color setting code before polygon drawing commands using default color |

### Termination Switches

| Switch | Description |
|--------|-------------|
| `-beef` | Output commands with termination word |
| `-nobeef` | Output commands without termination word |

### Other Switches

| Switch | Description |
|--------|-------------|
| `-noatt` | When ATT file is missing or geometry data ID has no matching entry in ATT file, assume UV coordinates are 0-255 and output accordingly |

---

## Copyright and Trademarks

- AGD2AGC.EXE and AGD2AGC.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
