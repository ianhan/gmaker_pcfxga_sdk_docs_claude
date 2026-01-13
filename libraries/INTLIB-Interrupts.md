# Interrupt Control Library

Interrupt initialization and interrupt registration routines. Primarily for HuC6272 raster interrupt routines.

**Device Abbreviations:**
- HuC6270: 7up
- HuC6272: KING

---

## IrqInit - Initialize Interrupts

```c
#include <intlib.h>

void IrqInit(void)
```

### Notes

Performs initialization required to use intlib. Masks all interrupt requests, registers dummy handlers, and sets interrupt levels for each device. Interrupts are disabled after executing this function.

### Modified Global Variables

- `vfunc_t __vIrqVector[]`: Pointers to dummy handlers

---

## IrqSet - Register Routine to Interrupt Handler

```c
#include <intlib.h>

void IrqSet(void *kpHandler, char cDevNumber)
void *lpHandler;                /* Interrupt routine to register */
char cDevNumber;                /* Device number */
```

### Parameters

- `lpHandler`: Pointer to interrupt routine to register (`void interrupt` type)
- `cDevNumber`: Device number to register to
  - `XINT_TIM`: Timer interrupt
  - `XINT_EX`: Extended interrupt
  - `XINT_KP`: K-port interrupt
  - `XINT_7A`: HuC6270 (7up) A interrupt
  - `XINT_72`: KING interrupt
  - `XINT_7B`: HuC6270 (7up) B interrupt
  - `XINT_SIO`: SIO interrupt

### Notes

Registers the specified routine to the specified interrupt handler.

### Modified Global Variables

- `vfunc_t __vIrqVector[cDevNumber]`: Pointer to modified interrupt routine

---

## IrqGet - Get Address of Currently Registered Interrupt Handler Routine

```c
vfunc_t IrqGet(char cDevNumber)
char cDevNumber;                /* Device number to check */
```

### Parameters

- `cDevNumber`: Device number (same as IrqSet)

### Return Value

Pointer to registered handler

### Notes

Returns the address of the routine registered to the specified interrupt handler.

---

## IrqOn - Activate Interrupt Handler Routine

```c
void IrqOn(char cDevNumber)
char cDevNumber;               /* Device number to activate */
```

### Notes

Activates the interrupt handler for the specified device.

---

## IrqOff - Deactivate Interrupt Handler Routine

```c
void IrqOff(char cDevNumber)
char cDevNumber;             /* Device number to deactivate */
```

### Notes

Deactivates the interrupt handler for the specified device.

---

## IrqDelete - Delete Interrupt Handler Routine

```c
void IrqDelete(char cDevNumber)
char cDevNumber;                /* Device number to delete */
```

### Notes

Sets the interrupt handler for the specified device to a dummy routine.

---

## RasterInit - Initialize Raster Interrupt Processing Routine

```c
void RasterInit(void)
```

### Notes

Deactivates raster routines, registers Vsync processing routine to raster line 261, and registers the raster interrupt processing routine to KING's interrupt processing.

### Modified Global Variables

- `char __cActiveRaster[]`
- `vfunc_t __vUserRoutin[]`
- `int __iRasterCounter`

---

## RasterInt - Raster Processing Routine

```c
void interrupt RasterInt(void)
```

### Notes

Driver for registered raster interrupt routines.

### Modified Global Variables

- `int __iRasterCounter`

### Referenced Global Variables

- `vfunc_t __vUserRoutin[]`: Pointers to registered interrupt routines
- `char __cActiveRaster[]`: For active/inactive determination
- `int __iRasterCounter`: For raster number acquisition

---

## RasterSet - Register Raster Interrupt Routine

```c
int RasterSet(int iRasterNumber, vfunc_t vFunction)
int iRasterNumber;                /* Raster number to register */
vfunc_t vFunction;                /* Pointer to routine to register */
```

### Parameters

- `iRasterNumber`: Raster number to register (0-260)
- `vFunction`: Pointer to routine to register (do not register `interrupt` type)

### Return Value

- `-1`: Already registered
- `0`: Completed normally

### Notes

Registers a function to the specified raster number interrupt. The registered routine will not be active.

---

## RasterSetOn - Register and Activate Raster Interrupt Routine

```c
int RasterSetOn(int iRasterNumber, vfunc_t vFunction)
int iRasterNumber;                /* Raster number to register */
vfunc_t vFunction;                /* Pointer to routine to register */
```

### Notes

Registers a function to the specified raster number interrupt and activates it after registration.

---

## RasterOn - Activate Specified Raster Interrupt Routine

```c
void RasterOn(int iRasterNumber)
int iRasterNumber;                /* Raster number to activate */
```

### Notes

Activates the routine registered to the specified raster number. If not registered, a dummy routine becomes active.

---

## RasterOff - Deactivate Specified Raster Interrupt Routine

```c
void RasterOff(int iRasterNumber)
int iRasterNumber;                /* Raster number to deactivate */
```

### Notes

Deactivates the routine registered to the specified raster number. Does not delete the routine.

---

## RasterUnset - Delete Specified Raster Interrupt Routine

```c
void RasterUnset(int iRasterNumber)
int iRasterNumber;                /* Raster number to delete */
```

### Notes

Registers a dummy routine to the specified raster number and deactivates it.

---

## RasterOverride - Overwrite Specified Raster Interrupt Routine

```c
void RasterOverride(int iRasterNumber, vfunc_t vFunction)
int iRasterNumber;                /* Raster number to overwrite */
vfunc_t vFunction;                /* Routine to overwrite with */
```

### Notes

Overwrites the specified raster number's interrupt routine with the specified routine. Does not become active just by overwriting.

---

## RasterGet - Get Raster Number at Interrupt Time

```c
int RasterGet(void)
```

### Return Value

Raster number of last interrupt

### Notes

Does not return raster numbers without registered interrupt routines. Meaningless to use outside of raster interrupt routines.

### Referenced Global Variables

- `int __iOldRaster`: Used for return value

---

## VSyncInt - 1/60 Second Interrupt Routine

```c
void VSyncInt(void)
```

### Notes

Increments counter in 1/60 second units and calls user function if registered.

### Modified Global Variables

- `unsigned long __ulSyncCounter`

### Referenced Global Variables

- `char __cActiveVsync`: Determines if 1/60 interrupt user function is active
- `vfunc_t vUserSync`: Pointer to user function

---

## VSyncUnset - Deactivate User Routine Registered to 1/60 Second Interrupt

```c
void VSyncUnset(void)
```

### Notes

Deactivates the 1/60 second interrupt's user routine.

### Modified Global Variables

- `char __cActiveVsync`: Deactivated

---

## VSyncSet - Register User Routine to 1/60 Second Interrupt

```c
int VSyncSet(void)
```

### Return Value

- `-1`: Already registered
- `0`: Completed normally

### Notes

Adds a user routine to the 1/60 second interrupt.

### Modified Global Variables

- `vfunc_t vUserVSync`: Pointer to user routine
- `char __cActiveVsync`: Activated

---

## VSyncWait - Wait 1/60 Second

```c
void VSyncWait(void)
```

### Notes

Waits 1/60 second. Please keep VSyncInt running.

### Referenced Global Variables

- `unsigned long __ulSyncCounter`: Used for 1/60 second wait
