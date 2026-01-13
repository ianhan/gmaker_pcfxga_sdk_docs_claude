# HuC6272 Library

Screen initialization, character display routines, and more. This library refers to the HuC6272 as "KING".

---

## KINGScreen - Set Screen Mode

```c
#include <libm.h>

int KINGScreen(screen_mode)
char screen_mode;                /* Screen mode */
```

### Parameters

- `screen_mode`: KING screen mode
  - `0`: 16M color mode
  - `1`: 64K color mode

Both are internal dot sequential mode (bitmap mode).

### Return Value

- `-1`: Invalid screen mode specified
- `0`: Normal completion

### Notes

Sets KING's BG mode, screen count/mode, microprogram CG/BAT addresses, etc. Screen size is fixed at 256x256.

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `char __cScreenMode` | Set screen mode |
| `char __cBgColors` | Set display mode |
| `struct BGPRM ___BGparam` | Changes according to display mode |
| `struct BGCGADR ___BGcgadr` | BAT/CG address |

---

## KINGKanjiMode - Set Kanji Mode

```c
#include <libm.h>

void KINGKanjiMode(kanji_mode, kanji_color)
char kanji_mode;                        /* Kanji drawing mode */
unsigned short kanji_color;             /* Kanji drawing color code */
```

### Parameters

- `kanji_mode`: Kanji drawing mode
  - `PSET`: Overwrite mode
  - `XOR`: Exclusive OR mode

- `kanji_color`: The following predefined colors are available. Other YUV colors can be specified directly. 16-bit format with upper 8 bits for Y, and lower 8 bits split into upper 4 bits for U and lower 4 bits for V.
  - `YUV_BLACK`: Black
  - `YUV_BLUE`: Blue
  - `YUV_RED`: Red
  - `YUV_MAGENTA`: Magenta
  - `YUV_GREEN`: Green
  - `YUV_CYAN`: Cyan
  - `YUV_YELLOW`: Yellow
  - `YUV_WHITE`: White

### Return Value

None

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `char __cKanjiMode` | Drawing mode |
| `unsigned short __usKanjiColor` | Drawing color code |

---

## KINGPuts - Display Kanji String

```c
#include <libm.h>

void KINGPuts(cx, cy, *kanji_str);
short cx;                        /* X coordinate */
short cy;                        /* Y coordinate */
unsigned char *kanji_str;        /* Pointer to string */
```

### Parameters

- `cx`: X coordinate in dots
- `cy`: Y coordinate in dots
- `kanji_str`: Pointer to string to display (full-width/half-width mixed)

### Return Value

None

### Notes

Draws full-width/half-width mixed text at specified coordinates. Fonts not in the Hu28 Kanji ROM cannot be drawn. Only available in internal dot 64K color mode. Half-width hiragana is not supported.

### Referenced Global Variables

- `struct BGPRM ___BGparam`: Used to get screen size

---

## KINGScroll - Set Scroll Register

```c
#include <libm.h>

int KINGScroll(bg_number, cx, cy)
char bg_number;                  /* BG plane number to scroll */
short cx;                        /* X coordinate after movement */
short cy;                        /* Y coordinate after movement */
```

### Parameters

- `bg_number`: BG plane number to scroll (0-3). Currently please use `KING_BG0` only.
- `cx`: X coordinate after movement
- `cy`: Y coordinate after movement

### Return Value

- `-1`: BG number out of range specified
- `0`: Normal completion

### Notes

Sets KING's scroll register.

---

## KINGCls - Clear Screen

```c
#include <libm.h>

int KINGCls(bg_number)
char bg_number;                        /* BG plane number to clear */
```

### Parameters

- `bg_number`: BG plane number to clear (0-3). Currently please use `KING_BG0` only.

### Return Value

- `-1`: BG number out of range specified
- `0`: Normal completion

### Notes

Fills BAT with 00 for external block mode, fills 1 KRAM block (64K words) with 00 for internal block mode.

### Referenced Global Variables

- `char __cScreenMode`: For BG0 screen mode detection

---

## KINGTrans - Transfer Large Data to KRAM

```c
#include <libm.h>

int KINGTrans(bg_number, *picture_address, blocks)
char bg_number;                         /* Destination BG plane number */
unsigned short *picture_address;        /* Source image address */
unsigned char blocks;                   /* Number of blocks to transfer */
```

### Parameters

- `bg_number`: Destination BG plane number (0-3). Currently please use `KING_BG0` only.
- `picture_address`: Address of prepared image
- `blocks`: Transfer size in 64K units

### Return Value

- `-1`: Invalid BG number specified
- `0`: Normal completion

### Notes

Transfers data in 64K word units to KRAM at (BG number x 0x10000).

---

## KINGInit - Initialize KING

```c
#include <libm.h>

void KINGInit(void)
```

### Notes

Initialization for using this library. After initializing KING: stops microprogram, sets display ON/OFF, sets priority.

Priority order: RAINBOW > HuC6270 (7up) > BG3 > BG2 > BG1 > BG0

### Modified Global Variables

- `char __cDispStatus`: Set to `0` after executing this function

---

## KINGDispOn - Turn KING Display On

```c
#include <libm.h>

void KINGDispOn(void)
```

### Notes

Starts microprogram operation and sets HuC6261 to KING display mode.

### Modified Global Variables

- `char __cDispStatus`: Set to `1` after executing this function

