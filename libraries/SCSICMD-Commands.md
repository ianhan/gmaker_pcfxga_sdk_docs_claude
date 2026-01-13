# SCSI Commands Reference

## PC-FXGA Authoring Software - GMAKER Starter Kit Plus (Ver.1.1)

**NEC Home Electronics, Ltd.**
**July 30, 1996**

---

## Table of Contents

- Chapter 1: SCSI Commands
  - 1-1 Command List
  - 1-2 TEST UNIT READY Command
  - 1-3 REZERO UNIT Command
  - 1-4 REQUEST SENSE Command
  - 1-5 READ (6) Command
  - 1-6 SEEK (6) Command
  - 1-7 NO OPERATION Command
  - 1-8 INQUIRY Command
  - 1-9 MODE SELECT Command
  - 1-10 RESERVE Command
  - 1-11 RELEASE Command
  - 1-12 MODE SENSE Command
  - 1-13 START/STOP UNIT Command
  - 1-14 SEND DIAGNOSTIC Command
  - 1-15 PREVENT/ALLOW MEDIUM REMOVAL Command
  - 1-16 READ CD-ROM CAPACITY Command
  - 1-17 READ EXTENDED (10) Command
  - 1-18 SEEK EXTENDED (10) Command
  - 1-19 VERIFY Command
  - 1-20 READ SUB-CHANNEL Command
  - 1-21 READ TOC Command
  - 1-22 READ HEADER Command
  - 1-23 PLAY AUDIO MSF Command
  - 1-24 PLAY AUDIO TRACK INDEX Command
  - 1-25 PLAY AUDIO TRACK RELATIVE Command
  - 1-26 PAUSE/RESUME Command
  - 1-27 READ (12) Command
  - 1-28 PLAY AUDIO TRACK RELATIVE (12) Command
  - 1-29 VERIFY (12) Command
  - 1-30 AUDIO SCAN Command
  - 1-31 AUDIO TRACK SEARCH Command
  - 1-32 PLAY Command
  - 1-33 STILL Command
  - 1-34 SET STOP-TIME Command
  - 1-35 EJECT Command
  - 1-36 READ SUBCODE-Q Command
  - 1-37 READ TOC Command (Vendor Unique)
- Chapter 2: Sub-Channel Data List
- Chapter 3: Parameter List (SCSI-2 Compliant)
- Chapter 4: Vendor Unique Parameter List
- Chapter 5: Sense Data List

---

## Chapter 1: SCSI Commands

### 1-1 Command List

| Code | Command |
|------|---------|
| 00 | TEST UNIT READY |
| 01 | REZERO UNIT |
| 03 | REQUEST SENSE |
| 08 | READ (6) |
| 0B | SEEK (6) |
| 0D | NO OPERATION |
| 12 | INQUIRY |
| 15 | MODE SELECT |
| 16 | RESERVE |
| 17 | RELEASE |
| 1A | MODE SENSE |
| 1B | START/STOP UNIT |
| 1D | SEND DIAGNOSTIC |
| 1E | PREVENT/ALLOW MEDIUM REMOVAL |
| 25 | READ CD-ROM CAPACITY |
| 28 | READ EXTENDED (10) |
| 2B | SEEK EXTENDED (10) |
| 2F | VERIFY |
| 42 | READ SUB-CHANNEL |
| 43 | READ TOC |
| 44 | READ HEADER |
| 47 | PLAY AUDIO MSF |
| 48 | PLAY AUDIO TRACK INDEX |
| 49 | PLAY AUDIO TRACK RELATIVE |
| 4B | PAUSE/RESUME |
| A8 | READ (12) |
| A9 | PLAY AUDIO TRACK RELATIVE (12) |
| AF | VERIFY (12) |
| D2 | AUDIO SCAN |
| D8 | AUDIO TRACK SEARCH |
| D9 | PLAY |
| DA | STILL |
| DB | SET STOP-TIME |
| DC | EJECT |
| DD | READ SUBCODE-Q |
| DE | READ TOC (Vendor Unique) |

---

### 1-2 TEST UNIT READY Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00000000 | 00 |
| 01 | 00000000 | 00 |
| 02 | 00000000 | 00 |
| 03 | 00000000 | 00 |
| 04 | 00000000 | 00 |
| 05 | 00000000 | 00 |

Checks whether the unit is in READY state. Returns "CHECK CONDITION" status immediately after power-on or reset, when CD is not set, or in EJECT state.

