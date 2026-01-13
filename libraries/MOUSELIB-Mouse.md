# MOUSELIB.A Documentation

## PC-FXGA Authoring Software - GMAKER Starter Kit Plus (Ver.1.0)

**NEC Home Electronics, Ltd.**
**April 8, 1996**

---

## Table of Contents

- Chapter 1: Mouse Library Overview
  - 1.1 Mouse Library Segments
- Chapter 2: Mouse Control Functions
  - 2.1 Initialize Mouse-Compatible reset_check - `init_mouse_reset_check`
  - 2.2 Initialize Mouse + Pad - `init_get_mouse_pad`
  - 2.3 Initialize Mouse Only - `init_get_mouse`
  - 2.4 Get Mouse + Pad Data - `get_mouse_pad`
  - 2.5 Get Mouse Only Data - `get_mouse`
  - 2.6 Get Whether Mouse is Connected - `get_mouse_mode`
  - 2.7 Get Mouse Movement and Button State - `mouse_getdt`
  - 2.8 Get Mouse Cursor Position - `mouse_curgt`
  - 2.9 Set Mouse Cursor Position - `mouse_curst`
  - 2.10 Set Mouse Movement Range - `mouse_limit`
  - 2.11 Set Mouse Sensitivity - `mouse_mickey`

---

## Chapter 1: Mouse Library Overview

This is a library for controlling mice as external input devices.

When using this mouse library, connect the mouse to the main unit's pad connector or the multi-tap's port 1. Port 2 and later of the multi-tap are not supported.

Also, when a mouse is connected to port 1 of the multi-tap, only that mouse becomes active and devices connected to port 2 and later become inactive.

The mouse library is an upper-level library of VLIB.A. When using the mouse library, also link VLIB.A.

### 1.1 Mouse Library Segments

The mouse library mouselib.a is placed in the following segments:

| Attribute | Segment Name |
|-----------|--------------|
| Code section | mou_code |
| Data section | mou_data |
| BSS section | None |
| Zero page section | mou_zero |

---

## Chapter 2: Mouse Control Functions

### 2.1 Initialize Mouse-Compatible reset_check

**Name:** `init_mouse_reset_check`

**Format:**
```c
#include <mouse.h>
void init_mouse_reset_check(int padid, short delay);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #padid,ra0
mov.h #delay,ra1
call init_mouse_reset_check
```

**Description:**
Initializes `reset_check`.

Provides the same functionality as `init_reset_check` provided in the standard library VLIB.A.

`int padid` specifies with bits all pads that should be valid for reset when a standard 6-button pad is connected. pad00-pad05 correspond to bits 0-5, pad10-pad15 correspond to bits 8-13.

`short delay` specifies the wait time for delayed reset as the number of `reset_check` calls.

`init_reset_check` does not support mice, so use `init_mouse_reset_check` when implementing mouse support.

**See Also:**
- `int reset_check(void);`
- `void init_reset_check(int padid, short delay);`

**Notes:**
- When using MOUSELIB.A, do not use `init_reset_check`. If you accidentally use `init_reset_check`, `reset_check` will return incorrect results, causing malfunctions such as resetting just by moving the mouse.
- Call this function after calling `get_mouse` or `get_mouse_pad` to perform automatic detection of pad or mouse. Calling before automatic detection will cause malfunctions such as resetting just by moving the mouse.

**Example:**
```c
#include <mouse.h>
:
/* Prepare for get_mouse_pad call for mouse/pad auto-detection */
init_get_mouse_pad(0,1);

/* Discard first meaningless data */
get_pad();

    :     /* At least 1 V-Sync wait required */

/* Perform mouse/pad auto-detection */
get_mouse_pad();

/* Initialize reset_check. Pad 1 only, reset at 60 */
init_mouse_reset_check(0x0001,60);
```

---

### 2.2 Initialize Mouse + Pad

**Name:** `init_get_mouse_pad`

