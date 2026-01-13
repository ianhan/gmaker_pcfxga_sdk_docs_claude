# AID2AIC - AID to AIC File Converter

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**AID2AIC.EXE (Ver.1.01)**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Name

AID2AIC - AID to AIC File Converter

## Syntax

```
AID2AIC [switches] AID_filename [AIC_filename]
```

## Function

Converts AID files to command packet format AIC files.

AIC files have the packet data size in the first 4 bytes, followed by the data.

### Supported Formats

The following formats can be converted:

- `AID_IMG_FORMAT_INDEX9`
- `AID_IMG_FORMAT_INDEX12`
- `AID_IMG_FORMAT_INDEX16`
- `AID_IMG_FORMAT_UNPACK12`
- `AID_BG_FORMAT_INDEX9`
- `AID_BG_FORMAT_INDEX12`
- `AID_BG_FORMAT_INDEX16`
- `AID_BG_FORMAT_UNPACK12`

Data in `AID_IMG_FORMAT_INDEX9` and `AID_BG_FORMAT_INDEX9` formats are first unpacked based on the I-C mode information in the header and then converted.

In the current version, `AID_IMG_FORMAT_INDEX12`/`AID_BG_FORMAT_INDEX12` and `AID_IMG_FORMAT_UNPACK12`/`AID_BG_FORMAT_UNPACK12` are treated the same way.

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

### Texture Bank Switches

| Switch | Description |
|--------|-------------|
| `-banksel` | Output code to select the bank for storing texture data |
| `-nobanksel` | Do not output code to select the bank for storing texture data |

### Termination Switches

| Switch | Description |
|--------|-------------|
| `-beef` | Output commands with termination word |
| `-nobeef` | Output commands without termination word |

### I-C Mode Switches (for INDEX9 formats)

| Switch | Description |
|--------|-------------|
| `-forcei6c3` | Ignore image data color information and interpret IC Mode as I=6, C=3 |
| `-forcei5c4` | Ignore image data color information and interpret IC Mode as I=5, C=4 |
| `-forcei4c5` | Ignore image data color information and interpret IC Mode as I=4, C=5 |
| `-forcei3c6` | Ignore image data color information and interpret IC Mode as I=3, C=6 |

### Frame Buffer Switches

| Switch | Description |
|--------|-------------|
| `-putdisp` | Output code to write image data to frame buffer instead of texture buffer |
| `-z num` | Specify the Z value to use with the `-putdisp` switch |

---

## Copyright and Trademarks

- AID2AIC.EXE and AID2AIC.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
