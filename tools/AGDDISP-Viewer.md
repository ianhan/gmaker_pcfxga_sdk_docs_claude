# AGDDISP - AGD File Display Application

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**AGDDISP.EXE (Ver.1.0)**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Name

AGDDISP - AGD File Display Application

## Software Components

| File | Description |
|------|-------------|
| `AGDDISP.EXE` | Main program |
| `DISP.BIN` | PC-FXGA side execution module |

**Note:** Both files must be in the same directory for execution.

## Syntax

```
AGDDISP AGD_filename [ATT_filename] [ACD_filename]
```

## Function

Reads an AGD file (input_file.agd), ATT file (att_file.att), and ACD file (acd_file.acd), then displays them on the actual hardware.

- When ATT filename is omitted, it searches for and loads `input_file.att`
- ACD file is not loaded if not specified
- Extensions (`.agd`/`.att`/`.acd`) can be omitted
- When extensions are omitted, files are interpreted in the order: AGD file, ATT file, ACD file
- ATT and ACD files can be reordered or omitted individually by explicitly specifying their extensions

## ATT File Handling

- When no ATT file is specified, `infile.att` is loaded (assumed to be in the same directory as `infile`)
- To load a different ATT file, explicit specification is required
- AID files described in the ATT file are then loaded
- If a file doesn't exist, loading is skipped
- Texture data is loaded into the texture bank specified in the AID file
- To change the texture data destination, the AID file must be modified
- When the Texture_tag number in the AGD file matches an entry in the ATT file, the texture from the corresponding bank is used for display
- UV coordinates are recalculated based on position and size described in the ATT file

## IC Mode Priority

IC modes specified in each file are set in the following priority order: ACD file, AID file, AGD file. Different IC modes between files won't cause errors, but may result in unexpected display behavior.

## Color Map

- When an ACD file is specified, its contents are set as the color map
- When no ACD file is specified, a default color map corresponding to the IC mode is set

## Controls

After startup, the following operations can be performed from the controller:

### System Controls

| Input | Action |
|-------|--------|
| RUN + SELECT + I | Return to file input |
| RUN + SELECT | Reset graphics parameters |

### Camera Controls

| Input | Action |
|-------|--------|
| Left/Right | Camera Y-axis rotation |
| Up/Down | Zoom in/out |
| VI | Parameter freeze (stops movement) |

### Object Rotation Mode (RUN + I)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis rotation |
| II + Left/Right | Y-axis rotation |
| III + Left/Right | Z-axis rotation |
| Up/Down | Zoom in/out |

### Object Movement Mode (RUN + II)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis movement |
| II + Left/Right | Y-axis movement |
| III + Left/Right | Z-axis movement |
| Up/Down | Zoom in/out |

### Light 1 Mode (RUN + III)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis rotation |
| II + Left/Right | Y-axis rotation |
| III + Left/Right | Z-axis rotation |
| Up/Down | Light intensity change |

### Light 2 Mode (RUN + IV)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis rotation |
| II + Left/Right | Y-axis rotation |
| III + Left/Right | Z-axis rotation |
| Up/Down | Light intensity change |

### Normal Rotation Mode (RUN + V)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis rotation |
| II + Left/Right | Y-axis rotation |
| III + Left/Right | Z-axis rotation |

### Camera Rotation Mode (RUN + VI)

| Input | Action |
|-------|--------|
| I + Left/Right | X-axis rotation |
| II + Left/Right | Y-axis rotation |
| III + Left/Right | Z-axis rotation |
| Up/Down | Zoom in/out |

### Display Option Toggles

| Input | Action |
|-------|--------|
| SELECT + I | Texture on/off |
| SELECT + II | Specular on/off |
| SELECT + III | Backface cull on/off, Negative normal flip on/off |
| SELECT + IV | Toggle V/F normal (no change if data is missing) |
| SELECT + V | Toggle V/F color (no change if data is missing) |
| SELECT + VI | Status display |

---

## Copyright and Trademarks

- AGDDISP.EXE, DISP.BIN, and AGDDISP.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