**Format:**
```c
#include <mouse.h>
void init_get_mouse_pad(int padid, short delay);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #padid,ra0
mov.h #delay,ra1
call init_get_mouse_pad
```

**Description:**
Initializes `get_mouse_pad` and `get_mouse`, and executes `init_get_pad` and `init_get_mouse`.

The values and meanings given to `int padid` and `short delay` are the same as `init_mouse_reset_check`.

Initializes mouse movement sensitivity (MICKEY value) to 400, mouse cursor position to (0, 0), and mouse cursor movement range to (0, 0) - (511, 511).

When using `get_mouse_pad` or `get_mouse`, always initialize with `init_get_mouse_pad`.

**See Also:**
- `void init_mouse_reset_check(int padid, short delay);`
- `void init_get_pad(void);`
- `void init_get_mouse(int padid, short delay);`
- `void get_mouse_pad(void);`
- `void get_mouse(void);`

**Example:**
```c
#include <mouse.h>
:
/* Prepare for get_mouse_pad call for mouse/pad auto-detection */
init_get_mouse_pad(0x0001,60);

/* Discard first meaningless data */
get_pad();

    :     /* At least 1 V-Sync wait required */

/* Perform mouse/pad auto-detection */
get_mouse_pad();

/* Initialize reset_check. Pad 1 only, reset at 60 */
init_mouse_reset_check(0x0001,60);
```

---

### 2.3 Initialize Mouse Only

**Name:** `init_get_mouse`

**Format:**
```c
#include <mouse.h>
void init_get_mouse(int padid, short delay);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #padid,ra0
mov.h #delay,ra1
call init_get_mouse
```

**Description:**
Initializes `get_mouse` and executes `init_mouse_reset_check`.

The values and meanings given to `int padid` and `short delay` are the same as `init_mouse_reset_check`.

Mouse-related initialization content is the same as `init_get_mouse_pad`.

When using `get_mouse`, always initialize with `init_get_mouse`.

Unlike `init_get_mouse_pad`, `init_get_mouse` only initializes mouse-related items and does not initialize pad-related items.

**See Also:**
- `void init_mouse_reset_check(int padid, short delay);`
- `void init_get_mouse(int padid, short delay);`
- `void get_mouse(void);`

---

### 2.4 Get Mouse + Pad Data

**Name:** `get_mouse_pad`

**Format:**
```c
#include <mouse.h>
void get_mouse_pad(void);
```

**Assembler Format:**
```asm
include "mouse.sh"
call get_mouse_pad
```

**Description:**
Executes `get_pad` and `get_mouse`.

Mouse data is read by calling `get_mouse_pad`. Therefore, calling this function updates mouse movement amount, button state, mouse cursor position, and whether a mouse is connected.

**Notes:**
- This function calls `get_pad`, so when calling this function consecutively, leave at least 1 V-Sync (about 1/60 second) interval. Similarly, when calling `get_pad` and `get_mouse_pad` consecutively, about 1 V-Sync interval is required.
- The first `get_pad` immediately after initialization (including program startup) reads meaningless data, so call `get_pad` once immediately after initialization to discard (empty read) the meaningless data. Also, when calling `get_mouse_pad` consecutively after the `get_pad` call for discarding the first meaningless data, about 1 V-Sync interval is required between `get_pad` and `get_mouse_pad`.
- When using `get_mouse_pad`, always initialize with `init_get_mouse_pad`.

**See Also:**
- `void init_get_mouse_pad(int padid, short delay);`
- `void get_pad(void);`
- `void get_mouse(void);`

**Example:**
```c
#include <mouse.h>
:
init_get_mouse_pad(0x0001,60);
get_pad();
    :     /* At least 1 V-Sync wait required */
get_mouse_pad();
init_mouse_reset_check(0x0001,60);
while(1) {
    :     /* At least 1 V-Sync wait required */
    get_mouse_pad(); /* Get mouse data */
    if (get_mouse_mode() & 1) {  /* If pad 1 is a mouse */
        if (mouse_getdt(0) & MOUSE_RSW) break; /* End with right button */
    } else { /* If pad 1 is not a mouse */
        if (pad00.KD_DAT & KP_1) break; /* End with pad button 1 */
    }
}
```