---

### 1-3 REZERO UNIT Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00000001 | 01 |
| 01-05 | 00000000 | 00 |

Turns off laser, stops disc motor, then moves pickup to start position.

---

### 1-4 REQUEST SENSE Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00000011 | 03 |
| 01-03 | 00000000 | 00 |
| 04 | Sense Data Length | |
| 05 | 00000000 | 00 |

Transfers sense data for "CHECK CONDITION" status returned by executed command to initiator. Sense data is cleared after executing any command except "NO OPERATION" including this command.

- Sense Data Length = 00: First 4 bytes of sense data
- Sense Data Length >= 12H: 12H (18) bytes

Otherwise, specified length of sense data is transferred. See "Sense Data List" for details.

---

### 1-5 READ (6) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00001000 | 08 |
| 01 | 000 + Logical Block Address (MSB) | |
| 02 | Logical Block Address | |
| 03 | Logical Block Address (LSB) | |
| 04 | Transfer Block Count | |
| 05 | 00000000 | 00 |

Transfers data of specified transfer block count (8 bits) starting from block specified by logical block address (21 bits) to initiator. When transfer block count is 0, transfers 256 blocks.

Transferred data format and error handling are defined by "MODE SELECT" command issued prior to this command. MODE SELECT values are set to initial values upon power-on and SCSI bus reset.

---

### 1-6 SEEK (6) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00001011 | 0B |
| 01 | 000 + Logical Block Address (MSB) | |
| 02 | Logical Block Address | |
| 03 | Logical Block Address (LSB) | |
| 04-05 | 00000000 | 00 |

Executes SEEK operation to block specified by logical block address. Reports status after SEEK operation completes.

---

### 1-7 NO OPERATION Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00001101 | 0D |
| 01-05 | 00000000 | 00 |

Does nothing and does not change CD-ROM drive operation state.

---

### 1-8 INQUIRY Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00010010 | 12 |
| 01 | LUN (Logical Unit) + 00000 | |
| 02-03 | 00000000 | 00 |
| 04 | INQUIRY DATA Length | |
| 05 | 00000000 | 00 |

Transfers the following INQUIRY DATA showing CD-ROM drive attributes to initiator for specified byte count. However, even if specified byte count is 36 bytes or more, only 36 bytes are transferred.

**INQUIRY DATA:**
```
DB  05H, 80H, 02H, 00H, 1FH
DB  00H, 00H, 00H
DB  'NEC     '
DB  'CD-ROM DRIVE:FX '
DB  '1.0' ('1.0E')
```
*Parts vary by model. For PC-FX board and PC-FXGA, 'E' is appended at the end.*

When LUN is other than 000, INQUIRY DATA first byte 05H becomes 7FH and subsequent data is undefined.

---

### 1-9 MODE SELECT Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00010101 | 15 |
| 01 | 000 + PF + 0000 | 00 |
| 02-03 | 00000000 | 00 |
| 04 | Parameter List Length | |
| 05 | 00000000 | 00 |

Sets individual modes within CD-ROM.

- PF bit = 0: Vendor unique specification
- PF bit = 1: SCSI-2 specification compliant, supports:
  1. READ for all data modes and data lengths
  2. How to use read-ahead ring buffer

See "Parameter List (SCSI-2 Compliant)" and "Vendor Unique Parameter List" for each parameter list.

---

### 1-10 RESERVE Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00010110 | 16 |
| 01-05 | 00000000 | 00 |

Reserves CD-ROM drive for exclusive use by initiator. Reservation is released only in the following cases:

1. "RELEASE" command issued from initiator that issued "RESERVE" command
2. "BUS DEVICE RESET" message received from any initiator
3. Power re-applied or RESET condition detected

*To identify initiator ID, initiator ID bit must also be asserted during selection phase.*

---

### 1-11 RELEASE Command

| Byte | Bit 7-0 | Notes |
|------|---------|-------|
| 00 | 00010111 | 17 |
| 01-05 | 00000000 | 00 |

Releases CD-ROM drive reservation state.

*To identify initiator ID, initiator ID bit must also be asserted during selection phase.*

---

### 1-12 MODE SENSE Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00011010 | 1A |
| 01 | 0000 + DBD + 000 | |
| 02 | PC + Page Code | |
| 03 | 00000000 | 00 |
| 04 | Data Length | |
| 05 | 00000000 | 00 |

Transfers individual modes within CD-ROM to initiator.

