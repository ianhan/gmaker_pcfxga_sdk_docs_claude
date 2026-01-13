# ADPCM Control Library

---

## AdpcmInit - Initialize ADPCM Library

```c
#include <adp.h>

void AdpcmInit(void)
```

### Parameters

None

### Return Value

None

### Notes

Performs initialization required to use ADPCM. Lowers volume, performs ADPCM reset, turns off linear interpolation, etc.

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `__pPcmVol` | CD-PCM volume |
| `__kKsparam` | ADPCM playback parameters |
| `__nCh1Status`, `__nCh2Status` | Play/stop flags |

---

## AdpcmStatus - Get ADPCM Status

```c
#include <adp.h>

short AdpcmStatus(void)
```

### Return Value

Contents of HuC6230 status register

### Notes

Reads the C6230 status at execution time and modifies the status variable.

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `__kKSparam.ksmode` | PCM playback state |
| `__nCh1Status`, `__nCh2Status` | PCM playback state |

---

## AdpcmVolume - Change ADPCM Volume

```c
#include <adp.h>

int AdpcmVolume(short sChannel, short sLeftVolume, short sRightVolume)
short sChannel;          /* Channel to change volume */
short sLeftVolume;       /* Volume (left) */
short sRightVolume;      /* Volume (right) */
```

### Parameters

- `sChannel`: Channel to change volume
  - `CHANNEL_1`: Channel 1
  - `CHANNEL_2`: Channel 2
- `sLeftVolume`: Volume value (left), 0-63
- `sRightVolume`: Volume value (right), 0-63

### Return Value

- `-1`: Invalid channel specified
- `0`: Valid channel specified

### Notes

Changes the volume of the specified channel.

### Modified Global Variables

- `__aAdVol`: Volume

---

## AdpcmDataSet - Set ADP Format Data to KRAM

```c
#include <adp.h>

unsigned long AdpcmDataSet(struct PCMINFO *pInfo, unsigned short *pPcmData,
                           unsigned short usPcmBlock, int nMode)
struct PCMINFO *pInfo;          /* Structure to save registered data parameters */
unsigned short *pPcmData;       /* Pointer to data to register */
unsigned short usPcmBlock;      /* KRAM block number to register to */
int nMode;                      /* Loop mode/normal mode specification */
```

### Parameters

- `pInfo`: Structure to save parameters of set data
- `pPcmData`: Pointer to data to set
- `usPcmBlock`: KRAM block number to set (0-0x1FF)
- `nMode`: Normal mode/loop mode specification
  - `PCM_LOOP`: Loop mode
  - `PCM_NORMAL`: Normal mode

### Return Value

Number of blocks required for the set PCM

### Notes

Transfers ADP format data to KRAM and registers information to PCMINFO structure members.

---

## AdpcmPlay - Start Data Playback

```c
#include <adp.h>

int AdpcmPlay(short sChannel, struct PCMINFO *pInfo)
short sChannel;                /* Channel number to play */
struct PCMINFO *pInfo;         /* PCMINFO structure of data to play */
```

### Parameters

- `sChannel`: Channel number to play
  - `CHANNEL_1`: Channel 1
  - `CHANNEL_2`: Channel 2
- `pInfo`: PCMINFO structure registered with AdpcmDataSet

### Return Value

- `-1`: Specified PCMINFO structure was invalid, or specified channel was invalid
- `0`: Playback started successfully

### Notes

Starts data playback using the specified channel based on the set PCMINFO structure information.

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `__nCh1Status`, `__nCh2Status` | Playback state |
| `__kKSparam` | Playback mode, etc. |

---

## AdpcmStop - Stop Data Playback

```c
#include <adp.h>

void AdpcmStop(short sChannel)
short sChannel;                /* Channel to stop */
```

### Parameters

- `sChannel`: Channel number to stop
  - `CHANNEL_1`: Channel 1
  - `CHANNEL_2`: Channel 2
  - `CHANNEL_ALL`: Channels 1 and 2

### Notes

Stops data playback on the specified channel.

### Modified Global Variables

| Variable | Description |
|----------|-------------|
| `__kKSparam` | Playback state |
| `__nCh1Status`, `__nCh2Status` | Playback state |

---

## AdpcmWait - Wait Until Data Playback Ends

```c
#include <adp.h>

void AdpcmWait(short sChannel)
short sChannel;                /* Channel to wait for playback end */
```

### Parameters

- `sChannel`: Channel to wait for playback end
  - `CHANNEL_1`: Channel 1
  - `CHANNEL_2`: Channel 2
  - `CHANNEL_ALL`: Channels 1 and 2

### Notes

Waits until playback on the specified channel stops. For loop mode data, returns when the final address is played.

### Referenced Global Variables

- `__nCh1Status`, `__nCh2Status`: Playback state
