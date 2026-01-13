# FXLIB - Librarian

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**FXLIB.EXE (Ver.1.03)**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

1. [Librarian Overview](#chapter-1-librarian-overview)
2. [Usage Syntax](#chapter-2-usage-syntax)
3. [Switch Usage](#chapter-3-switch-usage)
4. [Error Messages](#chapter-4-error-messages)

---

## Chapter 1: Librarian Overview

Program development is often divided into functional modules, resulting in many object files being created during the process of building a single executable program. A library file is a file that groups multiple object files by function. Library files can be used with the linker just like regular object files.

The librarian maintains these library files.

---

## Chapter 2: Usage Syntax

### Name

fxlib - Librarian

### Syntax

```
fxlib [switches] library_file [object_file...]
```

### Description

The librarian performs three main operations:

#### (1) Object Registration/Update
Registers object files specified on the command line or in a command file into the library file in the specified order. Also updates already registered object files.

#### (2) Object Extraction
Extracts object files specified on the command line or in a command file from the library file.

#### (3) Object Deletion
Deletes object files specified on the command line or in a command file from the library file.

### Switches

Multiple object files can be specified. If an incorrect switch is specified, the following usage message is displayed:

```
FXLIB
Usage: fxlib [options] lib_file [file...]
        @xxx    indirect file
        -d      delete
        -e      extract all
        -x      extract
        -m      move to archive
        -r      update(default)
        -u      update only newer
        -t      show object file list
        -p      show public symbol list
        -V      show version
        -v      verbose mode
```

### Filenames

- Library filenames conventionally use the `.a` suffix
- Object filenames use the `.o` suffix
- When `.a` or `.o` is omitted from command line or indirect file, the suffix is automatically appended

### Library File Structure

```
+-----------------------------------+
|    File Header                    |
|    Module Header 1                |
|           :                       |
|    Module Header n                |
|    Public Symbol String           |
|    Object Module 1                |
|           :                       |
|    Object Module n                |
+-----------------------------------+
```

| Component | Description |
|-----------|-------------|
| File Header | File identification header and other info |
| Module Header | Information about object modules |
| Public Symbol String | List of public symbol strings |
| Object Module | Object file image |
| Object File | File output by assembler. Maximum object filename length: 32 characters |

---

## Chapter 3: Switch Usage

### 1) Indirect File Specification

An indirect file is a text file containing options and filenames, allowing long command line specifications to be simplified.

```
@filename
```

**Example:**

If `foo.ind` contains:
```
-r foo.a foo1.o foo2.o foo3.o foo4.o foo5.o foo6.o foo7.o foo8.o
```

Then `fxlib @foo.ind` is equivalent to:
```
fxlib -r foo.a foo1.o foo2.o foo3.o foo4.o foo5.o foo6.o foo7.o foo8.o
```

### 2) Delete Object from Library

Deletes specified object files from the library file.

```
-d
```

**Example:**
```
fxlib -d foo.a foo4.o
```
Deletes object file `foo4.o` from library file `foo.a`.

### 3) Extract All Objects from Library

Extracts all object files registered in the library file.

```
-e
```

**Example:**
```
fxlib -e foo.a
```
Extracts all object files registered in library file `foo.a`.

### 4) Extract Specified Objects from Library

Extracts specified object files from the library file.

```
-x
```

**Example:**
```
fxlib -x foo.a bar.o poi.o
```
Extracts object files `bar.o` and `poi.o` from library file `foo.a`.

### 5) Move Object Files to Library

Moves object files to the library file. After registration, the original object files are deleted.

```
-m
```

**Example:**
```
fxlib -m foobar.a fb1.o
```
Moves object file `fb1.o` to library file `foobar.a`. After registration, `fb1.o` is deleted.

### 6) Register Object Files in Library

Registers object files in the library file. Overwrites objects with the same name already in the library. This is the default operation when no option is specified.

```
-r
```

**Example:**
```
fxlib -r foo.a foo.o
```
Registers object file `foo.o` in library file `foo.a`.
Same as: `fxlib foo.a foo.o`

### 7) Register Newer Object Files in Library

Registers object files in the library file only if they are newer. If an object with the same name exists in the library, it is overwritten only if the timestamp is newer. If timestamps are equal or the new file is older, no action is taken.

```
-u
```

**Example:**
```
fxlib -u foo.a foo.o
```
Registers object file `foo.o` in library file `foo.a` (if newer).

### 8) List Objects in Library

Displays a list of object files registered in the library file.

```
-t
```

**Example:**
```
fxlib -t foo.a
```

### 9) List Public Symbols

Displays a list of public symbols from object files registered in the library file.

```
-p
```

**Example:**
```
fxlib -p foo.a
foo_entry
foo1
foo2
```

### 10) Display Version

Displays the librarian version. Normally, title and version are not displayed.

```
-V
```

### 11) Verbose Mode

Displays detailed librarian operation information.

```
-v
```

**Example 1:**
```
fxlib -vu foo.a foo.o bar.o
bar.o is same or older
update foo.o
```

**Example 2:**
```
fxlib -vd foo.a foo.o
delete foo.o
```

**Example 3:**
```
fxlib -vx foo.a foo.o bar.o
extract foo.o
extract bar.o
```

---

## Chapter 4: Error Messages

| Error Message | Meaning |
|--------------|---------|
| illegal switch -? | Invalid switch |
| too few arguments. | Not enough arguments |
| cannot open ~ | Cannot open ~ |
| ~ is not HuLIB file. | ~ is not a library file |
| ~ is not HuOBJ file. | ~ is not an object file |
| ~ has only 1 object file. | ~ has only 1 object file registered |
| ~: cannot delete all contents. | Cannot delete all contents of ~ |
| ~: name is too long. | ~ name is too long |

---

## Copyright and Trademarks

- FXLIB.EXE and FXLIB.TXT (hereinafter referred to as "this software") are part of the software development tools for PC-FXGA. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any direct or indirect damages resulting from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions regarding the operation methods, technical content, or other inquiries about this software. Please refrain from making inquiries.

- Please read the "Software Terms of Use" carefully before using this software.

- The copyright of this software is held by Hudson Soft Co., Ltd.

MS-DOS is a registered trademark of Microsoft Corporation, USA.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
