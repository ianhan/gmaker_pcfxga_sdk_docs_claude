# Device Manual Glossary (Terminology)

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**Device Manual Glossary**

NEC Home Electronics, Ltd.
November 10, 1995

Copyright (C) 1995 NEC Home Electronics, Ltd.

---

## PC-FXGA Device General Terms

**Borrow**
The carry from a higher digit during subtraction.

**Gate Array**
A device where logic circuit blocks are created in common, and the wiring between blocks is changed according to user specifications.

**Signature**
The device number connected to the K port.
Examples: Pad = F(h), Mouse = D(h), etc.

---

## HuC6230 Sound Controller Terms

**Address Counter**
A counter that specifies the write address within the waveform register. (In the program, only reset is possible; it is called a counter because it increases with each waveform data write.)

**ADPCM Linear Interpolation Mode**
A mode that directly interpolates between output data when the transfer rate is slow. (Interpolation data divided equally between the change width is inserted between output data to smooth the waveform.)

**Audio Output Disable**
Prohibiting audio output.

**Channel Address**
The channel number.

**Channel Volume Register**
A register that specifies the volume that can be set for each channel.

**Electronic Volume Function**
A function that can set the volume for each of PSG, ADPCM, and CD-DA.

**Initial Reset**
Setting to the initial state.

**Intermediate Calculation Precision**
The number of calculation bits during calculation.

**Output Level Hold Function**
A function that maintains the current output voltage (creates silence) when data is not input at the specified period. When the next continuous data is input, playback can continue correctly from that point.

**Overflow Interpolation Function**
A function that sets the result to the maximum value when the calculation result becomes larger than the maximum possible value.

**PCM Input Volume (VCA)**
Volume that adjusts the volume of the CD-DA sound source.

**Sampling Frequency / Sampling Rate**
The unit time when converting audio to data or when playing back.

**Stopped Channel**
A channel where data transfer from HuC6272 is not being performed.

**Transfer Cycle**
The period for receiving data from HuC6272.

**Underflow Interpolation Function**
A function that sets the result to the minimum value when the calculation result becomes smaller than the minimum possible value.

---

## HuC6261 Video Color Encoder Terms

**1/2 Dot Shift Function**
See Section 2.6.3 in C6261.WRI.

**Address Register**
A register that specifies the number of the register to be written to or read from.

**All Blanking**
A state where no image is displayed.

**Auto Increment Function**
A function where the address automatically increases when reading or writing data.

**Back Transparency**
A function that performs blend calculation with the fixed color surface at the very back of the display surfaces. Hardware registers use the name "Back Cellophane".

**BG Color Palette**
Color palette for BG (Background).

**BGM**
BG Mode.

**Blanking**
The period when not displaying.

**Chromakey Function**
A function that makes a specified color in the image transparent.

**Color Palette**
A container for storing colors to display, where the display color is specified by its number.

**Control Register (CR)**
A register that specifies mode switching of HuC6261 and the surface to display.

**Dot Clock**
The time to display one dot.

**Fixed Color Register (CCR)**
A register that sets the color when you want to overlay the same color on the entire screen or at the very back of the screen during transparency blending.

**Front Transparency**
A function that performs blend calculation with the fixed color surface at the very front of the display surfaces. Hardware registers use the name "Front Cellophane".

**Interlace**
See Section 2.6 in C6261.WRI.

**Multi-Layer Transparency**
Performing transparency blending on multiple images (up to 4 images in HuC6261). Hardware registers use the name "Multiple Cellophane".

**Non-Interlace Mode**
See Section 2.6 in C6261.WRI.

**Palette**
See Color Palette.

**Priority Function**
A function that gives display priority order to screens.

**Raster Count**
A function that counts the currently displaying line number.

**Raster Count Value**
The currently displaying line number.

**Status Register (SR)**
A register that shows the state of HuC6261 (address register value, currently processing raster value, even/odd field state, displaying/not displaying state).

**Transparency Blending / Cellophane**
A technique for overlaying and displaying the intermediate tones of two types of images. Known as "alpha blending" in modern terminology. The hardware registers use the name "Cellophane" (from Japanese セロファン).

**YUV**
Color information handled by HuC6261 (expressing color in luminance and color difference). See Section 2.8 in C6261.WRI.

---

## HuC6272 KING VDP Terms

