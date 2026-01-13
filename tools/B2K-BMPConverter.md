# B2K - BMP to HuC6272 Image File Converter

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**B2K.EXE (Ver.1.02)**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Name

B2K.EXE - BMP to HuC6272 Image File Converter

## Syntax

```
b2k [switches] BMP_filename [output_filename]
```

## Function

This tool converts MS-Windows standard image format BMP files to HuC6272 internal dot KRAM images.

It can convert uncompressed 2/16/256/16.78 million color BMP files to HuC6272-BG 65,000 color / 16.78 million color mode images.

## Switches

| Switch | Description |
|--------|-------------|
| `-64k` | Convert to internal dot 64K color mode (default) |
| `-16m` | Convert to internal dot 16M color mode |
| `-b` | Output KRAM image data file (default) |
| `-a` | Output KRAM image as ASCII file |
| `-x[n]` | Specify the width in dots after conversion. Dots beyond this position are ignored |
| `-y[n]` | Specify the height in dots after conversion. Dots beyond this position are ignored |

## Examples

### Example 1
```
b2k -a -16m bomb.bmp bomb.h
```
A 256 x 256 dot, 16.78 million color mode image file `bomb.h` is generated.

### Example 2
```
b2k baa.bmp
```
A 256 x 256 dot, 65,536 color mode image file `baa.bin` is generated.

### Example 3
```
b2k -x256 -y240 -16m myomyo.bmp
```
A 256 x 240 dot, 16.78 million color mode image file `myomyo.bin` is generated.

## Extension Handling When Omitted

| Switch | Extension |
|--------|-----------|
| `-b` (binary) | `.BIN` |
| `-a` (ASCII) | `.ASC` |

## ASCII File Output Format

```
0x5754,0x5f93,0x3f2f,0x6c89,0x6243,0x618c,0x5e51,0x5d91,0x6e59,0x5e91,0x5b5a,0x5f8e,0x647b,0x5993,0x5251,0x5d91,
    :
0x4142,0x7589,0x494d,0x788a,0x3d40,0x788a,0x3d44,0x768e,0x3e37,0x7b87,0x4044,0x7889,0x433e,0x7989,0x4640,0x7a88,
```

---

## Copyright and Trademarks

- B2K.EXE and B2K.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Windows is a trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
