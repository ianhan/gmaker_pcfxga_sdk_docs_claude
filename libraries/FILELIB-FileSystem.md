# FILELIB.A - File System Library Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**FILELIB.A Documentation**

NEC Home Electronics, Ltd.
May 30, 1995

---

## Table of Contents

- [Chapter 1: Backup File Management Library Overview](#chapter-1-backup-file-management-library-overview)
  - [1.1 Notes on File Management](#11-notes-on-file-management)
- [Chapter 2: File Access Functions](#chapter-2-file-access-functions)
- [Chapter 3: Built-in SRAM Handling](#chapter-3-built-in-sram-handling)
- [Chapter 4: External Card Handling](#chapter-4-external-card-handling)

---

## Chapter 1: Backup File Management Library Overview

The file management method provided by this library is basically based on MS-DOS compatible FAT management. Standard internal memory (SRAM) file system and external card file system are provided.

When these file systems are added, they can be handled using the standard function group.

### 1.1 Notes on File Management

The DOS-compatible file system kernel allows MS-DOS equivalent file management, but there are differences from MS-DOS as noted below:

1. **Recognized Filename Length**
   MS-DOS recognizes main filename 8 characters + extension 3 characters, but this file system recognizes main filename 18 characters + extension 3 characters. Main filename and extension are separated by '.'. All 21 characters are compared during file existence check and search.

2. **Characters Usable in Filenames**
   Symbols ($&#%`'@_^(){}~!), alphabetic characters, numbers, single-byte katakana, and kanji (SJIS) can be used.

3. **Uppercase and Lowercase Distinction**
   Uppercase and lowercase letters are treated as different characters. Attempting to operate on an uppercase file with a lowercase filename (or vice versa) will treat them as different filenames and fail to operate on the target file.

4. **Path Separator**
   The path separator is `/` (0x2F), not `\` (0x5C). Note that `\` is not a separator.

5. **Drive Name Concept**
   This file system has no concept of drive names. The accessed media is switched by path position, not drive name.

6. **Read-Only Attribute**
   This file system has no concept of read-only attribute. While MS-DOS prevents writing to files/directories with read-only attribute, this file system ignores read-only attribute and allows writing/deletion.

---

## Chapter 2: File Access Functions

### 2.1 Initialize File System and Mount Standard Devices - fsys_init

**Format:**
```c
#include <fsys.h>
#include <syswork.h>

int fsys_init(unsigned char *heap_start, unsigned char *heap_end, int (*err_trap)());
```

**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `heap_start` | Heap area start pointer (typically `_E_stk_bss`) |
| `heap_end` | Heap area end pointer + 1 (typically `MEMEND + 1`) |
| `err_trap` | Pointer to error handling function |

**Description:**
Performs file system initialization, internal date initialization, and standard device mounting.

- File system initialization also initializes the heap area used internally
- Internal date is initialized to "no date" (January 0, 1980, 00:00:00)
- Internal date is used for volume name creation date and directory creation date

Standard devices mounted:

| Device Name | Access Path | Target Hardware | PC-FXGA Emulation DOS Filename |
|-------------|-------------|-----------------|-------------------------------|
| /DOS/SRAM/ | /SRAM | Internal memory | PCFXBACK.RAM |
| /DOS/CARD/ | /CARD | External card | PCFXCARD.RAM |

**Error Handler Function Format:**
```c
int err_trap(int function, DPB *dpb_ptr, int err_code);
```

| Function Value | Description |
|----------------|-------------|
| IO_READ | During read |
| IO_WRITE | During write |
| IO_CHECK | During I/O check (before read, before continued write) |
| IO_CTRL | During direct control (fsys_ctrl issued) |
| IO_WCHECK | Error occurred during check (before first write) |

Error handler return values:
- 0: Ignore error
- -1: Retry
- Negative number (other than -1): Treat as error

**Return Value:**
- 0: Success
- Negative: Error code

---

### 2.2 Mount New File System - fsys_mount

**Format:**
```c
#include <fsys.h>
int fsys_mount(unsigned char *path, FSYS *fsys);
```

**Description:**
Used within device driver initialization routines to register a file system pointer as the driver for accessing files under the specified path name. (Not normally used in applications)

---

### 2.3 Direct Interface with Mounted Driver - fsys_ctrl

**Format:**
```c
#include <fsys.h>
int fsys_ctrl(unsigned char *path, int no, unsigned char *bf, int len);
```

**Description:**
Requests execution of the specified interface to the driver handling the specified path name. Processing details are arbitrarily determined by each device driver.

For standard devices /SRAM and /CARD:

| Call | Description |
|------|-------------|
| `fsys_ctrl("/SRAM", CTRL_IPLREAD, buf, len)` | Read IPL record (first 1 record) |
| `fsys_ctrl("/SRAM", CTRL_IPLWRITE, buf, len)` | Write IPL record |
| `fsys_ctrl("/SRAM", CTRL_BPBGET, &buf, 0)` | Read BIOS parameters |
| `fsys_ctrl("/SRAM", CTRL_BPBSET, &buf, 0)` | Write BIOS parameters |
| `fsys_ctrl("/SRAM", CTRL_GETSTAT, NULL, 0)` | Get device status |

---

### 2.4 Get File System Pointer - fsys_getfsys

**Format:**
```c
#include <fsys.h>
FSYS *fsys_getfsys(unsigned char *path);
```

**Description:**
Use when checking if a device driver is mounted for the specified path name.

**Return Value:**
- On success: File system pointer
- On failure: 0

---

### 2.5 Format File System - fsys_format

**Format:**
```c
#include <fsys.h>
int fsys_format(unsigned char *path, unsigned char *fmt_id);
```

**Description:**
Executes format on the file system mounted at the specified path. All existing data is erased. Physical format is not performed.

`fmt_id` must be the string `"FSYS_FORMAT_OK"` to prevent accidental formatting.

---

### 2.6 Get File System Free Space - fsys_diskfree

**Format:**
```c
#include <fsys.h>
long fsys_diskfree(unsigned char *path);
```

**Return Value:**
Returns free space in bytes for the file system managing files accessed via the specified path.

---

### 2.7 Get Logical Block Size - fsys_getblocks

**Format:**
```c
#include <fsys.h>
long fsys_getblocks(unsigned char *path);
```

**Description:**
Returns the minimum unit of space consumed when a file is created. This is the size consumed when creating a 1-byte file.

**Note:** When creating multiple files, calculate consumed bytes as:
```
(File Size / Logical Block Size + 1) * Logical Block Size = Consumed Bytes
```

---

### 2.8 Open File - fsys_open

**Format:**
```c
#include <fsys.h>
int fsys_open(unsigned char *path, int mode);
```

**Mode Values:**

| Mode | Description |
|------|-------------|
| O_READ | Open for reading |
| O_WRITE | Open for writing |
| O_APPEND | Open for append writing. Seeks to end after open. |
| O_CREAT | Create new if doesn't exist. Use with O_WRITE. |
| O_TRUNC | Discard existing content. Use with O_WRITE. |
| O_EXCL | Error if already exists. Use with O_WRITE. |

**Important:** When creating new files, always create a dedicated directory and create files inside it. Do not create files in the root directory - files in root cannot be maintained by the built-in "File Maintenance" in ROM.

---

### 2.9 Read Data from File - fsys_read

**Format:**
```c
#include <fsys.h>
int fsys_read(int hnd, unsigned char *bf, int length);
```

**Return Value:**
- On success: Returns bytes read (same as requested)
- On error: Returns different value than requested bytes
- At end of file: Returns 0

---

### 2.10 Write Data to File - fsys_write

**Format:**
```c
#include <fsys.h>
int fsys_write(int hnd, unsigned char *bf, int length);
```

**Note:** To truncate an existing file, seek to the truncation position and write 0 length.

---

### 2.11 Move File Pointer - fsys_seek

**Format:**
```c
#include <fsys.h>
long fsys_seek(int hnd, long offset, int base);
```

**Base Values:**

| Value | Description | Definition |
|-------|-------------|------------|
| 0 | From file start | SEEK_SET |
| 1 | From current position | SEEK_CUR |
| 2 | From file end | SEEK_END |

---

### 2.12 Set/Read File Modification Date - fsys_htime

**Format:**
```c
#include <fsys.h>
long fsys_htime(int hnd, long time);
```

**Time Format (32-bit):**

| Bits | Content |
|------|---------|
| 31-25 | Year - 1980 |
| 24-21 | Month |
| 20-16 | Day |
| 15-11 | Hour |
| 10-5 | Minute |
| 4-0 | Second / 2 |

Pass -1 to read current modification time. Other values set the modification time.

---

### 2.13 Close File - fsys_close

**Format:**
```c
#include <fsys.h>
int fsys_close(int hnd);
```

---

### 2.14 Delete File - fsys_delete

**Format:**
```c
#include <fsys.h>
int fsys_delete(unsigned char *path);
```

**Note:** Cannot delete directories.

---

### 2.15 Rename File - fsys_rename

**Format:**
```c
#include <fsys.h>
int fsys_rename(unsigned char *old_path, unsigned char *new_name);
```

**Note:** `new_name` must be filename only without path. Cannot move to different directory.

---

### 2.16 Create Directory - fsys_mkdir

**Format:**
```c
#include <fsys.h>
int fsys_mkdir(unsigned char *path);
```

**Important:**
- Do not create subdirectories inside directories - always create directories in root
- Directory names are 18 characters max + 3-character extension
- Extension must be your assigned "Manufacturer ID" (e.g., `GAME01.HUD`)
- For freeware, the special ID `FSW` can be used
- Master approval requires correct manufacturer ID extension

---

### 2.17 Delete Directory - fsys_rmdir

**Format:**
```c
#include <fsys.h>
int fsys_rmdir(unsigned char *path);
```

**Note:** Directory must be empty and not be current directory.

---

### 2.18-2.19 Change/Get Current Directory

```c
int fsys_chdir(unsigned char *path);
int fsys_curdir(unsigned char *buff);  // buff must be 128 bytes
```

---

### 2.20-2.22 File Search Functions

```c
int fsys_ffiles(FILESBF *bf, unsigned char *path);  // Start search
int fsys_nfiles(FILESBF *bf);                        // Continue search
int fsys_efiles(FILESBF *bf);                        // End search
```

**FILESBF Structure:**
```c
typedef struct filesbf {
    int fsys_flg;           /* System reserved */
    FSYS *fsysp;            /* Pointer to corresponding driver */
    unsigned char temp[64]; /* System reserved */
    long fsize;             /* File size (0 for DIR/VOL) */
    long ftime;             /* Creation date/time */
    int atr;                /* File attribute */
    unsigned char path[128];/* Path + 0 + Filename + 0 */
    unsigned char *name;    /* Pointer to filename */
    unsigned char *upath;   /* Pointer to user path */
    int name_max;           /* Maximum name length */
} FILESBF;
```

Wildcards `*` and `?` can be used in path.

---

### 2.23 Set/Read System Internal Date - fsys_datetime

**Format:**
```c
#include <fsys.h>
long fsys_datetime(long time);
```

**Description:**
Pass -1 to read current date. Other values set the internal date used for file/directory creation timestamps.

After `fsys_init()`, internal date is "no date". Applications should set an appropriate date (e.g., release date) before creating files or directories.

---

## Chapter 3: Built-in SRAM Handling

Capacity: 32K bytes. First 1 sector is reserved.

| Specification | Value |
|---------------|-------|
| Bytes per sector | 128 bytes |
| Sectors per FAT | 1 sector |
| Logical block size | 128 bytes |
| FAT sectors | 3 sectors |
| Root directory entries | 64 entries |
| Root directory sectors | 16 sectors |
| Data/file directory area | 236 blocks, 30,208 bytes |

---

## Chapter 4: External Card Handling

Maximum capacity: 8M bytes. Supports 7 sizes: 8M, 4M, 2M, 1M, 512K, 256K, 128K bytes.

### 4.1 8M Byte Card

| Specification | Value |
|---------------|-------|
| Bytes per sector | 128 bytes |
| Sectors per FAT entry | 8 sectors |
| Logical block size | 1,024 bytes |
| FAT sectors | 128 sectors |
| Root directory entries | 252 entries |
| Root directory sectors | 63 sectors |
| Data/file directory area | 8,168 blocks, 8,364,032 bytes |

### 4.2-4.7 Other Card Sizes

Similar specifications apply for 4M, 2M, 1M, 512K, 256K, and 128K byte cards with proportionally scaled parameters.

---

## Copyright and Trademarks

- FILELIB.A and FILELIB.TXT (hereinafter "this software") are part of the PC-FXGA software development tools. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from making inquiries.

- When using this software, please read the "Software Terms of Use" carefully.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
