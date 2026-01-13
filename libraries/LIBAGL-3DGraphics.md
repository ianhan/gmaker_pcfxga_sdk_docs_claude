# LIBAGL.A - AGL 3D Graphics Library Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**LIBAGL.A Documentation**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 AGL Overview](#11-agl-overview)
  - [1.2 Data Types](#12-data-types)
- [Chapter 2: Object Control](#chapter-2-object-control)
  - [2.1 Reset Object to World Origin - AGLResetObj](#21-reset-object-to-world-coordinate-system-origin)
  - [2.2 Rotate Object Around X Axis (Angle) - AGLRotateObjX](#22-rotate-object-around-x-axis-angle-specification)
  - [2.3 Rotate Object Around Y Axis (Angle) - AGLRotateObjY](#23-rotate-object-around-y-axis-angle-specification)
  - [2.4 Rotate Object Around Z Axis (Angle) - AGLRotateObjZ](#24-rotate-object-around-z-axis-angle-specification)
  - [2.5 Rotate Object Around X Axis (sin,cos) - AGLRotateObjXSC](#25-rotate-object-around-x-axis-sincos-specification)
  - [2.6 Rotate Object Around Y Axis (sin,cos) - AGLRotateObjYSC](#26-rotate-object-around-y-axis-sincos-specification)
  - [2.7 Rotate Object Around Z Axis (sin,cos) - AGLRotateObjZSC](#27-rotate-object-around-z-axis-sincos-specification)
  - [2.8 Scale Object - AGLScaleObj](#28-scale-object)
  - [2.9 Translate Object - AGLTranslateObj](#29-translate-object)
  - [2.10 Transform Object (Matrix) - AGLObjMulMatrix](#210-transform-object-matrix-specification)
- [Chapter 3: Material Control](#chapter-3-material-control)
  - [3.1 Finalize Lighting Parameters - AGLSetMaterial](#31-finalize-lighting-parameters)
- [Chapter 4: Light Control](#chapter-4-light-control)
  - [4.1 Set Light Intensity - AGLSetLightStrength](#41-set-light-intensity)
  - [4.2 Set Light Direction - AGLSetLightVector](#42-set-light-direction)
  - [4.3 Set Light Intensity and Direction - AGLSetLight](#43-set-light-intensity-and-direction)
  - [4.4 Reset Light Direction - AGLResetLight](#44-reset-light-direction)
  - [4.5-4.10 Rotate Light Functions](#45-410-rotate-light-functions)
  - [4.11 Transform Light Direction (Matrix) - AGLLightMulMatrix](#411-transform-light-direction-matrix-specification)
- [Chapter 5: Camera Control](#chapter-5-camera-control)
  - [5.1 Reset Camera - AGLResetCamera](#51-reset-camera)
  - [5.2-5.7 Rotate Camera Functions](#52-57-rotate-camera-functions)
  - [5.8 Zoom Camera - AGLZoomCamera](#58-zoom-camera-magnification)
  - [5.9 Translate Camera - AGLTranslateCamera](#59-translate-camera)
  - [5.10 Look At Camera - AGLLookAtCamera](#510-point-camera-at-target)
  - [5.11 Perspective Camera - AGLPerspectiveCamera](#511-apply-perspective-to-camera)
  - [5.12 Transform Camera Matrix - AGLCameraMulMatrix](#512-transform-camera-matrix-matrix-specification)
- [Chapter 6: Drawing and Other Functions](#chapter-6-drawing-and-other-functions)
  - [6.1 Initialize AGL and HuC6273 - AGLInit](#61-initialize-agl-and-huc6273)
  - [6.2 Finalize Object Operations - AGLFixObj](#62-finalize-object-operations)
  - [6.3 Draw Object - AGLPutObj](#63-draw-object)
  - [6.4 Finalize and Draw Object - AGLFixPutObj](#64-finalize-and-draw-object)
  - [6.5 Swap Frame - AGLShot](#65-swap-frame)
- [Chapter 7: Supplementary Information](#chapter-7-supplementary-information)
  - [7.1 Notes on Using AGL](#71-notes-on-using-agl)
  - [7.2 Structures and Global Variables](#72-structures-and-global-variables)

---

## Chapter 1: Introduction

### 1.1 AGL Overview

AGL is a 3D graphics library written for the HuC6273. AGL utilizes FARL functionality, so FARL must be linked together when using AGL.

The purpose of AGL is to introduce the concept of a world coordinate system not supported by HuC6273, provide a set of functions that can independently control multiple objects, cameras, and lights, and provide source code so that developers can learn the basic usage of HuC6273's 3D graphics functionality.

AGL does not cover all of HuC6273's 3D graphics functionality. AGL only handles matrix-related processing for cameras, lights, and objects, so other instructions to HuC6273 and system settings must be performed separately. Use FARL for HuC6273 and VLIB for other functionality as needed. For FARL, refer to "LIBFARL.A Documentation". For details on HuC6273's data format, coordinate system, and command specifications, refer to the HuC6273 manual.

### 1.2 Data Types

The following data types are defined in agl.h:

| Type | Description |
|------|-------------|
| `fix1015` | Fixed-point data in <1.0.15> format handled by HuC6273 |
| `fix187` | Fixed-point data in <1.8.7> format handled by HuC6273 |

---

## Chapter 2: Object Control

Controls the movement of each object (transformation from model coordinate system to world coordinate system).

The following structure (referred to as the object structure below) is defined to represent individual objects:

```c
typedef struct object {
    int       *geometryTop;         /* AGC object data storage address */
    int       geometryLength;       /* Object data length */
    Material  *material;            /* Pointer to material structure */
    int       objChanged;           /* Matrix change flag */
    fix187    objToWorld187[4][4];  /* World coordinate transformation matrix */
    fix1015   objToWorld1015[3][3]; /* World coordinate transformation matrix */
    short     dummy1;
    fix187    objMatrix[4][4];      /* Object matrix */
    fix1015   nrmMatrix[3][3];      /* Normal matrix */
    short     dummy2;
} object;
```

Pass this structure to object control functions to control object movement, and finally pass it to the AGLFixPutObj function to draw the object.

The members that the user directly sets are the following three:

| Member | Description |
|--------|-------------|
| `geometryTop` | Starting address of 3D drawing commands (AGC format model data) to transfer to HuC6273 for drawing the object. Must be a 32-bit word boundary address. |
| `geometryLength` | Length of the above AGC data (word count in 32-bit units). If the AGC data is an odd number of 16-bit words, it must be padded with 0x0000 (NOP) at the end to align to 32-bit word units. |
| `material` | Indicates the material representing the object surface texture. In AGL, material information is defined in a material structure (see Chapter 3 "Material Control"), and a pointer to the material structure is set here. If you set the material structure address in material, that material information will be set to HuC6273 during object drawing and rendering will be performed accordingly. If you set NULL in material, the HuC6273's internal material information is not updated during object drawing, and rendering uses the previously set material information. |

Other members hold status such as object matrix and normal matrix for object movement. All object movements are controlled through functions.

---

### 2.1 Reset Object to World Coordinate System Origin

**Name:** AGLResetObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLResetObj(object *obj)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |

**Description:**
Resets the object indicated by `obj` to the world coordinate system origin.

**Note:** This function is a macro.

**Return Value:** None

---

### 2.2 Rotate Object Around X Axis (Angle Specification)

**Name:** AGLRotateObjX

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjX(object *obj, int angle)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `angle` | Rotation angle (0-3599) |

**Description:**
Rotates the object indicated by `obj` around the X axis of the world coordinate system. The angle unit is 0.1 degrees, with a specifiable range of 0-3599 (0 to 359.9 degrees).

**Return Value:** None

---

### 2.3 Rotate Object Around Y Axis (Angle Specification)

**Name:** AGLRotateObjY

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjY(object *obj, int angle)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `angle` | Rotation angle (0-3599) |

**Description:**
Rotates the object indicated by `obj` around the Y axis of the world coordinate system. The angle unit is 0.1 degrees.

**Return Value:** None

---

### 2.4 Rotate Object Around Z Axis (Angle Specification)

**Name:** AGLRotateObjZ

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjZ(object *obj, int angle)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `angle` | Rotation angle (0-3599) |

**Description:**
Rotates the object indicated by `obj` around the Z axis of the world coordinate system. The angle unit is 0.1 degrees.

**Return Value:** None

---

### 2.5 Rotate Object Around X Axis (sin,cos Specification)

**Name:** AGLRotateObjXSC

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjXSC(object *obj, fix1015 SinXX, fix1015 CosXX)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `SinXX` | sin value (<1.0.15>) |
| `CosXX` | cos value (<1.0.15>) |

**Description:**
Rotates the object indicated by `obj` around the X axis of the world coordinate system. As parameters, provide sin(theta) and cos(theta) for rotation angle theta in <1.0.15> fixed-point format.

**Return Value:** None

---

### 2.6 Rotate Object Around Y Axis (sin,cos Specification)

**Name:** AGLRotateObjYSC

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjYSC(object *obj, fix1015 SinYY, fix1015 CosYY)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `SinYY` | sin value (<1.0.15>) |
| `CosYY` | cos value (<1.0.15>) |

**Description:**
Rotates the object indicated by `obj` around the Y axis of the world coordinate system.

**Return Value:** None

---

### 2.7 Rotate Object Around Z Axis (sin,cos Specification)

**Name:** AGLRotateObjZSC

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateObjZSC(object *obj, fix1015 SinZZ, fix1015 CosZZ)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `SinZZ` | sin value (<1.0.15>) |
| `CosZZ` | cos value (<1.0.15>) |

**Description:**
Rotates the object indicated by `obj` around the Z axis of the world coordinate system.

**Return Value:** None

---

### 2.8 Scale Object

**Name:** AGLScaleObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLScaleObj(object *obj, fix187 sx, fix187 sy, fix187 sz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `sx` | X-direction scale factor (<1.8.7>) |
| `sy` | Y-direction scale factor (<1.8.7>) |
| `sz` | Z-direction scale factor (<1.8.7>) |

**Description:**
Relatively scales the object indicated by `obj` by sx, sy, sz times in the X, Y, Z directions of the world coordinate system. sx, sy, sz are each in <1.8.7> fixed-point format.

**Note:** This function is a macro.

**Return Value:** None

---

### 2.9 Translate Object

**Name:** AGLTranslateObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLTranslateObj(object *obj, fix187 dx, fix187 dy, fix187 dz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `dx` | X-direction translation amount (<1.8.7>) |
| `dy` | Y-direction translation amount (<1.8.7>) |
| `dz` | Z-direction translation amount (<1.8.7>) |

**Description:**
Translates the object indicated by `obj` by dx, dy, dz in the X, Y, Z directions of the world coordinate system. dx, dy, dz are each in <1.8.7> fixed-point format.

**Note:** This function is a macro.

**Return Value:** None

---

### 2.10 Transform Object (Matrix Specification)

**Name:** AGLObjMulMatrix

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLObjMulMatrix(object *obj, fix187 m187[4][4], fix1015 m1015[3][3])
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |
| `m187` | 4x4 matrix in <1.8.7> format |
| `m1015` | 3x3 matrix in <1.0.15> format |

**Description:**
Multiplies matrix m187 with the objToWorld187 member and m1015 with objToWorld1015 of the object structure indicated by `obj`. Allows applying arbitrary geometric transformations to the object.

**Return Value:** None

---

## Chapter 3: Material Control

The following structure (referred to as the material structure below) is defined to represent object surface texture (material):

```c
typedef struct Material {
    fix1015    ambient;    /* Ambient light reflection coefficient */
    fix1015    diffuse;    /* Diffuse reflection coefficient */
    fix1015    specular;   /* Specular reflection coefficient */
    fix1015    dummy1;
    fix1015    rmat[5];    /* Parameters actually set to HuC6273 */
} Material;
```

By setting material coefficients in the material structure and setting the address of that material structure in the object structure's material member, that material information is reflected in the object's drawing (this material information, the object surface direction, light direction, and light intensity determine the actual brightness of the object surface visible on screen).

The members that the user directly sets are the following three:

| Member | Description |
|--------|-------------|
| `ambient` | Sets the intensity of light always reflected from the object surface regardless of light settings or surface direction |
| `diffuse` | Sets the ratio at which light diffuses in all directions on the object surface |
| `specular` | Sets the ratio of specular reflection on the object surface |

These are controlled by directly modifying the material structure. Each is a fixed-point value in <0.0.15> format, with values from 0x0000 to 0x7fff.

The rmat member stores lighting parameters calculated from the above three values and light intensity by the AGLSetMaterial function, and this value is set to HuC6273's TE light coefficient register by the AGLPutObj function. Note that changes to the above three values or light intensity are not actually reflected unless AGLSetMaterial is explicitly called.

Note that these lighting parameters are only reflected in rendering when ALL of the following conditions are met:

- Object data has normals attached
- HuC6273 color mode is set to I-C color mode (TE control register: ICM=1)
- HuC6273 lighting calculation is ON (TE control register: LTEN=1)

The specular setting is only effective when the following additional condition is met:

- HuC6273 specular calculation is ON (TE control register: SPEN=1)

Furthermore, to reflect lighting parameters on texture-mapped surfaces, the following setting is required:

- HuC6273 texture lighting calculation is ON (PE control register: TLEN=1)

---

### 3.1 Finalize Lighting Parameters

**Name:** AGLSetMaterial

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLSetMaterial(material *mat, int n)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `mat` | Starting address of material structure array |
| `n` | Number of material structures |

**Description:**
Reflects the current material settings and light intensity settings in the n material structures starting from mat. Unless this function is called explicitly, changes to light intensity or material are not reflected in the lighting parameters.

**Return Value:** None

---

## Chapter 4: Light Control

Function group for controlling the intensity and direction in world coordinates of the two lights (parallel lights) supported by HuC6273.

Light numbers for function arguments are defined in agl.h as:

```c
#define AGL_LIGHT0    0
#define AGL_LIGHT1    1
```

---

### 4.1 Set Light Intensity

**Name:** AGLSetLightStrength

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLSetLightStrength(int ln, fix1015 str)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number (AGL_LIGHT0 or AGL_LIGHT1) |
| `str` | Intensity (<0.0.15>) |

**Description:**
Sets the intensity of the light indicated by `ln` to `str`. str is a fixed-point value in <0.0.15> format, with values from 0x0000 to 0x7fff.

When changing light intensity, before drawing objects with materials, you need to explicitly call AGLSetMaterial to finalize that material information (lighting parameters) (see 3.1 "Finalize Lighting Parameters").

**Note:** This function is a macro.

**Return Value:** None

---

### 4.2 Set Light Direction

**Name:** AGLSetLightVector

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLSetLightVector(int ln, fix1015 vx, fix1015 vy, fix1015 vz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number |
| `vx, vy, vz` | Vector (<1.0.15>) |

**Description:**
Sets the direction of the light indicated by `ln` to (vx, vy, vz) in world coordinates. vx, vy, vz are in <1.0.15> format. This vector must be normalized to length 1. Set as a vector pointing toward the light source.

```
--------->    <Light Source>
(vx,vy,vz)
```

**Note:** This function is a macro.

**Return Value:** None

---

### 4.3 Set Light Intensity and Direction

**Name:** AGLSetLight

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLSetLight(int ln, fix1015 vx, fix1015 vy, fix1015 vz, fix1015 str)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number |
| `vx, vy, vz` | Vector (<1.0.15>) |
| `str` | Intensity (<0.0.15>) |

**Description:**
Sets the direction of the light indicated by `ln` to (vx, vy, vz) in world coordinates and the intensity to str.

**Note:** This function is a macro combining AGLSetLightVector and AGLSetLightStrength.

**Return Value:** None

---

### 4.4 Reset Light Direction

**Name:** AGLResetLight

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLResetLight(int ln)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number (AGL_LIGHT0 or AGL_LIGHT1) |

**Description:**
Initializes the vector of the light indicated by `ln` to (0.0, 0.0, 1.0). Does not change light intensity. Same as AGLSetLightVector(ln, 0.0, 0.0, 1.0).

**Note:** This function is a macro.

**Return Value:** None

---

### 4.5-4.10 Rotate Light Functions

**Names:**
- AGLRotateLightX - Rotate around X axis (angle)
- AGLRotateLightY - Rotate around Y axis (angle)
- AGLRotateLightZ - Rotate around Z axis (angle)
- AGLRotateLightXSC - Rotate around X axis (sin, cos)
- AGLRotateLightYSC - Rotate around Y axis (sin, cos)
- AGLRotateLightZSC - Rotate around Z axis (sin, cos)

**Format (example for X axis):**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateLightX(int ln, int angle)
void AGLRotateLightXSC(int ln, fix1015 SinXX, fix1015 CosXX)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number (AGL_LIGHT0 or AGL_LIGHT1) |
| `angle` | Rotation angle (0-3599) |
| `SinXX` | sin value (<1.0.15>) |
| `CosXX` | cos value (<1.0.15>) |

**Description:**
Rotates the light indicated by `ln` around the specified axis of the world coordinate system. For angle-specified versions, the angle unit is 0.1 degrees (0 to 359.9 degrees). For sin/cos versions, provide the values in <1.0.15> fixed-point format.

**Return Value:** None

---

### 4.11 Transform Light Direction (Matrix Specification)

**Name:** AGLLightMulMatrix

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLLightMulMatrix(int ln, fix1015 mx[3][3])
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `ln` | Light number (AGL_LIGHT0 or AGL_LIGHT1) |
| `mx` | 3x3 matrix in <1.0.15> format |

**Description:**
Multiplies matrix mx with the vector of the light indicated by `ln`. Allows applying arbitrary coordinate transformations to the light vector (direction).

**Return Value:** None

---

## Chapter 5: Camera Control

Function group for controlling the virtual camera set in the world coordinate system. Objects and lights are transformed from world coordinate system to normalized screen coordinate system according to this virtual camera setting.

---

### 5.1 Reset Camera

**Name:** AGLResetCamera

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLResetCamera(void)
```

**Parameters:** None

**Description:**
Resets the camera to the world coordinate system origin.

**Note:** This function is a macro.

**Return Value:** None

---

### 5.2-5.7 Rotate Camera Functions

**Names:**
- AGLRotateCameraX - Rotate around X axis (angle)
- AGLRotateCameraY - Rotate around Y axis (angle)
- AGLRotateCameraZ - Rotate around Z axis (angle)
- AGLRotateCameraXSC - Rotate around X axis (sin, cos)
- AGLRotateCameraYSC - Rotate around Y axis (sin, cos)
- AGLRotateCameraZSC - Rotate around Z axis (sin, cos)

**Format (example for X axis):**
```c
#include <farl.h>
#include <agl.h>
void AGLRotateCameraX(int angle)
void AGLRotateCameraXSC(fix1015 SinXX, fix1015 CosXX)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `angle` | Rotation angle (0-3599) |
| `SinXX` | sin value (<1.0.15>) |
| `CosXX` | cos value (<1.0.15>) |

**Description:**
Rotates the camera around the specified axis of the world coordinate system. For angle-specified versions, the angle unit is 0.1 degrees (0 to 359.9 degrees). For sin/cos versions, provide the values in <1.0.15> fixed-point format.

**Return Value:** None

---

### 5.8 Zoom Camera Magnification

**Name:** AGLZoomCamera

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLZoomCamera(fix187 zx, fix187 zy, fix187 zz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `zx` | X-direction magnification (<1.8.7>) |
| `zy` | Y-direction magnification (<1.8.7>) |
| `zz` | Z-direction magnification (<1.8.7>) |

**Description:**
Relatively scales the camera magnification by zx, zy, zz times in the X, Y, Z directions of the world coordinate system. zx, zy, zz are each in <1.8.7> fixed-point format.

**Note:** This function is a macro.

**Return Value:** None

---

### 5.9 Translate Camera

**Name:** AGLTranslateCamera

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLTranslateCamera(fix187 dx, fix187 dy, fix187 dz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `dx` | X-direction translation amount (<1.8.7>) |
| `dy` | Y-direction translation amount (<1.8.7>) |
| `dz` | Z-direction translation amount (<1.8.7>) |

**Description:**
Translates the camera by dx, dy, dz in the X, Y, Z directions of the world coordinate system. dx, dy, dz are each in <1.8.7> fixed-point format.

**Return Value:** None

---

### 5.10 Point Camera at Target

**Name:** AGLLookAtCamera

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLLookAtCamera(fix187 x, fix187 y, fix187 z,
                     fix1015 vx, fix1015 vy, fix1015 vz)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `x, y, z` | Target point coordinates (<1.8.7>) |
| `vx, vy, vz` | Up direction vector (<1.0.15>) |

**Description:**
Points the camera at coordinates (x, y, z) and aligns the camera's up direction to vector (vx, vy, vz). However, if the distance between the camera position and target point is 0, nothing is done.

Target point (x, y, z) specifies coordinates in world coordinate system in <1.8.7> fixed-point format.

Up direction vector (vx, vy, vz) specifies the vector when camera direction is taken as the Z axis direction, in <1.0.15> fixed-point format.

**Note:** In the current version, vz is ignored and treated as a 2D vector (vx, vy). This 2D vector (vx, vy) must be normalized to length 1.

**Return Value:** None

---

### 5.11 Apply Perspective to Camera

**Name:** AGLPerspectiveCamera

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLPerspectiveCamera(fix187 prs)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `prs` | Perspective parameter (<1.8.7>) |

**Description:**
Applies prs amount of perspective to the camera (i.e., coordinate transformation from world coordinate system to normalized screen coordinate system). prs is in <1.8.7> fixed-point format.

**Note:** This function is a macro.

**Return Value:** None

---

### 5.12 Transform Camera Matrix (Matrix Specification)

**Name:** AGLCameraMulMatrix

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLCameraMulMatrix(fix187 m187[4][4], fix1015 m1015[3][3])
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `m187` | 4x4 matrix in <1.8.7> format |
| `m1015` | 3x3 matrix in <1.0.15> format |

**Description:**
Multiplies matrix m187 with the camera structure's camMatrix187 member and m1015 with camMatrix1015. Allows applying arbitrary geometric transformations to the camera (i.e., coordinate transformation from world coordinate system to normalized screen coordinate system).

**Return Value:** None

---

## Chapter 6: Drawing and Other Functions

### 6.1 Initialize AGL and HuC6273

**Name:** AGLInit

**Format:**
```c
#include <farl.h>
#include <agl.h>
int AGLInit(void)
```

**Parameters:** None

**Description:**
Performs AGL internal state and HuC6273 initialization. Call once at the beginning.

For HuC6273 initialization, it calls FarlInit, and FarlInit's return value becomes AGLInit's return value. For FarlInit's behavior, refer to "LIBFARL.A Documentation".

AGL internal state is initialized as follows:

| Component | Initial State |
|-----------|---------------|
| Camera | State from AGLResetCamera() |
| Light AGL_LIGHT0 | Direction = (0.0, 0.0, 1.0), Intensity = 1.0 (maximum) |
| Light AGL_LIGHT1 | Direction = (0.0, 0.0, 1.0), Intensity = 0.0 (zero) |

**Return Value:** FarlInit's return value (see "LIBFARL.A Documentation")

---

### 6.2 Finalize Object Operations

**Name:** AGLFixObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLFixObj(object *obj)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |

**Description:**
Finalizes operations (rotation, translation, etc.) performed on the object indicated by `obj`. Camera operations are also reflected on each object here. To reflect camera operations on objects, you need to call this function even for objects that are not drawn.

**Return Value:** None

---

### 6.3 Draw Object

**Name:** AGLPutObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLPutObj(object *obj)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |

**Description:**
Draws the object indicated by `obj`. If the object has material information, lighting parameters are set to HuC6273's TE light coefficient register beforehand.

Before calling this function, you need to call AGLFixObj. Also, if the object has material information and that material or light intensity has been changed, you need to call AGLSetMaterial for that material beforehand.

**Return Value:** None

---

### 6.4 Finalize and Draw Object

**Name:** AGLFixPutObj

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLFixPutObj(object *obj)
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `obj` | Pointer to object structure |

**Description:**
Finalizes operations (rotation, translation, etc.) performed on the object indicated by `obj`, reflects camera operations on the object, and then draws the object. If the object has material information, lighting parameters are set to HuC6273's TE light coefficient register beforehand.

Normally, use this function for object drawing.

**Note:** This function is a macro.

**Return Value:** None

---

### 6.5 Swap Frame

**Name:** AGLShot

**Format:**
```c
#include <farl.h>
#include <agl.h>
void AGLShot(void)
```

**Parameters:** None

**Description:**
Swaps the display buffer. The previous drawing surface becomes the display surface, and the previous display surface becomes the new drawing surface. Also, AGL internal state is reset for the new frame's drawing.

If sprite drawing was performed, wait for sprite drawing to complete before calling this function.

Also, this function does not wait for swap completion, so after calling this function, wait for swap operation completion before modifying HuC6273 registers related to swap operation or starting sprite drawing execution.

**Return Value:** None

---

## Chapter 7: Supplementary Information

### 7.1 Notes on Using AGL

AGL is written emphasizing speed and simplicity, so it performs almost no checking of passed parameters. Therefore, be careful not to set values outside the range.

Each AGL function operates by repeatedly calculating on one internally held matrix. Note the following points:

- Changing the order in which functions are called also changes the calculation result. Be careful about the order of function calls. For example, moving an object and then rotating it gives a different result than rotating and then moving.

- Errors accumulate as calculations are repeated. AGL is written to minimize use of floating-point for speed, so calculation precision is not very high. Be careful not to let errors become too large.

### 7.2 Structures and Global Variables

AGL has the following two global variables. Since they are all operated through functions, users do not directly modify them.

**Camera Information:**
```c
struct camera __AGLCamera;
```

Holds camera information. The camera structure is defined as follows:

```c
typedef struct camera {
    fix187      camMatrix187[4][4];     /* Camera matrix 1 */
    fix1015     camMatrix1015[3][3];    /* Camera matrix 2 */
    int         camChanged;             /* Matrix change flag */
} camera;
```

**Light Information:**
```c
struct light __AGLLight[2];
```

Holds information for two lights. The light structure is defined as follows:

```c
typedef struct light {
    fix1015     lightVector[3];         /* Light vector (direction) */
    fix1015     lightStrength;          /* Light intensity */
    int         lightChanged;           /* Light vector change flag */
} light;
```

**Matrix Details:**

camMatrix187 and camMatrix1015 in the camera structure hold the coordinate transformation matrix from world coordinate system to normalized screen coordinate system.

objToWorld187 and objToWorld1015 in the object structure (see Chapter 2 "Object Control") hold the coordinate transformation matrix from the object's model coordinate system to world coordinate system. objMatrix and nrmMatrix are copies of camMatrix187 and camMatrix1015 respectively. During object drawing, the result of multiplying objToWorld187 by objMatrix is set to HuC6273's TE object matrix, and the result of multiplying objToWorld1015 by nrmMatrix is set to HuC6273's TE normal matrix.

**Change Flag Values:**

| Flag | Value | Description |
|------|-------|-------------|
| objChanged | -2 | Object has been reset. Both objToWorld187 and objToWorld1015 matrices are identity matrices. |
| objChanged | -1 | Only objToWorld187 has been changed. objToWorld1015 is identity matrix. |
| objChanged | 1 | Both objToWorld187 and objToWorld1015 have been changed. |
| camChanged | -2 | Only camera reset has been performed. Both camMatrix187 and camMatrix1015 are identity matrices. |
| camChanged | -1 | Only camMatrix187 has been changed. camMatrix1015 is identity matrix. |
| camChanged | 1 | Both camMatrix187 and camMatrix1015 have been changed. |
| lightChanged | 0 | Light is in reset state. |
| lightChanged | 1 | Light direction has been changed. |
| lightChanged | -1 | Light vector has already been transferred. |

---

## Copyright and Trademarks

- LIBAGL.A and LIBAGL.TXT (hereinafter "this software") are part of the PC-FXGA software development tools. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software. Please refrain from making inquiries.

- When using this software, please read the "Software Terms of Use" carefully.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
(C)1995 KUBOTA CORP.