---

## KINGDispOff - Turn KING Display Off

```c
#include <libm.h>

void KINGDispOff(void)
```

### Notes

Stops microprogram and sets HuC6261 to KING non-display mode.

### Modified Global Variables

- `char __cDispSatus`: Set to `0` after executing this function

---

## KINGCylinder - Set KING-BG Secondary Screen Cylinder Mode

```c
#include <libm.h>

void KINGCylinder(cBgNumber, cCylMode)
char cBgNumber;                  /* BG plane number to modify */
char cCylMode;                   /* Mode to set */
```

### Parameters

- `cBgNumber`: BG number to toggle cylinder mode ON/OFF
- `cCylMode`: Mode
  - `0`: Off
  - `1`: On

### Modified Global Variables

- `struct BGPRM ___BGparam`: Changes according to set mode

---

## ChangeSize? - Change KING-BG Screen Size

```c
#include <libm.h>

void ChangeSize?( unsigned short usSize)
unsigned short usSize;                /* Screen size after change */
```

### Parameters

- `usSize`: Size to change to. The following are defined in libm.h:
  - `DISP_NORMAL`: 256 x 256 dots
  - `DISP_WIDE`: 512 x 256 dots
  - `DISP_LONG`: 256 x 512 dots

### Notes

Use different functions depending on the BG plane. Currently use 0 only.
- 0: `ChangeSize0`
- 1: `ChangeSize1`
- 2: `ChangeSize2`
- 3: `ChangeSize3`

---

## KINGBox - Draw Rectangle on KING-BG

```c
#include <libm.h>

int KINGBox(int intx, int inty, int endx, int endy, unsigned short color)
```

### Parameters

- `intx`: Start X coordinate
- `inty`: Start Y coordinate
- `endx`: End X coordinate (must be greater than start X)
- `endy`: End Y coordinate (must be greater than start Y)
- `color`: Color for drawing (YUV specification)

### Return Value

- `-1`: End point smaller than start point
- `0`: Otherwise

### Notes

Draws a rectangle in the specified area. Only supports KING-BG0 256x256 mode.

---

## KINGBoxFill - Draw Filled Rectangle on KING-BG

```c
#include <libm.h>

int KINGBoxFill(int intx, int inty, int endx, int endy, unsigned short color)
```

### Parameters

Same as KINGBox.

### Notes

Fills a rectangle in the specified area. Only supports KING-BG0 256x256 mode.

---

## KINGGetRect - Save Rectangular Area from KING-BG to Memory

```c
#include <libm.h>

int KINGGetRect(int intx, int inty, int endx, int endy, unsigned short *buffer)
```

### Parameters

- `intx`, `inty`: Start coordinates
- `endx`, `endy`: End coordinates (must be greater than start)
- `buffer`: Pointer to save location

### Notes

Transfers specified rectangular area from KING-BG to the buffer specified by pointer. Only supports KING-BG0 256x256 mode.

---

## KINGPutRect - Copy from Memory to KING-BG Rectangular Area

```c
#include <libm.h>

int KINGPutRect(int intx, int inty, int endx, int endy, unsigned short *buffer)
```

### Notes

Transfers from area saved with KINGGetRect to specified rectangular area on KING-BG. Only supports KING-BG0 256x256 mode.

---

## NTInit - Initialize C6261

```c
#include <libm.h>

void NTInit(void)
```

### Notes

After executing vlib's init_nt(), sets screen to non-interlace mode.

### Modified Global Variables

- `char __cel_stat`: Set to `0`
- `char __cel_fb`: Set to `0`

---

## NTCelMode - Set Blending Mode

```c
#include <libm.h>

void NTCelMode(device_no, cel_mode)
char device_no;                        /* Device number */
char cel_mode;                         /* Mode to set */
```

### Parameters

- `device_no`: Device number to set
  - `DEV_7BG`: HuC6270 (7up) BG
  - `DEV_7SP`: HuC6270 (7up) SP
  - `DEV_KBG0`: KING-BG 0
  - `DEV_KBG1`: KING-BG 1
  - `DEV_KBG2`: KING-BG 2
  - `DEV_KBG3`: KING-BG 3
  - `DEV_RAIN`: RAINBOW

- `cel_mode`: Mode to set
  - `CEL_OFF`: Blending off
  - `CEL_1`: Use blend coefficient 1
  - `CEL_2`: Use blend coefficient 2
  - `CEL_3`: Use blend coefficient 3

### Notes

Sets transparency blending ON/OFF for specified device and which blend coefficient to use.

---

## NTFbCel - Front/Back Transparency ON/OFF

```c
#include <libm.h>

void NTFbCel(cel_mode)
char cel_mode;
```

### Parameters

- `cel_mode`: Front/back transparency selection
  - `CEL_OFF`: Front/back transparency off
  - `CEL_FRONT`: Use front transparency
  - `CEL_BACK`: Use back transparency

### Modified Global Variables

- `__cel_stat`: `0` when blending off, `1` when on
- `__cel_fb`: `0` when off or back selected, `1` when front selected

---

## NTFixc - Set Fixed Color Register

```c
#include <libm.h>

void NTFixc(usFixedColor)
unsigned short usFixedColor;                /* Color to set */
```

### Notes

Sets the color code used for front/back transparency.

### Modified Global Variables

- `__cel_param.fixc`: Set code