---

### 2.5 Get Mouse Only Data

**Name:** `get_mouse`

**Format:**
```c
#include <mouse.h>
void get_mouse(void);
```

**Assembler Format:**
```asm
include "mouse.sh"
call get_mouse
```

**Description:**
Updates mouse state based on data obtained by previously called `get_pad`. Therefore, calling this function updates mouse movement amount, button state, mouse cursor position, and whether a mouse is connected.

`get_pad` must be called beforehand each time this function is called. Calling `get_mouse` two or more times consecutively without calling `get_pad` will attempt to update mouse state based on the same data, making mouse operation unstable.

When using `get_mouse`, always initialize with `init_get_mouse`.

When calling `get_pad` and `get_mouse` consecutively, it's better to use `get_mouse_pad` which calls both consecutively.

**See Also:**
- `void init_get_mouse_pad(int padid, short delay);`
- `void get_pad(void);`
- `void get_mouse_pad(void);`

**Example:**
```c
#include <mouse.h>
:
init_get_mouse_pad(0x0001,60);
get_pad();
    :     /* At least 1 V-Sync wait required */
get_mouse_pad();
init_mouse_reset_check(0x0001,60);
while(1) {
    :  /* At least 1 V-Sync wait required */
    get_pad(); /* Get pad data */
    get_mouse(); /* Update mouse data based on obtained pad data */
    if (get_mouse_mode() & 1) {  /* If pad 1 is a mouse */
        if (mouse_getdt(0) & MOUSE_RSW) break; /* End with right button */
    } else { /* If pad 1 is not a mouse */
        if (pad00.KD_DAT & KP_1) break; /* End with pad button 1 */
    }
}
```

---

### 2.6 Get Whether Mouse is Connected

**Name:** `get_mouse_mode`

**Format:**
```c
#include <mouse.h>
int get_mouse_mode(void);
```

**Assembler Format:**
```asm
include "mouse.sh"
call get_mouse_mode
```

**Description:**
Checks whether a mouse is connected to the pad connector.

This function becomes valid after calling `get_mouse` or `get_mouse_pad`, so it cannot be used before calling `get_mouse` or `get_mouse_pad`.

Return values of `get_mouse_mode`:

| Pad Port 1 | Pad Port 2 | Return Value |
|------------|------------|--------------|
| Pad or Multi-tap | Pad or Multi-tap | 0 |
| Mouse | Pad or Multi-tap | 1 |
| Pad or Multi-tap | Mouse | 2 |
| Mouse | Mouse | 3 |

**See Also:**
- `void get_pad(void);`
- `void get_mouse_pad(void);`
- `void get_mouse(void);`

**Notes:**
When `get_mouse_mode` returns that a mouse is connected, the `struct KEYDATA` values for `get_pad` indicating that pad port's state become invalid. Do not reference the values.

For example, if a mouse is connected to pad port 2, the data values of `struct KEYDATA pad10, pad11, pad12, pad13, pad14, pad15` become invalid.
Similarly, if a mouse is connected to pad port 1, the data values of `struct KEYDATA pad00, pad01, pad02, pad03, pad04, pad05` become invalid.

**Example:**
```c
#include <mouse.h>
:
init_get_mouse_pad(0x0001,60);
get_pad();
    :     /* At least 1 V-Sync wait required */
get_mouse_pad();
init_mouse_reset_check(0x0001,60);
while(1) {
    :  /* At least 1 V-Sync wait required */
    get_pad(); /* Get pad data */
    get_mouse(); /* Update mouse data based on obtained pad data */
    if (get_mouse_mode() & 1) {  /* If pad 1 is a mouse */
        if (mouse_getdt(0) & MOUSE_RSW) break; /* End with right button */
    } else { /* If pad 1 is not a mouse */
        if (pad00.KD_DAT & KP_1) break; /* End with pad button 1 */
    }
    if (get_mouse_mode() & 2) {  /* If pad 2 is a mouse */
        if (mouse_getdt(1) & MOUSE_RSW) break; /* End with right button */
    } else { /* If pad 2 is not a mouse */
        if (pad10.KD_DAT & KP_1) break; /* End with pad button 1 */
    }
}
```

