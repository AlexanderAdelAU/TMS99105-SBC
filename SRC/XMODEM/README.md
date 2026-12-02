# XMODEM59 — file receiver for the TMS99105 SBC

`XMODEM59.A99` implements the **receiving** side of the XMODEM protocol
on the SBC. It transfers a file from a terminal program on the host PC
into the SBC disk filesystem through BDOS. The operating-system build
packages the assembled program as `XMODEM.COM`.

## Usage

At the Shell prompt, enter:

```text
XMODEM <FILENAME> [-HHHH]
```

- `FILENAME` is the destination file on the SBC (for example,
  `DEMO.COM` or `NOTES.TXT`).
- `-HHHH` is an optional load address of **one to four hexadecimal
  digits**. The default is `1000` (the transient program area).
- The switch records the load address in the file's directory/FCB
  metadata; it does **not** relocate the file's contents.

Examples:

```text
XMODEM DEMO.COM
XMODEM DEMO.COM -0500
XMODEM NOTES.TXT
```

After starting XMODEM on the SBC, use your terminal application's
**XMODEM Send** command to send the selected file from the PC. The SBC
receives it and writes it to disk using BDOS.

**Important:** The program first erases an existing destination file
with the same name before creating the new one. Choose the filename
carefully—this is an overwrite operation.

The file is written into the **current folder**: run XMODEM from
`[TOOLS]%` and the file lands in `TOOLS`.

## Receiving a PACK99 archive (`.PAK`)

From version 1.9R, a file received with the extension `.PAK` is
unpacked straight away:

```text
[TOOLS]%XMODEM JOB.PAK
MODEM VERSION 2.0 - READY.
LOAD ADDRESS: 1000
CCCCCCCCCC...SUCCESS.
UNPACKING:
  FILE1.R99
  CLIB99.LIB
  CLIB99.NDX
3 FILE(S) UNPACKED.
  JOB.PAK ERASED.
```

- The files are written into the same folder as the archive, the
  current one, each replacing any file of the same name.
- If every file is written, `JOB.PAK` is erased. After any error
  (a damaged archive, a full disk) the files written so far are kept,
  `JOB.PAK` is kept, and `** ARCHIVE KEPT ... **` is printed, so
  `UNPACK JOB` can be run on it later.
- Archives are made on Windows with `pack99.ps1` from the
  [TMS99105-Native-Toolchain](https://github.com/AlexanderAdelAU/TMS99105-Native-Toolchain/tree/main/pack99)
  repository. The unpacking code is `UNPACK.A99`'s, from the same
  folder; `UNPACK.COM` is still useful for a `.PAK` already on disk.

## Supported transfer behaviour

The implementation:

- Requests **CRC-16** initially by sending the `C` character, then
  falls back to the original one-byte checksum handshake if the
  sender does not respond.
- Accepts both standard **128-byte packets** (`SOH`) and
  **1,024-byte packets** (`STX`, XMODEM-1K).
- Validates the block number, its complement and the CRC/checksum.
- Acknowledges repeated packets without writing duplicate data,
  and rejects out-of-sequence packets.
- Buffers received data into 512-byte disk writes through BDOS,
  flushing the remaining records when the transfer finishes.
- Acknowledges the end-of-transmission marker (`EOT`); on a fatal
  transfer/write error it sends a cancel character and attempts
  to erase the incomplete destination file.

### Timing (version 2.0)

Every wait is in milliseconds. At start-up XMODEM sends one NUL and
counts its polling loop while the TMS9902 shifts the character out
(11 bits at 57600 baud = 191 µs), so the timeouts hold at any CPU clock
or number of wait states. They are the XMODEM ones:

- handshake: `C` every 1 s (checksum NAK after 20 tries), up to 60 s
- the next block: 10 s, then NAK; 10 tries
- between the characters of a block: 1 s
- after a bad block: discard until 1 s of silence, then NAK

The byte loop uses `BL` and a table-driven CRC-16, so it keeps up with
57600 baud with plenty to spare (the 9902 holds one received character).
The 9902 runs from its own 4 MHz clock (CRUCLK), independent of the CPU
clock, so the baud rate and the calibration both stay put when the CPU
clock changes.

The source also derives the SBC file type from common extensions:
`COM`, `EXE`, `TXT`, `BAS` and `PRO`. Unrecognised extensions
fall back to the `SYS` type code.

## Building and dependencies

The maintained source is:

```text
SRC/XMODEM/XMODEM59.A99
```

Run `MAKE_SYSTEM.bat` from the repository root on drive C:. The build
assembles this file to `Build/XMODEM59.H99`, which SYSGEN packages as
`XMODEM.COM`. XMODEM depends on the SBC's ROM monitor serial services
and on BDOS filesystem functions.

It is **not** part of the ROM Disc Monitor: the latter is maintained
separately under `SRC/DISC_MONITOR` and is not included in the SYSGEN
operating-system payload.

## Source notes

The header of `XMODEM59.A99` records the incremental development of
CRC reception, optional load addresses, XMODEM-1K packets and filename
validation. These features are present in the current source even though
the distributed filename remains `XMODEM59.A99`.
