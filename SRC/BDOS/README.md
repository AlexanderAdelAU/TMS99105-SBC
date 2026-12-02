# BDOS 6.1 — TMS99105 SBC filesystem

## Overview

- `BDOS61.A99` — the kernel: file system, folders and the BDOS API.
- `BDTEST62.A99` — filesystem regression and stress test; not part of the
  SYSGEN payload.
- `DSKINIT62.A99` — the disk initialiser, kept in
  [`SRC/DSKINIT`](../DSKINIT/README.md).
- Build the complete OS volume with `MAKE_SYSTEM.bat` from the repository root.
- CP/M-style flat directory, with one level of folders added on top by a folder
  ID stamped into each directory entry (the "folder alias" scheme below).

## 1. Where the BDOS runs

- Assembled at `AORG >E000`, flat, in common memory below the monitor (`>F000`).
- Applications call `CALL @>0084` (`BDOS_PTR`), which is `B @BGATE`.
- `BGATE` (`>02F6`, set up by the shell) is `PSEL_DIS` / `CALL @>E000` /
  `PSEL_EN` / `RET`, so the whole BDOS call runs with paging off and sees page 0.
- Shell command pages get `BDOS EQU BGATE` from `CORE.INC`.
- R2 = function number, R3 = argument (usually an FCB pointer).
- Result in R1 (−1 = error / not found). SEARCH also returns R3.
- The BDOS runs in the caller's workspace: assume R0 and R2–R8 are lost.
- Buffers and FCBs passed in R3 must be visible with PSEL off (page 0), e.g.
  `FCB` (`>0280`) or `COMM_BUF` (`>0300`).
- The memory mapper (6116 map registers) is on the CRU at `>80C0`, written with
  `LDCR`. The BDOS does not touch it.
- Disk and console go through the monitor vectors:

| Vector | Name | Use |
| --- | --- | --- |
| `>F00C` | `MCONIN` | console in |
| `>F010` | `MCONOUT` | console out, character in the MSB of R2 |
| `>F014` | `MSELDSK` | select disk |
| `>F038` | `MRDDBR` | read 512 bytes: R3 = LBA (256-byte units), R4 = buffer; R1 = 0 on success |
| `>F03C` | `MWRDBR` | write 512 bytes, same registers |

## 2. Geometry

- 1 IDE LBA = 256 bytes.
- 1 BDOS sector (record) = 512 bytes = 2 LBAs.
- 1 block = 4,096 bytes = 8 sectors = 16 LBAs.
- 4,096 blocks = 16 MB (16,777,216 bytes) per disk.
- Blocks 0–7 hold the system; files use blocks 8–4095 (4,088 blocks).
- Largest file: 4,088 × 8 = 32,704 records (about 16.7 MB).
- Directory: 512 entries, shared by Root and all folders.
- Folders: 32 at most.

## 3. Disk layout

| Block | Sectors | LBA | Size | Contents |
| --- | --- | --- | --- | --- |
| 0 | 0–7 | 0–15 | 4 KB | Boot |
| 1–2 | 8–23 | 16–47 | 8 KB | BAT — Block Allocation Table |
| 3–6 | 24–55 | 48–111 | 16 KB | Directory — 512 × 32-byte entries |
| 7 | 56 | 112–113 | 512 B | Folder alias table — 32 × 16-byte slots |
| 7 | 57–63 | 114–127 | 3.5 KB | Unused (zeroed by DSKINIT) |
| 8–4095 | 64– | 128– | 16 MB | File data |

What `DSKINIT62` writes:

- BAT — all `>0000` (every block free).
- Directory — all `>E5` (every entry free).
- Block 7 — all `>00` (no folders).

## 4. BAT (blocks 1–2)

- 16 sectors × 256 words = 4,096 entries, one 16-bit word per block.
- Entry *n* holds the block that follows block *n* in its file (a linked chain).
- `>0000` = free.
- `>FF80` (`LASTBLK`) = last block of a file.
- A file's chain starts at the block in its directory entry's `FSB`.
- The allocator only hands out blocks 8 (`FIRSTBLK`) to 4095 (`MAXBLK`).
- Function 27 counts the `>0000` entries in that range and returns free space in KB.

## 5. Directory (blocks 3–6)

- 32 sectors × 16 entries = 512 entries of 32 bytes.
- Root files and the files of every folder share this one table. `FLD_ID` says
  which folder an entry belongs to.
- First byte of an entry:
  - `>00` — end of directory: a search stops here.
  - MSB set — free. `DSKINIT` writes `>E5`. `ERA` sets the MSB of the first
    name character.
  - Anything else — a file.
- `MAKFIL` takes the first entry whose first byte is not a positive character.

### Directory entry / FCB

- 32 bytes on disk. The FCB in RAM is 36 bytes: the same 32, then 4 bytes of
  work space.

| Offset | Size | Name | Contents |
| --- | --- | --- | --- |
| 0–7 | 8 | `NAM` | file name, space padded |
| 8–10 | 3 | — | extension, space padded |
| 11 | 1 | `FTY` | type: 1 COM, 2 EXE, 3 TXT, 4 BAS, 5 PRO |
| 12–13 | 2 | `FSB` | first block of the chain |
| 14–15 | 2 | `FSZ` | size in 512-byte records |
| 16–17 | 2 | `FLA` | load address |
| 18 | 1 | `FLD_ID` | folder ID: `>00` = Root, 1–32 = a folder |
| 19 | 1 | — | unused |
| 20–21 | 2 | `LRBL` | bytes used in the last record |
| 22–23 | 2 | — | unused |
| 24–25 | 2 | `CBN` | current block (cursor, RAM FCB) |
| 26–27 | 2 | `CRN` | current record (cursor, RAM FCB) |
| 28–29 | 2 | `RELB` | random block |
| 30–31 | 2 | `RELR` | random record |
| 32–35 | 4 | — | RAM only |

