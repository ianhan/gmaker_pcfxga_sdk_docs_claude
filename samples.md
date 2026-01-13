# PC-FXGA Sample Programs

**PC-FXGA Authoring Software "GMAKER" Starter Kit**

This document consolidates all sample program documentation from the GMAKER SDK.

---

## Table of Contents

- [Sample Overview](#sample-overview)
- [Sample Game: BULLY OFF](#sample-game-bully-off)
  - [File List](#file-list)
  - [How to Play](#how-to-play)
  - [Program Flow Diagram](#program-flow-diagram)
  - [Memory Map](#memory-map)
- [3D Graphics Samples (AGL)](#3d-graphics-samples-agl)
- [Sprite Samples (ASL)](#sprite-samples-asl)
- [Low-Level Graphics Samples (FARL)](#low-level-graphics-samples-farl)
- [ADPCM Audio Samples](#adpcm-audio-samples)
  - [ADPPLAY Quick Manual](#adpplay-quick-manual)
  - [PCM Data Collection](#pcm-data-collection)
- [PLUS Kit Samples](#plus-kit-samples)
  - [HuC6270/HuC6272 Display Sample](#huc6270huc6272-display-sample)
  - [Mouse Sample](#mouse-sample)
  - [MIXPLAY Video Player](#mixplay-video-player)
  - [PSG Driver](#psg-driver)
  - [MMC MML Compiler](#mmc-mml-compiler)
  - [SCSI Driver Programming](#scsi-driver-programming)

---

## Sample Overview

**NEC Home Electronics, Ltd. - November 10, 1995**

### GAME - Sample Game

| File | Description |
|------|-------------|
| BULLYOFF.TXT | Quick operation documentation |
| README.TXT | File list |
| FLOW.TXT | Flowchart |
| MEMORY.TXT | Memory map |
| BULLYOFF.EX | Executable file |
| START.BAT | Startup batch file |

### FARL - Low-Level Graphics Samples

**BUTAJ:**
| File | Description |
|------|-------------|
| README.TXT | Documentation |
| BUTA.EX | Executable |

**CUBE:**
| File | Description |
|------|-------------|
| README.TXT | Documentation |
| CUBE.EX | Executable |

**HELI:**
| File | Description |
|------|-------------|
| README.TXT | Documentation |
| HELI.EX | Executable |

**BUTACMT:**
| File | Description |
|------|-------------|
| README.TXT | Documentation |
| BUTA.EX | Executable |

### AGL - 3D Graphics Library Samples

| File | Description |
|------|-------------|
| README.TXT | Documentation |
| CUBE27.EX | 27 rotating cubes |
| CUBES.EX | Variable cube count |
| LOOK1.EX | Camera tracking |
| LOOK2.EX | Camera orbit |
| RUN.EX | Corner navigation |
| SAMP1.EX | Basic rotation |
| SAMP2.EX | Translated camera |
| OTEST.EX | Object test |
| CTEST.EX | Camera test |
| LTEST.EX | Light test |

### ASL - Sprite Library Samples

| File | Description |
|------|-------------|
| README.TXT | Documentation |
| TEXLOAD.EX | Image file transfer |
| SPROT.EX | Sprite rotation |
| SPZOOM.EX | Sprite zoom |
| SPZROT.EX | Zoom + rotation |
| SPQUAD.EX | Quad sprites |
| SPWAVE.EX | Wave effect |
| SPVWAVE.EX | Vertical wave |
| SPTWIST.EX | Twist effect |

### COMMON - Shared Libraries

| File | Description |
|------|-------------|
| LIBCMN73.A | Common library |

### ADPCM - Audio Samples

| File | Description |
|------|-------------|
| ADPPLAY.TXT | Documentation |
| README.TXT | File list |
| ADPPLAY.EX | Executable |
| DATA/ | PCM data collection |

---

## Sample Game: BULLY OFF

A complete sample game demonstrating FARL, AGL, and ASL libraries.

### File List

#### Documentation Files

| File | Description |
|------|-------------|
| README.TXT | This file |
| BULLYOFF.TXT | Sample game startup/operation instructions |
| FLOW.TXT | Overall game flow diagram |
| MEMORY.TXT | Simple memory map |

#### Executable Files

| File | Description |
|------|-------------|
| START.BAT | Sample game startup batch file |
| BULLYOFF.EX | Sample game executable |
| SOUND.EX | Sample game sound data |

#### Build Files

| File | Description |
|------|-------------|
| MK.BAT | Sample game build batch file |
| LINKFILE | Linker indirect file |

#### Source Files

| File | Description |
|------|-------------|
| ADPCM.C | Load ADPCM data and set to KRAM |
| ASIN.C | Calculate arctangent |
| BOSS.C | Boss behavior |
| CAMERA.C | Camera movement |
| CAR.C | Vehicle object data |
| DWARF.C | ROUND 1 enemy AI routine |
| ELF.C | ROUND 2 enemy AI routine |
| FALL.C | Fall animation |
| FILEIO.C | File operations |
| FONT.C | Font object data |
| GAME.C | Game manager and others |
| GROUND.C | Field initialization, size calculation by remaining time |
| HUMAN.C | 1P vs COM player |
| HUMAN1.C | 1P vs 2P (Player 1) |
| HUMAN2.C | 1P vs 2P (Player 2) |
| INITDEV.C | Various device initialization |
| INITVAR.C | Variable declarations |
| MAIN.C | Main routine |
| MSL.C | Menu and pause handling |
| OBJECT.C | Object manager and collision detection |
| PADCTRL.C | Pad input processing |
| TITLE.C | Title screen |
| TRANS.C | Data transfer routines |

---

### How to Play

#### How to Start

Run `start.bat`. On the title screen, select the game mode using Up/Down on Pad 1, then press RUN button to start the game.

#### 1P vs COM

An enemy is on the field. Knock the enemy off the field within the time limit to win. The field shrinks as time runs out. Be careful!

**Note:** The final boss has a different way to defeat.

#### 1P vs 2P

In versus mode, first select your vehicle. Select with Up/Down and confirm with Button 1.

Each vehicle has different parameters and characteristics:
- **Acc** (Acceleration)
- **Brk** (Braking power)
- **Hnd** (Handling performance)
- **Wgt** (Vehicle weight)

More stars indicate higher values.

During the game, the top screen is Player 1 and the bottom screen is Player 2.

**Note:** Two pads are required for versus mode.

#### Controls

| Input | Action |
|-------|--------|
| Up | Vehicle selection, Game mode selection |
| Down | Vehicle selection, Game mode selection |
| Left | Turn left |
| Right | Turn right |
| Button 1 | Brake |
| Button 2 | Accelerate |
| Button 3 | Brake |

#### Radar

The radar in the upper left of the game screen shows your position as a blue dot and the enemy as a red dot.

#### Installation

Since the program loads data, please copy to the hard disk maintaining the directory structure exactly as is.

---

### Program Flow Diagram

**Note:** Due to representing the flow with text characters, this uses a notation different from standard flowcharts.

#### 1. Main Routine

```
   (START)              main.c
      |
  +--------+            libm.a: DevInit()
  |  Init  |            initdev.c: UserInitDev()
  +--------+
      |
  +--------+            game.c: ResetGame()
  |  Game  |            game.c: game()
  +--------+
      |
   ( END )
```

#### 2. Peripheral Device Initialization

```
   ( Init )             initdev.c
      |
  +--------------+      libm.a: DevInit()
  |  Peripheral  |      UserInitDev()
  |    Chip      |        Color palette transfer, AGL initialization/settings
  |    Init      |        Raster interrupt driver routine init, PSG init
  +--------------+        Pad reading init, display settings
      |
   ( END )
```

#### 3. Game Start Settings

```
   (Game)
      |                         game.c: ResetGame()
  +------------------------+
  | Font, Texture Transfer |
  +------------------------+
      |
  +-------------------------------+
  | Player Setup, Boss Core Pos   |
  | Initialization                |
  +-------------------------------+
      |
  +------------------+              game.c: Opening()
  | Opening Sequence |    Game mode (1P vs COM, 1P vs 2P) selection
  +------------------+
      |
  +----------------------+          game.c: InitGame()
  | Game Start Init      |    Player position init, ground setup, collision
  +----------------------+    param init, control routine setup by game mode,
      |                       background/ground texture loading by round
  +---------------------+
  | Game Start Logo     |           game.c: GameStart()
  +---------------------+
      |
  +------------+
  | Game Main  |                    game.c: GameMain()
  +------------+
      |
  +---------------------+
  | Win/Loss Sequence   |           game.c: GameMatch()
  | (when one loses)    |
  +---------------------+
      |
   ( END )
```

#### 4. Game Main

```
   (Game Main)                      game.c: GameMain.c
      |
  +-------------+
  | Pad Reading |
  +-------------+
      |
  +----------------+       +---------------+
  | Paused?        |--YES->| Pause Process | msl.c: Pause()
  +----------------+       +---------------+
      | No                         |
      |<---------------------------+
  +----------------+       +----------------------+
  | Boss Round?    |--YES->| Boss Object Manager  | object.c: BossObjectMan()
  +----------------+       +----------------------+
      | No                         |
  +-------------------+            |
  | Object Manager    | object.c: ObjectMan()
  +-------------------+            |
      |                            |
      |<---------------------------+
  +------------------+
  | Ground Size Calc | ground.c: SetGround()
  +------------------+
      |
  +-----------+       +----------------------------------+
  | vs COM?   |--YES->| Draw objects from camera's own  | camera.c: SetCamera()
  +-----------+       | viewpoint only                  | object.c: DrawObjects()
      | No (1P vs 2P) +----------------------------------+ DrawGround()
  +--------------------+           |
  | 1P vs 2P Screen    |           |
  | Drawing            |           |
  +--------------------+           |
      |                            |
      |<---------------------------+
  +---------------------+
  | Each Player Move    |
  +---------------------+
      |
  +------------------+
  | Remaining Time   |
  | Drawing          |
  +------------------+
      |
  +------------------+
  | Engine Sound     |
  | Playback         |
  +------------------+
      |
  +---------------------+
  | Object Draw Surface |
  | Swap                |
  +---------------------+
      |
   ( END )
```

#### 5. Object Manager (General/Boss)

```
   (START)              object.c: ObjectMan()
                        object.c: BossObjectMan()
      |
  +---------------+     object.c: IfCollision()
  | Collision     |     object.c: IfBossCollision()
  | Processing    |
  +---------------+
      |
  +---------------------------+
  | Collision Vector Addition |
  | & Vehicle Position Move   |
  +---------------------------+
      |
  +--------------+
  | Fall Check   |      fall.c: IfFall()
  +--------------+
      |
   ( END )
```

#### 6. Collision Processing

**General Collision:**
```
   (START)              object.c: IfCollision()
      |
  +---------------+     object.c: colsub()
  | Colliding?    |--NO----------------------+
  +---------------+                          |
      | YES                                  |
  +---------------------+                    |
  | Set Collision       |                    |
  | Effect Duration     |                    |
  +---------------------+                    |
      |                                      |
  +--------------------------------+         |
  | Add opponent's acceleration    |         |
  | by reflection coefficient      |         |
  +--------------------------------+         |
      |                                      |
  +------------------------+                 |
  | Vehicle Rotation Based |                 |
  | on Collision Position  |                 |
  +------------------------+                 |
      |                                      |
  +------------------+                       |
  | Play Collision   |                       |
  | Sound            |                       |
  +------------------+                       |
      |<-------------------------------------+
   ( END )
```

**Boss Collision:**
```
   (START)              object.c: IfBossCollision()
      |
  +---------------+     object.c: BossColsub()
  | Colliding?    |--NO----------------------+
  +---------------+                          |
      | YES                                  |
  +---------------------+                    |
  | Set Collision       |                    |
  | Effect Duration     |                    |
  +---------------------+                    |
      |                                      |
  +--------------------------------+         |
  | Add own acceleration           |         |
  | by reflection coefficient      |         |
  +--------------------------------+         |
      |                                      |
  +------------------------+                 |
  | Vehicle Rotation Based |                 |
  | on Collision Position  |                 |
  +------------------------+                 |
      |                                      |
  +------------------+                       |
  | Play Collision   |                       |
  | Sound            |                       |
  +------------------+                       |
      |<-------------------------------------+
   ( END )
```

#### 7. Fall Detection

```
   (START)              fall.c: IfFall()
      |
  +--------------------------------+
  | Is vehicle coordinate outside  |--NO--+
  | ground boundary?               |      |
  +--------------------------------+      |
      | YES                               |
  +----------------------------+          |
  | Shift vehicle to prevent   |          |
  | clipping into ground       |          |
  +----------------------------+          |
      |                                   |
  +------------------------+              |
  | Determine fall type    | fall.c: Fall1(), Fall2()
  | randomly, play fall    |              |
  | animation              |              |
  +------------------------+              |
      |<----------------------------------+
   ( END )
```

#### 8. Win/Loss Sequence

```
   (START)              game.c: GameMatch()
      |
  +-----------------+       +-----------------------------+
  | 1P vs COM Mode? |--NO-->| Display "?P WON" based on   |
  +-----------------+       | winning player              |
      | YES                 +-----------------------------+
  +----------------+       +------------+       +---------------+   |
  | Did self fall? |--NO-->| Boss       |--NO-->| YOU WON       |   |
  +----------------+       | Battle?    |       | Display       |   |
      | YES                +------------+       +---------------+   |
      |                        | YES                  |             |
      |                    +----------------+   +---------------+   |
      |                    | Boss Explosion |   | Increment     |   |
      |                    | Processing     |   | Round Number  |   |
      |                    +----------------+   +---------------+   |
      |                        |                      |             |
      |                        +--------+     +-------+             |
      |                                 |             |             |
  +-------------------------------+     |             |             |
  | Display YOU LOST then         |     |             |             |
  | GAME OVER                     |     |             |             |
  +-------------------------------+     |             |             |
      |<--------------------------------+-------------+-------------+
  +------------------------------------------+        |
  | If entered boss battle, reload vehicle   |        |
  | textures                                 |        |
  +------------------------------------------+        |
      |                                               |
  +------------------+      game.c: Opening()         |
  | Opening Sequence |      Game mode selection       |
  +------------------+      (1P vs COM, 1P vs 2P)     |
      |<----------------------------------------------+
   ( END )
```

---

### Memory Map

Approximate memory layout used in BULLY OFF.

#### Main Memory

| Address Range | Description |
|---------------|-------------|
| 00000000H - 00008000H | **Zero Page** - Place variables here for faster calculations |
| 00008000H - 0001AFFFH | **Code** - Program code is stored here |
| 0001AFFFH - 00030000H | Free space |
| 00030000H - 00040000H | **Sound** - Music data and PSG sound effect data |
| 00040000H - 00083FFFH | **Data** - Initialized data |
| 00083FFFH - 000D0000H | Free space |
| 000D0000H - 0013FFFFH | **Work** - Uninitialized work area |

**Important:** The sound data `sound.ex` is designed to be placed at 00030000H. Do not use the range 00030000H - 0003FFFFH for program, data, or work areas.

#### KRAM Layout

**Page 0:**
| Bank | Address Range | Bank A | Bank B |
|------|---------------|--------|--------|
| 0 | 00000H - 0FFFFH | HuC6272-BG0 | Unused |
| 0 | 10000H - 1FFFFH | HuC6272-BG0 (512x256 or 256x512 mode) | Unused |

**Page 1:**
| Bank | Address Range | Bank A | Bank B |
|------|---------------|--------|--------|
| 1 | 00000H - 0FFFFH | ADPCM Buffer | Unused |
| 1 | 10000H - 1FFFFH | ADPCM Buffer (continued) | Unused |

#### Texture Buffer

| Bank | Contents |
|------|----------|
| 0 | Ground texture data |
| 1 | Sprite font |
| 2 | Vehicle texture (1-1) |
| 3 | Vehicle texture (1-2) |
| 4 | Vehicle texture (2-1) |
| 5 | Vehicle texture (2-2) |

---

## 3D Graphics Samples (AGL)

```
======================================================================
         Copyright (c) KUBOTA Corporation and HUDSON SOFT,
                  1994, 1995 All Rights Reserved
======================================================================
```

Since many of these programs were written as tests while developing AGL, there isn't much exciting content. Please read the programs, compile them and be disappointed (lol), etc., using the overviews below as reference.

To compile all files, run `mkall.bat`. To compile individual files, run `mk programname` (e.g., `mk cube27`).

### cube27.c

After arranging 27 cubes in a 3x3x3 configuration, all cubes are rotated together around Y/X/Z axes. The camera is initially placed at Z-axis position 0x95 (approximately 1.165) with perspective applied, and remains unchanged afterward.

### cubes.c

Varies the number of rotating cubes from 1 to 64. This program is for observing at what cube count the frame rate drops.

### look1.c

A cube moving at constant velocity from (-1.0, -1.0, -0.5) to (1.0, 1.0, -0.5) is being watched by a camera at the world coordinate origin. Since the up vector is being changed, the cube appears to rotate.

### look2.c

Inside 6 cubes placed at octahedron vertex positions, a single moving cube is being watched by a camera on the outside. Since the light is from the same direction and the camera position is in circular motion, the camera moves in and out of shadowed areas.

### run.c

A cube going around right-angle corners is being watched by a camera positioned slightly above the corner.

### samp1.c

A composition showing a cube rotating near the world coordinate origin from outside. Since the current camera operation functions don't clearly distinguish between camera position and orientation manipulation, even with this camera movement, the object remains at the center of the screen.

### samp2.c

A composition showing a cube rotating near the world coordinate origin from outside. As the name implies, a camera that has moved away from the world coordinate origin using the Translate function is looking at the origin position.

### otest.c

Object transformation tests.

### ctest.c

Camera function tests.

### ltest.c

Lighting function tests.

---

## Sprite Samples (ASL)

```
======================================================================
         Copyright (c) KUBOTA Corporation and HUDSON SOFT,
                  1994, 1995 All Rights Reserved
======================================================================
```

A collection of simple sample programs using ASL and scan parameter tables. These programs are written using ASL and FARL.

**texload** is a program for loading sprite image data to the texture buffer, so please run it before running other samples. (When execution ends, it returns to IPL, so terminate execution with CTRL-B and run another program.)

### Files

| File | Description |
|------|-------------|
| mk.bat | Compilation batch file (mk texload) |
| mkall.bat | Batch file to compile all files |
| texload.c | Texture loader source |
| spdata.aic | Sprite image data (AIC format) |
| sprot.c | Sprite rotation |
| spzoom.c | Sprite zoom |
| spzrot.c | Zoom + rotation |
| spquad.c | Quad sprites |
| spwave.c | Horizontal wave effect |
| spvwave.c | Vertical wave effect |
| sptwist.c | Twist effect |

### Tools Used

| Tool | Description |
|------|-------------|
| bmp2aid | Create sprite image data (bmp -> aid) |
| aid2aic | Create command packets for sprite image data (aid -> aic) |

---

## Low-Level Graphics Samples (FARL)

### BUTA CMT

```
======================================================================
         Copyright (c) KUBOTA Corporation and HUDSON SOFT,
                  1994, 1995 All Rights Reserved
======================================================================
```

**Program:** `buta.ex`

A sphere with a pig texture rotates, deforms, and bounces around. This program is written using FARL and utilizes the HuC6273's Hidden Clear and CMT functions.

#### Files

| File | Description |
|------|-------------|
| mk.bat | Compilation batch file |
| main.c | Main routine |
| move.c | Initialization routine, pig movement calculation |
| butaagc.c | Sphere geometry data (AGC format) |
| butaaic.c | Pig texture image (AIC format) |
| buta.ex | Executable file |

#### Tools Used

| Tool | Description |
|------|-------------|
| 3ds2agd | Create geometry data (3ds -> agd) |
| agdl2s | Convert from Triangle List to Triangle Strip |
| agd2agc | Create command packets for geometry data |
| bmp2aid | Create texture data (bmp -> aid) |
| aid2aic | Create command packets for texture data |

---

## ADPCM Audio Samples

### ADPPLAY Quick Manual

**For Adpplay.ex version 1.02**

This sample program plays ADPCM files with the `.adp` extension.

Stereo ADPCM files are not supported. Operation is not guaranteed for files larger than 256KB.

#### Execution Method

Run FXDB.EXE and execute the following commands:

```
y adpplay [CR]
rg [CR]
```

#### Usage

When executed, the host machine will prompt:

```
Input filename:
```

Enter the filename of the ADP file you want to play.

**Note:** By adding a `+` at the end of the filename, the file will be played 5 times in succession. Use this when you want to hear a short sound continuously.

#### Sample ADPCM Files

| File | Description |
|------|-------------|
| ERASE1.ADP | Sample ADPCM data 1 |
| MONSTER1.ADP | Sample ADPCM data 2 |
| OK.ADP | Sample ADPCM data 3 |
| OVER6.ADP | Sample ADPCM data 4 |
| START.ADP | Sample ADPCM data 5 |

---

### PCM Data Collection

The following PCM data is recorded at 44.1KHz. ADPCM data is created using MPCONV2.

#### Voice Samples

| File | Description |
|------|-------------|
| ROUND.WAV | Voice: "Round" |
| 0.WAV - 9.WAV | Voice: Numbers "0" through "9" |
| START.WAV | Voice: "Game Start" |
| WON1.WAV, WON2.WAV | Voice: "You Won" |
| LOST1.WAV - LOST3.WAV | Voice: "You Lost" |
| TIME_UP1.WAV - TIME_UP3.WAV | Voice: "Time Up" |
| DRAW1.WAV - DRAW3.WAV | Voice: "Draw Game" |
| OVER1.WAV - OVER7.WAV | Voice: "Game Over" |
| U1.WAV, U2.WAV | Voice: "Ugh" (damage) |
| UHWA1.WAV, UHWA2.WAV | Voice: "Uwaa" (defeated) |
| ORYA1.WAV - ORYA4.WAV | Voice: "Orya" (attack) |
| A1.WAV - A3.WAV | Voice: "Ah" (damage) |
| IYA1.WAV - IYA3.WAV | Voice: "Iyaa" (defeated) |
| TAH1.WAV - TAH3.WAV | Voice: "Taa" (attack) |
| END1.WAV - END7.WAV | Voice: "It's Over" |

#### Sound Effects

| File | Description |
|------|-------------|
| HIT1.WAV - HIT13.WAV | Object collision sounds |

---

## PLUS Kit Samples

Additional samples from the GMAKER Starter Kit Plus.

---

### HuC6270/HuC6272 Display Sample

Demonstrates combined HuC6270 and HuC6272 display.

#### Files

| File | Description |
|------|-------------|
| bgtest.ex | Debugger executable file |
| mk.bat | Build batch file |
| main.c | Sample program source |
| data.s | Data assembly file |
| 72back.tn8 | HuC6272 internal dot 256-color sample |
| 72back.tco | Color palette |
| back.tbg | HuC6270 BG 16-color sample |
| ship.tsp | HuC6270 SP 16-color sample |

#### CD Emulator Files

| File | Description |
|------|-------------|
| bgtest.bin | CD emulator executable |
| mk2.bat | Build batch file |
| cdem.inf | Sector layout data |
| cdem.cde | Sector relocation information |

#### How to Start

After starting the debugger:

```
>y bgtest.ex
>rg
```

#### Controls

- D-pad: Move the ship
- [2] button + D-pad: Move faster
- [1] button: Fire missile

#### CD Emulator Usage

Use CDMAKE.EXE to create sector relocation information:

```
cdmake cdem.inf
```

Run NXCD2.EXE (PC-FXGA must be in reset state), then the sample will execute from the emulated CD.

---

### Mouse Sample

Demonstrates mouse input handling.

#### How to Start

After starting the debugger:

```
>y mouse.ex
>rg
```

#### Controls

- Move mouse: Move the ship
- Right button + move: Move faster
- Left button: Fire missiles

---

### MIXPLAY Video Player

**NEC Home Electronics, Ltd. - April 8, 1996**

Plays MIX video files created with Windows MpConv2 using PC-FXGA.

#### Syntax

```
mixplay [switches] [MIX file names...]
```

#### Switches

| Switch | Description |
|--------|-------------|
| -b binary_filename | Specify PC-FXGA side program (binary starting at $8000) |
| -d | Toggle debug mode (shows SCSI commands and messages) |

#### Supported Formats

| Item | Supported Values |
|------|-----------------|
| fps | 1, 2, 3, 6, 12, 15, 20, 30 |
| Audio output | Mono, Stereo |
| Audio frequency | 3.9KHz, 7.9KHz, 15.8KHz, 31.6KHz |

#### Notes

- Stops playback if transfer rate cannot keep up
- Transfer rate may drop significantly depending on host machine performance
- Can continuously play multiple MIX files

---

### PSG Driver

**1996/02/15**

A simple PSG driver capable of 6-track playback using timer interrupts.

#### Features

- Quarter note = 192 steps
- Note numbers 24-108 specifiable
- Entire song loop function
- HuC6230 register direct write function

#### Usage Example

```c
IrqInit();
init_timer();
irq_enable();
/* PSG driver initialization */
drvinit();
/* Music data registration */
dataset(MusicData);
/* Start playback */
playstart();
```

#### Functions

| Function | Description |
|----------|-------------|
| `void interrupt drvplay(void)` | Driver interrupt handler |
| `void waveset(track, *wave_data)` | Set 32-byte waveform data |
| `void drvinit(void)` | Initialize driver |
| `void playstart(void)` | Start playback |
| `void playstop(void)` | Stop playback |
| `void dataset(*cMusicBuffer[])` | Register music data |
| `char gettrackinfo(void)` | Get playback status (bits 0-5 = tracks 0-5) |

#### Track Data Commands

| Command | Description |
|---------|-------------|
| 1n vv | Write vv to HuC6230 PSG register n |
| 20 ll hh | Wait hhll counts |
| 90 kk | Play note number kk (24-108) |
| B0 lr | Set main volume (l,r: 0-15) |
| BA lr | Set LR volume |
| B7 vv | Set channel volume (0-31) |
| 30 ll hh | Set timer down counter |
| 80 | Silent state |
| dc | Loop to track beginning |
| c0 nn | Change tone to nn |
| 1a | Track end |

#### Notes

- Requires libm.a for operation
- Do not use timer interrupts for anything other than PSG playback

---

### MMC MML Compiler

**1996/02/15**

Compiles MML (Music Macro Language) to PSG driver format.

#### Syntax

```
mmc [switches] input.mml
```

#### Switches

| Switch | Description |
|--------|-------------|
| -h | Display help |
| -V | Display version |
| -v | Verbose output |
| -t label | Specify global label name |
| -o filename | Specify output file |

#### MML Commands

| Command | Description |
|---------|-------------|
| ; | Comment |
| @n | Tone change (0-127) |
| A-G | Notes (La-Sol in C major) |
| +, # | Sharp |
| - | Flat |
| . | Dotted note |
| Rn | Rest |
| On | Octave (1-8, default 4) |
| < | Octave down |
| > | Octave up |
| Vn | Master volume (0-15, default 12) |
| vn | Channel volume (0-31, default 31) |
| Ln | Default note length (1-256, default 4) |
| Tn | Tempo (30-300, default 120) |
| Qn | Quantization (1-8, default 8) |
| Ym,nn | Write nn to C6230 register m |
| Z | Loop to beginning |

#### Example

```mml
0 t120o5V14l8 cdefgab>c
0 c1+g4#a-g..
```

#### Usage

```
A:\> mmc -o sample.mms sample.mml
```

---

### SCSI Driver Programming

Programming guide for accessing TGFX.SYS from user programs.

#### Overview

CD emulators use SCSI target mode. This driver provides functions that do not depend on SCSI chipsets and allow free use of SCSI functionality.

**Supported SCSI:**
- ANSI SCSI-2 (without synchronous transfer or WIDE SCSI)

#### Usage Steps

1. Get the target manager entry point
2. Call the target manager function

#### Getting Entry Point

Open the driver:
- AX: 3D00h
- DS:DX: Pointer to 'TGMSCSI$'

Get entry point via IOCTL:
- AX: 4402h
- DS:DX: Pointer to 4-byte buffer
- CX: 4
- BX: File handle

Returns offset and segment address of target manager.

#### STRB Header

| Offset | Size | Content |
|--------|------|---------|
| 00h | 01h | Command code |
| 01h | 01h | Status |
| 02h | 01h | Host adapter number |

#### Command Codes

| Code | Description |
|------|-------------|
| 00 | Host adapter inquiry |
| 01 | Get system information |
| 02 | Execute SCSI I/O request |
| 03 | Abort SCSI I/O request |
| 04 | Reset SCSI device |
| 05 | Set device/system parameters |

#### Status Codes

| Value | Description |
|-------|-------------|
| 00h | Target service in progress |
| 01h | Complete without error |
| 02h | Aborted by host |
| 04h | Complete with error |
| 08h | Change SCSI bus phase |
| 10h | SCSI attention detected |
| 80h | Invalid request |
| 81h | Invalid host adapter number |
| 82h | Device not found |

#### Target Commands

| Command | Description |
|---------|-------------|
| 0 | Adapter_init |
| 1 | SCSI_bus_reset |
| 2 | SCSI_enable_select |
| 3 | SCSI_disable_select |
| 4 | SCSI_send_message |
| 5 | SCSI_send_status |
| 6 | SCSI_receive_message |
| 7 | SCSI_receive_command |
| 8 | SCSI_bus_sense |
| 9 | SCSI_command_complete |
| 10 | SCSI_send_data_esp |
| 11 | SCSI_send_complete |
| 12 | SCSI_send_block_esp |
| 13 | SCSI_receive_data_esp |
| 14 | SCSI_receive_complete |
| 15 | SCSI_receive_block_esp |
| 16 | SCSI_disconnect |
| 19 | SCSI_bus_phase |
| 20 | SCSI_get_selection |

---

*Documentation consolidated from GMAKER SDK samples*
*(C) 1995-1996 Hudson Soft / Kubota Corporation / NEC Home Electronics*
