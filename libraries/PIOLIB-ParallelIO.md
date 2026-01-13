# PIOLIB.A - Parallel I/O Library Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**PIOLIB.A Documentation**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: PIO Library Overview](#chapter-1-pio-library-overview)
  - [1.1 PIO Library File Structure](#11-pio-library-file-structure)
  - [1.2 PIO Library Segments](#12-pio-library-segments)
- [Chapter 2: PIO Functions](#chapter-2-pio-functions)
  - [2.1 Check PC-FXGA Data Send - pio_sendchk](#21-check-pc-fxga-data-send---pio_sendchk)
  - [2.2 Check PC-FXGA Data Receive - pio_recvchk](#22-check-pc-fxga-data-receive---pio_recvchk)
  - [2.3 Write Data to File - pio_fwrite](#23-write-data-to-file---pio_fwrite)
  - [2.4 Read Data from File - pio_fread](#24-read-data-from-file---pio_fread)
  - [2.5 Move File Read/Write Position - pio_fseek](#25-move-file-readwrite-position---pio_fseek)
  - [2.6 Open File - pio_fopen](#26-open-file---pio_fopen)
  - [2.7 Close File - pio_fclose](#27-close-file---pio_fclose)
  - [2.8 Display Character - pio_putchar](#28-display-character---pio_putchar)
  - [2.9 Display String - pio_putstr](#29-display-string---pio_putstr)
  - [2.10 Key Input - pio_getchar](#210-key-input---pio_getchar)
  - [2.11 Get Host Machine Error Code - pio_geterror](#211-get-host-machine-error-code---pio_geterror)

---

## Chapter 1: PIO Library Overview

The PIO Library is a library for interfacing between the host machine and PC-FXGA via parallel I/O.

To use the PIO Library, a debugger (FXDB.EXE) running environment is required. It cannot be used when the debugger is not running.

This library supports the following four features:

1. Access to MS-DOS files on the host machine from user programs on PC-FXGA
2. Keyboard input from the keyboard connected to the host machine in user programs on PC-FXGA
3. Character output to the host machine screen from user programs on PC-FXGA
4. Retrieval of error codes that occurred on the host machine

### 1.1 PIO Library File Structure

| File | Description |
|------|-------------|
| PIOLIB.A | PIO Library |
| PIO.H | Header file (declares functions and constants) |

### 1.2 PIO Library Segments

The PIO Library is placed in the following segments:

| Attribute | Segment Name |
|-----------|--------------|
| Code section | pio_code |
| Data section | None |
| BSS section | None |
| Zero page section | None |

---

## Chapter 2: PIO Functions

### 2.1 Check PC-FXGA Data Send - pio_sendchk

**Format:**
```c
#include <pio.h>
int pio_sendchk(void);
```

**Parameters:** None

**Description:**
Checks whether data can be sent from PC-FXGA to the host machine and returns whether other PIO functions can be used.

If data cannot be sent, PIO functions other than `pio_sendchk()` and `pio_recvchk()` cannot be used.

If you call PIO functions while data cannot be sent, the function will not return until data sending becomes possible.

**Return Value:**
- 0: Data can be sent from PC-FXGA to host machine
- Non-zero: Data cannot be sent; only `pio_sendchk()` and `pio_recvchk()` can be used

---

### 2.2 Check PC-FXGA Data Receive - pio_recvchk

**Format:**
```c
#include <pio.h>
int pio_recvchk(void);
```

**Parameters:** None

**Description:**
Checks whether data is being sent from the host machine to PC-FXGA and returns whether there is data for PC-FXGA to receive.

If there is data to receive, PIO functions other than `pio_recvchk()` cannot be used.

If you call PIO functions while there is data to receive, both PC-FXGA and host machine will request data transmission, neither can respond to receive, and the function will not return.

**Return Value:**
- 0: No data is being sent from host machine
- Non-zero: Data is being sent from host machine; only `pio_recvchk()` can be used

---

### 2.3 Write Data to File - pio_fwrite

**Format:**
```c
#include <pio.h>
long pio_fwrite(int fh, long len, char *buf);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `fh` | File handle of the file to write to |
| `len` | Length of data to write |
| `buf` | Pointer to the start of data to write |

**Description:**
Writes data of length `len` from `buf` to the file specified by `fh`.

`fh` must be a file handle returned from `pio_fopen()`. The file must be opened in a writable mode.

`len` must be 1 or greater.

**Return Value:**
- On success: Returns the actual number of bytes written. If disk full occurs, returns a value smaller than specified in `len`.
- On failure (no bytes written): Returns a negative error code.

---

### 2.4 Read Data from File - pio_fread

**Format:**
```c
#include <pio.h>
long pio_fread(int fh, long len, char *buf);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `fh` | File handle of the file to read from |
| `len` | Length of data to read |
| `buf` | Pointer to the buffer to store read data |

**Description:**
Reads data of length `len` from the file specified by `fh` into the `buf` area.

`fh` must be a file handle returned from `pio_fopen()`.

`len` must be 1 or greater.

**Return Value:**
- On success: Returns the actual number of bytes read. If end of file is reached during read, returns a value smaller than specified in `len`.
- On failure (no bytes read): Returns a negative error code.
- If reading at end of file position: Returns 0.

---

### 2.5 Move File Read/Write Position - pio_fseek

**Format:**
```c
#include <pio.h>
long pio_fseek(int fh, long pos, int from_where);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `fh` | File handle of the file to move position |
| `pos` | Position to move, relative to base |
| `from_where` | Specifies the base for movement |

**Description:**
Moves the read/write position of the file specified by `fh` to the position specified by `pos` relative to `from_where`.

`fh` must be a file handle returned from `pio_fopen()`.

`pos` specifies the relative position from base. Negative for positions before base (toward file start), positive for positions after base (toward file end), 0 for same as base.

Cannot move to positions before file start or after file end.

| from_where | Base Position | Definition |
|------------|---------------|------------|
| 0 | File start | PIO_SEEK_SET |
| 1 | Current read/write position | PIO_SEEK_CUR |
| 2 | File end | PIO_SEEK_END |

**Return Value:**
- On success: Returns the position after movement as absolute position from file start. This is a non-negative number (including 0).
- On failure: Returns a negative error code.

---

### 2.6 Open File - pio_fopen

**Format:**
```c
#include <pio.h>
int pio_fopen(char *file, char *mode);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `file` | Pointer to filename string to open |
| `mode` | Pointer to string indicating open mode |

**Description:**
Opens the file specified by `file` according to the mode specified by `mode`.

`file` specifies a filename on the host machine's MS-DOS. The filename can include drive name and path name, such as `"C:\\FXGA\\TESTFILE.DAT"`. (In C, use `\\` to represent `\` in strings)

`mode` specifies read, write, update write, append write, or new file write:

| Mode | Description |
|------|-------------|
| r | Open for reading only. Cannot write. Error if file does not exist. |
| w | Open for new write. Cannot read. If file exists, existing content is discarded. |
| a | Open for append write. Cannot read. If file exists, write position moves to end after open. If file doesn't exist, creates new file. |
| r+ | Open existing file for update. Both read and write possible. Error if file does not exist. |
| w+ | Open for new write. If file exists, existing content is discarded. |
| a+ | Open for append write. If file exists, write position moves to end after open. If file doesn't exist, creates new file. |

**Return Value:**
- On success: Returns file handle.
- On failure: Returns negative error code.

---

### 2.7 Close File - pio_fclose

**Format:**
```c
#include <pio.h>
void pio_fclose(int fh);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `fh` | File handle of the file to close |

**Description:**
Closes the file specified by `fh` and ends file usage.

`fh` must be a file handle returned from `pio_fopen()`.

When file read/write is complete, always close the file. If not closed, the open file cannot be used by other programs, and written content may be lost or the file itself may be lost.

**Return Value:** None

---

### 2.8 Display Character - pio_putchar

**Format:**
```c
#include <pio.h>
void pio_putchar(int c);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `c` | Character to display |

**Description:**
Displays character `c` on the host machine screen.

To create a new line, two characters `'\r'` (0x0D) and `'\n'` (0x0A) must be displayed consecutively.

**Return Value:** None

---

### 2.9 Display String - pio_putstr

**Format:**
```c
#include <pio.h>
void pio_putstr(char *str);
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `str` | Pointer to string to display |

**Description:**
Displays string `str` on the host machine screen.

The null terminator `'\0'` (0x00) at the end of the string is not displayed.

To create a new line, include `"\r\n"` (0x0D, 0x0A) in the string.

**Return Value:** None

---

### 2.10 Key Input - pio_getchar

**Format:**
```c
#include <pio.h>
int pio_getchar(void);
```

**Parameters:** None

**Description:**
Inputs one character from the host machine keyboard. The function does not return until a key is pressed on the host machine keyboard.

CTRL+B and CTRL+C cannot be input.

**Return Value:**
Returns the character input from the host machine keyboard. Since CTRL+B and CTRL+C cannot be input, 0x02 and 0x03 are never returned.

---

### 2.11 Get Host Machine Error Code - pio_geterror

**Format:**
```c
#include <pio.h>
int pio_geterror(void);
```

**Parameters:** None

**Description:**
Gets the error code of errors that occurred on the host machine. When using the PIO library, errors may occur on the host machine's MS-DOS. This function can check what error occurred in MS-DOS.

**Return Value:**
Returns the host machine error code:

| Error Code | Meaning |
|------------|---------|
| 0x01 | Invalid function code or parameter |
| 0x02 | File not found |
| 0x03 | Path not found |
| 0x04 | Cannot open more files |
| 0x05 | Access denied |
| 0x06 | Invalid file handle |
| 0x07 | Memory block corrupted |
| 0x08 | Insufficient memory |
| 0x09 | Invalid memory block specification |
| 0x0A | Invalid MS-DOS environment |
| 0x0B | Invalid format |
| 0x0C | Invalid access code |
| 0x0D | Invalid data |
| 0x0E | Reserved (unused) |
| 0x0F | Invalid drive name |
| 0x10 | Cannot delete current directory |
| 0x11 | Not the same device |
| 0x12 | No more files |
| 0x13 | Write protected |
| 0x14 | Bad disk |
| 0x15 | Drive not ready |
| 0x16 | Invalid disk command |
| 0x17 | CRC error (bad sector) |
| 0x18 | Invalid disk data length |
| 0x19 | Cannot seek |
| 0x1A | Non-MS-DOS disk |
| 0x1B | Sector not found |
| 0x1C | Out of paper |
| 0x1D | Write failed |
| 0x1E | Read failed |
| 0x1F | Other general failure |
| 0x20 | Sharing violation |
| 0x21 | File locked |
| 0x22 | Invalid disk |
| 0x23 | FCB unavailable |
| 0x50 | File already exists |
| 0x52 | Cannot create |
| 0x53 | MS-DOS INT 24H failed |
| 0x57 | Invalid parameter |
| 0x58 | Network write failed |

(Additional network-related error codes from 0x32-0x5B are also defined)

---

## Copyright and Trademarks

- PIOLIB.A and PIOLIB.TXT (hereinafter "this software") are part of the PC-FXGA software development tools. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from making inquiries.

- When using this software, please read the "Software Terms of Use" carefully.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
