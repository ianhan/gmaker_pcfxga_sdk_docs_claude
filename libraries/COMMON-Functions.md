# Common Function Library

---

## strlen - Get String Length

```c
#include <common.h>

int strlen(*string)
unsigned char *string;          /* Pointer to string */
```

### Parameters

- `string`: Pointer to the string whose length you want to get

### Return Value

String length

### Notes

Supports up to 32768 characters.

---

## iskanji1 - Check if Character is First Byte of Shift-JIS Kanji

```c
#include <common.h>

int iskanji1(kanji1)
unsigned char kanji1;           /* Character to check */
```

### Parameters

- `kanji1`: Character to check

### Return Value

- `-1`: Determined to be first byte
- `0`: Determined not to be first byte

### Notes

Half-width hiragana will be incorrectly identified as a first byte.

---

## strhex - Convert Number to Hexadecimal String

```c
#include <common.h>

void strhex(unsigned char *pSrc, char *pDest, char cSrcSize)
unsigned char *pSrc;            /* Pointer to number to convert */
char *pDest;                    /* Pointer to buffer for converted string */
char cSrcSize;                  /* Size of number to convert */
```

### Parameters

- `pSrc`: Pointer to number to convert
- `pDest`: Pointer to buffer for converted string
- `cSrcSize`: Size of number to convert (e.g., `sizeof(int)`)

### Return Value

None

### Notes

Converts the specified number to a hexadecimal string of specified length.

---

## memcpy - Copy n Bytes Block

```c
#include <common.h>

char *memcpy(char *pDest, char *pSrc, unsigned long length)
char *pDest;                    /* Destination address */
char *pSrc;                     /* Source address */
unsigned long length;           /* Transfer size */
```

### Parameters

- `pDest`: Destination address
- `pSrc`: Source address
- `length`: Transfer size

### Return Value

Value of `pDest`

### Notes

Copies a block of specified size to the specified address. Behavior is not guaranteed if destination address is invalid.

---

## memtoreg_h / memtoreg_l - Write n Bytes Block to I/O Port

```c
#include <common.h>

void memtoreg_..(unsigned long lPortno, *pSrc, unsigned long length)
unsigned long lPortNo;          /* Port number */
[short | long] *pSrc;           /* Source address */
unsigned long length;           /* Transfer size */
```

### Parameters

- `lPortNo`: I/O port number to write data to
- `pSrc`:
  - `memtoreg_h`: `short *pSrc`
  - `memtoreg_l`: `long *pSrc`
  - Source address
- `length`: Number of words to write

### Return Value

None

### Notes

Writes `length` size data to specified port. Two types available depending on data size:
- `memtoreg_h`: Half word
- `memtoreg_l`: Word