When DBD, PC, and Page Code are all 0, uses vendor unique parameter list specification. Otherwise supports SCSI-2 specification:

- DBD = 1: Does not transfer 8-byte block descriptor
- PC: 00B = Current, 01B = Changeable, 10B = Default, 11B = Unused (Saved)

See parameter list references for page codes and formats.

---

### 1-13 START/STOP UNIT Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00011011 | 1B |
| 01 | 000000 + IMMED | |
| 02-03 | 00000000 | 00 |
| 04 | 000000 + Lo/Ej + START | |
| 05 | 00000000 | 00 |

Sets to SET-UP state or STOP state.

- IMMED: 0 = Return status after command execution, 1 = Return status when command issued
- START: 0 = Stop drive, 1 = Set up drive

| Lo/Ej | START | Action |
|-------|-------|--------|
| 0 | 0 | STOP |
| 0 | 1 | START |
| 1 | 0 | STOP & EJECT (reports error status for top-loading) |
| 1 | 1 | LOAD & START |

*Note: For PC-FX board and PC-FXGA, issuing Lo/Ej=0, START=0 during playback stop returns "CHECK CONDITION" status.*

---

### 1-14 SEND DIAGNOSTIC Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00011101 | 1D |
| 01 | 00000 + SELF + 00 | 04 |
| 02-05 | 00000000 | 00 |

Executes test operation for CD-ROM drive.

- SELF = 1: Executes series of pre-defined tests within CD-ROM drive
- SELF = 0: Invalid

---

### 1-15 PREVENT/ALLOW MEDIUM REMOVAL Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00011110 | 1E |
| 01-03 | 00000000 | 00 |
| 04 | 0000000 + PREVENT | 00 |
| 05 | 00000000 | 00 |

Sets enable/disable of CD-ROM drive EJECT key.

- PREVENT = 0: EJECT possible with both EJECT key and "EJECT" command (initial setting)
- PREVENT = 1: EJECT key disabled, EJECT only possible with "EJECT" command

Reverts to initial setting upon power re-application, RESET condition detection, or "BUS DEVICE RESET" message. Drives without EJECT function return "CHECK CONDITION" status.

---

### 1-16 READ CD-ROM CAPACITY Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00100101 | 25 |
| 01 | 00000000 | 00 |
| 02 | Logical Block Address (MSB) | |
| 03-04 | Logical Block Address | |
| 05 | Logical Block Address (LSB) | |
| 06-07 | 00000000 | 00 |
| 08 | 0000000 + PMI | |
| 09 | 00000000 | 00 |

Transfers CD disc capacity information to initiator.

- PMI = 0: Returns lead-out area - 1 logical block address, or value equal to or greater than (within 75 sectors) the last block address readable or playable on media
- PMI = 1: Returns data end address after specified logical block address, or playable end address

Returns: 4-byte logical block address + 4-byte block length. Block length indicates logical block length set by latest MODE SELECT command.

---

### 1-17 READ EXTENDED (10) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00101000 | 28 |
| 01 | 00000000 | 00 |
| 02 | READ Target Address (MSB) | |
| 03-04 | READ Target Address | |
| 05 | READ Target Address (LSB) | |
| 06 | 00000000 | 00 |
| 07 | Transfer Block Count (MSB) | |
| 08 | Transfer Block Count (LSB) | |
| 09 | TYPE + 000000 | Control |

Transfers data of specified transfer block count (16 bits) starting from block specified by READ target address (32 bits) to initiator. When transfer block count is 0, completes normally without transferring anything.

- TYPE: 00B = Logical block address, 01B = MIN,SEC,FRAME,0 in BCD, 10B = TNO,0,0,0 in BCD, 11B = Unused

---

### 1-18 SEEK EXTENDED (10) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00101011 | 2B |
| 01 | 00000000 | 00 |
| 02 | SEEK Target Address (MSB) | |
| 03-04 | SEEK Target Address | |
| 05 | SEEK Target Address (LSB) | |
| 06-08 | 00000000 | 00 |
| 09 | TYPE + 000000 | Control |

Executes SEEK operation to block specified by SEEK target address. Reports status after SEEK operation completes.

- TYPE: Same as READ EXTENDED (10)

---

### 1-19 VERIFY Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 00101111 | 2F |
| 01 | 00000000 | 00 |
| 02-05 | Verify Target Address | |
| 06 | 00000000 | 00 |
| 07-08 | Verify Length | |
| 09 | TYPE + 000000 | Control |

