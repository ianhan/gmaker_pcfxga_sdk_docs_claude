# Device Manual About (Revised Edition)

**PC-FXGA Authoring Software**
**GMAKER Starter Kit Plus (Ver.1.1)**
**About Device Manual (Revised Edition)**

NEC Home Electronics, Ltd.
July 30, 1996

Copyright (C) 1996 NEC Home Electronics, Ltd.

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
- [Chapter 2: About Device Manual Files](#chapter-2-about-device-manual-files)
  - [2.1 Write Files in \DOC\DEVICE Directory](#21-write-files-in-docdevice-directory)
  - [2.2 About V810 Device Manual](#22-about-v810-device-manual)
- [Chapter 3: PC-FXGA Block Diagram](#chapter-3-pc-fxga-block-diagram)

---

## Chapter 1: Introduction

This file (DEVMANU2.WRI) contains information to help you better understand the device manuals. This file adds information from the GMAKER Starter Kit Plus to the device manual (DEVMANU.WRI) included with the GMAKER Starter Kit.

**Chapter 2: About Device Manual Files** describes the contents of the write files in the \DOC\DEVICE directory and information about the V810 device manual.

**Chapter 3: PC-FXGA Block Diagram** provides a simplified PC-FXGA block diagram to help understand the overall device configuration of the PC-FXGA.

---

## Chapter 2: About Device Manual Files

### 2.1 Write Files in \DOC\DEVICE Directory

The original documentation was split across multiple .WRI files. These have been consolidated into the markdown files below.

| Original File | Markdown | Description |
|---------------|----------|-------------|
| DEVMANU.WRI, DEVMANU2.WRI | This file | About Device Manual |
| FXGABOAD.WRI | [FXGA-Board.md](FXGA-Board.md) | PC-FXGA Overall Device Explanation |
| FXGA_GA.WRI | [FXGA-Architecture.md](FXGA-Architecture.md) | Gate Array Explanation |
| C6230.WRI | [HuC6230-Sound.md](HuC6230-Sound.md) | HuC6230 Sound Controller |
| C6261.WRI | [HuC6261-VideoEncoder.md](HuC6261-VideoEncoder.md) | HuC6261 Video Color Encoder |
| C6270.WRI | [HuC6270-VDC.md](HuC6270-VDC.md) | HuC6270 Video Display Controller |
| C6271.WRI | [HuC6271-VCE.md](HuC6271-VCE.md) | HuC6271 Rainbow/Motion Decoder |
| C6272_1-3.WRI | [HuC6272-KING.md](HuC6272-KING.md) | HuC6272 KING Controller |
| C6273_1-5.WRI, C6273_A.WRI | [HuC6273-3DGPU.md](HuC6273-3DGPU.md) | HuC6273 3D Graphics Processor |
| C6273_S1-2.WRI | [HuC6273-3DGPU.md](HuC6273-3DGPU.md) | HuC6273 Sprite Supplementary |
| ROMFONT.WRI | [ROM-Font.md](ROM-Font.md) | Built-in ROM Font |
| YOUGO.WRI | [Terminology.md](Terminology.md) | Device Manual Glossary |

### 2.2 About V810 Device Manual

The V810 device manual is not included in this electronic manual.
Please refer to the "V810 Family User's Manual" included in the package.

---

## Chapter 3: PC-FXGA Block Diagram

To help understand the overall device configuration of the PC-FXGA, a simplified PC-FXGA block diagram is shown below.

```
+------------------+     +------------------+
|                  |     |                  |
|       PAD        |     |        GA        |
|                  |     |   (Gate Array)   |
+------------------+     +------------------+
        |                        |
        v                        v
+------------------+     +------------------+
|                  |     |                  |
|       MPU        |     |      MRAM        |
|      V810        |     |                  |
+------------------+     +------------------+
        |                        |
        v                        v
+------------------+     +------------------+
|                  |     |                  |
|       ROM        |     |     HuC6272      |
|                  |     |                  |
+------------------+     +------------------+
                                 |
        +------------------------+
        |                        |
        v                        v
+------------------+     +------------------+
|                  |     |                  |
|      KRAM        |     |       PIO        |
|                  |     |                  |
+------------------+     +------------------+
        |                        |
        v                        v
+------------------+     +------------------+
|                  |     |                  |
|      SCSI        |     |     PC/AT        |
|                  |     |    ISA Bus       |
+------------------+     +------------------+

+------------------+
|                  |
|     HuC6273      |
|                  |
+------------------+
        |
        v
+------------------+
|                  |
|    VD Bus        |
|                  |
+------------------+
        |
        v
+------------------+
|                  |
|    Selector      |
|                  |
+------------------+
        |
        +------------------------+------------------------+
        |                        |                        |
        v                        v                        v
+------------------+     +------------------+     +------------------+
|                  |     |                  |     |                  |
|  Z Buffer        |     | Display Buffer   |     | Display Buffer   |
|                  |     |      #0          |     |      #1          |
+------------------+     +------------------+     +------------------+
                                 |                        |
                                 v                        v
                         +------------------+     +------------------+
                         |                  |     |                  |
                         |  Texture Buffer  |     |     HuC6261      |
                         |                  |     |                  |
                         +------------------+     +------------------+
                                                          |
+------------------+                                      |
|                  |                                      |
|     HuC6271      |<-------------------------------------+
|                  |
+------------------+
        |
        v
+------------------+
|                  |
|      RRAM        |
|                  |
+------------------+
        |
        v
+------------------+
|                  |
|   Video OUT      |
|                  |
+------------------+

+------------------+
|                  |
|   HuC6270        |
|   #0, #1         |
+------------------+
        |
        v
+------------------+
|                  |
|  VRAM #0, #1     |
|                  |
+------------------+

+------------------+
|                  |
|     HuC6230      |
|                  |
+------------------+
        |
        v
+------------------+
|                  |
|   Audio OUT      |
|                  |
+------------------+
```

### PC-FXGA Device Overview

| Device | Description |
|--------|-------------|
| **V810** | 32-bit RISC CPU (MPU) |
| **GA (Gate Array)** | System control and bus arbitration |
| **PAD** | Game controller interface |
| **ROM** | Program storage |
| **MRAM** | Main RAM (work memory) |
| **KRAM** | King RAM (graphics work memory) |
| **HuC6230** | Audio processor (ADPCM sound) |
| **HuC6261** | Video Color Encoder (palette, color mixing) |
| **HuC6270 #0, #1** | Video Display Controller (background, sprites) |
| **HuC6271** | Motion Decoder (DCT/run-length video decompression) |
| **HuC6272** | Transfer Controller (DMA, data management) |
| **HuC6273** | 3D graphics processor |
| **VRAM** | Video RAM for HuC6270 |
| **RRAM** | R-RAM for HuC6271 decoded data buffer |
| **Display Buffer** | Frame buffers for display |
| **Z Buffer** | Depth buffer for 3D rendering |
| **Texture Buffer** | Texture storage for 3D graphics |
| **Selector** | Video signal routing |
| **PIO** | Parallel I/O interface |
| **SCSI** | CD-ROM drive interface |
| **ISA Bus** | PC/AT expansion bus interface |
| **VD Bus** | Video Data bus |

### Data/Address Bus

The components are connected via system data and address buses controlled by the Gate Array (GA) for bus arbitration and timing control.

---

*Document extracted from original NEC PC-FXGA GMAKER documentation*
