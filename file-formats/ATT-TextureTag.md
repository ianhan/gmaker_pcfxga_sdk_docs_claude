# ATT File Format Specification

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**ATT File Format Documentation**

NEC Home Electronics Co., Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: ATT File Overview](#chapter-1-att-file-overview)
- [Chapter 2: ATT File Format](#chapter-2-att-file-format)
- [Chapter 3: Sample Example](#chapter-3-sample-example)

---

## Chapter 1: ATT File Overview

The ATT file is used together with AGD files and others to control texture data on 3D model data handled by the HuC6273. It is also useful when downloading image data or examining the contents of AID files.

The ATT file is an ASCII file and can be edited with any text editor.

---

## Chapter 2: ATT File Format

In an ATT file, information for each image data must be described within a single line. However, it is possible to list information for multiple image data in the same file.

The format is as follows:

```
<id> <BNK> <X> <Y> <Xsize> <Ysize> <texture name> <filename> #<comment>
```

### Format Rules

- Lines starting with `#` are treated as comments
- All elements except comments must be specified
- `<id>`, `<BNK>`, `<X>`, `<Y>`, `<Xsize>`, `<Ysize>` are written as positive decimal integers (0-65535)
- `<texture name>` and `<filename>` must be ASCII strings without spaces/tabs (16 characters or less including trailing '\0')
- Only `<texture name>` can include spaces/tabs if enclosed in double quotes (e.g., "Clouds Texture")
- Each element is separated by one or more spaces/tabs
- One image data entry cannot span multiple lines

### Field Descriptions

| Field | Description |
|-------|-------------|
| `id` | **Texture ID** - AGD data references texture data using this management number. Avoid duplicate numbers. Behavior is not guaranteed if duplicate numbers exist. |
| `BNK` | **Bank Number** - The texture buffer bank number where the image data should be stored. |
| `X` | **X coordinate of image data within bank** - Uses the left edge of image data as reference. (Usually 255 or less) |
| `Y` | **Y coordinate of image data within bank** - Uses the top edge of image data as reference. (Usually 255 or less) |
| `Xsize` | **Horizontal size of image data** |
| `Ysize` | **Vertical size of image data** |
| `texture name` | **Texture name** |
| `filename` | **AID filename** |
| `comment` | **Comment** - Not used by the tool suite. |

---

## Chapter 3: Sample Example

```
###########################################################################
#  Aurora Texture Tag File <Sample>
###########################################################################
#<id> <BNK> <X> <Y> <Xsize> <Ysize> <txt name> <filename> #<comment>
0      0    128 128   64   64       tree       tree.aid   # Tree texture
1      0      0   0  128   64       rock1      rock.aid   # Black rock texture
2      1      0   0  128   64       rock2      rock.aid   # White rock texture
3      2      0   0  128   64    "sample tex" rock.aid   # White rock texture
```

---

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