Reads CD-ROM data and checks for errors. No data transfer required. Reads from specified address for specified length and counts errors. Accumulates error count in error counter through this command. Error counter clear is done with MODE SELECT page 2AH.

- TYPE: Same as READ EXTENDED (10)

---

### 1-20 READ SUB-CHANNEL Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01000010 | 42 |
| 01 | 000000 + MSF + 0 | |
| 02 | 0 + SUBQ + 000000 | |
| 03 | Sub-Channel Data Format | |
| 04-05 | 00000000 | 00 |
| 06 | Track Number | |
| 07-08 | Transfer Byte Count | |
| 09 | 00000000 | 00 |

Returns specified subcode Q and audio playback status currently in operation.

- MSF: 0 = Return CD-ROM address in logical block format, 1 = Return in SCSI-2 MSF format
- SUBQ: 0 = Return sub-channel data header only, 1 = Return header + data specified by Sub-Channel Data Format

Sub-Channel Data Format values:
- 00H: SUB-Q Channel Data
- 01H: CD-ROM Current Position
- 02H: Media Catalog Number (UPC/Bar Code)
- 03H: Track International Standard Recording Code (ISRC)

Track Number: Valid only when Sub-Channel Data Format is 03H, indicates TNO for ISRC data transfer.

---

### 1-21 READ TOC Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01000011 | 43 |
| 01 | 0000000 + MSF | |
| 02-05 | 00000000 | 00 |
| 06 | Starting Track Number | |
| 07-08 | Allocation Length | |
| 09 | 00000000 | 00 |

Transfers CD-ROM TOC (Table of Contents) information to initiator.

- MSF: 0 = Track start address in logical block format, 1 = Track start address in MSF format

---

### 1-22 READ HEADER Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01000100 | 44 |
| 01 | 0000000 + MSF | |
| 02-05 | Logical Block Address | |
| 06 | 00000000 | 00 |
| 07-08 | Allocation Length | |
| 09 | 00000000 | 00 |

Returns data header information from specified position.

---

### 1-23 PLAY AUDIO MSF Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01000111 | 47 |
| 01 | 00000000 | 00 |
| 02 | 00000000 | 00 |
| 03 | Starting M (Minutes) | |
| 04 | Starting S (Seconds) | |
| 05 | Starting F (Frames) | |
| 06 | Ending M (Minutes) | |
| 07 | Ending S (Seconds) | |
| 08 | Ending F (Frames) | |
| 09 | 00000000 | 00 |

Performs audio playback from specified MSF start address to specified MSF end address.

---

### 1-24 PLAY AUDIO TRACK INDEX Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01001000 | 48 |
| 01-03 | 00000000 | 00 |
| 04 | Starting Track | |
| 05 | Starting Index | |
| 06 | 00000000 | 00 |
| 07 | Ending Track | |
| 08 | Ending Index | |
| 09 | 00000000 | 00 |

Performs audio playback from specified track/index to specified ending track/index.

---

### 1-25 PLAY AUDIO TRACK RELATIVE Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01001001 | 49 |
| 01 | 00000000 | 00 |
| 02-05 | Relative Address | |
| 06 | Track Number | |
| 07-08 | Transfer Length | |
| 09 | 00000000 | 00 |

Performs audio playback from position at relative address from specified track start.

---

### 1-26 PAUSE/RESUME Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 01001011 | 4B |
| 01-07 | 00000000 | 00 |
| 08 | 0000000 + Resume | |
| 09 | 00000000 | 00 |

Pauses or resumes audio playback.

- Resume = 0: Pause playback
- Resume = 1: Resume playback from paused position

---

### 1-27 READ (12) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 10101000 | A8 |
| 01 | 00000000 | 00 |
| 02-05 | READ Target Address | |
| 06-09 | Transfer Block Count | |
| 10 | 00000000 | 00 |
| 11 | TYPE + 000000 | Control |

12-byte version of READ command with 32-bit transfer block count.

---

### 1-28 PLAY AUDIO TRACK RELATIVE (12) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 10101001 | A9 |
| 01 | 00000000 | 00 |
| 02-05 | Relative Address | |
| 06-09 | Transfer Length | |
| 10 | Track Number | |
| 11 | 00000000 | 00 |

12-byte version of PLAY AUDIO TRACK RELATIVE command.

---

### 1-29 VERIFY (12) Command

