# HuC6230 Sound Controller Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.1)**
**Device: HuC6230 Explanation**

NEC Home Electronics, Ltd.
May 30, 1996

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 HuC6230 Overview](#11-huc6230-overview)
  - [1.2 HuC6230 Features](#12-huc6230-features)
- [Chapter 2: Internal Registers](#chapter-2-internal-registers)
  - [2.1 Register List](#21-register-list)
    - [2.1.1 PSG Registers](#211-psg-registers)
    - [2.1.2 ADPCM/PCM Registers](#212-adpcmpcm-registers)
  - [2.2 Register Functions](#22-register-functions)
    - [2.2.1 PSG Register Functions](#221-psg-register-functions)
    - [2.2.2 ADPCM/PCM Register Functions](#222-adpcmpcm-register-functions)
  - [2.3 Register Configuration Methods](#23-register-configuration-methods)
- [Chapter 3: Reset Operation](#chapter-3-reset-operation)
  - [3.1 System Reset](#31-system-reset)
  - [3.2 Soft Reset](#32-soft-reset)
- [Chapter 4: ADPCM Decompression Playback Function](#chapter-4-adpcm-decompression-playback-function)
  - [4.1 ADPCM Decompression Flow](#41-adpcm-decompression-flow)
  - [4.2 HuC6272-HuC6230 Data Transfer Timing](#42-huc6272-huc6230-data-transfer-timing)
  - [4.3 Output Level Hold Function](#43-output-level-hold-function)
  - [4.4 Audio Output Disable Operation](#44-audio-output-disable-operation)
  - [4.5 PCM Value Calculation Limitations](#45-pcm-value-calculation-limitations)
- [Chapter 5: Sampling Frequency Switching Function](#chapter-5-sampling-frequency-switching-function)
  - [5.1 Sampling Frequency List](#51-sampling-frequency-list)
  - [5.2 Output Frequency Interpolation Function](#52-output-frequency-interpolation-function)
- [Chapter 6: 4-Channel Mixing Output Function](#chapter-6-4-channel-mixing-output-function)
- [Chapter 7: PSG](#chapter-7-psg)
  - [7.1 Overview](#71-overview)
  - [7.2 Operating Functions](#72-operating-functions)
    - [7.2.1 System Reset](#721-system-reset)
    - [7.2.2 Built-in D/A Converter](#722-built-in-da-converter)
    - [7.2.3 Block Diagram](#723-block-diagram)
    - [7.2.4 Waveform Data Creation](#724-waveform-data-creation)
    - [7.2.5 Volume Adjustment](#725-volume-adjustment)
    - [7.2.6 Frequency Setting](#726-frequency-setting)
    - [7.2.7 LFO Frequency Setting](#727-lfo-frequency-setting)
    - [7.2.8 Noise Frequency Setting](#728-noise-frequency-setting)
- [Reference Materials](#reference-materials)
  - [ADPCM Compression Flow](#adpcm-compression-flow)
  - [ADPCM Data Compression Calculation Notes](#adpcm-data-compression-calculation-notes)
  - [ADPCM Data vs. Change Amount vs. Level Increase/Decrease Table](#adpcm-data-vs-change-amount-vs-level-increasedecrease-table)
  - [Scale Level Table](#scale-level-table)
  - [Pitch Table](#pitch-table)

---

## Chapter 1: Introduction

### 1.1 HuC6230 Overview

The HuC6230 is an audio processing LSI with the following features:
- ADPCM code decompression and playback function
- PSG (Programmable Sound Generator)
- 4-channel mixing function (2 ADPCM audio output channels, PSG output, and CD-ROM built-in PCM output)
- Electronic volume function

All operations of the HuC6230 are controlled by signals from the HuC6272 and CPU.

### 1.2 HuC6230 Features

#### ADPCM Code Decompression Playback Function
This function decompresses ADPCM-encoded data according to a preset transfer rate, converts it to PCM data, and outputs it as audio through SLOUT and SROUT. This LSI has 2 channels of this function, each of which can be operated independently.

#### Sampling Rate Switching Function
Four sampling frequencies can be set according to the frequency used when sampling PCM data. The available frequencies are 31.47 / 15.73 / 7.87 / 3.93 KHz. For playback at 15.73 / 7.87 / 3.93 KHz, linear interpolation execution can be selected via register.

#### PSG Function
The sound source uses a waveform memory format, allowing various sounds to be created through software control. It also has 2 channels of noise generators and 1 channel of low-frequency oscillator built-in, enabling creation of various sound effects.

#### 4-Channel Mixing Function
2 channels of ADPCM audio output, PSG output, and CD-ROM built-in PCM output (4 channels total) can be mixed and output in stereo.

#### Electronic Volume Function
Electronic volume controls are available for each of the left and right channels of the 2 ADPCM channels, and for each of the left and right PCM input paths. For ADPCM, volume can be adjusted in 1.5dB steps down to -52.5dB. For the PCM input path, you can switch between electronic volume via VCA control terminal (external) and electronic volume using the chip's built-in VCA.

---

## Chapter 2: Internal Registers

### 2.1 Register List

#### 2.1.1 PSG Registers

| Register | Address | Function |
|----------|---------|----------|
| Channel Select | $00 | Selects which PSG channel to control |
| Main Volume | $01 | Master volume control |
| Frequency Low | $02 | Lower 8 bits of frequency |
| Frequency High | $03 | Upper 4 bits of frequency |
| Channel Control | $04 | Channel on/off, DDA mode |
| Channel Volume | $05 | Per-channel L/R volume |
| Waveform Data | $06 | 32-byte waveform table entry |
| Noise Control | $07 | Noise enable and frequency |
| LFO Frequency | $08 | LFO frequency setting |
| LFO Control | $09 | LFO enable and trigger mode |

#### 2.1.2 ADPCM/PCM Registers

| Register | Address | Function |
|----------|---------|----------|
| ADPCM Control | - | ADPCM playback control |
| ADPCM Volume L/R | - | Left/Right volume for ADPCM |
| PCM Volume L/R | - | Left/Right volume for PCM input |
| Sampling Rate | - | Sampling frequency selection |
| Interpolation | - | Linear interpolation enable |

### 2.2 Register Functions

#### 2.2.1 PSG Register Functions

**Channel Select Register**
- Selects the PSG channel (0-5) to be controlled by subsequent register writes

**Main Volume Register**
- Controls the overall output volume of the PSG

**Frequency Registers**
- 12-bit frequency value split across two registers
- Determines the pitch of the generated tone

**Channel Control Register**
- Bit 7: Channel enable
- Bit 6: DDA (Direct D/A) mode enable
- Bits 0-4: Channel-specific controls

**Waveform Data Register**
- 32 entries of 5-bit waveform data
- Address counter auto-increments on write

#### 2.2.2 ADPCM/PCM Register Functions

**ADPCM Control Register**
- Controls ADPCM playback start/stop
- Selects sampling rate
- Enables/disables linear interpolation

**Volume Registers**
- Separate L/R volume for each ADPCM channel
- 1.5dB step resolution
- Range: 0dB to -52.5dB

### 2.3 Register Configuration Methods

Registers are accessed through the system bus interface. The CPU writes control values after the HuC6272 sets up the appropriate addressing.

---

## Chapter 3: Reset Operation

### 3.1 System Reset

Upon system reset:
- All PSG channels are disabled
- All volume registers are set to 0
- ADPCM playback stops
- All internal counters are cleared

### 3.2 Soft Reset

Soft reset preserves certain state while reinitializing playback:
- Volume settings are preserved
- Waveform data is preserved
- Playback position resets to start

---

## Chapter 4: ADPCM Decompression Playback Function

### 4.1 ADPCM Decompression Flow

1. Receive 4-bit ADPCM data from HuC6272
2. Look up scale value from current step
3. Calculate PCM difference value
4. Add difference to previous PCM value
5. Clamp result to valid range
6. Update step index based on ADPCM code
7. Output PCM value to DAC

### 4.2 HuC6272-HuC6230 Data Transfer Timing

Data transfer between HuC6272 and HuC6230 occurs at the selected sampling rate. The HuC6272 provides ADPCM data in time for each sample period.

### 4.3 Output Level Hold Function

When data is not received within the specified period, the output maintains the last voltage level (creates silence). When continuous data resumes, playback continues correctly from that point.

### 4.4 Audio Output Disable Operation

When audio output is disabled:
- Output lines go to zero level
- Internal processing continues
- Re-enabling produces immediate audio output

### 4.5 PCM Value Calculation Limitations

- Intermediate calculation precision: 16-bit
- Overflow handling: Clamp to maximum value
- Underflow handling: Clamp to minimum value

---

## Chapter 5: Sampling Frequency Switching Function

### 5.1 Sampling Frequency List

| Setting | Frequency | Notes |
|---------|-----------|-------|
| 00 | 31.47 KHz | Full rate, no interpolation needed |
| 01 | 15.73 KHz | Half rate, interpolation available |
| 10 | 7.87 KHz | Quarter rate, interpolation available |
| 11 | 3.93 KHz | Eighth rate, interpolation available |

### 5.2 Output Frequency Interpolation Function

For lower sampling rates (15.73 / 7.87 / 3.93 KHz), linear interpolation can be enabled:
- Calculates intermediate values between samples
- Smooths the output waveform
- Reduces aliasing artifacts
- Can be enabled/disabled per channel via register

---

## Chapter 6: 4-Channel Mixing Output Function

The HuC6230 mixes four audio sources:

1. **ADPCM Channel 0** - First ADPCM decompression channel
2. **ADPCM Channel 1** - Second ADPCM decompression channel
3. **LINE (CD-DA/PCM)** - External PCM input from CD-ROM
4. **PSG** - Internal PSG sound generator

Each source has independent L/R volume controls. All four are mixed to stereo output (SLOUT/SROUT).

---

## Chapter 7: PSG

### 7.1 Overview

The PSG section provides 6 channels of programmable sound:
- Channels 0-3: Standard waveform channels
- Channels 4-5: Can output noise or waveform
- 1 LFO channel for frequency modulation

### 7.2 Operating Functions

#### 7.2.1 System Reset
On reset, all channels are silent with zero volume.

#### 7.2.2 Built-in D/A Converter
Each channel has a 5-bit DAC for waveform output. DDA mode allows direct DAC writes for sample playback.

#### 7.2.3 Block Diagram

```
Waveform RAM (32 x 5-bit) --> DAC --> Volume --> Mixer
                              ^
Frequency Counter ------------+
                              |
LFO (optional) ---------------+
```

#### 7.2.4 Waveform Data Creation
- 32 samples per waveform
- 5-bit resolution (0-31)
- Write sequentially starting from address 0
- Address counter auto-increments

Example waveforms:
- Square wave: 0,0,0,0,...,31,31,31,31,...
- Sawtooth: 0,1,2,3,...,30,31
- Triangle: 0,2,4,...,30,31,30,...,2,0

#### 7.2.5 Volume Adjustment
- Main volume: Affects all channels
- Channel volume: L/R independently adjustable
- 4-bit resolution per side

#### 7.2.6 Frequency Setting
12-bit frequency value determines pitch:
- Lower values = higher pitch
- Formula: Output Freq = Clock / (32 * Frequency Value)

#### 7.2.7 LFO Frequency Setting
The LFO modulates channel frequency:
- 8-bit frequency setting
- Can modulate channels 0 and 1

#### 7.2.8 Noise Frequency Setting
Channels 4 and 5 can generate noise:
- 5-bit frequency control
- Pseudo-random noise generator

---

## Reference Materials

### ADPCM Compression Flow

1. Calculate difference from previous sample
2. Determine sign bit
3. Quantize difference using current step
4. Output 4-bit ADPCM code
5. Update step index
6. Decode for prediction

### ADPCM Data Compression Calculation Notes

- Input: 16-bit signed PCM
- Output: 4-bit ADPCM codes (2 samples per byte)
- Step size adapts based on signal dynamics
- Overflow/underflow clamping required

### ADPCM Data vs. Change Amount vs. Level Increase/Decrease Table

| ADPCM Code | Delta Index | Typical Change |
|------------|-------------|----------------|
| 0 | -1 | Small decrease |
| 1 | -1 | Small decrease |
| 2 | -1 | Small decrease |
| 3 | -1 | Small decrease |
| 4 | +2 | Moderate increase |
| 5 | +4 | Large increase |
| 6 | +6 | Larger increase |
| 7 | +8 | Maximum increase |

(Sign bit determines direction)

### Scale Level Table

The step size table contains 49 entries, starting at 16 and increasing exponentially to provide dynamic range compression.

### Pitch Table

Standard musical note frequencies mapped to 12-bit register values for easy pitch programming.

---

*Copyright (C) 1995-1996 NEC Home Electronics, Ltd.*
