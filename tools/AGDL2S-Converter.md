# AGDL2S - AGD File Triangle List to Triangle Strip Converter

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**AGDL2S.EXE (Ver.1.41)**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Name

AGDL2S - AGD File Triangle List to Triangle Strip Converter

## Syntax

```
AGDL2S [switches] input_filename [output_filename]
```

## Function

Converts triangle list data in the input file (input_file.agd) into multiple triangle strip data segments and outputs them to the output file (output_file.agd).

If the output file is omitted, a file with the same name as the input file is created in the current directory, along with a backup file of the input file. If the input file is in the current directory, it will be overwritten.

Data that cannot be converted to triangle strips remains as triangle list data. Triangle strip conversion is performed only within each Geometry Data Block and does not search across Geometry Data Block boundaries.

## Switches

| Switch | Description |
|--------|-------------|
| `-b` | When output filename is omitted, overwrite the input file without saving a backup. By default, the input file is saved with its extension changed to `.bak` |
| `-l [num]` | Specify the maximum number of polygons per strip. Normally, specify the maximum number of polygons that the command can transfer at once. However, if no strip sequence longer than this maximum is found, this value is ignored. Default is 34 (maximum polygon count transferable with vertex normal/vertex color commands) |
| `-m [num]` | Specify the minimum number of polygons per strip. Normally not specified; use when concerned about the number of Geometry Data divisions (e.g., during debugging). Strip sequences with fewer polygons than this minimum will not be generated. Default is 2 |
| `-v` | When vertex normal is specified, treat points with the same coordinates as identical even if normals differ. By default, points with different normals are treated as separate points even if coordinates match |
| `-t` | When texture UV is specified, treat points with the same coordinates as identical even if UV differs. By default, points with different UV are treated as separate points even if coordinates match |

---

## Copyright and Trademarks

- AGDL2S.EXE and AGDL2S.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
