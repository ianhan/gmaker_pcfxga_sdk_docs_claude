# HuC6261 Video Color Encoder

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver.1.1)
### Device: HuC6261 Technical Reference

**NEC Home Electronics, Ltd.**
**May 30, 1996**

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 HuC6261 Overview](#11-huc6261-overview)
  - [1.2 HuC6261 Features](#12-huc6261-features)
- [Chapter 2: Operating Functions](#chapter-2-operating-functions)
  - [2.1 Internal Registers](#21-internal-registers)
  - [2.2 Color Palette RAM](#22-color-palette-ram)
  - [2.3 Priority Function](#23-priority-function)
  - [2.4 Chroma Key Function (Transparency Processing)](#24-chroma-key-function-transparency-processing)
  - [2.5 Transparency Blending Function](#25-transparency-blending-function)
  - [2.6 Interlace/Non-Interlace Mode](#26-interlacenon-interlace-mode)
  - [2.7 320-Dot Mode (7MHz Dot Clock Mode)](#27-320-dot-mode-7mhz-dot-clock-mode)
  - [2.8 YUV Output](#28-yuv-output)
  - [2.9 HuC6270 Registers](#29-huc6270-registers)
  - [2.10 Display Position](#210-display-position)
  - [2.11 Post-Reset State](#211-post-reset-state)
  - [2.12 HuC6273 Image Display](#212-huc6273-image-display)

---

## Chapter 1: Introduction

### 1.1 HuC6261 Overview

The HuC6261 is a CMOS Video Color Encoder that integrates the following circuits on a single chip:
- Sync signal generation circuit
- Color palette RAM
- Priority processing circuit
- Transparency blending circuit
- Video signal D/A converter

The HuC6261 has the capability to:
- Convert image (palette) data output from HuC6270 (x2), HuC6273, HuC6272, and HuC6271 using the color palette RAM
- Overlay image (Y, U, V) data output from HuC6272 and HuC6271 according to priority order
- Output the result as a video signal

### 1.2 HuC6261 Features

- **Monolithic CMOS Video Color Encoder**
- **Advanced image overlay processing** (priority, chroma key, transparency blending)
- **Image input data types:**
  - Y, U, V data
  - Palette data
- **Maximum expressible colors:**
  - 16M colors (with Y, U, V data input)
  - 64K colors (using color palette with 512 addresses)
- **Color palette contents can be continuously read/written from CPU data bus**
- **Built-in sync signal generation circuit**
- **External sync function available**
- **Video signal can be generated with minimal external circuitry**

---

## Chapter 2: Operating Functions

### 2.1 Internal Registers

#### 2.1.1 Accessing Internal Registers

The HuC6261 has various internal registers. By accessing these from the CPU, you can configure operating modes, read/write color palettes, and implement various functions.

##### (1) Directly Accessible Registers from CPU

The following registers can be accessed directly from the CPU when both the chip enable pin and A1 pin are at "L" level:
- **Address Register (Write)**
- **Status Register (Read)**

##### (2) Registers Accessible via Address Register

All other registers are accessed by first setting the register number in the Address Register, then setting the chip enable pin to "L" and the A1 pin to "H" level.

Note: The Address Register contents do not change unless rewritten.

| A1 Pin | Access | Write | Read |
|--------|--------|-------|------|
| 0 | Address Register write | Status Register read | - |
| 1 | Write to register specified by Address Register | Read from register specified by Address Register | - |

**Notes:**
- Each register should basically be accessed using 16-bit (half-word) input/output instructions.
- When accessing with 32-bit (word) I/O instructions, two accesses occur to the same register (lower 16 bits, then upper 16 bits). This can be used to access 2 addresses of color palette RAM data with a single instruction.
- Accessing with other instructions may cause abnormal operation.
- The A1 pin is connected to CPU's A2 in the PC-FXGA system.

#### 2.1.2 Internal Register List

##### Directly Accessible Registers

| R/W | Reg No. | Register Name | D15 | D14 | D13 | D12 | D11 | D10 | D09 | D08 | D07 | D06 | D05 | D04 | D03 | D02 | D01 | D00 |
|-----|---------|--------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| W | - | Address Register | - | - | - | - | - | - | - | - | - | - | - | AR | AR | AR | AR | AR |
| R | - | Status Register | DISP | O/E | RASTER COUNT (9 bits) | AR (5 bits) |

##### Address Register Accessible Registers

| R/W | Reg | Register Name | Description |
|-----|-----|---------------|-------------|
| RW | R00 | Control Register | Display mode settings |
| RW | R01 | Color Palette Address Register (CPA) | Palette RAM address |
| W | R02 | Color Palette Data Write Register | Write palette data |
| R | R03 | Color Palette Data Read Register | Read palette data |
| RW | R04 | Color Palette Address Offset 1 | HuC6270 SP/BG offset |
| RW | R05 | Color Palette Address Offset 2 | HuC6272 BMG0/BMG1 offset |
| RW | R06 | Color Palette Address Offset 3 | HuC6272 BMG2/BMG3 offset |
| RW | R07 | Color Palette Address Offset 4 | HuC6271 offset |
| RW | R08 | Priority Register 1 | HuC6270 BG/SP, HuC6271 priority |
| RW | R09 | Priority Register 2 | HuC6272 BMG0-3 priority |
| RW | R0A | Chroma Key Y Register | Y max/min for HuC6271 |
| RW | R0B | Chroma Key U Register | U max/min for HuC6271 |
| RW | R0C | Chroma Key V Register | V max/min for HuC6271 |
| RW | R0D | Fixed Color Register | Front/Back transparency color |
| RW | R0E | Cellophane Surface Setting Register (BLE) | Blending ON/OFF per surface |
| RW | R0F | SP Cellophane Individual Setting Register (SPBL) | Per-sprite blending |
| RW | R10 | Cellophane Coefficient Register 1A | Y/U/V coefficients set 1A |
| RW | R11 | Cellophane Coefficient Register 1B | Y/U/V coefficients set 1B |
| RW | R12 | Cellophane Coefficient Register 2A | Y/U/V coefficients set 2A |
| RW | R13 | Cellophane Coefficient Register 2B | Y/U/V coefficients set 2B |
| RW | R14 | Cellophane Coefficient Register 3A | Y/U/V coefficients set 3A |
| RW | R15 | Cellophane Coefficient Register 3B | Y/U/V coefficients set 3B |

**Note:** At reset, all registers except Status Register and SP Cellophane Individual Setting Register (R0F) are cleared. SP Cellophane Individual Setting Register is set to FFH.

#### 2.1.3 Internal Register Functions

##### (1) Address Register (AR) - Write Only

| Bits | Function |
|------|----------|
| 0-4 | AR - Internal register number (00H-15H) |
| 5-15 | Reserved (do not use) |

The Address Register specifies which internal register (R00-R15) to access. Before reading/writing internal registers R00-R15, you must first write the register number to AR.

**Note:** Do not write 16H-1FH to AR as it may cause abnormal operation.

##### (2) Status Register (SR) - Read Only

| Bits | Function |
|------|----------|
| 0-4 | AR - Current Address Register value |
| 5-13 | RASTER COUNT - Currently displayed raster number (22-261 during display) |
| 14 | O/E - Odd/Even field (0=Even, 1=Odd) in interlace mode |
| 15 | DISP - Display period indicator (0=Blanking, 1=Display period) |

**Notes:**
- RASTER COUNT is continuously updated; read twice or more to confirm the value.
- During external sync, if the external sync signal is disturbed, RASTER COUNT becomes 1FFH.

##### (3) Control Register (CR: R00)

Effective from next vertical period (bits 8-14 from next horizontal period).

| Bits | Function | Values |
|------|----------|--------|
| 0-1 | DCC - Interlace/Non-interlace mode | 00=Non-interlace (263 lines), 01=Non-interlace (262 lines), 10=Interlace (no 1/2 dot shift), 11=Interlace (with 1/2 dot shift) |
| 2 | EX - External sync | 0=Internal sync, 1=External sync (disabled in PC-FXGA) |
| 3 | DC7 - HuC6270 dot clock | 0=5MHz (256 dots), 1=7MHz (320 dots) |
| 6 | BG 256-color extension | 0=16-color mode, 1=256-color extension mode |
| 7 | SP 256-color extension | 0=16-color mode, 1=256-color extension mode |
| 8 | BG blanking | 0=Hide HuC6270 BG, 1=Display HuC6270 BG |
| 9 | SP blanking | 0=Hide HuC6270 SP, 1=Display HuC6270 SP |
| 10 | BMG0 blanking | 0=Hide HuC6272 BMG0, 1=Display BMG0 |
| 11 | BMG1 blanking | 0=Hide HuC6272 BMG1, 1=Display BMG1 |
| 12 | BMG2 blanking | 0=Hide HuC6272 BMG2, 1=Display BMG2 |
| 13 | BMG3 blanking | 0=Hide HuC6272 BMG3, 1=Display BMG3 |
| 14 | BG71 blanking | 0=Hide HuC6271, 1=Display HuC6271 |

**Note:** When all blanking bits (8-14) are 0 (same as reset state), black (Y=00H, U=80H, V=80H) is output.

##### (4) Color Palette Address Register (CPA: R01)

Effective immediately after writing.

| Bits | Function |
|------|----------|
| 0-8 | CPA - Color palette address (0-511) |

The CPA sets the color palette RAM address for CPU access. It auto-increments after each Color Palette Data Write/Read access.

##### (5) Color Palette Data Write Register (CPW: R02) - Write Only

| Bits | Function |
|------|----------|
| 0-3 | V data (4 bits) |
| 4-7 | U data (4 bits) |
| 8-15 | Y data (8 bits) |

Writes data to the color palette RAM at the address specified by CPA. CPA auto-increments after each write.

**Note:** Writing to color palette RAM during display will cause noise on screen.

##### (6) Color Palette Data Read Register (CPR: R03) - Read Only

Same format as CPW. Reads data from the color palette RAM address specified by CPA.

**Note:** Reading color palette RAM during display will cause noise on screen.

##### (7) Color Palette Address Offset Registers (R04-R07)

Effective from next horizontal display period.

| Register | Lower 8 bits | Upper 8 bits |
|----------|--------------|--------------|
| R04 (CPO1) | HuC6270 BG offset | HuC6270 SP offset |
| R05 (CPO2) | HuC6272 BMG0 offset | HuC6272 BMG1 offset |
| R06 (CPO3) | HuC6272 BMG2 offset | HuC6272 BMG3 offset |
| R07 (CPO4) | HuC6271 offset | Reserved |

**Formula:** Color Palette Address = Color Palette Data + (Offset Value x 2)

##### (8) Priority Registers (R08-R09)

Effective from next horizontal display period.

| Register | Bits | Function |
|----------|------|----------|
| R08 | 0-2 | HuC6270 BG priority (0-7) |
| R08 | 4-6 | HuC6270 SP priority (0-7) |
| R08 | 8-10 | HuC6271 priority (0-7) |
| R09 | 0-2 | HuC6272 BMG0 priority (0-7) |
| R09 | 4-6 | HuC6272 BMG1 priority (0-7) |
| R09 | 8-10 | HuC6272 BMG2 priority (0-7) |
| R09 | 12-14 | HuC6272 BMG3 priority (0-7) |

Higher values indicate higher priority. Do not set the same value for multiple surfaces.

##### (9) HuC6271 Chroma Key Registers (R0A-R0C)

Effective from next horizontal display period.

| Register | Lower 8 bits | Upper 8 bits |
|----------|--------------|--------------|
| R0A (CKY) | Y MIN | Y MAX |
| R0B (CKU) | U MIN | U MAX |
| R0C (CKV) | V MIN | V MAX |

These registers set the upper/lower limits for YUV values that will be treated as transparent (key color) for HuC6271 YUV data surfaces.

**Note:** To disable chroma key, set MAX < MIN for any of the three registers.

##### (10) Fixed Color Register (CCR: R0D)

Effective from next horizontal display period.

| Bits | Function |
|------|----------|
| 0-3 | V data |
| 4-7 | U data |
| 8-15 | Y data |

Sets the color used for front transparency or back transparency blending.

##### (11) Cellophane Surface Setting Register (BLE: R0E)

Effective from next horizontal display period.

| Bits | Surface | Values |
|------|---------|--------|
| 0-1 | HuC6270 BG | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 2-3 | HuC6270 SP | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 4-5 | HuC6272 BMG0 | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 6-7 | HuC6272 BMG1 | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 8-9 | HuC6272 BMG2 | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 10-11 | HuC6272 BMG3 | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 12-13 | HuC6271 | 00=OFF, 01=Coeff 1, 10=Coeff 2, 11=Coeff 3 |
| 14 | E/D | 0=Front/Back transparency OFF, 1=ON |
| 15 | F/B | 0=Back transparency, 1=Front transparency |

**Note:** When front transparency is selected, coefficient register 1A/B is always used.

##### (12) SP Cellophane Individual Setting Register (SPBL: R0F)

Effective from next horizontal display period.

Each bit (0-15) controls transparency blending for sprites using the corresponding color palette bank:
- 0 = Blending OFF for that bank
- 1 = Blending ON for that bank

This register is only effective when SP surface blending is ON in R0E.

##### (13) Cellophane Coefficient Registers (R10-R15)

Effective from next horizontal display period.

Each coefficient register pair (1A/1B, 2A/2B, 3A/3B) contains:

| Bits | Function |
|------|----------|
| 0-3 | V coefficient (0-8) |
| 4-7 | U coefficient (0-8) |
| 8-11 | Y coefficient (0-8) |

The blend calculation is:

```
Y  = my x YA        + ny x YB
U  = mu x (UA-80H)  + nu x (UB-80H) + 80H
V  = mv x (VA-80H)  + nv x (VB-80H) + 80H
```

Where:
- (YA, UA, VA) = overlaying surface data
- (YB, UB, VB) = underlying surface data
- my, mu, mv = coefficients from register A (n/8)
- ny, nu, nv = coefficients from register B (n/8)

Results are clipped to FFH if overflow occurs.

**Note:** Coefficient values 9-F are not supported.

---

### 2.2 Color Palette RAM

The color palette RAM converts color palette data into YUV data for actual display. It consists of 512 addresses with 16-bit data width.

#### 2.2.1 Color Palette RAM Structure

Each address (one color) contains:

| Bits | Data | Range |
|------|------|-------|
| 0-3 | V (color difference, red-green) | 0-15 (8 = neutral) |
| 4-7 | U (color difference, blue-yellow) | 0-15 (8 = neutral) |
| 8-15 | Y (luminance) | 00H-FFH |

This allows 65,536 colors (64K colors) to be expressed.

**Note:** After reset, address 0 is set to Y=00H, U=00H, V=00H (green-ish). Other addresses are undefined.

#### 2.2.2 Writing YUV Data to Color Palette RAM

**To write data continuously:**

1. Set AR to 01H (CPA register number)
2. Write starting address to CPA
3. Set AR to 02H (CPW register number)
4. Write data to CPW (CPA auto-increments)
5. Repeat step 4 as needed

**To read data continuously:**

1. Set AR to 01H (CPA register number)
2. Write starting address to CPA
3. Set AR to 03H (CPR register number)
4. Read data from CPR (CPA auto-increments)
5. Repeat step 4 as needed

#### 2.2.3 Color Palette Data Display

The color palette address is calculated as:

```
Color Palette Address (9 bits) = Color Palette Data (8 bits) + (Offset Value x 2)
```

If the address exceeds 511, the 10th bit is simply discarded (wraps to 0).

**Color Palette Data Format by Device:**

| Device | Mode | Data Format |
|--------|------|-------------|
| HuC6270 | BG 16-color | Bank (4 bits) + Palette (4 bits) |
| HuC6270 | BG 256-color | Lower Palette (4 bits) + Upper Palette (4 bits) |
| HuC6270 | SP 16-color | Bank (4 bits) + Palette (4 bits) |
| HuC6270 | SP 256-color | Lower Palette (4 bits) + Upper Palette (4 bits) |
| HuC6272 | 4-color | Bank (6 bits) + Palette (2 bits) |
| HuC6272 | 16-color | Bank (4 bits) + Palette (4 bits) |
| HuC6272 | 256-color | Palette (8 bits) |
| HuC6271 | 16-color | Palette (4 bits) |
| HuC6271 | 32-color | Palette (5 bits) |
| HuC6271 | 64-color | Palette (6 bits) |
| HuC6271 | 128-color | Palette (7 bits) |

**Note:** Do not read/write color palette RAM during display period as it will cause screen noise. Perform access during blanking period.

---

### 2.3 Priority Function

The priority function processes image dot information sent simultaneously from HuC6270, HuC6272, and HuC6271, determining which image dot to display based on the priority order specified in the Priority Registers.

#### 2.3.1 Screen Composition

- **HuC6270 (2 surfaces):** Sprite (SP), Background (BG)
- **HuC6272 (4 surfaces):** BMG0, BMG1, BMG2, BMG3
- **HuC6271 (1 surface):** YUV data / Color palette data image

#### 2.3.2 Upper and Lower HuC6270 Relationship

The HuC6261 can connect two HuC6270s. In 16-color mode, the upper HuC6270 is normally selected; when the upper HuC6270 outputs chroma key data, the lower HuC6270 is selected.

In 256-color extension mode with VDB7=1, data from both HuC6270s is combined:

```
MSB                                                LSB
SPB/-BGB  VDA3  VDA2  VDA1  VDA0  VDB3  VDB2  VDB1  VDB0
```

**Note:** When VDB7=0, the upper HuC6270 data takes priority (same as 16-color mode).

#### 2.3.3 Priority Setting

Set screen priorities using the Priority Registers (R08, R09). Each surface has a 3-bit priority value (0-7), where higher values indicate higher priority.

**Important:** Do not set the same value for multiple surfaces.

Changes take effect from the next horizontal display period. The HuC6261 Priority Registers alone cannot change HuC6270 SP/BG or HuC6272 BMG0-3 internal priorities; you must also configure each device.

#### 2.3.4 Priority Processing Flow

In 256-dot mode, processing occurs at 4x the dot clock frequency, performing priority, chroma key, and transparency blending.

In 320-dot mode, surface priority is determined at 21MHz intervals. Since only HuC6270 is at 320 dots (HuC6272/HuC6271 remain at 256 dots), HuC6271 YUV chroma key and transparency blending are disabled in this mode.

---

### 2.4 Chroma Key Function (Transparency Processing)

The chroma key function treats certain parts of a surface as transparent, allowing lower-priority surfaces to show through. Specific colors (key colors) are designated as transparent, and these differ based on whether the surface uses color palette data, HuC6271 YUV data, or HuC6272 YUV data.

**Note:** Chroma key cannot be turned OFF. If you don't want to use chroma key, avoid using key colors when creating images.

#### 2.4.1 Chroma Key Image

When a pixel on a higher-priority surface matches the key color, the corresponding pixel from a lower-priority surface is displayed instead.

#### 2.4.2 Key Color for Color Palette Data Surfaces

**Key Color = Color Palette Data 0** (Palette number 0 for HuC6270)

For HuC6272 and HuC6271 color palette data surfaces, color palette data 0 is transparent in all color modes. For HuC6270, palette number 0 is transparent across all palette banks.

Even in 256-color extension mode, if the upper HuC6270's palette number is 0, it is judged as chroma key regardless of the palette bank number, and the lower HuC6270 data is selected.

#### 2.4.3 Key Color for HuC6272 YUV Data Surfaces (16M/64K Color Mode)

**Key Color = Colors where Y data is 00H**

When Y data is 00H, that dot becomes transparent regardless of U/V values.

**Note:** To prevent unwanted transparency, add 01H to Y data that would otherwise be 00H.

#### 2.4.4 Key Color for HuC6271 YUV Data Surfaces

**Key Color = Colors within the range set by Chroma Key Registers**

A color is judged as key color when all of the following conditions are true:

```
(Y_max >= Y_display >= Y_min) AND
(U_max >= U_display >= U_min) AND
(V_max >= V_display >= V_min)
```

**Note:** In 320-dot mode, HuC6271 YUV surface chroma key is disabled.

#### 2.4.5 Chroma Key Processing for Lowest Priority Surface

When the lowest-priority surface has a chroma key area, the color at color palette address 0 is displayed. This applies even when all surfaces including YUV data surfaces are transparent.

#### 2.4.6 Summary Table

| Device | Surface | Color Palette/YUV | Key Color |
|--------|---------|-------------------|-----------|
| HuC6270 | Sprite | Color Palette | Palette number 0 (all banks) |
| HuC6270 | BG | Color Palette | Palette number 0 (all banks) |
| HuC6272 | 16M color | YUV | Y = 00H |
| HuC6272 | 64K color | YUV | Y = 00H |
| HuC6272 | 4/16/256 color | Color Palette | Color palette data 0 |
| HuC6271 | YUV | YUV | Range set by CKY/CKU/CKV registers |
| HuC6271 | 16-128 color | Color Palette | Palette number 0 |

---

### 2.5 Transparency Blending Function

The transparency function blends upper and lower images during priority-based compositing. For example, enabling transparency on HuC6272's BMG0 surface causes it to blend with lower-priority surfaces, making BMG0 appear semi-transparent.

By varying the blending ratio, you can achieve fade-in/out effects and smooth image transitions.

#### 2.5.1 Main Specifications

##### Blend Calculation

With overlaying surface data (YA, UA, VA) and underlying surface data (YB, UB, VB):

```
Y = my x YA        + ny x YB
U = mu x (UA-80H)  + nu x (UB-80H) + 80H
V = mv x (VA-80H)  + nv x (VB-80H) + 80H
```

For U and V, 80H is treated as 0 (signed arithmetic). If coefficient is 0, result is 80H. Results are clipped to FFH (overflow) or 00H (underflow).

##### Coefficients

- 9 levels from 0/8 to 8/8
- my, mu, mv, ny, nu, nv can be set independently
- 3 sets of coefficient registers available (1A/B, 2A/B, 3A/B)
- Setting 0 in the surface setting register disables blending for that surface

**Note:** Coefficient values 9-F are not supported.

##### Chroma Key Interaction

Transparency blending is not performed on chroma key areas; normal chroma key processing takes precedence.

##### Multi-Layer Transparency

Blending can be applied to surfaces that have already been blended.

##### Front Transparency

Changes the overall color tone/brightness by applying blending with a preset color (from Fixed Color Register) over the entire composited image.

##### Back Transparency

Applies blending with a preset color to the lowest-priority surface, which normally cannot have blending applied (no surface beneath it).

##### Sprite Special Processing

For sprite surfaces, blending can be enabled/disabled per palette bank using the SP Cellophane Individual Setting Register (R0F).

#### 2.5.2 Transparency Data Flow

1. Surfaces are composited according to priority
2. For each dot, if the surface has blending enabled and is not chroma key:
   - Blend calculation is performed with underlying surface data
3. Result is passed to the next stage

#### 2.5.3 Blend Processing Flow

The transparency blending block executes the following in one dot clock:
1. Check if current surface has blending enabled
2. Check if current pixel is chroma key
3. If blending enabled and not chroma key, perform blending calculation
4. Pass result to next priority level

#### 2.5.4 Blend Processing Image

- Processing proceeds from lowest to highest priority
- Blending is applied between the surface with blending ON and the composite result below it
- If surface blending is OFF, the surface simply obscures what's below (except at chroma key areas)
- Even if the lowest surface has blending set, it's ineffective without back blending enabled
- Blending ON/OFF is determined per-dot based on each surface

#### 2.5.5 Transparency Blending Function Limitations

Blending cannot be applied between surfaces from the same device:
- Cannot blend HuC6272 BMG1 with BMG2
- Cannot blend HuC6270 SP with HuC6270 BG
- Cannot blend between upper and lower HuC6270

This is because each device outputs only one surface's dot data at a time (after internal priority selection).

#### 2.5.6 Front Transparency and Back Transparency

Front and back transparency use a single-color surface (fixed color surface) from the Fixed Color Register.

**Front Transparency:** After all HuC6270/6272/6271 surface processing, performs blending with the fixed color surface. Uses coefficient register 1.

**Back Transparency:** Applies blending between the lowest-priority surface and the fixed color surface before processing other surfaces. Uses the coefficient register specified for surface 1.

**Note:** Front and back transparency cannot be used simultaneously.

#### 2.5.7 Sprite Special Processing

All HuC6270 sprites are recognized as the SP surface, so enabling SP transparency applies to all sprites by default.

To exclude specific sprites from blending, set their palette bank to blending OFF in the SP Cellophane Individual Setting Register (R0F).

**Notes:**
- This only applies during SP surface transparency blending
- If a higher-priority surface has blending enabled, all sprites become blending targets for that processing
- In 256-color extension mode, palette bank numbers are swapped with lower HuC6270 palette numbers
- If the lowest-priority surface is chroma key, even if the next surface has blending ON, it displays without transparency blending
- If front transparency is ON but all data for a dot is chroma key, the fixed color is displayed

---

### 2.6 Interlace/Non-Interlace Mode

The scanning method can be selected between non-interlace mode and interlace mode. In interlace mode, the 1/2-dot shift function enables higher-resolution image display.

#### 2.6.1 Non-Interlace Mode

Fixed at 263 or 262 scan lines per frame (same as HuC6260).

Display range: Raster count 22 (start) to 261 (end)

#### 2.6.2 Interlace Mode

Standard television scanning mode.

- First 1/60 second: Odd field (O/E = 1), displays like non-interlace
- Next 1/60 second: Even field (O/E = 0), displays 1/2 line higher
- Fills in scan line gaps for smoother appearance
- If both fields show the same image, display appears to flicker vertically
- For optimal results, prepare separate images for each field

#### 2.6.3 Interlace Mode + 1/2 Dot Shift

Shifts every other scan line by 1/2 dot horizontally for more natural images. Display is masked at edges, resulting in 255.5 effective dots.

---

### 2.7 320-Dot Mode (7MHz Dot Clock Mode)

The HuC6261 supports 256-dot (5MHz) and 320-dot (7MHz) horizontal modes, configured via the Control Register. After reset, 256-dot mode is active.

In 320-dot mode:
- Only HuC6270 displays 320 horizontal dots
- HuC6270 settings must also be changed
- Actually displays 341.33 dots
- HuC6272 and HuC6271 remain at 256 dots
- **All transparency blending functions (including front/back) are disabled**
- HuC6271 YUV chroma key is disabled
- Priority is calculated at 1/4-pixel intervals for correct surface overlay

---

### 2.8 YUV Output

YUV signals are converted to analog via built-in 8-bit D/A converters.

For palette data with only 4-bit U/V, the lower 4 bits are padded with 0000 to make 8 bits.

- **Y:** 00H to FFH converted linearly to analog
- **U and V:** Converted linearly with 80H as the reference point
  - Above 80H = positive, below 80H = negative
  - Color saturation proportional to distance from 80H
  - 00H and FFH = maximum saturation
  - U = V = 80H = colorless (grayscale)

**Hue** is determined by the ratio and polarity of U and V deviations from 80H.

**Warning:** YUV colors with very low luminance (Y) and high color difference (U/V) may not reproduce correctly on displays. NTSC/PAL encoding further limits the color range due to composite signal modulation constraints.

---

### 2.9 HuC6270 Registers

Default HuC6270 register settings:

**Vertical Parameters:**

| Register | Value | Description |
|----------|-------|-------------|
| Vertical display characters | 30 | - |
| R0C (VDS:VSW) | 1102H | Vertical display start/sync width |
| R0D (VDW) | 00EFH | Vertical display width |
| R0E (VCR) | 0002H | Vertical character rate |

**Horizontal Parameters:**

| Register | 5MHz Value | 7MHz Value | Description |
|----------|------------|------------|-------------|
| Horizontal display characters | 32 | 43 | - |
| R0A (HDS:HSW) | 0202H | 0303H | Horizontal display start/sync width |
| R0B (HDE:HDW) | 041FH | 042AH | Horizontal display end/width |

**Note:** At 7MHz, the above horizontal parameters cause a 6-dot display start offset that must be corrected with scroll registers.

---

### 2.10 Display Position

#### 2.10.1 HuC6271, HuC6272, HuC6270 (5MHz Dot Clock) Display Center

The HuC6261 effective display range is 240 rasters x 256 dots. The screen center is at vertical raster 120.5, horizontal dot 128.5.

#### 2.10.2 256-Dot (5MHz) and 320-Dot (7MHz) Overlay

The HuC6261 can supply 5MHz or 7MHz dot clock to HuC6270. The effective display range remains constant at 240 rasters x 256 dots (at 5MHz equivalent).

At 7MHz, HuC6270 pixel width becomes 3/4 of normal:
- Horizontal: 256 / (3/4) = 341.333... dots

---

### 2.11 Post-Reset State

After reset, the HuC6261 enters the following state:

1. **All registers (R00-R15) cleared** except Status Register and SP Cellophane Individual Setting Register (R0F), which is set to FFH. Address Register is cleared.

2. **Timing signals output during reset:** DCKKR, DCK70, -HSYNCA, -HSYNCB, -HSYNCC, -VSYNC, OD/-EV. Phase alignment takes up to 5 rasters after OSC input.

3. **NTSC sync signals output during reset.** Image display period outputs blanking level.

4. **Control Register blanking bits (8-14) cleared,** so UV output is black (Y=00H, U=80H, V=80H).

5. **Color palette address 0 cleared** (Y=00H, U=00H, V=00H). After reset, backdrop displays green-ish color. Reconfigure address 0 with desired color data.

6. **Priority Registers (R08, R09) cleared.** Default priority order: HuC6270 > HuC6272 > HuC6271.

---

### 2.12 HuC6273 Image Display

The HuC6273 connects to HuC6261 in place of the lower HuC6270. Switching between HuC6270 and HuC6273 is controlled by HuC6273's Misc status register bit 15 (SEL).

At power-on and HuC6273 reset, SEL=0 (HuC6270 connected). Setting SEL=1 connects HuC6273 instead.

#### 2.12.1 HuC6273 Settings

**HuC6270/HuC6273 Switch:**
Set Misc status register bit 15 (SEL) = 1

**Screen Mode and Display Position:**

For 256-dot (5MHz) mode:
| Register | Value |
|----------|-------|
| PE control register bit 11 (WDM) | 0 (256x240 mode) |
| Horizontal timing register | EHB=61, SHB=317 |
| Vertical timing register | EVB=22, SVB=262 |

For 320-dot (7MHz) mode:
| Register | Value |
|----------|-------|
| PE control register bit 11 (WDM) | 1 (320x200 mode) |
| Horizontal timing register | EHB=82-103, SHB=402-423 |
| Vertical timing register | EVB=22-62, SVB=222-262 |

#### 2.12.2 HuC6270 Settings

Set Control Register (CR: R05) bit 6 (SB) and bit 7 (BB) to 0 to disable HuC6270 display.

#### 2.12.3 HuC6261 Settings

The following HuC6270-related settings apply to HuC6273:

**R00 Control Register (CR):**
- Set both bit 8 (BG) and bit 9 (SP) to 1 to display HuC6273
- Set both to 0 to hide HuC6273
- bit 3 (DC7) selects HuC6273 dot clock (0=256 dots, 1=320 dots)

**R04 Color Palette Address Offset 1 (CPO1):**
- Set to 8000H

**R08 Priority Register 1 (PRI1):**
- bit 0-2 (HuC6270 BG) and bit 4-6 (HuC6270 SP) settings become HuC6273 priority

Example priority: BMG3 > HuC6273 > BMG0 > BMG1 > BMG2 > HuC6271
- PRI1: R08 = 0165H
- PRI2: R09 = 7234H

**R0E Cellophane Surface Setting Register (BLE):**
- bit 0-1 (HuC6270 BG) and bit 2-3 (HuC6270 SP) settings apply to HuC6273
- Set BG and SP to the same values (bit0=bit2, bit1=bit3)

**R0F SP Cellophane Individual Setting Register (SPBL):**
- For HuC6273 transparency blending, set all 16 bits to 1 (SPBL = FFFFH)

Additionally, configure the color palette RAM with colors needed for HuC6273 image display.

---

## Copyright and Trademark Notice

This technical document is part of the PC-FXGA software development tools. Do not use this document for purposes other than PC-FX or PC-FXGA software development.

Hudson Soft shall not be liable for any direct or indirect damages resulting from the use of this technical document.

Hudson Soft does not directly answer questions about the contents of this technical document. Please refrain from inquiries.

Please review the "Software Terms of Use" before using this technical document.

The copyright of this technical document is held by Hudson Soft.

**(C) 1995 HUDSON SOFT**
