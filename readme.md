# PC-FXGA GMAKER SDK Documentation - English Translation

![NEC PC-FXGA](https://retrostuff.org/wp-content/uploads/2023/12/pcfxga_title.jpg)

*Image credit: [retrostuff.org](https://retrostuff.org/2023/12/31/nec-pc-fxga-pc-fxga-dos-v-and-its-breakout-box/)*

**GMAKER Starter Kit (Ver.1.1)** - NEC Home Electronics, Ltd., May 30, 1996

This documentation has been translated from the original Japanese Shift-JIS encoded files to English Markdown.

---

## System Overview

The PC-FXGA is a development board that plugs into a DOS/V PC's ISA bus, providing the complete PC-FX console hardware for game development.

### Block Diagram

<pre>
+-----------------------------------------------------------------------+
|                            DOS/V ISA Bus                              |
+----------------------------------+------------------------------------+
                                   |
                     +-------------+-------------+
                     | <a href="hardware/FXGA-Architecture.md">G/A (uPD65641) Gate Array</a> |
                     +-------------+-------------+
                                   |
     +-----------------------------+-----------------------------+
     |                             |                             |
+----+----+                  +-----+-----+                 +-----+-----+
|   MPU   |                  |    ROM    |                 |   MRAM    |
|  <a href="hardware/v810.pdf">V810</A>   |                  |   1 MB    |                 |   2 MB    |
+---------+                  +-----------+                 +-----------+
     |
     +------------------+------------------+------------------+
     |                  |                  |                  |
+----+----+       +-----+-----+      +-----+-----+      +-----+-----+
| <a href="hardware/HuC6272-KING.md">HuC6272</a> |       |  <a href="hardware/HuC6270-VDC.md">HuC6270</a>  |      |  <a href="hardware/HuC6261-VideoEncoder.md">HuC6261</a>  |      |  <a href="hardware/HuC6230-Sound.md">HuC6230</a>  |
|  KING   |       |  VDC #0,1 |      |    VCE    |      |   Sound   |
+----+----+       +-----+-----+      +-----+-----+      +-----+-----+
     |                  |                  |                  |
+----+----+       +-----+-----+            |              Audio OUT
|  KRAM   |       |   VRAM    |            |
|  1 MB   |       |   #0,#1   |            |
+---------+       +-----------+            |
                                     +-----+-----+
+----+----+                          |  <a href="hardware/HuC6273-3DGPU.md">HuC6273</a>  |
| <a href="hardware/HuC6271-VCE.md">HuC6271</a> |                          |   3D GPU  |
|  RRAM   |                          +-----+-----+
+---------+                                |
     |                               +-----+-----+
Video OUT &lt;--------------------------| Display   |
                                     | Buffer    |
                                     +-----------+
                                           |
                                     +-----+-----+
                                     | Texture   |
                                     | Buffer 1MB|
                                     +-----------+
</pre>

**Reference:** [Board Specs](hardware/FXGA-Board.md) | [ROM Font](hardware/ROM-Font.md) | [Terminology](hardware/Terminology.md) | [Dev Manual+](hardware/Development-Manual-Plus.md)


## Sample Code

- [Sample Programs](samples.md) - Complete sample documentation including:
  - **BULLY OFF** - Full game sample with source code, flow diagrams, and memory maps
  - **AGL Samples** - 3D graphics library demos (cube rotation, camera control, lighting)
  - **ASL Samples** - Sprite library demos (rotation, zoom, wave effects)
  - **FARL Samples** - Low-level HuC6273 graphics demos
  - **ADPCM Samples** - Audio playback with PCM data collection
  - **PLUS Kit Samples** - CD emulator, PSG driver, mouse input, MIX video player

## Libraries

### Graphics Libraries
- [LIBAGL](libraries/LIBAGL-3DGraphics.md) - High-level 3D graphics (AGL)
- [LIBASL](libraries/LIBASL-Sprites.md) - Sprite library (ASL)
- [LIBFARL](libraries/LIBFARL-LowLevel.md) - Low-level HuC6273 access (FARL)
- [VLIB](libraries/VLIB-Video.md) - Video/display library
- [LIBM HuC6272](libraries/LIBM-HuC6272.md) - HuC6272 KING screen/drawing library

### System Libraries
- [STARTUP](libraries/STARTUP-Init.md) - Startup and initialization
- [PIOLIB](libraries/PIOLIB-ParallelIO.md) - Parallel I/O library
- [FILELIB](libraries/FILELIB-FileSystem.md) - File system library
- [SCDEV](libraries/SCDEV-SCSI.md) - SCSI/CD-ROM library
- [MOUSELIB](libraries/MOUSELIB-Mouse.md) - Mouse input library
- [INTLIB](libraries/INTLIB-Interrupts.md) - Interrupt control library
- [ADPCM](libraries/ADPCM-Control.md) - ADPCM audio control library
- [COMMON](libraries/COMMON-Functions.md) - Common utility functions

## Development Tools

### Compiler/Assembler/Linker
- [FXCC C Compiler](tools/FXCC-Compiler.md) - V810 C compiler
- [FXAS Assembler](tools/FXAS-Assembler.md) - V810 assembler
- [FXLK Linker](tools/FXLK-Linker.md) - Object file linker
- [FXLIB Librarian](tools/FXLIB-Librarian.md) - Library archive manager
- [FXDB Debugger](tools/FXDB-Debugger.md) - Source-level debugger

### Data Converters
- [AGD2AGC](tools/AGD2AGC-Converter.md) - Geometry data to command packets
- [AID2AIC](tools/AID2AIC-Converter.md) - Image data to command packets
- [AGDL2S](tools/AGDL2S-Converter.md) - Triangle list to strip converter
- [B2K](tools/B2K-BMPConverter.md) - BMP to HuC6272 image converter

### Utilities
- [AGDDISP](tools/AGDDISP-Viewer.md) - 3D model viewer
- [MIXPLAY](tools/MIXPLAY-Player.md) - MIX video file player
- [NXCD2](tools/NXCD2-CDEmulator.md) - CD-ROM emulator

## File Format Specifications

- [AGD File Format](file-formats/AGD-GeometryData.md) - 3D geometry data
- [AID File Format](file-formats/AID-ImageData.md) - Image/texture data
- [ACD File Format](file-formats/ACD-ColorMap.md) - Color map data
- [ATT File Format](file-formats/ATT-TextureTag.md) - Texture tag files