**ADPCM**
Data format that HuC6230 can play back. (Adaptive Differential Pulse Code Modulation)

**Affine Transformation**
A technique used for rotation, enlargement, and reduction of BG surfaces.

**Background Image (BG)**
BG image. See Section 3.6 in C6272_2.WRI.

**BAT (Background Attribute Table)**
A table where background character numbers and palette bank numbers are arranged. Character numbers are read from this table, and actual character data is read and displayed. (In external block sequential mode; in external dot sequential mode, the data indicated by the character number is dot-by-dot.)

**Bitmap Image**
Data where each dot is specified (CG data structure in internal dot sequential mode).

**CG (Character Generator)**
An area in VRAM that defines character patterns.

**Character Code**
The number from the CG address of the character.

**Continuous Playback Timing**
A state where data is being transferred to HuC6230 at a constant period.

**CPU-KRAM Read**
Reading from CPU to KRAM.

**CPU-KRAM Write**
Writing from CPU to KRAM.

**DMA Transfer**
Data transfer performed without direct CPU control.

**External Block Sequential**
See Reference b) in C6272_3.WRI.

**External Dot Sequential**
See Reference b) in C6272_3.WRI.

**Initial Refresh Operation**
Initial refresh operation of DRAM from power-on.

**Interlace Display Mode**
See Section 2.6 in C6261.WRI.

**Internal Dot Sequential**
See Reference b) in C6272_3.WRI.

**KRAM**
RAM dedicated to HuC6272, used for data reading, ADPCM, BG display, etc.

**KRAM Access**
Reading from/writing to KRAM.

**Natural Image Background Image (BG Image)**
BG image held within HuC6272.

**Non-Rotation Mode**
A mode that does not use rotation, enlargement, or reduction.

**Palette Bank**
A collection of palettes. The collection unit of palettes is determined for each color mode, and by specifying different palette bank numbers for each character, more color expression is possible.

**Priority Judgment**
Judgment of which BG surface to output with priority.

**Pseudo DMA Transfer Mode**
See Section 3.3.6 in C6272_2.WRI.

**Read Address Pointer**
Data transfer address for HuC6230.

**Refresh Function**
A mode that automatically continues transfer from the start address after transferring the DRAM data buffer to the end address.

**Sequential Buffer Mode**
A mode that plays the HuC6230 data buffer once from start to end and then terminates.

**Sequential DMA Mode**
A mode that requests a large amount of data at once and transfers it in divided portions.

**Start Raster Register**
A register that specifies the transfer start raster.

**Subcode Block Period**
The time interval from when one subcode data is transferred until the next subcode is transferred.

**Tiling Display**
Displaying images arranged like laying tiles.

**Transfer Period**
The interval for transferring data to HuC6230.

**Transparent Overlay Mode**
A mode that makes parts without images transparent.

---

## Common Terms

### Display-Related

**Blanking**
The period when the display is not outputting visible pixels.

**Frame Buffer**
Memory area where the display image is stored.

**HBLANK (Horizontal Blanking)**
The period between the last pixel of one scanline and the first pixel of the next.

**Scanline**
A single horizontal line of the display.

**Sprite**
A small movable graphic object that can be positioned independently of the background.

**VBLANK (Vertical Blanking)**
The period between the last scanline of one frame and the first scanline of the next.

**VRAM (Video RAM)**
Memory dedicated to video display operations.

### Audio-Related

**ADPCM (Adaptive Differential PCM)**
Compressed audio format that stores differences between samples.

**LFO (Low Frequency Oscillator)**
An oscillator used to modulate other sound parameters at low frequencies.

**PCM (Pulse Code Modulation)**
Digital audio format where analog signals are sampled at regular intervals.

**PSG (Programmable Sound Generator)**
Sound generation chip that creates tones using waveform synthesis.

**Waveform**
The shape of an audio signal over time.

### System-Related

**Bus**
A communication system that transfers data between components.

**Clock**
A signal that synchronizes operations in a digital system.

**DMA (Direct Memory Access)**
Hardware-controlled data transfer without CPU involvement.

**IRQ (Interrupt Request)**
A signal requesting CPU attention for an event.

**Register**
A small, fast memory location used to control hardware.

---

*Copyright (C) 1995 NEC Home Electronics, Ltd.*