| Byte | Content | Notes |
|------|---------|-------|
| 00 | 10101111 | AF |
| 01 | 00000000 | 00 |
| 02-05 | Verify Target Address | |
| 06-09 | Verify Length | |
| 10 | 00000000 | 00 |
| 11 | TYPE + 000000 | Control |

12-byte version of VERIFY command with 32-bit verify length.

---

### 1-30 AUDIO SCAN Command (Vendor Unique: D2)

Performs audio scan operation (fast forward/rewind with audio).

---

### 1-31 AUDIO TRACK SEARCH Command (Vendor Unique: D8)

Searches to specified audio track position.

---

### 1-32 PLAY Command (Vendor Unique: D9)

Starts playback from current position.

---

### 1-33 STILL Command (Vendor Unique: DA)

Pauses playback at current position.

---

### 1-34 SET STOP-TIME Command (Vendor Unique: DB)

Sets motor stop time when idle.

---

### 1-35 EJECT Command (Vendor Unique: DC)

Ejects the disc tray.

---

### 1-36 READ SUBCODE-Q Command (Vendor Unique: DD)

Reads subcode Q data at current position.

---

### 1-37 READ TOC Command (Vendor Unique: DE)

Vendor unique version of READ TOC with different format options.

---

## Chapter 2: Sub-Channel Data List

### 2-1 SUB-Q Channel Data (Data Format 00h)

Returns raw Q sub-channel data from current position.

### 2-2 CD-ROM Current Position Data (Data Format 01h)

Returns current playback position information including:
- Audio status
- Track number
- Index number
- Absolute CD-ROM address
- Relative track address

### 2-3 Media Catalog Number Data (Data Format 02h)

Returns media catalog number (UPC/Bar code) if present on disc.

### 2-4 ISRC Data (Data Format 03h)

Returns International Standard Recording Code for specified track if present.

---

## Chapter 3: Parameter List (SCSI-2 Compliant)

### 3-1 Mode Select Data Header

4-byte header containing:
- Mode Data Length
- Medium Type
- Device Specific Parameter
- Block Descriptor Length

### 3-2 Mode Sense Data Header

Same format as Mode Select Data Header but returned from device.

### 3-3 Block Descriptor

8-byte descriptor containing:
- Density Code
- Number of Blocks
- Reserved
- Block Length

### 3-4 Page 29H (Buffer Usage Parameter)

Controls read-ahead buffer behavior.

### 3-5 Page 2AH (Error Count Parameter)

Error counting and recovery parameters.

### 3-6 Page 2BH (Pitch Control Parameter)

Audio playback pitch/speed control.

### 3-7 Page 0EH (Audio Control Parameter)

Audio output configuration including:
- Volume levels for each channel
- Port assignments
- SOTC (Stop On Track Crossing) control

---

## Chapter 4: Vendor Unique Parameter List

Vendor-specific parameter pages for NEC CD-ROM drive features not covered by SCSI-2 standard.

---

## Chapter 5: Sense Data List

### 5-1 Sense Data

Standard sense data format (18 bytes):

| Byte | Content |
|------|---------|
| 0 | Error Code (70h) |
| 1 | Segment Number |
| 2 | Sense Key + Flags |
| 3-6 | Information |
| 7 | Additional Sense Length |
| 8-11 | Command Specific Information |
| 12 | Additional Sense Code |
| 13 | Additional Sense Code Qualifier |
| 14 | Field Replaceable Unit Code |
| 15-17 | Sense Key Specific |

### 5-2 Table 1: SENSE KEY

| Key | Meaning |
|-----|---------|
| 0 | NO SENSE - No error |
| 1 | RECOVERED ERROR - Error recovered |
| 2 | NOT READY - Device not ready |
| 3 | MEDIUM ERROR - Media error |
| 4 | HARDWARE ERROR - Hardware failure |
| 5 | ILLEGAL REQUEST - Invalid command/parameter |
| 6 | UNIT ATTENTION - Device reset or media changed |
| 7 | DATA PROTECT - Write protected |
| B | ABORTED COMMAND - Command aborted |

### 5-3 Table 2: SUB ERROR CLASS/CODE

Detailed error codes specific to CD-ROM operations including:
- Track following errors
- Focus errors
- Spindle errors
- Read errors
- Audio operation errors
- Mechanical errors

---

**(C) 1996 NEC Home Electronics, Ltd. / Hudson Soft**
