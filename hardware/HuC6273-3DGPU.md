# HuC6273 2D/3D Graphics Processor - Part 1: Overview

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver.1.1)
### Device: HuC6273 Documentation

**NEC Home Electronics, Ltd.**
**May 30, 1996**

---

## Table of Contents

### [Chapter 1: Feature Overview](#chapter-1-feature-overview)
- [1.1 Introduction](#11-introduction)
  - [1.1.1 Basic Performance](#111-basic-performance)
  - [1.1.2 Block Diagram](#112-block-diagram)
- [1.2 3D Graphics Processing Functions](#12-3d-graphics-processing-functions)
  - [1.2.1 3D Graphics Flow](#121-3d-graphics-flow)
  - [1.2.2 Coordinate Systems](#122-coordinate-systems)
  - [1.2.3 Coordinate Transformation](#123-coordinate-transformation)
  - [1.2.4 Polygon Rejection and Clipping](#124-polygon-rejection-and-clipping)
    - [1.2.4.1 Rejection](#1241-rejection)
    - [1.2.4.2 X,Y Clipping](#1242-xy-clipping)
    - [1.2.4.3 Z Clipping](#1243-z-clipping)
  - [1.2.5 Lighting Calculation](#125-lighting-calculation)
  - [1.2.6 HuC6273 Fixed-Point Format](#126-huc6273-fixed-point-format)
  - [1.2.7 Matrix Calculation Functions](#127-matrix-calculation-functions)
  - [1.2.8 3D Primitives](#128-3d-primitives)
  - [1.2.9 Shading](#129-shading)
    - [1.2.9.1 How to Specify Color Information](#1291-how-to-specify-color-information)
    - [1.2.9.2 How to Specify Normals](#1292-how-to-specify-normals)
- [1.3 Color Modes](#13-color-modes)
  - [1.3.1 I-C Color Mode](#131-i-c-color-mode)
  - [1.3.2 Index Color Mode](#132-index-color-mode)
- [1.4 Buffer Formats](#14-buffer-formats)
  - [1.4.1 Display Size](#141-display-size)
  - [1.4.2 Display Buffer](#142-display-buffer)
    - [1.4.2.1 Display Plane](#1421-display-plane)
    - [1.4.2.2 Overlay Plane](#1422-overlay-plane)
    - [1.4.2.3 Collision Detection Bit Plane](#1423-collision-detection-bit-plane)
    - [1.4.2.4 Pixel Valid Flag Plane](#1424-pixel-valid-flag-plane)
    - [1.4.2.5 Dither Random Plane](#1425-dither-random-plane)
  - [1.4.3 Z Buffer](#143-z-buffer)
  - [1.4.4 Texture Buffer](#144-texture-buffer)
- [1.5 About Commands](#15-about-commands)
- [1.6 Per-Pixel Processing](#16-per-pixel-processing)
  - [1.6.1 Normal Drawing Mode](#161-normal-drawing-mode)
  - [1.6.2 Shadow Mode](#162-shadow-mode)
  - [1.6.3 Fog Mode](#163-fog-mode)
  - [1.6.4 Reverse Fog Mode](#164-reverse-fog-mode)
  - [1.6.5 Texture Mapping](#165-texture-mapping)
  - [1.6.6 Mesh Drawing](#166-mesh-drawing)
  - [1.6.7 Flash Drawing](#167-flash-drawing)
- [1.7 Sprite Functions](#17-sprite-functions)
- [1.8 Command Macro Function](#18-command-macro-function)
- [1.9 Texture Buffer Direct Access Function](#19-texture-buffer-direct-access-function)
  - [1.9.1 Pack Mode](#191-pack-mode)
  - [1.9.2 Unpack Mode](#192-unpack-mode)
- [1.10 Display Buffer Clear Function](#110-display-buffer-clear-function)

---

## Chapter 1: Feature Overview

### 1.1 Introduction

The HuC6273 is a graphics processor with various functions necessary for 3D graphics, including coordinate transformation, lighting calculation, and texture mapping. It also has built-in sprite functions that enable various transformation displays.

The HuC6273 supports a logical space with 16-bit integer precision in the X, Y, and Z directions. It performs calculations such as rotation, scaling, and translation on 3D polygons placed within this space according to a given coordinate transformation matrix, converts them to device coordinates of 256x256, and draws them. It has a Z buffer and performs Z-buffer hidden surface removal in hardware.

Unless otherwise noted in this manual, the following terminology definitions apply:

| Term | Definition |
|------|------------|
| word | 16 bits |
| double word | 32 bits |

Additionally, the byte order within words is little-endian.

---

### 1.1.1 Basic Performance

#### 3D Drawing Primitives
- Triangle Strip
- Triangle List
- Polyline
- Line List

#### 3D Drawing Speed
- Maximum approximately 100,000 triangles/second

#### Buffer Sizes
| Buffer | Size |
|--------|------|
| Display plane | 256 x 256 x 12bit x 2 (double buffer) |
| Overlay plane | 256 x 256 x 2bit x 2 (double buffer) |
| Z Buffer | 256 x 256 x 16bit |
| Texture buffer | 256 x 256 x 9bit x 16 |

*Note: The display area of one screen is 256x240 or 320x200.*

#### Displayable Colors
- 512 colors (9-bit mode)

#### Shading Functions
- Flat Shading
- Pseudo-Gouraud Shading
- Texture Mapping

#### Lighting Calculation
- Hardware support for 1 ambient light and up to 2 directional lights (white light only)

#### Special Effects
- Shadow
- Fog
- Mesh

#### Sprite Functions
- Buffer-based sprite function
- No drawing count limit (maximum 2048 per invocation)
- No horizontal limit
- Rotation, scaling, and transformation possible

#### Other Functions
1. Fixed frame rate function (1/60 second to 1.07 seconds)
2. Coprocessor function as a matrix calculator
3. Command macro function to execute 3D drawing command lists placed in texture buffer
4. Direct access function to texture buffer memory
5. Hidden clear function to clear frame buffer without overhead
6. Clear with Texture (CWT) function to clear display buffer by copying from texture buffer
7. Display to Texture copy (DTT) function to transfer images generated in display buffer to texture buffer
8. Windowing function
9. Non-transparent pixel collision detection function
10. Raster detection function

#### Pixel Drawing Speed
| Mode | Speed |
|------|-------|
| 3D pixels with Z comparison | Approx. 5M pixels/second |
| Texture map 3D pixels (with or without Z comparison) | Approx. 5M pixels/second |
| 3D and 2D pixels without Z comparison | Approx. 10M pixels/second |

---

### 1.1.2 Block Diagram

The HuC6273 consists of the following major functional blocks:

```
+------------------+     +------------------+     +------------------+
|   Host CPU       |     |  Transform       |     |   Pixel          |
|   Interface      |---->|  Engine (TE)     |---->|   Engine (PE)    |
+------------------+     +------------------+     +------------------+
        |                        |                        |
        v                        v                        v
+------------------+     +------------------+     +------------------+
|  Command FIFO    |     |  Matrix          |     |  Rasterizer      |
+------------------+     |  Operations      |     +------------------+
                         +------------------+              |
                                                          v
                         +------------------+     +------------------+
                         |  Texture Buffer  |<--->|  Display Buffer  |
                         |  (16 banks)      |     |  + Z Buffer      |
                         +------------------+     +------------------+
                                                          |
                                                          v
                         +------------------+     +------------------+
                         |  Sprite Engine   |<----|  Video Output    |
                         +------------------+     +------------------+
```

**Figure 1.1: HuC6273 Block Diagram**

---

### 1.2 3D Graphics Processing Functions

#### 1.2.1 3D Graphics Flow

3D graphics processing consists of two main processes:

**Modeling**
The 3D object to be represented is constructed as data within the computer. The shape, dimensions, color, and surface light reflectance of the target object are converted to data. Typically, this process is performed with software called a 3D modeler. The 3D models created by these modelers are stored in the modeler's own internal format.

**Rendering**
The 3D object model created by the modeler is displayed on actual graphics hardware. Rendering processing is performed through cooperation between graphics libraries and graphics hardware.

1. **Coordinate Transformation and Lighting Calculation**
   This is the process of calculating where and how each polygon constituting the target object appears on the screen, adding effects such as viewpoint position, direction, and lighting. The HuC6273 processes most of this in hardware.

2. **Rasterization Processing**
   This is the process of generating pixels that make up each polygon and writing them to the display buffer.

---

#### 1.2.2 Coordinate Systems

3D graphics rendering is the process of generating an image on the screen of how an object represented by a model appears under certain conditions. It's easy to understand by imagining arranging a camera, lights, and objects in a photography studio. The object corresponds to the 3D model, the camera to the viewpoint, and the film to the display.

A coordinate system is needed as a reference for placing objects and determining camera positions. The HuC6273 uses the following 5 coordinate systems:

**1. Model Coordinate System (Body Coordinate System)**
The coordinate system used as a reference in modeling the target object. Modeling is performed in an independent coordinate system where the coordinate origin and axes are set at positions convenient for modeling each object. In the HuC6273, it is limited to the range: -1.0 < x < 1.0, -1.0 < y < 1.0, -1.0 < z < 1.0.

**2. World Coordinate System**
The coordinate system equivalent to the studio. It is a global coordinate system where objects defined in the model coordinate system are placed. The camera (viewpoint) and light sources are also placed in the world coordinate system.

**3. View Coordinate System (Eye Coordinate System)**
A coordinate system with the center of the projection plane as the origin and the line of sight direction as the Z-axis. Since the HuC6273 hardware corresponds to a camera, this is the coordinate system that serves as the reference for the external world for the HuC6273 hardware's internal processing.

**4. Normalized Screen Coordinate System**
Objects placed in the view coordinate system are projected onto a screen equivalent to the film surface. The normalized screen coordinate system is taken on this screen. It is a perspective-transformed coordinate system from the view coordinate system where distant objects appear smaller.

**5. Device Coordinate System**
A coordinate system taken to match the physical display buffer size and pixel addresses. The HuC6273's physical display buffer size is 256x256 or 320x200, with the top-left being (0,0) and the bottom-right being (255,255) or (319,199) respectively.

Objects defined in the model coordinate system during modeling are successively coordinate-transformed through the above coordinate systems and finally placed in the device coordinate system. This data is sent to rasterization processing, becomes pixel data, is written to the display buffer, and is displayed on the display.

---

### Coordinate System Diagrams

**Figure 1.2: Model Coordinate System**
```
       Y
       ^
       |
       |
       +------> X
      /
     /
    Z

Range: -1.0 to +1.0 for each axis
```

**Figure 1.3: World Coordinate System**
```
                    Y (up)
                    ^
                    |
    Object A        |        Object B
      [*]           |          [*]
                    |
   -----------------+----------------> X
                   /|
                  / |
                 /  |
                Z   |

    Light Source    Camera/Viewpoint
        [*]            [O]
```

**Figure 1.4: View Coordinate System**
```
              Y
              ^
              |
    +---------+---------+
    |         |         |
    |    Projection     |
    |      Plane        |
    +---------+---------+---> X
             /
            /
           Z (viewing direction)
```

**Figure 1.5: Normalized Screen Coordinate System**
```
    (0,0) +------------------+
          |                  |
          |    Screen        |
          |    Coordinates   |
          |                  |
          +------------------+ (1,1)

    With depth (Z) for hidden surface removal
```

---

## Copyright and Trademark Notice

- This technical document is part of the PC-FXGA software development tools. Please do not use this technical document for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft shall not be liable for any direct or indirect damages resulting from the use of this technical document.

- Hudson Soft does not directly answer questions regarding the contents of this technical document. Please refrain from inquiries.

- When using this technical document, please read the "Software Terms of Use" carefully.

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Part 2: Coordinate Transformation and Rendering

## 1.2.3 Coordinate Transformation

The coordinates of each polygon vertex defined in the model coordinate system are transformed to the device coordinate system. Coordinate transformation is represented by affine transformation using a 4x4 homogeneous matrix.

If the coordinates of a vertex in the model coordinate system are [xm, ym, zm] and the coordinates of that point in the view coordinate system are [xv, yv, zv], then:

```
[xv]       [xm]
[yv] = Mwv * Mmw * [ym]
[zv]       [zm]
[1]        [1]
```

Where:
- **Mmw** = Model to World transformation matrix
- **Mwv** = World to View transformation matrix

Furthermore, perspective transformation is performed to convert to normalized screen coordinate values [xs, ys, zs]. This perspective transformation is computed in the following 2 steps:

### Step 1: Homogeneous Division Preparation

```
[wx']      [xv]
[wy'] = Mp * [yv]
[wz']      [zv]
[w]        [1]
```

Where **Mp** is the perspective projection matrix.

### Step 2: Perspective Division

```
xs = wx' / w
ys = wy' / w
zs = wz' / w
```

The combined transformation from model coordinates to normalized screen coordinates can be expressed as:

```
M = Mwv * Mmw
```

This is the **Object Matrix** that the HuC6273 uses for coordinate transformation.

---

## 1.2.4 Polygon Rejection and Clipping

### 1.2.4.1 Rejection

Before expensive clipping calculations, polygons that are entirely outside the view frustum are quickly rejected. The HuC6273 performs the following rejection tests:

1. **View frustum rejection** - Polygons completely outside the viewing area
2. **Back-face culling** - Polygons facing away from the viewer (optional)
3. **Near/far plane rejection** - Polygons beyond the Z clipping range

### 1.2.4.2 X,Y Clipping

Polygons that partially intersect the screen boundaries are clipped to the visible region. The HuC6273 supports:

- Hardware clipping against a programmable window region
- Window defined by the **Window Clip Register**
- Clipping is performed after coordinate transformation

The window clip register defines:
- X minimum and maximum coordinates
- Y minimum and maximum coordinates

### 1.2.4.3 Z Clipping

Z clipping removes portions of polygons that are:
- Closer than the near clipping plane
- Farther than the far clipping plane

The Z range is defined in the TE (Transform Engine) control register.

---

## 1.2.5 Lighting Calculation

The HuC6273 supports hardware lighting calculation with:

- **1 Ambient Light** - Constant illumination applied uniformly
- **2 Directional Lights** - Parallel light sources (white light only)

### Lighting Model

The lighting equation used is:

```
I = Ia + Id1 * (N . L1) + Id2 * (N . L2)
```

Where:
- **I** = Final intensity
- **Ia** = Ambient intensity
- **Id1, Id2** = Directional light intensities
- **N** = Surface normal vector
- **L1, L2** = Light direction vectors
- **(N . L)** = Dot product (cosine of angle between normal and light)

### Light Coefficient Register

The light coefficients are stored in the **Light Coefficient Register**:
- Coefficients [0-4] control ambient and directional light contributions

### Light Vector Registers

Two light vectors can be programmed:
- **Light1 Vector** [3 components]
- **Light2 Vector** [3 components]

---

## 1.2.6 HuC6273 Fixed-Point Format

The HuC6273 uses several fixed-point number formats:

### 1.0.15 Format (16-bit)
```
Bit 15: Sign bit
Bits 14-0: Fractional part (15 bits)
Range: -1.0 to +0.999969...
```

### 1.8.7 Format (16-bit)
```
Bit 15: Sign bit
Bits 14-7: Integer part (8 bits)
Bits 6-0: Fractional part (7 bits)
Range: -256.0 to +255.9921875
```

### 8.8 Format (16-bit, unsigned)
```
Bits 15-8: Integer part (8 bits)
Bits 7-0: Fractional part (8 bits)
Range: 0.0 to 255.99609375
```

### Matrix Element Format

Object Matrix and Normal Matrix elements use **1.0.15** format for high precision in transformation calculations.

---

## 1.2.7 Matrix Calculation Functions

The HuC6273 includes hardware matrix calculation capabilities that can be used as a coprocessor:

### Supported Matrix Operations

1. **3x1 Matrix Multiplication** (1.0.15 format)
   - Vector transformation

2. **4x4 Matrix Multiplication** (1.0.15 format)
   - Full transformation matrix composition

3. **3x3 Matrix Multiplication** (1.0.15 format)
   - Rotation/scaling operations

4. **4x4 Matrix Multiplication** (1.8.7 format)
   - Extended range calculations

5. **3x3 Matrix Multiplication** (1.8.7 format)
   - Extended range rotation/scaling

### Matrix Registers

| Register | Description |
|----------|-------------|
| Object Matrix [4x4] | Main transformation matrix |
| Normal Matrix [3x3] | Normal vector transformation |
| Source Matrix [4x4] | Input matrix for operations |
| Result Register | Output of matrix operations |

### Matrix Copy Operations

The following copy operations are supported:
- Destination to Source
- Destination to Object
- Destination to Normal
- Destination to Result
- Source to Result
- Result to Source
- Destination to Light1 Vector
- Destination to Light2 Vector

---

## 1.2.8 3D Primitives

The HuC6273 supports the following 3D primitives:

### Triangle Strip
A series of connected triangles where each new vertex forms a triangle with the previous two vertices.

```
    V0----V2----V4
    |    / |    / |
    |   /  |   /  |
    |  /   |  /   |
    | /    | /    |
    V1----V3----V5

Triangles: (V0,V1,V2), (V2,V1,V3), (V2,V3,V4), (V4,V3,V5)...
```

### Triangle List
Individual triangles specified by groups of 3 vertices.

```
Triangle 1: V0, V1, V2
Triangle 2: V3, V4, V5
Triangle 3: V6, V7, V8
...
```

### Polyline
Connected line segments.

```
V0----V1----V2----V3----V4
```

### Line List
Individual line segments.

```
Line 1: V0 to V1
Line 2: V2 to V3
Line 3: V4 to V5
...
```

---

## 1.2.9 Shading

### 1.2.9.1 How to Specify Color Information

Colors can be specified in three ways:

**1. Vertex Color**
Each vertex has its own color. Colors are interpolated across the polygon surface (Gouraud shading effect).

**2. Facet Color**
One color is specified per polygon face. The entire polygon is drawn with this color (Flat shading).

**3. Default Color**
Uses the color set in the Default Color Register. Useful for drawing multiple primitives with the same color.

### 1.2.9.2 How to Specify Normals

Normals are used for lighting calculations:

**1. Vertex Normal**
Each vertex has its own normal vector. Lighting is calculated per-vertex and interpolated (smooth shading).

**2. Facet Normal**
One normal is specified per polygon face. Lighting is uniform across the polygon (flat shading).

**3. No Normal**
No lighting calculation is performed. The specified colors are used directly without modification.

### Shading Modes Summary

| Color Type | Normal Type | Result |
|------------|-------------|--------|
| Vertex Color | No Normal | Colors interpolated, no lighting |
| Vertex Color | Vertex Normal | Full Gouraud shading |
| Facet Color | Facet Normal | Flat shading with lighting |
| Texture Map | No Normal | Texture mapping without lighting |
| Texture Map | Vertex Normal | Texture mapping with lighting |
| Texture Map | Facet Normal | Texture mapping with flat lighting |
| Default Color | No Normal | Solid color, no lighting |
| Default Color | Vertex Normal | Solid color with smooth lighting |
| Default Color | Facet Normal | Solid color with flat lighting |

---

## Coordinate Transformation Pipeline Summary

```
Model Coordinates
      |
      v
[Object Matrix 4x4] ---> Mmw * Mwv combined
      |
      v
View Coordinates
      |
      v
[Perspective Division]
      |
      v
Normalized Screen Coordinates
      |
      v
[Window Scaling]
      |
      v
Device Coordinates (256x256 or 320x200)
      |
      v
[Clipping & Rasterization]
      |
      v
Display Buffer
```

---

## Important Notes

1. The Object Matrix must be set before issuing drawing commands
2. The Normal Matrix should be the upper-left 3x3 of the inverse-transpose of the Object Matrix for correct lighting
3. All matrix operations use fixed-point arithmetic - watch for overflow
4. Coordinate values outside the -1.0 to +1.0 range in model space will cause incorrect results

---

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Part 3: Color Modes and Buffers

## 1.3 Color Modes

The following color format modes are supported. However, there are restrictions on mixing them within a single application (because the HuC6261 color palette is shared between both modes).

1. **9-bit I-C Color Mode**
2. **9-bit Index Color Mode**

---

## 1.3.1 I-C Color Mode

Inside the HuC6273, color data is always handled as 12-bit data. The color data is divided into a 6-bit color specification field (C field) and a 6-bit intensity specification field (I field). In 9-bit I-C color mode, 9 bits of these 12 bits are output.

Which fields are output and how many bits are specified by the **PE IC Mask Register**. The color specification field can be set from 6 to 3 bits, and the intensity specification field can be set from 6 to 3 bits. However, the sum of both fields is always 9 bits.

This function allows you to:
- Reduce the number of colors and increase intensity resolution
- Increase the number of colors and reduce intensity resolution

To set I-C Color Mode:
- TE control register: ICM = 1
- PE control register: C12M = 0

### I-C Color Mode Formats

#### I=6, C=3 Mode (6 bits intensity, 3 bits color)
```
Bit:  11  10  9   8   7   6   5   4   3   2   1   0
     +---+---+---+---+---+---+---+---+---+---+---+---+
     |     I Field (6 bits)      | 0 | 0 | 0 | C (3)|
     +---+---+---+---+---+---+---+---+---+---+---+---+
```
- 64 intensity levels
- 8 colors

#### I=5, C=4 Mode (5 bits intensity, 4 bits color)
```
Bit:  11  10  9   8   7   6   5   4   3   2   1   0
     +---+---+---+---+---+---+---+---+---+---+---+---+
     |   I Field (5 bits)    | 0 | 0 | 0 | C (4 bits)|
     +---+---+---+---+---+---+---+---+---+---+---+---+
```
- 32 intensity levels
- 16 colors

#### I=4, C=5 Mode (4 bits intensity, 5 bits color)
```
Bit:  11  10  9   8   7   6   5   4   3   2   1   0
     +---+---+---+---+---+---+---+---+---+---+---+---+
     | I Field (4) | 0 | 0 | 0 |   C Field (5 bits)  |
     +---+---+---+---+---+---+---+---+---+---+---+---+
```
- 16 intensity levels
- 32 colors

#### I=3, C=6 Mode (3 bits intensity, 6 bits color)
```
Bit:  11  10  9   8   7   6   5   4   3   2   1   0
     +---+---+---+---+---+---+---+---+---+---+---+---+
     |I (3)| 0 | 0 | 0 |      C Field (6 bits)       |
     +---+---+---+---+---+---+---+---+---+---+---+---+
```
- 8 intensity levels
- 64 colors

---

## 1.3.2 Index Color Mode

In Index Color Mode, the 9-bit color value is used as an index into a color lookup table (CLUT). This provides:
- 512 possible index values
- Each index maps to a full color through the HuC6261's palette

To set Index Color Mode:
- TE control register: ICM = 0
- PE control register: C12M = 0

---

## 1.4 Buffer Formats

### 1.4.1 Display Size

The HuC6273 supports two display modes:

| Mode | Resolution | Aspect |
|------|------------|--------|
| Mode 0 | 256 x 240 | 4:3 (standard) |
| Mode 1 | 320 x 200 | 16:10 (wide) |

The display mode is set in the **PE Control Register: WDM** bit.

---

### 1.4.2 Display Buffer

The display buffer consists of multiple planes that are combined for final output:

#### 1.4.2.1 Display Plane

- **Size**: 256 x 256 x 12 bits x 2 (double buffer)
- **Purpose**: Main graphics output
- Contains the rendered 3D graphics and 2D sprites
- Double buffering allows smooth animation

#### 1.4.2.2 Overlay Plane

- **Size**: 256 x 256 x 2 bits x 2 (double buffer)
- **Purpose**: Overlay graphics layer
- Can be used for:
  - Status displays
  - HUD elements
  - Fog/atmospheric effects
- Overlay colors are defined by the **Overlay LUT** (4 colors)

#### 1.4.2.3 Collision Detection Bit Plane

- **Size**: 2 bits per pixel
- **Purpose**: Hardware collision detection
- Sprites can be configured to:
  - Set collision bits when drawn
  - Check collision bits before drawing
- Results are reported in the **CD Result Registers**

#### 1.4.2.4 Pixel Valid Flag Plane (PVLD)

- **Size**: 2 bits per pixel
- **Purpose**: Track which pixels have been drawn
- Used for:
  - Hidden clear mode optimization
  - Selective buffer clearing
- PVLD bits can be set/cleared through the PE Mask Register

#### 1.4.2.5 Dither Random Plane

- **Purpose**: Dithering for color quantization
- Helps reduce banding artifacts when converting from internal 12-bit color to 9-bit output

---

### Display Buffer Bit Layout (16 bits per pixel)

```
Bit: 15  14  13  12  11  10  9   8   7   6   5   4   3   2   1   0
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
    |PVLD |OVL|       Color Data (12 bits)                         |
    +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+

PVLD[1:0] = Pixel Valid Flags
OVL[1:0]  = Overlay plane bits
Color[11:0] = Display color data
```

---

### 1.4.3 Z Buffer

- **Size**: 256 x 256 x 16 bits
- **Purpose**: Depth information for hidden surface removal
- **Range**: 0x0000 (farthest) to 0xFFFF (nearest)

#### Z Buffer Operation

The Z buffer is used for hidden surface removal using the painter's algorithm with depth testing:

1. Before drawing each pixel, compare its Z value with the Z buffer
2. If the new pixel is closer (larger Z value), draw it and update Z buffer
3. If the new pixel is farther, discard it

#### Z Comparison Modes

Set in the **PE Control Register**:

| Mode | Description |
|------|-------------|
| ZCE = 0 | Z comparison disabled (always draw) |
| ZCE = 1 | Z comparison enabled |

#### Z Write Modes

| Mode | Description |
|------|-------------|
| ZWE = 0 | Z write disabled |
| ZWE = 1 | Z write enabled |

---

### 1.4.4 Texture Buffer

- **Size**: 256 x 256 x 9 bits x 16 banks
- **Purpose**: Storage for texture data
- **Total**: 16 texture banks

#### Texture Bank Selection

Textures are organized into 16 banks. The active bank is selected using the **PE Texture Select Register**:

```
Texture Select Register:
Bits [3:0] = Bank select (0-15)
```

#### Texture Addressing

Within each 256x256 texture bank:
- U coordinate: 0-255 (horizontal)
- V coordinate: 0-255 (vertical)

#### Texture Mapping Modes

The HuC6273 supports:
- Point sampling (nearest neighbor)
- Texture wrapping and clamping

---

## 1.5 About Commands

All drawing and register access (except sprite drawing) is done through command packets written to the **Command FIFO Port**. Commands consist of:

1. **Header** (1 word) - Specifies command type and length
2. **Body** (up to 254 words) - Command parameters
3. **Termination Word** (1 word, optional) - Always 0xBEEF

See Chapter 3 for detailed command specifications.

---

## 1.6 Per-Pixel Processing

### 1.6.1 Normal Drawing Mode

Standard rendering with:
- Color interpolation (if Gouraud shading)
- Z comparison (if enabled)
- Pixel output to display buffer

### 1.6.2 Shadow Mode

Creates shadow effects by:
- Reducing the intensity of existing pixels
- Using the Shadow coefficient in the PE Control Register

### 1.6.3 Fog Mode

Simulates atmospheric perspective by:
- Blending pixel color with fog color based on Z depth
- Distant objects fade toward the fog color
- Fog parameters set in PE registers

### 1.6.4 Reverse Fog Mode

Inverted fog effect where:
- Near objects are more affected by fog
- Can be used for underwater or special effects

### 1.6.5 Texture Mapping

Applies texture images to polygon surfaces:
- Texture coordinates (U, V) specified per vertex
- Coordinates interpolated across polygon
- Texture fetched from texture buffer

### 1.6.6 Mesh Drawing

Draws a pattern of pixels rather than solid fills:
- Controlled by **Mesh Pattern Register**
- Useful for transparency effects without alpha blending
- Can create screen-door transparency effect

### 1.6.7 Flash Drawing

Special rendering mode that:
- Uses the Flash IC Value Register
- Can create flashing or highlight effects

---

## 1.7 Sprite Functions

The HuC6273 includes a powerful sprite engine with the following capabilities:

- **No per-line limit** - Unlike line-buffer sprites, any number can appear on a line
- **Maximum 2048 sprites** per invocation
- **Transformation support**:
  - Scaling (zoom in/out)
  - Rotation
  - Shearing/skewing
- **Z-buffer integration** - Sprites can interact with 3D depth
- **Collision detection** - Hardware-assisted sprite collision

Sprites are defined by **Sprite Control Tables (SCT)** stored in the texture buffer.

See Chapter 2 for detailed sprite specifications.

---

## 1.8 Command Macro Function

The HuC6273 can execute pre-stored command sequences from the texture buffer:

- Commands can be stored in texture buffer
- Executed via Command Macro Table (CMT) registers
- Reduces CPU overhead for repeated command sequences

### CMT Registers

| Register | Function |
|----------|----------|
| CMT Bank Select | Selects texture bank containing commands |
| CMT Start Address | Starting address of command sequence |
| CMT Byte Count | Number of bytes to execute |

---

## 1.9 Texture Buffer Direct Access Function

The CPU can directly read/write the texture buffer through special access modes.

### 1.9.1 Pack Mode

- Efficient transfer mode
- Multiple pixels packed into each access
- Faster for bulk data transfer

### 1.9.2 Unpack Mode

- Individual pixel access
- Each access handles one pixel
- Useful for precise texture manipulation

### Direct Access Registers

The following memory-mapped registers control direct access:
- Texture buffer address registers
- Data port registers
- Access mode control

---

## 1.10 Display Buffer Clear Function

Several methods are available for clearing the display buffer:

### 1. Standard Clear

- Uses **Fill Buffer** command
- Clears to value in Clear Color Value Register
- Clears Z buffer to Clear Z Value Register

### 2. Hidden Clear Mode

- Zero-overhead buffer clearing
- Uses Pixel Valid Flags
- Display automatically clears invalid pixels during video output
- Most efficient for double-buffered rendering

### 3. Clear With Texture (CWT)

- Copies from texture buffer to display buffer
- Can use pre-rendered backgrounds
- Faster than CPU-based initialization

### 4. Display to Texture (DTT)

- Copies display buffer contents to texture buffer
- Useful for:
  - Screen capture for texture use
  - Post-processing effects
  - Motion blur

---

## Buffer Summary Table

| Buffer | Size | Bits | Banks | Purpose |
|--------|------|------|-------|---------|
| Display | 256x256 | 12 | 2 | Main graphics |
| Overlay | 256x256 | 2 | 2 | Overlay layer |
| Z Buffer | 256x256 | 16 | 1 | Depth testing |
| Texture | 256x256 | 9 | 16 | Textures & sprites |

---

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Part 4: Hardware Specifications

## Chapter 2: Hardware Functional Specifications

---

## 2.1 Sprites

The attribute table that defines sprites can be placed at any location on a 32-byte boundary in the texture buffer. Also, the parameter table can be placed at any 16-byte boundary. In the HuC6273, the attribute table is called the **Sprite Control Table (SCT)**.

### 2.1.1 Sprite Control Table (SCT) Structure

The HuC6273 sprite drawing operation is defined by a 16-word (32-byte) attribute table.

```
    15    14    13   12   11   10    9    8    7    6    5    4    3    2    1    0
   +-----------------------------------------------------------------------------------+
+0 |Fnc.lvl[2:0]    | reserved        | V  | H  | reserved        | BankSel[4:0]       |
   |-----------------------------------------------------------------------------------|
+1 |CDen|PDD |Zcmp  |Zwen| 0  |CDres.idx[2:0] | Flag set bits[3:0]|Flag chk mask[3:0]  |
   |-----------------------------------------------------------------------------------|
+2 |         reserved                 |           Disp XPos[9:0]                       |
   |-----------------------------------------------------------------------------------|
+3 |         reserved                      |         Disp YPos[8:0]                    |
   |-----------------------------------------------------------------------------------|
+4 |      Disp Ysize[7:0]                  |          Disp Xsize[7:0]                  |
   |-----------------------------------------------------------------------------------|
+5 |      Src YPos[7:0]                    |          Src XPos[7:0]                    |
   |-----------------------------------------------------------------------------------|
+6 |                              Zvalue[15:0]                                         |
   |-----------------------------------------------------------------------------------|
+7 |      Src YSize[7:0]                   |          Src XSize[7:0]                   |
   |-----------------------------------------------------------------------------------|
+8 |                           Src X Offset[15:0]                                      |
   |-----------------------------------------------------------------------------------|
+9 |                           Src Y Offset[15:0]                                      |
   |-----------------------------------------------------------------------------------|
+10|                           Src X Scan[15:0]                                        |
   |-----------------------------------------------------------------------------------|
+11|                           Src Y Scan[15:0]                                        |
   |-----------------------------------------------------------------------------------|
+12|                        Parameter Table Addr Hi[15:0]                              |
   |-----------------------------------------------------------------------------------|
+13|                        Parameter Table Addr Lo[15:0]                              |
   |-----------------------------------------------------------------------------------|
+14|                              reserved                                             |
   |-----------------------------------------------------------------------------------|
+15|                              reserved                                             |
   +-----------------------------------------------------------------------------------+
```

---

### 2.1.2 Word 0 - Head Control

| Bits | Name | Description |
|------|------|-------------|
| 15:13 | Fnc.lvl | Function level (0-7) - determines sprite complexity |
| 12:11 | reserved | Reserved |
| 10 | V | Vertical flip (1=flip) |
| 9 | H | Horizontal flip (1=flip) |
| 8:5 | reserved | Reserved |
| 4:0 | BankSel | Texture bank selection (0-15) |

#### Function Levels

| Level | Name | Words Used | Features |
|-------|------|-----------|----------|
| 0 | Simple | 8 | Basic sprite, no transform |
| 1 | Z-enabled | 8 | Simple + Z comparison |
| 2 | Zoom/Rotate | 12 | Scaling and rotation |
| 3 | Zoom/Rotate+Z | 12 | Zoom/Rotate + Z comparison |
| 4 | Parameter | 16 | Per-line parameter control |
| 5 | Parameter+Z | 16 | Parameter + Z comparison |
| 6 | reserved | - | - |
| 7 | reserved | - | - |

---

### 2.1.3 Word 1 - Control Flags

| Bits | Name | Description |
|------|------|-------------|
| 15 | CDen | Collision detection enable |
| 14 | PDD | Pixel data disable (1=check only, don't draw) |
| 13:12 | Zcmp | Z comparison mode |
| 11 | Zwen | Z write enable |
| 10 | reserved | Always 0 |
| 9:7 | CDres.idx | Collision result index (0-7) |
| 6:4 | Flag set bits | Bits to set in PVLD/OVL when drawing |
| 3:0 | Flag chk mask | Bits to check in PVLD/OVL before drawing |

#### Z Comparison Modes (Zcmp)

| Value | Description |
|-------|-------------|
| 0 | No comparison (always draw) |
| 1 | Draw if Z >= buffer Z |
| 2 | Draw if Z > buffer Z |
| 3 | Draw if Z <= buffer Z |

---

### 2.1.4 Word 2 - Display X Position

| Bits | Name | Description |
|------|------|-------------|
| 15:10 | reserved | Reserved |
| 9:0 | Disp XPos | X position on display (0-1023, signed) |

---

### 2.1.5 Word 3 - Display Y Position

| Bits | Name | Description |
|------|------|-------------|
| 15:9 | reserved | Reserved |
| 8:0 | Disp YPos | Y position on display (0-511, signed) |

---

### 2.1.6 Word 4 - Display Size

| Bits | Name | Description |
|------|------|-------------|
| 15:8 | Disp Ysize | Display height - 1 (0-255) |
| 7:0 | Disp Xsize | Display width - 1 (0-255) |

---

### 2.1.7 Word 5 - Source Position

| Bits | Name | Description |
|------|------|-------------|
| 15:8 | Src YPos | Y position in texture bank (0-255) |
| 7:0 | Src XPos | X position in texture bank (0-255) |

---

### 2.1.8 Word 6 - Z Value

| Bits | Name | Description |
|------|------|-------------|
| 15:0 | Zvalue | 16-bit Z depth value |

---

### 2.1.9 Word 7 - Source Size

| Bits | Name | Description |
|------|------|-------------|
| 15:8 | Src YSize | Source height - 1 (0-255) |
| 7:0 | Src XSize | Source width - 1 (0-255) |

---

### 2.1.10-2.1.11 Words 8-9 - Source Offset

Used for zoom/rotate modes. Specifies the starting point within the source texture.

| Word | Name | Format | Description |
|------|------|--------|-------------|
| 8 | Src X Offset | 8.8 fixed point | X offset in texture |
| 9 | Src Y Offset | 8.8 fixed point | Y offset in texture |

---

### 2.1.12-2.1.13 Words 10-11 - Source Scan

Used for zoom/rotate modes. Specifies how texture coordinates change per display pixel.

| Word | Name | Format | Description |
|------|------|--------|-------------|
| 10 | Src X Scan | 1.7.8 fixed point | X increment per pixel |
| 11 | Src Y Scan | 1.7.8 fixed point | Y increment per pixel |

#### Scan Calculation

For each display pixel at position (dx, dy):
```
texture_x = Src_X_Offset + dx * Src_X_Scan - dy * Src_Y_Scan
texture_y = Src_Y_Offset + dx * Src_Y_Scan + dy * Src_X_Scan
```

This allows rotation and scaling in a single operation.

---

### 2.1.14-2.1.17 Words 12-15 - Parameter Table Address

Used for parameter mode sprites. Points to a per-line parameter table.

| Word | Name | Description |
|------|------|-------------|
| 12 | Param Addr Hi | High 16 bits of address |
| 13 | Param Addr Lo | Low 16 bits of address |
| 14 | reserved | Reserved |
| 15 | reserved | Reserved |

---

### 2.1.18 Parameter Table Structure

For parameter-mode sprites, a parameter table provides per-scanline control:

```
Each entry (4 words per scanline):
+0: X Offset for this line
+1: Y Offset for this line
+2: X Scan for this line
+3: Y Scan for this line
```

This enables effects like:
- Per-line scrolling (parallax)
- Wave distortion
- Perspective correction

---

## 2.2 Command Accessed Registers

### 2.2.1 TE Register

The Transform Engine registers are accessed via commands. These include:

| Register | Size | Description |
|----------|------|-------------|
| Object Matrix | 4x4 | 16-bit | Main transformation matrix |
| Normal Matrix | 3x3 | 16-bit | Normal vector transformation |
| Light1 Vector | 3 | 16-bit | First light direction |
| Light2 Vector | 3 | 16-bit | Second light direction |
| Light Coefficient | 5 | 16-bit | Lighting parameters |
| TE Control | 1 | 16-bit | Transform engine control |
| Window Clip | 4 | 16-bit | Clipping boundaries |
| Window Scaling | 4 | 16-bit | Screen scaling factors |
| Mesh Pattern | 1 | 16-bit | Mesh drawing pattern |
| Source Matrix | 4x4 | 16-bit | Source for matrix ops |
| UV Offset | 2 | 16-bit | Texture coordinate offset |
| Default Color | 1 | 16-bit | Default drawing color |

---

### 2.2.2 PE Register

The Pixel Engine registers are accessed via commands:

| Register | Size | Description |
|----------|------|-------------|
| Texture Select | 1 | 16-bit | Texture bank selection |
| Target | 1 | 16-bit | Drawing target control |
| Mask | 1 | 16-bit | Pixel write mask |
| PE Control | 1 | 16-bit | Pixel engine control |
| Clear Z Value | 1 | 16-bit | Z buffer clear value |
| Frame Control | 1 | 16-bit | Frame/swap control |
| Clear Color Value | 1 | 16-bit | Color buffer clear value |
| I-C Mask | 1 | 16-bit | I-C color mode mask |
| Flash IC Value | 1 | 16-bit | Flash effect value |
| Clear Texture Select | 1 | 16-bit | CWT source bank |
| Clear Mask | 1 | 16-bit | Clear operation mask |
| CWT X Offset | 1 | 16-bit | Clear with texture X offset |
| CWT Y Offset | 1 | 16-bit | Clear with texture Y offset |

---

## 2.3 Memory Mapped Registers

### 2.3.1 Register Overview

#### 2.3.1.1 Functional Registers

| Address | Register | R/W | Description |
|---------|----------|-----|-------------|
| 0x00 | Command FIFO Port | W | Command input |
| 0x02 | Command FIFO Status | R | FIFO status |
| 0x04 | Command FIFO Control | R/W | FIFO control |
| 0x06 | CMT Bank Select | R/W | Command macro bank |
| 0x08 | CMT Start Address | R/W | Command macro start |
| 0x0A | CMT Byte Count | R/W | Command macro length |
| 0x0C | Interrupt Mask | R/W | Interrupt enables |
| 0x0E | Interrupt Clear | W | Clear interrupts |
| 0x10 | Interrupt Status | R | Interrupt flags |
| 0x12 | Read Back | R | Register read back |
| 0x14 | H Timing | R/W | Horizontal timing |
| 0x16 | V Timing | R/W | Vertical timing |
| 0x18 | SCT Address Hi | R/W | Sprite table address |
| 0x1A | Sprite Control | R/W | Sprite control |
| 0x1C | CD Result 0 | R | Collision result 0 |
| 0x1E | CD Result 1 | R | Collision result 1 |
| 0x20 | Sprite Window | R/W | Sprite clipping |
| 0x22 | Misc Status | R/W | Miscellaneous status |
| 0x24 | Display Control | R/W | Display control |
| 0x26 | Status Control | R/W | Status control |
| 0x28 | Config | R/W | Configuration |
| 0x2A | Raster Hit | R/W | Raster compare |
| 0x40-0x5E | Result[0-15] | R | Matrix op results |

#### 2.3.1.2 Texture Buffer Direct Access

| Address | Register | R/W | Description |
|---------|----------|-----|-------------|
| 0x60 | TB Address Lo | R/W | Texture address low |
| 0x62 | TB Address Hi | R/W | Texture address high |
| 0x64 | TB Data Port | R/W | Texture data access |
| 0x66 | TB Control | R/W | Access mode control |

---

### 2.3.2 Command FIFO Port

**Address**: 0x00
**Access**: Write only

Commands are written to this port as a series of 16-bit words. The FIFO can buffer multiple commands.

---

### 2.3.3 Command FIFO Status Register

**Address**: 0x02
**Access**: Read only

```
Bit 15-8: FIFO count (number of words in FIFO)
Bit 7: FIFO full
Bit 6: FIFO empty
Bit 5: TE busy
Bit 4: PE busy
Bit 3-0: Reserved
```

---

### 2.3.4 Command FIFO Control Register

**Address**: 0x04
**Access**: Read/Write

```
Bit 15: FIFO reset (1=reset FIFO)
Bit 14: TE reset (1=reset transform engine)
Bit 13: PE reset (1=reset pixel engine)
Bit 12-0: Reserved
```

---

### 2.3.5 Command Macro Table Control Registers

#### 2.3.5.1 CMT Bank Select Register

**Address**: 0x06

Selects the texture bank containing the command macro.

```
Bits 3:0 = Bank number (0-15)
```

#### 2.3.5.2 CMT Start Address Register

**Address**: 0x08

Starting address within the texture bank.

#### 2.3.5.3 CMT Byte Count Register

**Address**: 0x0A

Number of bytes to execute from the command macro.

---

### 2.3.6 Interrupt Mask Register

**Address**: 0x0C
**Access**: Read/Write

```
Bit 7: Vsync interrupt mask
Bit 6: Hsync interrupt mask
Bit 5: Raster hit interrupt mask
Bit 4: Command complete interrupt mask
Bit 3: TE sync interrupt mask
Bit 2: PE sync interrupt mask
Bit 1: Command sync error interrupt mask
Bit 0: Reserved
```

1 = Interrupt enabled, 0 = Interrupt disabled

---

### 2.3.7 Interrupt Clear Register

**Address**: 0x0E
**Access**: Write only

Write 1 to corresponding bit to clear the interrupt.

---

### 2.3.8 Interrupt Status Register

**Address**: 0x10
**Access**: Read only

```
Bit 7: VSY - Vsync occurred
Bit 6: HSY - Hsync occurred
Bit 5: RHT - Raster hit occurred
Bit 4: CMC - Command complete
Bit 3: TES - TE sync complete
Bit 2: PES - PE sync complete
Bit 1: CSE - Command sync error
Bit 0: Reserved
```

---

### 2.3.9 Read Back Register

**Address**: 0x12
**Access**: Read only

Returns data from Read TE/PE Register commands.

---

### 2.3.10 Video Timing Registers

#### 2.3.10.1 Horizontal Timing Register

**Address**: 0x14

Controls horizontal display timing.

#### 2.3.10.2 Vertical Timing Register

**Address**: 0x16

Controls vertical display timing.

---

### 2.3.11 Sprite Registers

#### 2.3.11.1 SCT Address Hi Register

**Address**: 0x18

High bits of Sprite Control Table address in texture buffer.

#### 2.3.11.2 Sprite Control Register

**Address**: 0x1A

Writing to this register starts sprite rendering.

```
Bits 10:0 = Number of sprites to render (max 2048)
Writing initiates sprite processing
```

#### 2.3.11.3 CD Result Registers 0,1

**Address**: 0x1C, 0x1E

Collision detection results from sprite rendering.

#### 2.3.11.4 Sprite Window Clip Register

**Address**: 0x20

Defines clipping rectangle for sprite rendering.

---

### 2.3.12 Misc Status Register

**Address**: 0x22
**Access**: Read/Write

```
Bit 15: NTRM - No termination word mode (1=commands without 0xBEEF)
Bit 14-0: Reserved/status bits
```

---

### 2.3.13 Display Control Register

**Address**: 0x24
**Access**: Read/Write

```
Bit 15-14: Reserved
Bit 13: HCE - Hidden clear enable
Bit 12: DTT - Display to texture transfer enable
Bit 11: ASWP - Auto swap enable
Bit 10-9: BCM - Buffer clear mode
Bit 8-3: FSC - Frame sync count (frame rate control)
Bit 2-0: Reserved
```

#### Buffer Clear Modes (BCM)

| Value | Description |
|-------|-------------|
| 0 | No clear |
| 1 | Clear color buffer |
| 2 | Clear Z buffer |
| 3 | Clear both |

---

### 2.3.14 Status Control Register

**Address**: 0x26

General status and control bits.

---

### 2.3.15 Config Register

**Address**: 0x28

Hardware configuration settings.

---

### 2.3.16 Raster Hit Register

**Address**: 0x2A

Scanline number for raster interrupt.

---

### 2.3.17 Result Registers [0..15]

**Address**: 0x40-0x5E

16 registers containing results from matrix operations.

---

## 2.4 Texture Buffer Direct Access

### 2.4.1 Pack Mode

Multiple pixels packed per access for efficient bulk transfer.

### 2.4.2 Unpack Mode

Individual pixel access for precise manipulation.

### 2.4.3 Texture Buffer Addressing

```
Address = Bank * 0x10000 + Y * 256 + X
```

Where:
- Bank = 0-15
- X = 0-255
- Y = 0-255

---

## 2.5 Register Summary

### 2.5.1 TE Registers

| Index | Register |
|-------|----------|
| 0x00-0x0F | Object Matrix [4][4] |
| 0x10-0x18 | Normal Matrix [3][3] |
| 0x19-0x1B | Light1 Vector [3] |
| 0x1C-0x1E | Light2 Vector [3] |
| 0x1F-0x23 | Light Coefficient [5] |
| 0x24 | TE Control |
| 0x25-0x28 | Window Clip [4] |
| 0x29-0x2C | Window Scaling [4] |
| 0x2D | Mesh Pattern |
| 0x2E-0x3D | Source Matrix [4][4] |
| 0x3E-0x3F | UV Offset [2] |
| 0x40 | Default Color |

### 2.5.2 PE Registers

| Index | Register |
|-------|----------|
| 0x00 | Texture Select |
| 0x01 | Target |
| 0x02 | Mask |
| 0x03 | PE Control |
| 0x04 | Clear Z Value |
| 0x05 | Frame Control |
| 0x06 | Clear Color Value |
| 0x07 | I-C Mask |
| 0x08 | Flash IC Value |
| 0x09 | Clear Texture Select |
| 0x0A | Clear Mask |
| 0x0B | CWT X Offset |
| 0x0C | CWT Y Offset |

### 2.5.3 Overlay LUT

4-entry lookup table for overlay plane colors:
- Entry 0: Transparent
- Entry 1-3: Overlay colors

### 2.5.4 Memory Mapped Register Map

| Address | Size | Register |
|---------|------|----------|
| 0x00 | 2 | Command FIFO Port |
| 0x02 | 2 | Command FIFO Status |
| 0x04 | 2 | Command FIFO Control |
| 0x06 | 2 | CMT Bank Select |
| 0x08 | 2 | CMT Start Address |
| 0x0A | 2 | CMT Byte Count |
| 0x0C | 2 | Interrupt Mask |
| 0x0E | 2 | Interrupt Clear |
| 0x10 | 2 | Interrupt Status |
| 0x12 | 2 | Read Back |
| 0x14 | 2 | H Timing |
| 0x16 | 2 | V Timing |
| 0x18 | 2 | SCT Address Hi |
| 0x1A | 2 | Sprite Control |
| 0x1C | 2 | CD Result 0 |
| 0x1E | 2 | CD Result 1 |
| 0x20 | 2 | Sprite Window |
| 0x22 | 2 | Misc Status |
| 0x24 | 2 | Display Control |
| 0x26 | 2 | Status Control |
| 0x28 | 2 | Config |
| 0x2A | 2 | Raster Hit |
| 0x40-0x5E | 32 | Result[0-15] |
| 0x60 | 2 | TB Address Lo |
| 0x62 | 2 | TB Address Hi |
| 0x64 | 2 | TB Data Port |
| 0x66 | 2 | TB Control |

---

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Part 5: Command Specifications

## Chapter 3: Command Functional Specifications

---

## 3.1 Command Definition

All drawing and register access (except sprite drawing) is initiated by writing command packets to the Command FIFO port. A command packet consists of:

1. **Header** (1 word) - Command type and length
2. **Body** (maximum 254 words) - Command parameters
3. **Termination Word** (1 word, optional) - Always 0xBEEF

```
+------------------+
| Header (1 word)  |  <- Specifies opcode, option, length
+------------------+
| Body             |  <- Command parameters
| (up to 254 words)|
+------------------+
| 0xBEEF           |  <- Termination word (optional)
+------------------+
```

**Note**: The termination word format can be mixed with non-termination format, but attention to error checking is required. See section 3.3 for details.

---

## 3.2 Header Definition

The header specifies the command type and packet length:

```
Bits 15-12: Opcode (4 bits) - Command type
Bits 11-8:  Option (4 bits) - Command variant
Bits 7-0:   Length (8 bits) - Body word count including termination
```

**Length** is the number of words in the Body including the Termination word. For example, if the body has 1 word, Length = 2 (1 data word + 1 termination word).

Exception: For Length = 0 (NOP command), the Termination word is omitted.

For the no-termination-word format, the Length value remains the same.

---

## 3.3 Command Format Error Checking

The hardware has the following format checking capabilities. When these errors are detected, a Command Sync Error (CSE bit in Interrupt Status Register) occurs:

**(A)** The word at the position specified by the Length field is not the Termination word (0xBEEF).

**(B)** The Length field value is inconsistent with the command definition.

For example, the Write PE Register command always has Length = 2. If a different value is specified, case (B) applies.

With the termination-word format, both (A) and (B) cases are detected. Without the termination word, only (B) can be detected.

The Misc. Status Register NTRM bit (section 2.3.12) sets whether to use the no-termination-word format or the termination-word format.

When using the no-termination-word format, set Misc. Status Register: NTRM = 1. In this case, if the word at the termination position is not 0xBEEF, it's assumed to be a command header and processing continues. Therefore, with NTRM = 1, both formats can be mixed.

---

## 3.4 Opcode and Option Summary

| Opcode | Command | Description |
|--------|---------|-------------|
| 0x0 | NOP | No operation |
| 0x1 | Triangle Strip | Connected triangles |
| 0x2 | Triangle List | Independent triangles |
| 0x3 | Poly Line | Connected lines |
| 0x4 | Line List | Independent lines |
| 0x5 | (Reserved) | - |
| 0x6 | Put Image | Transfer image data |
| 0x7 | Read Pixel | Read pixel data |
| 0x8 | Write TE Register | Write transform engine registers |
| 0x9 | Write PE Register | Write pixel engine registers |
| 0xA | Misc Command | Various utility commands |
| 0xB | (Reserved) | - |
| 0xC | Read TE Register | Read transform engine registers |
| 0xD | Read PE Register | Read pixel engine registers |
| 0xE | Write LUT | Write lookup table |
| 0xF | Read LUT | Read lookup table |

---

## 3.5 About 3D Drawing

3D drawing commands (Triangle Strip, Triangle List, Poly Line, Line List) support multiple variants based on:

1. **Color specification method**:
   - Vertex color (per-vertex)
   - Facet color (per-face)
   - Texture map
   - Default color

2. **Normal specification method**:
   - No normal (no lighting)
   - Vertex normal (smooth shading)
   - Facet normal (flat shading)

---

## 3.6 Command Details

### 3.6.1 NOP (0x0)

No operation. Can be used for timing or padding.

```
Header: 0x0000
Body: None
Termination: Omitted
```

---

### 3.6.2 Triangle Strip (0x1)

Draws connected triangles. Each new vertex forms a triangle with the previous two vertices.

#### 3.6.2.1 Triangle Strip (vertex color, no normal)

**Option**: 0x0

```
Header: 0x10xx (xx = length)
Body:
  Vertex count (1 word)
  For each vertex:
    X coordinate (1 word) - 1.0.15 format
    Y coordinate (1 word) - 1.0.15 format
    Z coordinate (1 word) - 1.0.15 format
    Color (1 word) - 12-bit color
```

#### 3.6.2.2 Triangle Strip (vertex color, vertex normal)

**Option**: 0x1

```
Header: 0x11xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
    Color (1 word)
    Normal X, Y, Z (3 words) - 1.0.15 format
```

#### 3.6.2.3 Triangle Strip (facet color, facet normal)

**Option**: 0x2

```
Header: 0x12xx
Body:
  Vertex count (1 word)
  For first 2 vertices:
    X, Y, Z coordinates (3 words)
  For remaining vertices:
    X, Y, Z coordinates (3 words)
    Color (1 word)
    Normal X, Y, Z (3 words)
```

#### 3.6.2.4 Triangle Strip (texture map, no normal)

**Option**: 0x3

```
Header: 0x13xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
    U coordinate (1 word) - 8.8 format
    V coordinate (1 word) - 8.8 format
```

#### 3.6.2.5 Triangle Strip (texture map, vertex normal)

**Option**: 0x4

```
Header: 0x14xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
    U, V coordinates (2 words)
    Normal X, Y, Z (3 words)
```

#### 3.6.2.6 Triangle Strip (texture map, facet normal)

**Option**: 0x5

```
Header: 0x15xx
Body:
  Vertex count (1 word)
  For first 2 vertices:
    X, Y, Z coordinates (3 words)
    U, V coordinates (2 words)
  For remaining vertices:
    X, Y, Z coordinates (3 words)
    U, V coordinates (2 words)
    Normal X, Y, Z (3 words)
```

#### 3.6.2.7 Triangle Strip (default color, no normal)

**Option**: 0x6

```
Header: 0x16xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
```

Uses color from Default Color Register.

#### 3.6.2.8 Triangle Strip (default color, vertex normal)

**Option**: 0x7

```
Header: 0x17xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
    Normal X, Y, Z (3 words)
```

#### 3.6.2.9 Triangle Strip (default color, facet normal)

**Option**: 0x8

```
Header: 0x18xx
Body:
  Vertex count (1 word)
  For first 2 vertices:
    X, Y, Z coordinates (3 words)
  For remaining vertices:
    X, Y, Z coordinates (3 words)
    Normal X, Y, Z (3 words)
```

---

### 3.6.3 Triangle List (0x2)

Draws independent triangles. Each group of 3 vertices forms one triangle.

Options mirror Triangle Strip (0x0-0x8), but triangles are independent rather than connected.

---

### 3.6.4 Poly Line (0x3)

Draws connected line segments.

#### 3.6.4.1 Poly Line (vertex color, no normal)

**Option**: 0x0

```
Header: 0x30xx
Body:
  Vertex count (1 word)
  For each vertex:
    X, Y, Z coordinates (3 words)
    Color (1 word)
```

Options 0x1-0x5 follow same pattern as triangles for different color/normal modes.

---

### 3.6.5 Line List (0x4)

Draws independent line segments. Each pair of vertices forms one line.

Options mirror Poly Line format.

---

### 3.6.6 Put Image (0x6)

Transfers image data to buffers.

#### 3.6.6.1 Put Image (to D/Z buffer)

**Option**: 0x0

```
Header: 0x60xx
Body:
  X position (1 word)
  Y position (1 word)
  Width (1 word)
  Height (1 word)
  Pixel data (width * height words)
```

#### 3.6.6.2 Put Image (to texture buffer)

**Option**: 0x1

```
Header: 0x61xx
Body:
  Bank (1 word)
  X position (1 word)
  Y position (1 word)
  Width (1 word)
  Height (1 word)
  Pixel data
```

#### 3.6.6.3 Put Image (to D/Z with D/Z value)

**Option**: 0x2

Includes Z values with each pixel.

---

### 3.6.7 Read Pixel (0x7)

Reads pixel data from buffers.

#### 3.6.7.1 Read Pixel (from D/Z buffer)

**Option**: 0x0

```
Header: 0x70xx
Body:
  X position (1 word)
  Y position (1 word)
  Width (1 word)
  Height (1 word)
```

Results available through Read Back register.

#### 3.6.7.2 Read Pixel (from Texture buffer)

**Option**: 0x1

Similar format with bank selection.

---

### 3.6.8 Write TE Register (0x8)

Writes to Transform Engine registers.

#### 3.6.8.1 Object Matrix [4][4]

**Option**: 0x0

```
Header: 0x80xx
Body:
  16 words (4x4 matrix, row-major)
  Each element in 1.0.15 format
```

#### 3.6.8.2 Normal Matrix [3][3]

**Option**: 0x1

```
Header: 0x81xx
Body:
  9 words (3x3 matrix)
```

#### 3.6.8.3 Light1 Vector [3]

**Option**: 0x2

```
Header: 0x8202
Body:
  X, Y, Z components (3 words)
```

#### 3.6.8.4 Light2 Vector [3]

**Option**: 0x3

```
Header: 0x8302
Body:
  X, Y, Z components (3 words)
```

#### 3.6.8.5 Light Coefficient [5]

**Option**: 0x4

```
Header: 0x8405
Body:
  5 coefficient words
```

#### 3.6.8.6 TE Control Register

**Option**: 0x5

```
Header: 0x8502
Body:
  Control value (1 word)
```

**TE Control Register Bits**:
| Bit | Name | Description |
|-----|------|-------------|
| 15 | ICM | I-C color mode enable |
| 14 | BFC | Back-face culling enable |
| 13 | ZCE | Z clipping enable |
| 12:0 | Various | Other control bits |

#### 3.6.8.7 Window Clip Register

**Option**: 0x6

```
Header: 0x8604
Body:
  X min, X max, Y min, Y max (4 words)
```

#### 3.6.8.8 Window Scaling Register

**Option**: 0x7

```
Header: 0x8704
Body:
  X scale, X offset, Y scale, Y offset (4 words)
```

#### 3.6.8.9 Mesh Pattern Register

**Option**: 0x8

```
Header: 0x8802
Body:
  16-bit mesh pattern
```

#### 3.6.8.10 Source Matrix [4][4]

**Option**: 0x9

```
Header: 0x89xx
Body:
  16 words (4x4 matrix)
```

#### 3.6.8.11 Source Matrix [6] (Abbreviated)

**Option**: 0xA

```
Header: 0x8Axx
Body:
  6 words (abbreviated matrix format)
```

#### 3.6.8.12 UV Offset Register

**Option**: 0xB

```
Header: 0x8B02
Body:
  U offset, V offset (2 words)
```

#### 3.6.8.13 Default Color Register

**Option**: 0xC

```
Header: 0x8C02
Body:
  Color value (1 word)
```

#### 3.6.8.14 Write TE Register (with address)

**Option**: 0xF

```
Header: 0x8Fxx
Body:
  Address (1 word)
  Data (variable)
```

---

### 3.6.9 Write PE Register (0x9)

Writes to Pixel Engine registers. **Length is always 2**.

#### 3.6.9.1 Texture Select Register

**Option**: 0x0

```
Header: 0x9002
Body:
  Bank select (bits 3:0)
```

#### 3.6.9.2 Target Register

**Option**: 0x1

```
Header: 0x9102
Body:
  Target control value
```

#### 3.6.9.3 Mask Register

**Option**: 0x2

```
Header: 0x9202
Body:
  16-bit pixel write mask
```

#### 3.6.9.4 PE Control Register

**Option**: 0x3

```
Header: 0x9302
Body:
  Control value
```

**PE Control Register Bits**:
| Bit | Name | Description |
|-----|------|-------------|
| 15 | WDM | Wide display mode (320x200) |
| 14 | ZCE | Z comparison enable |
| 13 | ZWE | Z write enable |
| 12 | C12M | 12-bit color mode |
| 11 | SHD | Shadow mode |
| 10 | FOG | Fog mode |
| 9 | RFG | Reverse fog mode |
| 8 | MSH | Mesh mode |
| 7 | PES | PE sync request |
| 6:0 | Various | Other control bits |

#### 3.6.9.5 Clear Z Value Register

**Option**: 0x4

```
Header: 0x9402
Body:
  Z clear value (16-bit)
```

#### 3.6.9.6 Frame Control Register

**Option**: 0x5

```
Header: 0x9502
Body:
  Frame control value
```

**Frame Control Register Bits**:
| Bit | Name | Description |
|-----|------|-------------|
| 15 | SWP | Swap buffers |
| 14 | SWV | Swap with vsync |
| 13:12 | BSL | Buffer select |
| 11:0 | Various | Other control |

#### 3.6.9.7 Clear Color Value Register

**Option**: 0x6

```
Header: 0x9602
Body:
  Color clear value
```

#### 3.6.9.8 I-C Mask Register

**Option**: 0x7

```
Header: 0x9702
Body:
  I-C field mask value
```

#### 3.6.9.9 Flash IC Value Register

**Option**: 0x8

```
Header: 0x9802
Body:
  Flash value
```

#### 3.6.9.10 Clear Texture Select Register

**Option**: 0x9

```
Header: 0x9902
Body:
  CWT source bank
```

#### 3.6.9.11 Clear Mask Register

**Option**: 0xA

```
Header: 0x9A02
Body:
  Clear operation mask
```

#### 3.6.9.12 CWT, DTT Offset Notes

When using Clear With Texture (CWT) or Display To Texture (DTT), the offsets specify the source/destination position in the texture buffer.

#### 3.6.9.13 CWT X Offset Register

**Option**: 0xB

```
Header: 0x9B02
Body:
  X offset value
```

#### 3.6.9.14 CWT Y Offset Register

**Option**: 0xC

```
Header: 0x9C02
Body:
  Y offset value
```

---

### 3.6.10 Misc Command (0xA)

Various utility commands.

#### 3.6.10.1 Fill Buffer

**Option**: 0x0

Fills display/Z buffer with clear values.

```
Header: 0xA002
Body:
  Fill control flags
```

#### 3.6.10.2 Vertex Test

**Option**: 0x1

Tests vertex transformation without drawing.

#### 3.6.10.3 TE Sync

**Option**: 0x2

Synchronizes with Transform Engine completion.

```
Header: 0xA202
Body:
  Sync flags
```

#### 3.6.10.4 About Matrix Operations

The HuC6273 can perform matrix calculations as a coprocessor:

1. Set source matrix using Write TE Register (Source Matrix)
2. Issue matrix operation command
3. Read result from Result Registers

#### 3.6.10.5 Matrix Op (3x1, 1.0.15)

**Option**: 0x3

Vector transformation with 1.0.15 fixed-point.

#### 3.6.10.6 Matrix Op (4x4, 1.0.15)

**Option**: 0x4

Full 4x4 matrix multiply with 1.0.15 fixed-point.

#### 3.6.10.7 Matrix Op (3x3, 1.0.15)

**Option**: 0x5

3x3 matrix multiply with 1.0.15 fixed-point.

#### 3.6.10.8 Matrix Op (4x4, 1.8.7)

**Option**: 0x6

Full 4x4 matrix multiply with 1.8.7 fixed-point (extended range).

#### 3.6.10.9 Matrix Op (3x3, 1.8.7)

**Option**: 0x7

3x3 matrix multiply with 1.8.7 fixed-point.

#### 3.6.10.10 Matrix Copy (destination to source)

**Option**: 0x8

Copies destination matrix to source matrix register.

#### 3.6.10.11 Matrix Copy (destination to object)

**Option**: 0x9

Copies destination matrix to object matrix.

#### 3.6.10.12 Matrix Copy (destination to normal)

**Option**: 0xA

Copies destination matrix to normal matrix.

#### 3.6.10.13 Matrix Copy (destination to result)

**Option**: 0xB

Copies destination matrix to result registers.

#### 3.6.10.14 Matrix Copy (source to result)

**Option**: 0xC

Copies source matrix to result registers.

#### 3.6.10.15 Matrix Copy (result to source)

**Option**: 0xD

Copies result to source matrix.

#### 3.6.10.16 Matrix Copy (destination to light1_vector)

**Option**: 0xE

Copies to light1 vector register.

#### 3.6.10.17 Matrix Copy (destination to light2_vector)

**Option**: 0xF

Copies to light2 vector register.

---

### 3.6.11 Read TE Register (0xC)

Reads Transform Engine register values.

```
Header: 0xC0xx
Body:
  Register address (1 word)
```

Result available through Read Back register.

---

### 3.6.12 Read PE Register (0xD)

Reads Pixel Engine register values.

```
Header: 0xD0xx
Body:
  Register address (1 word)
```

---

### 3.6.13 Write LUT (0xE)

Writes to lookup tables (Overlay LUT).

```
Header: 0xE0xx
Body:
  LUT index (1 word)
  LUT data (variable)
```

---

### 3.6.14 Read LUT (0xF)

Reads from lookup tables.

```
Header: 0xF0xx
Body:
  LUT index (1 word)
```

---

## Command Quick Reference Table

| Opcode | Option | Command | Length |
|--------|--------|---------|--------|
| 0x0 | - | NOP | 0 |
| 0x1 | 0-8 | Triangle Strip | Variable |
| 0x2 | 0-8 | Triangle List | Variable |
| 0x3 | 0-5 | Poly Line | Variable |
| 0x4 | 0-5 | Line List | Variable |
| 0x6 | 0-2 | Put Image | Variable |
| 0x7 | 0-1 | Read Pixel | Variable |
| 0x8 | 0-F | Write TE Register | Variable |
| 0x9 | 0-C | Write PE Register | 2 |
| 0xA | 0-F | Misc Command | Variable |
| 0xC | - | Read TE Register | 2 |
| 0xD | - | Read PE Register | 2 |
| 0xE | - | Write LUT | Variable |
| 0xF | - | Read LUT | 2 |

---

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Appendix

---

## Appendix A: Write PE Register Ordering

### A.1 The Problem

When explicitly issuing a swap command via Write PE Register (Frame Control Register), followed by Write PE Register commands that modify registers related to clear operations (PE Clear Color Value Register, PE Clear Z Value Register, etc.), write ordering may not be guaranteed - the later writes may overtake the swap.

### A.2 Example

```c
// Intended sequence
WritePEReg(PE_Clear_Color_Value_Reg, 0x0000);    // Set clear color to black
WritePEReg(PE_Frame_Control_Reg, SWP|SWV|SWP_BUFFER);  // Swap buffers
WritePEReg(PE_Clear_Color_Value_Reg, 0xface);    // Set new clear color
```

### A.3 Expected Behavior

The operations should execute in order, so the back buffer should be cleared with 0x0000 (black).

### A.4 Actual Behavior

The subsequent PE register write may overtake the swap operation, resulting in the buffer being cleared with 0xface instead.

---

## A.2 Workaround

Insert a dummy swap command (a write to PE Frame Control Register without setting SWP) before PE register writes that should not overtake the swap:

```c
WritePEReg(PE_Clear_Color_Value_Reg, 0x0000);
WritePEReg(PE_Frame_Control_Reg, SWP|SWV|SWP_BUFFER);  // Real swap
WritePEReg(PE_Frame_Control_Reg, 0x0);                  // Dummy swap
WritePEReg(PE_Clear_Color_Value_Reg, 0xface);          // Now safe
```

---

## A.3 Explanation of the Problem

PE registers are referenced by both the Memory Controller and the PE (Pixel Engine). When the PE needs to access memory, it handshakes with the Memory Controller via a Busy signal. PE register accesses do **not** reference this Busy signal from the Memory Controller. However, the PE Frame Control Register **alone** is controlled by the Busy signal.

When the SWP bit is set in the PE Frame Control Register:
1. The Memory Controller asserts the Busy signal
2. Memory access is prohibited
3. If SWV (Swap with Vsync) is set, the system waits for the next Vsync
4. The display buffer swap occurs
5. If clear operations are specified, they execute
6. The Busy signal remains asserted throughout

**The Problem**: During the wait for Vsync, if registers related to clear operations are modified, the clear operation after Vsync will use the modified values.

In the example, since the PE Frame Control Register has SWP set and the PE Clear Color Value Register is subsequently modified, the clear uses the modified value.

**Why the dummy access works**: Since only the PE Frame Control Register is controlled by Busy, a dummy access ensures that subsequent PE register writes are guaranteed to take effect only after the swap operation completes.

---

## A.4 Sprite and Swap Ordering

This technique can also be used to ensure ordering between sprites and swap operations. Sprite drawing is initiated by writing to the Sprite Control Register (a memory-mapped register). Therefore, even if you issue a swap command before starting sprites, the execution order is not guaranteed - sprite initiation may overtake the swap command since the time until the swap actually executes is not constant.

### Correct Sequence for Sprite After Swap

```c
// 1. Issue swap command
WritePEReg(PE_Frame_Control_Reg, SWP|SWV|SWP_BUFFER);

// 2. Issue dummy swap command
WritePEReg(PE_Frame_Control_Reg, 0x0);

// 3. Issue PE sync
WritePEReg(PE_Control_Reg, PES);

// 4. Wait for PE sync completion
while (!(ReadMemReg(Interrupt_Status_Reg) & PES)) ;

// 5. Start sprite drawing
WriteMemReg(Sprite_Control_Reg, SCTaddress);
```

With this sequence, the PE sync execution (write to PE Control Register) is guaranteed to occur after the buffer switch, so sprite initiation is guaranteed to occur after the buffer switch.

---

# Appendix B: Hidden Clear Mode

## Overview

Hidden Clear Mode allows effectively zero clear time by manipulating the Pixel Valid Flag plane (PVLD[1:0]) during front buffer pixel data readout by the Video Out module. **This mode only works correctly in 256x240 mode.**

---

## Register Configuration for Hidden Clear Mode

### Display Control Register

```
BCM[1:0] = 0   // No clear operation (Note 1)
DTT      = 0   // Display to Texture disabled
ASWP     = X   // Auto swap mode (as needed)
HCE      = 1   // Hidden clear enable
FSC[5:0] = X   // Frame rate setting (as needed)
```

### PE Frame Control Register

```
BSL[1:0] = 2   // Front/back swap
SWV      = 1   // Swap with Vsync
```

### PE Mask Register

```
Binary: xx11 1111 1111 1111
// PVLD[1:0] corresponding bits = 1
// This causes PVLD to be set during 3D drawing
```

### PE Clear Mask Register

```
Standard:       xx11 1111 1111 1111  // PVLD[1:0] bits = 1 (Note 2)
With collision: 1111 1111 1111 1111  // For collision detection
With fog/overlay: 0011 1111 1111 1111  // For fog/overlay use
```

### PE Clear Color Value Register

```
Binary: xx00 xxxx xxxx xxxx  // PVLD[1:0] bits = 0
With collision: 0000 xxxx xxxx xxxx  // For collision detection
```

---

## Sprite Configuration for Hidden Clear

### SCT Word 1 - Flag Set Bits

```
Flag set bits [3:0] = xx11  // Set PVLD[1:0] bits
```

### SCT Word 1 - Flag Check Mask

```
Flag check mask [3:0] = xx00  // (when CDen = 1)
```

### For Background Sprites (drawn before 3D)

When using sprites to draw background before 3D rendering:

```
SCT Word 0: Fnc.lvl = 0 or >= 2
SCT Word 1: Zcmp = 0  // No Z comparison, always write Zvalue
SCT Word 6: Zvalue = 0x0000  // Farthest value
```

---

## Important Notes

### Note 1: BCM and DTT Interaction

If BCM[1:0] or DTT have any operation specified, the specified clear operation will occur at screen switch time. HCE only specifies the Video Out side operation and Z comparison behavior; the post-screen-switch clear operation is still controlled by ASWP, BCM, and DTT as before.

### Note 2: Clear Mask Register Effect

PE Clear Mask Register and PE Clear Color Value Register values are also effective during Video Out side clear operations.

### Note 3: Video Out Clear Operation

The Video Out side actually clears only bits [15:14] of the display buffer (2 bits) according to PE Clear Mask Register and PE Clear Color Value Register. This allows Hidden Clear and collision detection (2 bits only) to be used simultaneously.

In that case:
- PE Clear Color Value Register[15:14] = 00
- PE Clear Mask Register[15:14] = 11

### Note 4: 320x200 Mode Limitation

**Hidden Clear Mode does NOT work correctly in 320x200 mode** (PE Control Register: WDM=1). Use only in 256x240 mode.

---

## How Hidden Clear Works

1. **During 3D/Sprite rendering**: PVLD bits are set for each drawn pixel
2. **During Video Out readout**:
   - If PVLD bits are set: pixel is displayed normally
   - If PVLD bits are clear: pixel is displayed using clear color (effectively cleared)
3. **After display**: PVLD bits are cleared by hardware
4. **Result**: No explicit clear command needed; clear happens "for free" during display

### Benefits

- Zero frame time spent on buffer clearing
- Allows more time for actual rendering
- Automatic handling - no CPU intervention needed

### Limitations

- Only works in 256x240 mode
- Requires careful register configuration
- Limited collision detection bits when combined

---

## Summary Table

| Feature | Configuration |
|---------|---------------|
| Enable Hidden Clear | Display Control: HCE = 1 |
| Disable Normal Clear | Display Control: BCM = 0 |
| Set PVLD on 3D draw | PE Mask: [15:14] = 11 |
| Clear PVLD values | PE Clear Color: [15:14] = 00 |
| Set PVLD on sprites | SCT Word 1: Flag set = xx11 |
| Valid display mode | 256x240 only (WDM = 0) |

---

## Copyright and Trademark Notice

- This technical document is part of the PC-FXGA software development tools. Please do not use this technical document for purposes other than PC-FX and PC-FXGA software development.

- Hudson Soft shall not be liable for any direct or indirect damages resulting from the use of this technical document.

- Hudson Soft does not directly answer questions regarding the contents of this technical document. Please refrain from inquiries.

- When using this technical document, please read the "Software Terms of Use" carefully.

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Sprite Supplement Part 1

## PC-FXGA Authoring Software
### GMAKER Starter Kit (Ver.1.0)
### Device: HuC6273 Sprite Supplement Documentation

**NEC Home Electronics, Ltd.**
**November 10, 1995**

---

## Table of Contents

- Chapter 1: Introduction
  - 1.1 HuC6273 Sprite Function Features
  - 1.2 Terminology Explanation
  - 1.3 About SCT (Sprite Control Table)
  - 1.4 About Parameter Tables
- Chapter 2: Creating SCT and Drawing Execution
  - 2.1 Creating SCT for Simple Sprites
  - 2.2 Setting the SCT
  - 2.3 Executing Drawing
- Chapter 3: Sprite Scaling, Rotation
  - 3.1 Sprite Scaling (Zoom)
  - 3.2 Sprite Rotation
  - 3.3 Scan Start Precision and Offset
- Chapter 4: Sprite Transformation via Parameters
  - 4.1 Trapezoid Transformation
  - 4.2 Simulating Raster Scroll
  - 4.3 Setting the Parameter Table
- Chapter 5: Using Other Features
  - 5.1 Priority Control via Z Values
  - 5.2 Using Collision Detection
  - 5.3 Vertical Raster Scroll
  - 5.4 Performance Optimization

---

## Chapter 1: Introduction

This document is a simplified summary of how to use the HuC6273's sprite functions.

The HuC6273's sprite functions are highly flexible, but parameter configuration is complex and can be difficult to understand. There are also important considerations to be aware of. To help understand sprite functions, the ASL library with source code and sample programs using ASL are provided. However, it's difficult to cover all functions, and ASL only provides commonly-used features.

Also, since ASL is positioned as sample code, tuning that would reduce source code readability has been avoided. For speed improvements, you need to understand sprite functions well and directly manipulate SCT and scan parameter tables.

This document uses symbols and structures defined in ASL for explanations. For details, refer to the header file `asl.h`.

---

## 1.1 HuC6273 Sprite Function Features

The HuC6273 sprite functions have the following characteristics:

### No Per-Line Display Limit

Unlike commonly-used line-buffer sprites, there is no limit on the number of sprites that can be displayed on a single line. This is because HuC6273 sprites are a drawing mechanism that writes images to the display buffer, so there's no need to process multiple sprites simultaneously.

### Drawing Takes Time

HuC6273 sprites are fundamentally a drawing mechanism to the display buffer. Therefore, writing to the display buffer takes time proportional to area. A simple calculation shows that about 600 16x16 pixel sprites can be drawn per 1/60 second, but in practice, access conflicts with 3D drawing functions and screen clear functions significantly reduce the drawable count. (Also, SCT setup processing time must be considered.)

If you reduce the frame rate - for example, from 60 frames per second to 30 - the time available for drawing increases, allowing more sprites to be drawn.

### Sprite Priority via Z Buffer

The HuC6273 has a Z buffer, and sprites can use Z comparison. This allows control of priority between sprites and between sprites and 3D objects using a single mechanism. Also, for individual sprites, you can set:
- Whether to perform Z comparison
- Whether to write Z values

### Scaling and Rotation

Sprites can be scaled (zoomed) and rotated. While the hardware doesn't support higher-order transformations or bi-linear filtering directly, per-line parameter specification enables pseudo-implementations of these effects.

### Per-Line Parameter Specification

You can specify sprite parameters for each scanline. This enables effects like:
- Raster scroll
- Wave distortion
- Mode-7 style effects

### Collision Detection

The display buffer has 2 bits that can be used for collision detection. This allows hardware-assisted collision detection between sprites.

---

## 1.2 Terminology

| Term | Description |
|------|-------------|
| SCT | Sprite Control Table - attribute table defining sprite properties |
| Texture Buffer | Memory storing sprite pattern data (also used for 3D textures) |
| Display Buffer | Screen output buffer where sprites are drawn |
| Bank | One of 16 texture buffer sections (256x256 pixels each) |
| Function Level | Complexity level of sprite (0-7) |
| Texel | Texture element - one pixel in texture buffer |
| Scan | Process of reading texture pixels during sprite drawing |

---

## 1.3 About SCT (Sprite Control Table)

The SCT is a 16-word (32-byte) table that defines sprite attributes. It must be placed at a 32-byte boundary in the texture buffer.

### SCT Word Summary

| Word | Name | Description |
|------|------|-------------|
| 0 | head | Function level, flip flags, bank select |
| 1 | cntl | Collision, Z compare, flag bits |
| 2 | dsp_x_pos | Display X position |
| 3 | dsp_y_pos | Display Y position |
| 4 | dsp_xy_size | Display width and height |
| 5 | src_xy_pos | Source position in texture |
| 6 | z_value | Z depth value |
| 7 | src_xy_size | Source width and height |
| 8 | src_x_off | X scan start offset |
| 9 | src_y_off | Y scan start offset |
| 10 | src_x_scan | X scan increment |
| 11 | src_y_scan | Y scan increment |
| 12-13 | param_addr | Parameter table address |
| 14-15 | reserved | Reserved |

### Words Used by Function Level

| Fnc Level | Words Used | Features |
|-----------|------------|----------|
| 0 | 0-7 (8 words) | Simple sprite |
| 1 | 0-7 (8 words) | Simple + Z |
| 2 | 0-11 (12 words) | Zoom/Rotate |
| 3 | 0-11 (12 words) | Zoom/Rotate + Z |
| 4 | 0-15 (16 words) | Per-line parameters |
| 5 | 0-15 (16 words) | Parameters + Z |

---

## 1.4 About Parameter Tables

For Function Level 4 and 5, a parameter table provides per-scanline control. The parameter table must be placed at a 16-byte boundary.

### Parameter Table Entry (4 words per line)

| Word | Name | Description |
|------|------|-------------|
| 0 | x_off | X offset for this scanline |
| 1 | y_off | Y offset for this scanline |
| 2 | x_scan | X scan increment for this scanline |
| 3 | y_scan | Y scan increment for this scanline |

The number of entries should match the sprite's display height.

---

## Chapter 2: Creating SCT and Drawing Execution

### 2.1 Creating SCT for Simple Sprites

Below is an example of creating an SCT for a simple 1:1 sprite in C:

```c
// Variables:
// sct ............ SCT storage area
// bank ........... Texture bank containing sprite pattern (0-15)
// srcX, srcY ..... Position in texture bank
// sizeX, sizeY ... Sprite dimensions
// dstX, dstY ..... Display buffer destination position

sct.head = ASL_VAL_FNC_SIMPLE | (bank & ASL_MSK_BANKSEL);
sct.cntl = 0;
sct.dsp_x_pos = dstX & ASL_MSK_DSP_X_POS;
sct.dsp_y_pos = dstY & ASL_MSK_DSP_Y_POS;
sct.dsp_xy_size = ((sizeX - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);
sct.src_xy_pos = (srcX & ASL_MSK_SRC_X_POS)
    | ((srcY << ASL_SFT_SRC_Y_POS) & ASL_MSK_SRC_Y_POS);
sct.src_xy_size = ((sizeX - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);
```

**Important Notes:**

1. The function level for simple sprites is `ASL_VAL_FNC_SIMPLE`
2. For simple sprites, only 8 words (words 0-7) are used
3. Display size and source size use **(size - 1)** format
4. X position can be negative (for partial off-screen sprites)

---

### 2.2 Setting the SCT

The SCT must be placed in the texture buffer. Use the texture buffer direct access function:

```c
// Address calculation
// SCT must be at 32-byte (16-word) boundary
texAddr = (bank << 16) | (ypos << 8) | xpos;

// Write SCT to texture buffer
WriteTextureBuffer(texAddr, &sct, sizeof(sct));
```

---

### 2.3 Executing Drawing

Start sprite drawing by writing to the Sprite Control Register:

```c
// Calculate SCT address for hardware
sctAddr = CalculateSCTAddress(bank, xpos, ypos);

// Start sprite drawing
// Lower 11 bits = number of sprites (for chained SCTs)
WriteMemReg(Sprite_Control_Reg, sctAddr | spriteCount);
```

**Important**: Sprite drawing takes time. You may need to wait for completion or use double buffering.

---

## Chapter 3: Sprite Scaling and Rotation

### 3.1 Sprite Scaling (Zoom)

To scale a sprite, use Function Level 2 (`ASL_VAL_FNC_ZOOMROT`) and set the scan parameters.

#### Example: 2x Zoom (Magnification)

```c
sct.head = ASL_VAL_FNC_ZOOMROT | (bank & ASL_MSK_BANKSEL);
sct.cntl = 0;
sct.dsp_x_pos = dstX & ASL_MSK_DSP_X_POS;
sct.dsp_y_pos = dstY & ASL_MSK_DSP_Y_POS;

// Display size is 2x the source size
sct.dsp_xy_size = ((sizeX * 2 - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY * 2 - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);

sct.src_xy_pos = (srcX & ASL_MSK_SRC_X_POS)
    | ((srcY << ASL_SFT_SRC_Y_POS) & ASL_MSK_SRC_Y_POS);

// Source size is original size
sct.src_xy_size = ((sizeX - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);

// Scan starts at top-left of source
sct.src_x_off = 0;
sct.src_y_off = 0;

// For 2x magnification, scan at half speed
// 256 = 1.0 in 8.8 fixed point format
sct.src_x_scan = 256 / 2;  // = 128
sct.src_y_scan = 0;
```

### Understanding Scan Parameters

The `src_x_scan` and `src_y_scan` values define how texture coordinates change per display pixel:

- **1.7.8 fixed-point format**
- Value of 256 = 1.0 (1:1 mapping)
- Value of 128 = 0.5 (2x magnification)
- Value of 512 = 2.0 (0.5x reduction)

For each display pixel at (dx, dy):
```
texture_x = src_x_off + dx * src_x_scan - dy * src_y_scan
texture_y = src_y_off + dx * src_y_scan + dy * src_x_scan
```

When a scanline completes and moves down one pixel:
```
offset += (-src_y_scan, src_x_scan)
```

---

### 3.2 Sprite Rotation

Rotation is achieved by setting appropriate `src_x_scan` and `src_y_scan` values.

For rotation by angle theta:
```
src_x_scan = cos(theta) * 256
src_y_scan = sin(theta) * 256
```

#### Example: 45-Degree Rotation

```c
// cos(45) = sin(45) = 0.707...
// 0.707 * 256 = 181

sct.src_x_scan = 181;
sct.src_y_scan = 181;
```

#### Example: 90-Degree Rotation

```c
// cos(90) = 0, sin(90) = 1.0
sct.src_x_scan = 0;
sct.src_y_scan = 256;
```

---

### 3.3 Scan Start Precision and Offset

The `src_x_off` and `src_y_off` values specify where scanning begins within the source texture:

- **8.8 fixed-point format**
- Relative to `src_x_pos` and `src_y_pos`
- Can specify sub-pixel starting positions

#### Centering Rotation

For rotation around the sprite center rather than top-left:

```c
// Calculate center offset
centerX = (sizeX / 2) << 8;  // Convert to 8.8
centerY = (sizeY / 2) << 8;

// Offset to center
sct.src_x_off = centerX - (dispSizeX / 2) * src_x_scan
                        + (dispSizeY / 2) * src_y_scan;
sct.src_y_off = centerY - (dispSizeX / 2) * src_y_scan
                        - (dispSizeY / 2) * src_x_scan;
```

---

## Chapter 4: Sprite Transformation via Parameters

### 4.1 Trapezoid Transformation

Using per-line parameters (Function Level 4), you can create trapezoid (perspective) effects by varying the scan increment per line.

#### Example: Pseudo-3D Floor Effect

```c
// For each scanline y (0 to height-1):
for (y = 0; y < height; y++) {
    // Calculate perspective scale for this line
    // Lines closer to bottom (larger y) should scan faster
    float scale = 1.0 + (y / (float)height) * perspectiveFactor;

    paramTable[y].x_off = calculateXOffset(y);
    paramTable[y].y_off = y << 8;  // 8.8 format
    paramTable[y].x_scan = (int)(256 / scale);
    paramTable[y].y_scan = 0;
}
```

---

### 4.2 Simulating Raster Scroll

Per-line parameters enable raster scroll effects where each scanline can have a different horizontal offset.

#### Example: Wave Effect

```c
// Create wave distortion
for (y = 0; y < height; y++) {
    float wave = sin(y * 0.1 + phase) * amplitude;

    paramTable[y].x_off = (int)(wave * 256);  // 8.8 format
    paramTable[y].y_off = y << 8;
    paramTable[y].x_scan = 256;  // 1:1 horizontal
    paramTable[y].y_scan = 0;
}
```

---

### 4.3 Setting the Parameter Table

The parameter table must be placed in texture buffer at a 16-byte boundary:

```c
// SCT setup for parameter mode
sct.head = ASL_VAL_FNC_PARAM | (bank & ASL_MSK_BANKSEL);

// Set parameter table address
// Address is 32-bit, split into two 16-bit words
uint32_t paramAddr = CalculateTextureAddress(paramBank, paramX, paramY);
sct.param_addr_hi = (paramAddr >> 16) & 0xFFFF;
sct.param_addr_lo = paramAddr & 0xFFFF;

// Upload parameter table to texture buffer
WriteTextureBuffer(paramAddr, paramTable, sizeof(paramTable));
```

---

## Important Performance Considerations

1. **Parameter mode is slower** - Processing per-line parameters adds overhead
2. **Large sprites are expensive** - Drawing time is proportional to pixel count
3. **Consider frame rate tradeoffs** - Reducing to 30fps doubles available drawing time
4. **Minimize SCT transfers** - Keep frequently-used sprites resident in texture buffer
5. **Use appropriate function level** - Don't use zoom/rotate for 1:1 sprites

---

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**


---


# HuC6273 2D/3D Graphics Processor - Sprite Supplement Part 2

## Chapter 3: Sprite Scaling and Rotation (Continued)

---

### 3.1 Sprite Scaling (Detailed)

Below is a C language example of creating an SCT to draw a sprite scaled 2x:

```c
// Variables:
// sct ............... SCT storage area
// bank .............. Texture bank containing sprite pattern
// srcX, srcY ........ Position in texture bank
// sizeX, sizeY ...... Original sprite size
// dstX, dstY ........ Display buffer destination position

sct.head = ASL_VAL_FNC_ZOOMROT | (bank & ASL_MSK_BANKSEL);
sct.cntl = 0;
sct.dsp_x_pos = dstX & ASL_MSK_DSP_X_POS;
sct.dsp_y_pos = dstY & ASL_MSK_DSP_Y_POS;

// Display size is 2x, so multiply by 2
sct.dsp_xy_size = ((sizeX * 2 - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY * 2 - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);

sct.src_xy_pos = (srcX & ASL_MSK_SRC_X_POS)
    | ((srcY << ASL_SFT_SRC_Y_POS) & ASL_MSK_SRC_Y_POS);

// Source size remains original
sct.src_xy_size = ((sizeX - 1) & ASL_MSK_DSP_X_SIZE)
    | (((sizeY - 1) << ASL_SFT_DSP_Y_SIZE) & ASL_MSK_DSP_Y_SIZE);

// Scan offset - start at top-left
sct.src_x_off = 0;
sct.src_y_off = 0;

// For 2x magnification, scan at half speed
sct.src_x_scan = 256 / 2;  // = 128 (0.5 in 1.7.8)
sct.src_y_scan = 0;
```

### Understanding the Scan Parameters

For scaling/rotation sprites, the function level is `ASL_VAL_FNC_ZOOMROT`. This level uses 12 words (words 0-11) from the SCT.

Since the display size is doubled, `dsp_x_size` and `dsp_y_size` are set to 2x values. You also need to set `src_x_size` and `src_y_size` to the original sprite pattern size.

**src_x_off, src_y_off**: These specify the scan starting point for reading from the texture buffer, as relative coordinates from `src_x_pos` and `src_y_pos`. Here, both are 0 (same position as src_x_pos, src_y_pos) to start from the top-left.

**src_x_scan, src_y_scan**: These parameters specify how far to scan in the texture buffer when the display buffer scan advances by 1 pixel.

- Display buffer horizontal advance of 1 pixel -> texture buffer advances by (src_x_scan, src_y_scan)
- Display buffer vertical advance of 1 line -> texture buffer advances by (-src_y_scan, src_x_scan)

### Fixed-Point Format

`src_x_scan` and `src_y_scan` use **1.7.8 fixed-point format**:
- Bit 15: Sign
- Bits 14-8: Integer part (7 bits)
- Bits 7-0: Fractional part (8 bits)

This allows sub-texel precision scanning.

For 2x magnification:
- We want 1 texel per 2 display pixels
- scan value = 256/2 = 128 (which is 0.5 in 1.7.8 format)

---

### 3.2 Sprite Rotation (Detailed)

For rotation, set both `src_x_scan` and `src_y_scan`:

```c
// Rotate by angle theta (in radians)
// cos and sin return values in range [-1, 1]

int cosVal = (int)(cos(theta) * 256);  // Scale to 1.7.8
int sinVal = (int)(sin(theta) * 256);

sct.src_x_scan = cosVal;
sct.src_y_scan = sinVal;
```

#### Rotation Examples

| Angle | cos | sin | src_x_scan | src_y_scan |
|-------|-----|-----|------------|------------|
| 0 | 1.0 | 0.0 | 256 | 0 |
| 45 | 0.707 | 0.707 | 181 | 181 |
| 90 | 0.0 | 1.0 | 0 | 256 |
| 180 | -1.0 | 0.0 | -256 | 0 |
| 270 | 0.0 | -1.0 | 0 | -256 |

---

### 3.3 Scan Start Precision and Offset

The scan offset values (`src_x_off`, `src_y_off`) use **8.8 fixed-point format**:
- Bits 15-8: Integer part (8 bits)
- Bits 7-0: Fractional part (8 bits)

This allows specifying sub-pixel starting positions for smooth animation and rotation around arbitrary points.

#### Rotation Around Center

To rotate a sprite around its center rather than the top-left corner:

```c
// Calculate the display center
int displayCenterX = dispSizeX / 2;
int displayCenterY = dispSizeY / 2;

// Calculate source center in 8.8 format
int srcCenterX = (srcSizeX / 2) << 8;
int srcCenterY = (srcSizeY / 2) << 8;

// Calculate offset to rotate around center
// When display is at center, texture should be at center
sct.src_x_off = srcCenterX
    - displayCenterX * src_x_scan
    + displayCenterY * src_y_scan;

sct.src_y_off = srcCenterY
    - displayCenterX * src_y_scan
    - displayCenterY * src_x_scan;
```

---

## Chapter 4: Sprite Transformation via Parameters (Continued)

### 4.1 Trapezoid Transformation (Detailed)

Using per-line parameters (Function Levels 4 and 5), you can achieve pseudo-3D perspective effects.

```c
SCT_ENTRY sct;
PARAM_ENTRY paramTable[MAX_HEIGHT];

// Setup SCT for parameter mode
sct.head = ASL_VAL_FNC_PARAM | (bank & ASL_MSK_BANKSEL);
sct.cntl = 0;
sct.dsp_x_pos = dstX;
sct.dsp_y_pos = dstY;
sct.dsp_xy_size = ((dispWidth - 1) & 0xFF)
    | (((dispHeight - 1) << 8) & 0xFF00);

// Set source info
sct.src_xy_pos = (srcX & 0xFF) | ((srcY << 8) & 0xFF00);
sct.src_xy_size = ((srcWidth - 1) & 0xFF)
    | (((srcHeight - 1) << 8) & 0xFF00);

// Set parameter table address
sct.param_addr_hi = (paramAddr >> 16);
sct.param_addr_lo = (paramAddr & 0xFFFF);

// Build parameter table for perspective effect
for (int y = 0; y < dispHeight; y++) {
    // Calculate scale factor for this line
    // Near lines (larger y) = larger scale = faster scan
    float t = (float)y / (dispHeight - 1);  // 0.0 to 1.0
    float scale = 0.5 + t * 1.5;  // Example: scale from 0.5x to 2.0x

    // Calculate X offset to center the scaling
    float centerOffset = (srcWidth / 2.0) * (1.0 - 1.0/scale);

    paramTable[y].x_off = (int)(centerOffset * 256);  // 8.8 format
    paramTable[y].y_off = ((int)((float)y * srcHeight / dispHeight)) << 8;
    paramTable[y].x_scan = (int)(256 / scale);  // 1.7.8 format
    paramTable[y].y_scan = 0;
}
```

---

### 4.2 Raster Scroll Simulation

Per-line parameters enable traditional raster scroll effects.

#### Horizontal Wave Effect

```c
float phase = 0.0;  // Animation phase
float amplitude = 8.0;  // Wave amplitude in pixels
float frequency = 0.1;  // Wave frequency

for (int y = 0; y < height; y++) {
    float offset = sin(y * frequency + phase) * amplitude;

    paramTable[y].x_off = (int)(offset * 256);  // 8.8 format
    paramTable[y].y_off = y << 8;  // 8.8 format
    paramTable[y].x_scan = 256;  // 1:1 horizontal
    paramTable[y].y_scan = 0;
}

// Animate by incrementing phase each frame
phase += 0.1;
```

#### Parallax Scrolling

```c
// Different scroll speeds for different screen regions
for (int y = 0; y < height; y++) {
    float scrollSpeed;

    if (y < height / 3) {
        scrollSpeed = 0.25;  // Far background - slow
    } else if (y < height * 2 / 3) {
        scrollSpeed = 0.5;   // Mid background
    } else {
        scrollSpeed = 1.0;   // Foreground - fast
    }

    paramTable[y].x_off = (int)(scrollPosition * scrollSpeed * 256);
    paramTable[y].y_off = y << 8;
    paramTable[y].x_scan = 256;
    paramTable[y].y_scan = 0;
}
```

---

### 4.3 Parameter Table Setup

The parameter table must be placed in texture buffer at a **16-byte boundary**.

#### Parameter Table Format

Each entry is 4 words (8 bytes):

| Word | Field | Format | Description |
|------|-------|--------|-------------|
| 0 | x_off | 8.8 | X offset for this scanline |
| 1 | y_off | 8.8 | Y offset for this scanline |
| 2 | x_scan | 1.7.8 | X scan increment |
| 3 | y_scan | 1.7.8 | Y scan increment |

#### Upload to Texture Buffer

```c
// Calculate texture buffer address for parameter table
// Must be 16-byte aligned (8-word aligned)
uint32_t paramAddr = (paramBank << 16) | (paramY << 8) | paramX;

// Verify alignment
assert((paramAddr & 0x7) == 0);  // 8-word boundary

// Upload parameter table
WriteTextureBuffer(paramAddr, paramTable, sizeof(paramTable));

// Set in SCT
sct.param_addr_hi = (paramAddr >> 16) & 0xFFFF;
sct.param_addr_lo = paramAddr & 0xFFFF;
```

---

## Chapter 5: Using Other Features

### 5.1 Priority Control via Z Values

The HuC6273's Z buffer enables unified priority control between sprites and 3D objects.

#### Z Value Interpretation

- **0x0000**: Farthest (lowest priority)
- **0xFFFF**: Nearest (highest priority)

#### SCT Z Configuration

```c
// Enable Z comparison and Z write
sct.cntl = ASL_VAL_ZCMP_GTEQ  // Draw if sprite Z >= buffer Z
         | ASL_VAL_ZWEN;       // Write sprite Z to buffer

sct.z_value = spriteZDepth;    // 16-bit Z value
```

#### Z Comparison Modes

| Mode | Constant | Condition to Draw |
|------|----------|------------------|
| 0 | ASL_VAL_ZCMP_NONE | Always draw (no comparison) |
| 1 | ASL_VAL_ZCMP_GTEQ | Draw if sprite Z >= buffer Z |
| 2 | ASL_VAL_ZCMP_GT | Draw if sprite Z > buffer Z |
| 3 | ASL_VAL_ZCMP_LTEQ | Draw if sprite Z <= buffer Z |

---

### 5.2 Collision Detection

The display buffer has 2 bits (part of PVLD/Overlay) that can be used for collision detection.

#### Setting Up Collision Detection

```c
// SCT Word 1 configuration for collision detection
sct.cntl = ASL_VAL_CDEN           // Enable collision detection
         | (resultIndex << 7)      // CD result index (0-7)
         | ASL_VAL_FLAGSET(0x3)    // Set flags 0 and 1 when drawing
         | ASL_VAL_FLAGCHK(0x3);   // Check flags 0 and 1 before drawing
```

#### Reading Collision Results

After sprite drawing completes, read the collision result registers:

```c
uint16_t cdResult0 = ReadMemReg(CD_Result_Reg_0);
uint16_t cdResult1 = ReadMemReg(CD_Result_Reg_1);

// Each bit indicates collision detected for that sprite index
if (cdResult0 & (1 << spriteIndex)) {
    // Collision detected!
}
```

#### Collision Detection Flow

1. **First sprite draws**: Sets flag bits in pixels it draws
2. **Second sprite checks**: Before drawing each pixel, checks flag bits
3. **Collision recorded**: If flag bits match the check mask, collision is recorded
4. **Result available**: Read CD Result registers after drawing

---

### 5.3 Vertical Raster Scroll

While horizontal raster scroll uses per-line X offsets, vertical effects can be achieved by varying Y offsets:

```c
// Vertical wave distortion
for (int y = 0; y < height; y++) {
    // Y offset varies based on X position (conceptually)
    // Since we can't do per-column, fake it with Y distortion
    float distortion = sin(y * 0.2) * 4.0;

    paramTable[y].x_off = 0;
    paramTable[y].y_off = ((int)(y + distortion)) << 8;
    paramTable[y].x_scan = 256;
    paramTable[y].y_scan = 0;
}
```

#### Column-Based Effects

True per-column effects would require:
1. Using multiple narrow sprites
2. Or rotating the sprite 90 degrees and using horizontal parameters

---

### 5.4 Performance Optimization

#### Minimize Drawing Area

```c
// Clip sprites to visible region before drawing
if (dstX + sizeX < 0 || dstX >= SCREEN_WIDTH) return;  // Off screen
if (dstY + sizeY < 0 || dstY >= SCREEN_HEIGHT) return;

// Adjust for partial visibility
if (dstX < 0) {
    srcX -= dstX;
    sizeX += dstX;
    dstX = 0;
}
// Similar for Y, right edge, bottom edge...
```

#### Use Appropriate Function Level

```c
// Simple 1:1 sprite - use level 0 (8 words, fastest)
if (noScale && noRotation && noZBuffer) {
    sct.head = ASL_VAL_FNC_SIMPLE | bank;
}
// Scaled/rotated - use level 2 (12 words)
else if (noPerLineParams) {
    sct.head = ASL_VAL_FNC_ZOOMROT | bank;
}
// Per-line effects - use level 4 (16 words, slowest)
else {
    sct.head = ASL_VAL_FNC_PARAM | bank;
}
```

#### Batch Similar Sprites

```c
// Chain SCTs for batch processing
// All SCTs must be contiguous in texture buffer
for (int i = 0; i < numSprites; i++) {
    sctArray[i] = BuildSCT(sprites[i]);
}

// Upload all SCTs at once
WriteTextureBuffer(sctBaseAddr, sctArray, sizeof(sctArray));

// Draw all at once
WriteMemReg(Sprite_Control_Reg, sctBaseAddr | numSprites);
```

#### Pre-compute Transformations

```c
// Pre-compute rotation tables
int sinTable[360];
int cosTable[360];

for (int i = 0; i < 360; i++) {
    float rad = i * M_PI / 180.0;
    sinTable[i] = (int)(sin(rad) * 256);
    cosTable[i] = (int)(cos(rad) * 256);
}

// Use tables instead of runtime trig
sct.src_x_scan = cosTable[angle];
sct.src_y_scan = sinTable[angle];
```

---

## Performance Summary

| Operation | Relative Speed | Notes |
|-----------|---------------|-------|
| Simple sprite (Fnc 0) | Fastest | 8-word SCT |
| Z-enabled sprite (Fnc 1) | Fast | Z compare overhead |
| Zoom/Rotate (Fnc 2-3) | Medium | 12-word SCT, scan calculations |
| Per-line params (Fnc 4-5) | Slowest | 16-word SCT, param table fetch |

### Approximate Throughput

| Sprite Size | Sprites @ 60fps | Sprites @ 30fps |
|-------------|-----------------|-----------------|
| 16x16 | ~600 | ~1200 |
| 32x32 | ~150 | ~300 |
| 64x64 | ~37 | ~75 |
| 128x128 | ~9 | ~18 |

*Note: Actual performance varies based on other GPU activity (3D rendering, buffer clears, etc.)*

---

## Copyright and Trademark Notice

- This technical document is part of the PC-FXGA software development tools.
- Please do not use this technical document for purposes other than PC-FX and PC-FXGA software development.
- Hudson Soft shall not be liable for any direct or indirect damages resulting from the use of this technical document.
- Hudson Soft does not directly answer questions regarding the contents of this technical document.

**(C) 1995 HUDSON SOFT**
**(C) 1995 KUBOTA CORP.**