---

### 2.7 Get Mouse Movement and Button State

**Name:** `mouse_getdt`

**Format:**
```c
#include <mouse.h>
u_int mouse_getdt(int no);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #no,ra0
call mouse_getdt
```

**Description:**
Returns the button state and mouse movement amount for the mouse specified by `no`.

Specify 0 for `no` to check the mouse at pad port 1, or 1 to check the mouse at pad port 2.

Button state and movement amount are returned as follows:

```
Bit
31  30  29     ~     15  14     ~     0
R | L | XXXXXXXXXXXXXXX | YYYYYYYYYYYYYYY
|   |    |                 |
|   |    |                 +--- Y direction movement -16384 ~ -1, 0, 1 ~ 16383
|   |    +--------------------- X direction movement -16384 ~ -1, 0, 1 ~ 16383
|   +-------------------------- Left button 0 = not pressed, 1 = pressed
+------------------------------ Right button 0 = not pressed, 1 = pressed
```

The most significant bit of X and Y direction movement amounts is the sign bit, so positive X direction means moving right, negative means moving left. Positive Y direction means moving down, negative means moving up.

Button state and mouse movement amount are only updated when mouse/pad data acquisition like `get_mouse_pad` is performed, so repeatedly calling `mouse_getdt` without calling `get_mouse_pad` etc. will return the same value each time.

Mouse movement amount is affected by `mouse_mickey` sensitivity setting.

If a mouse is not connected to the pad port specified by `no`, it operates as if buttons are not pressed and mouse is not moving.

If an invalid value is specified for `no`, 0xffffffff ($ffffffff) is returned.

**See Also:**
- `void get_mouse_pad(void);`
- `int mouse_mickey(u_short mickey, int no);`

---

### 2.8 Get Mouse Cursor Position

**Name:** `mouse_curgt`

**Format:**
```c
#include <mouse.h>
u_int mouse_curgt(int no);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #no,ra0
call mouse_curgt
```

**Description:**
Returns the current mouse cursor position for the mouse specified by `no`.

Specify 0 for `no` to check the mouse at pad port 1, or 1 to check the mouse at pad port 2.

Mouse cursor current position is returned as follows:

```
Bit
31      ~     16  15     ~      0
XXXXXXXXXXXXXXXX | YYYYYYYYYYYYYYYY
 |                  |
 |                  +--- Y direction position 0 ~ 65535
 +---------------------- X direction position 0 ~ 65535
```

Position is returned as a value from 0 to 65535. However, if movement range is limited with `mouse_limit` or immediately after initialization with `init_get_mouse_pad`, values within the limited range are returned.

Even if a mouse is not connected to the pad port specified by `no`, mouse cursor position is returned.

If an invalid value is specified for `no`, 0xffffffff ($ffffffff) is returned.

**See Also:**
- `void init_get_mouse_pad(int padid, short delay);`
- `int mouse_curst(int posx, int posy, int no);`
- `int mouse_limit(int xsta, int ysta, int xend, int yend, int no);`

---

### 2.9 Set Mouse Cursor Position

**Name:** `mouse_curst`

**Format:**
```c
#include <mouse.h>
int mouse_curst(int posx, int posy, int no);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #posx,ra0
mov.w #posy,ra1
mov.w #no,ra2
call mouse_curst
```

**Description:**
Changes the current mouse cursor position for the mouse specified by `no`.

`posx` specifies the X direction position of the mouse cursor to change to.

