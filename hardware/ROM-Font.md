# ROM Font Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**About Kanji ROM FONT**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Overview

The PC-FXGA has ANK (Alphanumeric and Katakana) and Kanji fonts prepared in ROM. You can obtain the address of these fonts using the `font_adrs` function.

---

## ANK Fonts

ANK fonts are available from 00h to FFh in four sizes:

| Size | Dimensions | Description |
|------|------------|-------------|
| 8x16 | 8 pixels wide, 16 pixels tall | Standard size |
| 6x12 | 6 pixels wide, 12 pixels tall | Small size |
| 8x8 | 8 pixels wide, 8 pixels tall | Half-height |
| 8x12 | 8 pixels wide, 12 pixels tall | Medium size |

### ANK Character Set

The ANK font covers the full 256-character range:

| Range | Characters |
|-------|------------|
| 00h-1Fh | Control characters (no glyphs) |
| 20h-7Fh | ASCII printable characters |
| 80h-9Fh | Extended characters |
| A0h-DFh | Half-width Katakana |
| E0h-FFh | Extended symbols |

---

## Kanji Fonts

Kanji fonts are available from 8140h to EBB0h in two sizes:

| Size | Dimensions | Description |
|------|------------|-------------|
| 16x16 | 16 pixels wide, 16 pixels tall | Standard Kanji |
| 12x12 | 12 pixels wide, 12 pixels tall | Small Kanji |

### Kanji Character Set

The Kanji fonts follow a code system based on the new JIS standard, with additions for PC-98 compatibility:

| Category | Code Range | Description |
|----------|------------|-------------|
| Non-Kanji | 8140h-84BEh | Symbols, punctuation, kana |
| JIS Level 1 | 889Fh-9872h | Common kanji (2965 chars) |
| JIS Level 2 | 989Fh-EAA4h | Additional kanji (3390 chars) |

**Additions:**
- Half-width and full-width line drawing characters
- PC-98 compatible symbols
- Extended punctuation marks

For detailed code tables, please refer to standard JIS character set documentation.

---

## Using the Font Functions

### font_adrs Function

The `font_adrs` function returns the ROM address of the specified font character.

**Syntax:**
```c
unsigned char *font_adrs(int code, int size);
```

**Parameters:**
- `code`: Character code (ANK: 00h-FFh, Kanji: 8140h-EBB0h)
- `size`: Font size selector

**Size Values for ANK:**
| Value | Size |
|-------|------|
| 0 | 8x16 |
| 1 | 6x12 |
| 2 | 8x8 |
| 3 | 8x12 |

**Size Values for Kanji:**
| Value | Size |
|-------|------|
| 0 | 16x16 |
| 1 | 12x12 |

**Returns:**
- Pointer to font bitmap data in ROM
- NULL if invalid code or size

---

## Font Data Format

### ANK Font Bitmap Format

**8x16 Font (16 bytes per character):**
```
Each byte represents one row of 8 pixels
MSB = leftmost pixel, LSB = rightmost pixel
16 bytes total, top to bottom
```

**6x12 Font (12 bytes per character):**
```
Each byte represents one row, only 6 MSB bits used
12 bytes total, top to bottom
```

**8x8 Font (8 bytes per character):**
```
Each byte represents one row of 8 pixels
8 bytes total, top to bottom
```

**8x12 Font (12 bytes per character):**
```
Each byte represents one row of 8 pixels
12 bytes total, top to bottom
```

### Kanji Font Bitmap Format

**16x16 Font (32 bytes per character):**
```
2 bytes per row (16 pixels)
First byte = left 8 pixels, Second byte = right 8 pixels
16 rows, top to bottom
Total: 32 bytes per character
```

**12x12 Font (18 bytes per character):**
```
1.5 bytes per row (12 pixels)
Data packed across row boundaries
Total: 18 bytes per character
```

---

## Sample Program

A program called `KJDMP.BIN` is available to display all fonts on the PC-FXGA.

### Running the Font Display Program

Load and execute with FXDB:

```
fxdb r@ kjdmp.bin 8000;rg 8000
```

This will display sample output of all available font sizes and characters.

### Example Code

```c
#include <pcfxga.h>

// Display a string using ROM fonts
void draw_string(int x, int y, char *str, int size)
{
    unsigned char *font;
    int char_width;

    // Determine character width based on size
    switch(size) {
        case 0: char_width = 8; break;   // 8x16
        case 1: char_width = 6; break;   // 6x12
        case 2: char_width = 8; break;   // 8x8
        case 3: char_width = 8; break;   // 8x12
        default: return;
    }

    while(*str) {
        // Get font address
        font = font_adrs(*str, size);

        if(font != NULL) {
            // Draw character at position
            draw_font_bitmap(x, y, font, size);
        }

        x += char_width;
        str++;
    }
}

// Display Kanji string (Shift-JIS encoded)
void draw_kanji_string(int x, int y, char *str, int size)
{
    unsigned char *font;
    int code;
    int char_width = (size == 0) ? 16 : 12;

    while(*str) {
        if(*str >= 0x81 && *str <= 0x9F ||
           *str >= 0xE0 && *str <= 0xFC) {
            // Two-byte Kanji character
            code = (*str << 8) | *(str + 1);
            font = font_adrs(code, size);
            str += 2;
        } else {
            // Single-byte ANK character
            code = *str;
            font = font_adrs(code, size);
            str++;
            char_width = (size == 0) ? 8 : 6;  // ANK is half-width
        }

        if(font != NULL) {
            draw_font_bitmap(x, y, font, size);
        }

        x += char_width;
    }
}
```

---

## Font Samples

Below are visual representations of the available font sizes:

### ANK 8x16
```
Standard alphanumeric font, suitable for most text display.
Good balance of readability and screen space usage.
```

### ANK 6x12
```
Compact font for fitting more text on screen.
Useful for menus and status displays.
```

### ANK 8x8
```
Half-height font for score displays and compact information.
```

### ANK 8x12
```
Medium height font, compromise between 8x16 and 8x8.
```

### Kanji 16x16
```
Standard Kanji display size.
Full detail for complex characters.
```

### Kanji 12x12
```
Compact Kanji for more text in less space.
Some complex characters may lose detail.
```

---

## Copyright Notice

### Regarding Copyright and Registered Trademarks

- This technical documentation is part of the PC-FXGA software development tools. Please do not use this technical documentation for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages, direct or indirect, resulting from the use of this technical documentation.

- Hudson Soft Co., Ltd. does not directly answer questions about the contents of this technical documentation or other inquiries. Please refrain from making inquiries.

- When using this technical documentation, please carefully read the "Software Terms of Use" and use accordingly.

- The copyright of this technical documentation is held by Hudson Soft Co., Ltd.

---

*Copyright (C) 1995 HUDSON SOFT*
