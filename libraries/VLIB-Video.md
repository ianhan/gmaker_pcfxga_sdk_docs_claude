# VLIB.A - Video Library Documentation

**PC-FXGA Authoring Software**
**GMAKER Starter Kit (Ver.1.0)**
**VLIB.A Documentation**

NEC Home Electronics, Ltd.
November 10, 1995

---

## Table of Contents

- [Chapter 1: HuC6261-Related Library](#chapter-1-huc6261-related-library)
- [Chapter 2: HuC6271-Related Library](#chapter-2-huc6271-related-library)
- [Chapter 3: HuC6272-Related Library](#chapter-3-huc6272-related-library)
- [Chapter 4: HuC6230-Related Library](#chapter-4-huc6230-related-library)
- [Chapter 5: HuC6270-Related Library](#chapter-5-huc6270-related-library)
- [Chapter 6: PC-FXGA-Related Library](#chapter-6-pc-fxga-related-library)

---

**Note:** While this documentation includes explanations of HuC6270 and HuC6271 related libraries, the GMAKER Starter Kit does not provide detailed device documentation for HuC6270 and HuC6271.

---

## Chapter 1: HuC6261-Related Library

A collection of functions for setting and changing various features related to HuC6261, including priority, palette, chromakey, and transparency blending.

### 1.1 Initialize HuC6261 Device - init_nt

**Format:**
```c
#include <system.h>
#include <nt.h>
void init_nt(void);
```

**Description:**
Sets the following parameters:

| Register | Value | Description |
|----------|-------|-------------|
| _NT_CR | 0x0002 | All displays off, interlace mode, HuC6270 16 colors |
| _NT_CPA | 0x0000 | Palette #0 set to black |
| _NT_CPW | 0x0088 | |
| _NT_CPO0-3 | 0x0000 | All palette offsets 0 |
| _NT_PRI0 | 0x0176 | Priority: sp > bg > bg0 > bg1 > bg2 > bg3 > rainbow |
| _NT_PRI1 | 0x2345 | |
| _NT_CRMY/U/V | 0x0000 | Rainbow plane chroma key disabled |
| _NT_FIXC | 0x0088 | Fixed color plane set to black |
| _NT_CELCR | 0x0000 | All blending disabled |
| _NT_CELSP | 0x0000 | |
| _NT_CEL1A-3B | 0x0444 | All blending coefficients set to 50%:50% |

**Note:** Settings differ from hardware reset. Using during display may cause visible noise as timing is not monitored.

---

### 1.2 Set HuC6261 Blending Parameters - set_nt_cel

**Format:**
```c
#include <system.h>
#include <nt.h>
void set_nt_cel(struct CELPRM *celp);
```

**Description:**
Sets _NT_FIXC, _NT_CELCR, _NT_CELSP, _NT_CEL1A, _NT_CEL1B, _NT_CEL2A, _NT_CEL2B, _NT_CEL3A, _NT_CEL3B registers using the following structure:

```c
struct CELPRM {
    u_short fixc;     /* _NT_FIXC: Fixed color register */
    u_short celcr;    /* _NT_CELCR: Cellophane control register */
    u_short celsp;    /* _NT_CELSP: Sprite cellophane individual setting register */
    u_short cel1A;    /* _NT_CEL1A: Cellophane coefficient register 1A */
    u_short cel1B;    /* _NT_CEL1B: Cellophane coefficient register 1B */
    u_short cel2A;    /* _NT_CEL2A: Cellophane coefficient register 2A */
    u_short cel2B;    /* _NT_CEL2B: Cellophane coefficient register 2B */
    u_short cel3A;    /* _NT_CEL3A: Cellophane coefficient register 3A */
    u_short cel3B;    /* _NT_CEL3B: Cellophane coefficient register 3B */
};
```

---

### 1.3 Set HuC6261 Priority - set_nt_pri

**Format:**
```c
#include <system.h>
#include <nt.h>
void set_nt_pri(struct NT_PRI *pri);
```

**Description:**
Sets _NT_PRI0 and _NT_PRI1 registers using the following structure:

```c
struct NT_PRI {
    u_short pri0;  /* _NT_PRI0: Priority register #0 */
    u_short pri1;  /* _NT_PRI1: Priority register #1 */
};
```

**Note:** Only sets HuC6261 priority. Inconsistent settings with other device priorities may cause unexpected display results.

---

### 1.4 Set Rainbow Display Plane Chromakey Parameters - set_crm_yuv

**Format:**
```c
#include <system.h>
#include <nt.h>
void set_crm_yuv(struct NT_CRM *crm);
```

**Description:**
Sets _NT_CRMY, _NT_CRMU, _NT_CRMV registers using the following structure:

```c
struct NT_CRM {
    u_short crmy;    /* _NT_CRMY: Chromakey Y register */
    u_short crmu;    /* _NT_CRMU: Chromakey U register */
    u_short crmv;    /* _NT_CRMV: Chromakey V register */
};
```

---

### 1.5 Set Palette Offset for Each Plane - set_pallet_offset

**Format:**
```c
#include <system.h>
#include <nt.h>
void set_pallet_offset(struct NT_PLO *plo);
```

**Description:**
Sets _NT_CPO0 through _NT_CPO3 registers using the following structure:

```c
struct NT_PLO {
    u_short cpo0;    /* _NT_CPO0: Color palette address offset 0 */
    u_short cpo1;    /* _NT_CPO1: Color palette address offset 1 */
    u_short cpo2;    /* _NT_CPO2: Color palette address offset 2 */
    u_short cpo3;    /* _NT_CPO3: Color palette address offset 3 */
};
```

**Example:**
```c
/* 6270BG uses palette from 0, 6270SP, 6272 and 6271 use from 256 */
/* When using 6273, plo.cpo0 is normally set to 0x8000 */
plo.cpo0 = 0x8000;
plo.cpo1 = 0x8080;
plo.cpo2 = 0x8080;
plo.cpo3 = 0x0080;
set_pallet_offset(&plo);
```

---

### 1.6 Write Data to HuC6261 Color Palette RAM - write_pallet_datas

**Format:**
```c
#include <system.h>
#include <nt.h>
void write_pallet_datas(u_short top, u_short *datas, int len);
```

**Parameters:**
| Parameter | Description |
|-----------|-------------|
| `top` | Starting palette address |
| `datas` | Pointer to palette data |
| `len` | Number of palette entries to write |

---

### 1.7-1.8 Display On/Off - dispon, dispoff

**Format:**
```c
#include <system.h>
#include <nt.h>
void dispon(int video_device_no);
void dispoff(int video_device_no);
```

**Description:**
`dispon` ORs the passed value with _NT_CR. `dispoff` removes the passed value from _NT_CR.

Video device values: `bg`, `spr`, `bg0`, `bg1`, `bg2`, `bg3`, `rain`

Multiple devices can be specified. For HuC6273, specify `bg|spr`.

**Example:**
```c
dispon(bg | spr);
dispoff(bg | spr);
```

---

### 1.9-1.12 Interrupt-based Display Control

| Function | Description |
|----------|-------------|
| `init_dispon_irq()` | Initialize dispon_irq. Call before first use. |
| `dispon_irq()` | Apply display settings requested by dispon_req/dispoff_req |
| `dispon_req(int video_device_no)` | Request display on for dispon_irq |
| `dispoff_req(int video_device_no)` | Request display off for dispon_irq |

---

### 1.13-1.16 Transparency Blending Control

| Function | Description |
|----------|-------------|
| `cel_on(int video_device_no)` | Enable transparency blending for device |
| `cel_off(int video_device_no)` | Disable transparency blending for device |
| `celsp_on(int palette_no)` | Enable sprite blending for palette |
| `celsp_off(int palette_no)` | Disable sprite blending for palette |

---

### 1.17-1.18 Additional HuC6261 Functions

| Function | Description |
|----------|-------------|
| `set_nt_prio(int video_device_no, int prio)` | Set HuC6261 priority |
| `set_nt_mode(int mode)` | Set HuC6261 display mode |

---

## Chapter 2: HuC6271-Related Library

### 2.1 Initialize HuC6271 Device - init_rainbow

**Format:**
```c
#include <system.h>
#include <rainbow.h>
void init_rainbow(void);
```

**Description:**
Initializes the HuC6271 (Rainbow) device with default parameters.

---

### 2.2-2.6 HuC6271 Control Functions

| Function | Description |
|----------|-------------|
| `reset_rainbow()` | Reset HuC6271 and set previous parameters |
| `set_ra_fts(int flag)` | Set FTS (block noise filter enable) bit |
| `set_ra_wrap(int flag)` | Set CHR (wrap enable) bit |
| `set_ra_nrl(int nrl)` | Set NRL parameter |
| `set_ra_scroll(int x, int y)` | Set scroll values |

---

## Chapter 3: HuC6272-Related Library

### 3.1 Initialize HuC6272 Device - init_king

**Format:**
```c
#include <system.h>
#include <king.h>
void init_king(void);
```

**Description:**
Initializes the HuC6272 (KING) device.

---

### 3.2-3.11 K-RAM Functions

| Function | Description |
|----------|-------------|
| `set_kram_page(int page)` | Set K-RAM page for each function block |
| `set_kram_radr(int addr, int page, int inc)` | Set K-RAM read address, page, increment |
| `set_kram_wadr(int addr, int page, int inc)` | Set K-RAM write address, page, increment |
| `get_kram_cradr()` | Get current K-RAM read address |
| `get_kram_cwadr()` | Get current K-RAM write address |
| `write_kram_datas(u_short *data, int len)` | Write data to _KRAM_DATA register |
| `read_kram_datas(u_short *data, int len)` | Read data from _KRAM_DATA register |
| `mram_to_kram(u_short *src, int dst, int len)` | Transfer data from MRAM to KRAM |
| `kram_to_mram(int src, u_short *dst, int len)` | Read data from KRAM to MRAM |
| `fill_kram(int addr, u_short data, int len)` | Fill KRAM with specified data |
| `fill_kramp(int addr, u_short *pattern, int plen, int len)` | Fill KRAM with pattern |

---

### 3.12-3.19 BG Functions

| Function | Description |
|----------|-------------|
| `set_bg_prams(int bg, int mode, int pri, int wrap, int size)` | Set BG operation mode, priority, wrap setting, size |
| `set_bgcg_adrs(int bg, int cg, int bat)` | Set BG CG and BAT addresses |
| `set_bg_scrls(int bg, int x, int y)` | Set BG scroll values |
| `set_bg_afins(int bg, struct AFIN *afin)` | Set BG rotation plane affine parameters |
| `write_mp(u_short *data, int len)` | Write BG microprogram |
| `enable_mp()` | Enable BG microprogram |
| `disable_mp()` | Disable BG microprogram |

---

### 3.20-3.24 Bus Transfer Functions

| Function | Description |
|----------|-------------|
| `set_kr_pram(struct KR_PARAM *param)` | Set K-R bus (HuC6272<->HuC6271) transfer parameters |
| `set_kr_trans(int enable)` | Enable/disable K-R bus transfer |
| `set_king_raster_irq(int enable)` | Enable/disable raster interrupt |
| `set_king_raster_count(int count)` | Set raster monitor register value |
| `set_ks_pram(struct KS_PARAM *param)` | Set K-S bus (HuC6272<->HuC6230) parameters |

---

## Chapter 4: HuC6230-Related Library

### 4.1-4.6 Sound Functions

| Function | Description |
|----------|-------------|
| `init_soundbox()` | Initialize HuC6230 device |
| `reset_adp()` | Reset HuC6230 ADPCM/DAC |
| `set_adp_liner(int ch, int enable)` | Set linear interpolation bit for each ADPCM channel |
| `set_adp_rate(int ch, int rate)` | Set ADPCM playback rate |
| `set_adp_vol(int ch, int left, int right)` | Set ADPCM playback level |
| `set_pcm_vol(int left, int right)` | Set CD-PCM playback level |

---

## Chapter 5: HuC6270-Related Library

### 5.1-5.6 Basic HuC6270 Functions

| Function | Description |
|----------|-------------|
| `init_70()` | Initialize HuC6270 device |
| `set_70_ar(int addr)` | Set HuC6270 address register |
| `get_70_sr()` | Get HuC6270 status register value |
| `set_70_dr(u_short data)` | Write data to HuC6270 data register |
| `set_70_cr(u_short data)` | Set HuC6270 control register |
| `set_70_regs(int reg, u_short data)` | Set HuC6270 register |

---

### 5.7-5.15 Display and Control Functions

| Function | Description |
|----------|-------------|
| `setup_70_display(...)` | Set display parameters (mwr, hsr, hdr, vpr, vdw, vcr, dcr) |
| `sat_trans_trg()` | Request SAT buffer transfer to HuC6270 |
| `set_70_scrl(int x, int y)` | Set HuC6270 scroll registers |
| `set_70_iw(int iw)` | Set _70_CR IW bit |
| `get_70_iw()` | Get current IW value from _70_CR |
| `set_70_irqbit(int bit)` | Set specified IE bit in _70_CR |
| `reset_70_irqbit(int bit)` | Reset specified IE bit in _70_CR |
| `set_70_mode(int sb, int bb)` | Set SB BB bits |
| `get_70_mode()` | Get display mode |

---

### 5.16-5.21 VRAM Functions

| Function | Description |
|----------|-------------|
| `write_vram(int addr, u_short data)` | Write to HuC6270 VRAM |
| `read_vram(int addr)` | Read from HuC6270 VRAM |
| `mram_to_vram(int dst, u_short *src, int len)` | Write MRAM data to HuC6270 VRAM |
| `vram_to_mram(int src, u_short *dst, int len)` | Read HuC6270 VRAM data to MRAM |
| `fill_vram(int addr, u_short data, int len)` | Fill HuC6270 VRAM with data |
| `fill_vramp(int addr, u_short *pattern, int plen, int len)` | Fill HuC6270 VRAM with pattern |

---

## Chapter 6: PC-FXGA-Related Library

### 6.1-6.6 Interrupt Control Functions

| Function | Description |
|----------|-------------|
| `irq_enable()` | Enable CPU interrupts |
| `irq_disable()` | Disable CPU interrupts |
| `set_irq_level(int level)` | Change CPU interrupt enable level |
| `set_irq_mask(int device)` | Mask interrupt requests from devices |
| `reset_irq_mask(int device)` | Unmask interrupt requests from devices |
| `set_irq_prio(int device, int prio)` | Set device interrupt level |
| `set_irq_vector(int device, void (*handler)())` | Register interrupt handler |

---

### 6.7-6.10 Cache Control Functions

| Function | Description |
|----------|-------------|
| `cache_enable()` | Enable instruction cache |
| `cache_disable()` | Disable instruction cache |
| `cache_clear()` | Clear instruction cache entries |

---

### 6.11-6.14 Memory Management Functions

| Function | Description |
|----------|-------------|
| `init_get_mem(void *start, void *end)` | Initialize memory management control area |
| `get_mem(int size)` | Allocate available memory from management area |
| `resize_mem(void *ptr, int size)` | Resize allocated memory |
| `free_mem(void *ptr)` | Free memory allocated by memory management library |

---

### 6.15-6.19 Pad Input Functions

| Function | Description |
|----------|-------------|
| `init_get_pad()` | Initialize pad reading routine |
| `int_pad()` | K_Port interrupt handler |
| `int_pado()` | K_Port interrupt handler with output support |
| `get_pad(int port)` | Read pad |
| `set_get_pad_mode(int mode)` | Change int_pad/int_pado operation mode |

---

### 6.20-6.22 Reset Functions

| Function | Description |
|----------|-------------|
| `init_reset_check()` | Initialize reset_check |
| `reset_check()` | Check if reset operation was performed from pad |
| `soft_reset()` | Jump to soft_reset vector |

---

### 6.23-6.25 Timer Functions

| Function | Description |
|----------|-------------|
| `init_timer()` | Initialize timer |
| `start_timer(int count)` | Set timer counter initial value and start counting |
| `stop_timer()` | Stop timer counting |

---

### 6.26-6.31 Utility Functions

| Function | Description |
|----------|-------------|
| `fill_mram(void *addr, u_short data, int len)` | Fill MRAM with specified data |
| `init_reg_set_tb()` | Initialize table area for reg_set/reg_setb |
| `reg_set()` | Set device using table contents |
| `reg_setb()` | Set device using table contents (byte) |
| `req_reg_set(int device, u_short data)` | Set data in reg_set table |
| `req_reg_setb(int device, u_char data)` | Set data in reg_setb table |

---

### 6.32 Font Address Function - font_adrs

**Format:**
```c
#include <system.h>
void *font_adrs(int code);
```

**Description:**
Returns the font address for the specified ROM font code.

---

## Appendix: PC-FXGA Built-in ROM Font Pattern Data Structure

The PC-FXGA includes built-in ROM fonts. Refer to the original documentation for the font pattern data structure diagram.

---

## Copyright and Trademarks

- VLIB.A and VLIB.TXT (hereinafter "this software") are part of the PC-FXGA software development tools. Do not use this software for purposes other than PC-FX or PC-FXGA software development.

- Hudson Soft Co., Ltd. assumes no responsibility or liability for any damages arising directly or indirectly from the use of this software.

- Hudson Soft Co., Ltd. does not directly answer questions about the operation methods, technical content, or other inquiries regarding this software.

MS-DOS is a registered trademark of Microsoft Corporation in the United States.
Other company names and product names mentioned are registered trademarks or trademarks of their respective companies.

(C)1995 HUDSON SOFT