`posy` specifies the Y direction position of the mouse cursor to change to.

For `posx` and `posy`, specifying 0-65535 changes the cursor position, and specifying -1 does not change the position. Therefore, specifying -1 for only one allows changing only X direction or only Y direction.

If you try to move to a position beyond the range specified by `mouse_limit`, it moves to the limit position of the movement range.

Specify 0 for `no` to change the mouse at pad port 1, or 1 to change the mouse at pad port 2.

Even if a mouse is not connected to the pad port specified by `no`, the mouse cursor position is changed.

Returns 0 if cursor position change succeeds.

If an invalid value is specified for `no`, -1 is returned.

**See Also:**
- `int mouse_curgt(int posx, int posy, int no);`
- `int mouse_limit(int xsta, int ysta, int xend, int yend, int no);`

---

### 2.10 Set Mouse Movement Range

**Name:** `mouse_limit`

**Format:**
```c
#include <mouse.h>
int mouse_limit(int xsta, int ysta, int xend, int yend, int no);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.w #xsta,ra0
mov.w #ysta,ra1
mov.w #xend,ra2
mov.w #yend,ra3
mov.w #no,ra4
call mouse_limit
```

**Description:**
Sets the mouse cursor movement range for the mouse specified by `no`.

`xsta` and `xend` specify the X direction movement range of the mouse cursor to change.

`ysta` and `yend` specify the Y direction movement range of the mouse cursor to change.

For `xsta`, `xend`, `ysta`, and `yend`, specifying 0-65535 changes the cursor movement range, and specifying -1 does not change the movement range. Therefore, specifying -1 for some allows changing only X direction, only Y direction, only start point, or only end point.

There is no restriction on the size relationship between `xsta` and `xend`, or `ysta` and `yend`. Therefore, the following four examples all produce the same result:

```c
mouse_limit(  0,  0,200,200,0);
mouse_limit(200,  0,  0,200,0);
mouse_limit(  0,200,200,  0,0);
mouse_limit(200,200,  0,  0,0);
```

Specify 0 for `no` to change the mouse at pad port 1, or 1 to change the mouse at pad port 2.

Even if a mouse is not connected to the pad port specified by `no`, the mouse cursor movement range is changed.

Returns 0 if cursor movement range change succeeds.

If an invalid value is specified for `no`, -1 is returned.

If the current mouse cursor is at a position beyond the new movement range, the mouse cursor position is forcibly moved within the movement range.

---

### 2.11 Set Mouse Sensitivity

**Name:** `mouse_mickey`

**Format:**
```c
#include <mouse.h>
int mouse_mickey(u_short mickey, int no);
```

**Assembler Format:**
```asm
include "mouse.sh"
mov.h #mickey,ra0
mov.w #no,ra1
call mouse_mickey
```

**Description:**
Sets the movement sensitivity for the mouse specified by `no`.

`mickey` specifies mouse sensitivity (MICKEY = Mouse Inch Count KEY).

Mouse sensitivity `mickey` is specified with a value from 4 to 65535, with larger values making it more sensitive.

Specify 0 for `no` to change the mouse at pad port 1, or 1 to change the mouse at pad port 2.

Mouse movement sensitivity affects the movement amount returned by `mouse_getdt` and the mouse cursor position movement amount.

Even if a mouse is not connected to the pad port specified by `no`, mouse cursor sensitivity is changed.

Returns 0 if mouse movement sensitivity change succeeds.

If an invalid value is specified for `no`, -1 is returned.

**See Also:**
- `u_int mouse_getdt(int no);`
- `u_int mouse_curgt(int no);`
- `int mouse_curst(int posx, int posy, int no);`

---

## Copyright and Trademarks

- MOUSELIB.A and MOUSELIB.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft Co., Ltd. shall not be liable for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from inquiries.

- Please read the "Software Usage Conditions" carefully before using this software.

- The copyright of this software is owned by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

**(C) 1996 HUDSON**
