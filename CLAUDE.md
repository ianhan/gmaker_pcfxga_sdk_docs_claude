# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This directory contains **English-translated documentation** for the NEC PC-FXGA GMAKER Starter Kit. The original Japanese Shift-JIS documentation from `GMAKER/DOC/` has been translated to Markdown format.

For the main SDK reference (build commands, libraries, architecture), see the parent directory's `../CLAUDE.md`.

## Documentation Structure

```
docs/
├── readme.md              # Main index with system block diagram
├── samples.md             # Complete sample program documentation
├── hardware/              # Hardware chip documentation
│   ├── HuC6261-*.md       # Video color encoder
│   ├── HuC6270-*.md       # Video display processor
│   ├── HuC6271-*.md       # Motion decoder
│   ├── HuC6272-KING.md    # KING display processor
│   ├── HuC6273-3DGPU.md   # 3D graphics processor
│   ├── HuC6230-Sound.md   # Sound controller
│   └── v810.pdf           # V810 CPU datasheet
├── tools/                 # Development tool documentation
├── libraries/             # Library API documentation
├── file-formats/          # AGD, AID, ACD, ATT format specs
└── drivers/               # System driver documentation
```

## Key Documentation Files

| When you need to... | Read this |
|---------------------|-----------|
| Understand sample game architecture | `samples.md` (BULLY OFF section) |
| Work with 3D polygons | `libraries/LIBAGL-3DGraphics.md`, `hardware/HuC6273-3DGPU.md` |
| Work with sprites | `libraries/LIBASL-Sprites.md` |
| Understand video output | `hardware/HuC6261-VideoEncoder.md`, `hardware/HuC6272-KING.md` |
| Convert 3D models | `tools/AGD2AGC-Converter.md`, `file-formats/AGD-GeometryData.md` |
| Convert textures/images | `tools/AID2AIC-Converter.md`, `file-formats/AID-ImageData.md` |
| Debug programs | `tools/FXDB-Debugger.md` |
| Work with CD-ROM | `tools/NXCD2-CDEmulator.md`, `libraries/SCDEV-SCSI.md` |

## Chip Name Quick Reference

The documentation uses these codenames for the PC-FXGA chips:

| Codename | Chip | Function |
|----------|------|----------|
| NT | HuC6261 | Video color encoder |
| VDC | HuC6270 | Background/sprite processor |
| RAINBOW | HuC6271 | Motion decoder |
| KING | HuC6272 | Display processor, K-RAM control |
| (none) | HuC6273 | 3D GPU, polygon rendering |
| SOUNDBOX | HuC6230 | PSG + ADPCM sound |

## Library Hierarchy

```
Application Code
       │
   ┌───┴───┐
   │  AGL  │ ← High-level 3D (cameras, lighting, transforms)
   └───┬───┘
       │
   ┌───┴───┐
   │ FARL  │ ← Low-level HuC6273 access
   └───┬───┘
       │
   ┌───┴───┐
   │ VLIB  │ ← Device control, IRQ, memory, input
   └───────┘
```

For sprites: AGL → ASL → FARL → VLIB