- File size in bytes = 512 × (`FSZ` − 1) + `LRBL`. Older files with `LRBL` = 0
  count as `FSZ` × 512 (`DIR2` follows this).
- `FLD_ID` in the caller's FCB picks the folder searched:
  - `>FE` — Root, asked for explicitly.
  - `>FF`, `>20` or `>00` — the active folder (`CFLD`). A cleared FCB therefore
    means "here".
  - Anything else — that folder ID.
- New files (`MAKFIL`) are stamped with the active folder.
- Byte 18 is also `NAMEOFF2`, where `RENAME` takes the new name, so a rename
  always works in the active folder.

## 6. Folder alias table (block 7, sector 56, LBA 112)

- One 512-byte sector: 32 slots × 16 bytes. The rest of block 7 is unused.
- Slot layout:

| Byte | Contents |
| --- | --- |
| 0 | folder ID: `>00` = empty slot, otherwise 1–32 |
| 1–8 | folder name, space padded |
| 9–11 | folder extension, space padded (normally blank) |
| 12–15 | unused (zero) |

- Slot *n* holds folder ID *n* + 1: `MKDIR` takes the first slot whose ID is
  `>00` and writes ID = slot + 1.
- `RMDIR` refuses the active folder, and any folder that still has files. It
  then sets the ID to `>00` and the name to spaces. The slot and its ID can be
  used again.
- `CHDIR` finds the name and puts the ID in `CFLD` (BDOS RAM, `>00` = Root).
  A blank name returns to Root.
- SYSGEN numbers folders in order of first use. `SHC` (the shell command pages)
  is folder 1.
- Function 29 reads one slot, so a program can list the folders without knowing
  this layout.

### Example: a SYSGEN disk with two folders added

```
LBA 112  slot 0: 01 'SHC        ' 00 00 00 00
         slot 1: 02 'TOOLS      ' 00 00 00 00
         slot 2: 03 'WORK       ' 00 00 00 00
         slot 3-31: 00 ...
```

```
% DIR
[SHC]  [TOOLS]  [WORK]
XMODEM  COM  DIR2    COM
```

## 7. Function table

| R2 | Name | Argument (R3) | Result |
| --- | --- | --- | --- |
| 0 | warm boot | — | — |
| 1 | `CIN` | — | R1 = character |
| 2 | `COUT` | character (low byte) | — |
| 6 | `DCONIO` | MSB `>FF` = read; otherwise write the low-byte character | as 1 / 2 |
| 14 | `SELDSK` | disk number | — |
| 15 | `FOPEN` | FCB | R1 = −1 if not found |
| 16 | `FCLOSE` | FCB | writes the final size back to the directory |
| 17 | `SEARCH1` | FCB (`?` wildcards) | R1 = −1 if none; R3 → the 32-byte entry in the BDOS buffer (valid until the next disk call) |
| 18 | `SEARCH2` | FCB | the next match, as 17 |
| 19 | `ERAFIL` | FCB | marks the entry free, frees its blocks |
| 20 | `RDSEQ` | FCB | reads 512 bytes to DMA, advances `CRN` |
| 21 | `WRSEQ` | FCB | writes 512 bytes from DMA, allocates blocks as needed |
| 22 | `MAKFIL` | FCB | new entry in the active folder |
| 23 | `FRENAM` | FCB, new name at byte 18 | active folder only |
| 25 | get disk | — | R1 = current disk |
| 26 | `SETDMA` | buffer address | — |
| 27 | get free | — | R1 = free space in KB |
| 28 | `RMDIR` | 11-byte name | R1 = −1 if not found, active or not empty |
| 29 | `FLSTFLD` | 12-byte buffer, byte 0 = slot 0–31 | buffer = ID + 11-byte name; R1 = ID (0 = empty slot), −1 = slot ≥ 32 or disk error |
| 33 | `RDRND` | FCB, record in `RELR` | reads 512 bytes |
| 34 | `WRRND` | FCB, record in `RELR` | writes 512 bytes (overwrite or append) |
| 35 | `GETSIZ` | FCB | `RELR` = file size in records |
| 36 | `SETREL` | FCB | `RELR` = `CRN` |
| 41 | `FMKDIR` | 11-byte name | R1 = −1 if the table is full |
| 42 | `FCHDIR` | 11-byte name (blank = Root) | R1 = −1 if not found |

- 3–5, 7–13, 24, 30–32 and 37–40 return −1.
- Anything above 42 returns −1.
- Shell names for the codes are in `Includes/DECLS.INC`.

### Listing the folders (function 29)

```
        CLR  @SLOT
LOOP    MOV  @SLOT,R0
        SWPB R0
        MOVB R0,@COMM_BUF      ; byte 0 = slot
        LI   R2,FLSTFLD
        LI   R3,COMM_BUF
        CALL @BDOS
        MOV  R1,R1
        JLT  DONE              ; past slot 31
        JEQ  NEXT              ; empty slot
        ...                    ; COMM_BUF+1: 11-byte name
NEXT    INC  @SLOT
        JMP  LOOP
```

- Each call reads LBA 112 again, so it can be mixed freely with `SEARCH1`/`SEARCH2`.
