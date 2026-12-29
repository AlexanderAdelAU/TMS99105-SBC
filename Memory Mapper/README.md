# The TMS99105 SBC memory mapper

The CPU can address 64K. The board has 1MB. Rather than intercept the address
bus, this design leaves it completely alone and has a GAL contribute four
*extra* address lines alongside it — so a program uses far more memory than it
can address, at no cost in cycles and without knowing anything about it.

This page describes the hardware. How programs use it is described under
[Using the mapper](#using-the-mapper) at the end.

---

## The hardware: the address bus is never touched

```mermaid
flowchart LR
    CPU["TMS99105"]
    CPU -->|"A0-A14<br/>the full 64K, unaltered"| RAM["HM628512 pair<br/>SRAM A4-A18"]
    CPU -->|"A0-A3<br/>which 4K segment"| MUX["74LS157<br/>address / map-write"]
    MUX --> M6116["6116<br/>16 segment entries"]
    M6116 -->|"D4-D7"| GAL["GAL 22V10"]
    GAL -->|"SA0-SA3<br/>which page"| RAM
    GAL -->|"ROM_SEL RAM_SEL WAIT"| RAM
```

The CPU's `A0-A14` go straight to the SRAMs and address the whole 64K exactly
as they would with no mapper present. Nothing is intercepted, substituted or
delayed.

In parallel, the top four address bits index a 6116 holding one entry per 4K
segment. Its upper nibble reaches the GAL, which emits **SA0-SA3** — four
*additional* address lines. The SRAM address is therefore 19 bits wide where
the CPU only drove 15: the address space is **extended**, not rewritten.

| SRAM pins | Driven by |
| --- | --- |
| `A0-A3` | `SA0-SA3` from the GAL — the page |
| `A4-A18` | `A0-A14` from the CPU — the 64K address |

A GAL term decides which segments are mapped at all:

```
IS_PAGED = (A0 & !A1) # (A1 & !A2) # (A2 & !A0) # (A3 & !A0)
```

| Segments | Behaviour |
| --- | --- |
| 0 (`>0000-0FFF`) | **Common** — always page 0 |
| 1-D (`>1000-DFFF`) | **Paged** — whatever the 6116 says |
| E, F (`>E000-FFFF`) | **Common** — BDOS and ROM, always present |

Common segments matter more than they look. Code that changes the map cannot
live in a segment it is changing, so the gates that switch pages sit in segment
0, and the BDOS stays reachable whatever the mapper is doing.

### The schematic

![Memory mapper schematic: the HM628512 SRAM pair, the 6116 map, the 74LS157, the GAL 22V10 and the 74LS245 CRU interface](MemoryMapper.jpg)

The parts in the diagram above, as they appear on the schematic:

| Diagram | Schematic |
| --- | --- |
| HM628512 pair | U41 and U43, "Paged Memory High Byte" (`D0-D7`) and "Low Byte" (`D8-D15`). `SA0-SA3` drive their `A0-A3`; the CPU's `A0-A14` drive the rest |
| 6116 | "Virtual Memory - Paged Memory Mapper": the 16 segment entries, written from the PIO data bus. Fitted part: IDT6116SA35P (35ns) |
| 74F157 | U26: passes `A0-A3` to the 6116 normally, and `A11-A14` when `MAP_REG` selects a map write (originally a 74LS157) |
| GAL 22V10 | U44, rev 24X: decodes `MAP_SEL`, `ROM_SEL`, `RAM_SEL`, `WAIT` and `SA0-SA3`. Its clock is the CPU's CLKIN through three series 74LS04s |
| CRU write path | U31, the 74LS245 "CRU Based IO Interface", which puts the new page on the PIO data bus |

The two 6116s marked "Not Populated" (IC1, IC2) are unused footprints. U9 and U27
are the AT28C16 ROMs selected by `ROM_SEL`. The full schematic is in
[TMS99105-SBC-V4-Paged-Memory-System](https://github.com/AlexanderAdelAU/TMS99105-SBC-V4-Paged-Memory-System).

### Free of charge, in the shadow of the address latch

```mermaid
flowchart LR
    T1["ALATCH falls<br/>address valid"] --> T2["MAP_SEL low<br/>6116 read"]
    T2 --> T3["SA0-SA3 valid"]
    T3 --> T4["memory cycle<br/>no wait states"]
```

The lookup overlaps the address-latch phase of the same cycle, so the mapper
runs with no RAM wait states.

- **Timing (December 2026):** zero-wait-state reads and writes need GAL rev 24X,
  the GAL clock delayed through three 74LS04s, a 74F157 in U26 and a 35ns 6116.
  24X loads `SA0-SA3` once per bus cycle and holds them, so a write can no
  longer finish on page 0.
- **Details:** measurements, test results and the GAL source are in
  [TMS99105-SBC-V4-Paged-Memory-System](https://github.com/AlexanderAdelAU/TMS99105-SBC-V4-Paged-Memory-System).

### One 6116, two jobs

The same 6116 has to be written by the CPU when the map changes, and read by
the hardware on every cycle. A 74F157 (U26) switches its address inputs: `A0-A3`
during normal operation, `A11-A14` when `MAP_REG` selects the map for writing.
Only the upper nibble of each entry is used, so sixteen bytes describe the
entire address space.

---

## Using the mapper

- **Why it pays:**
  - **Swapping is a CRU write.** No copying, no disk access: every page is
    loaded once when the program starts, then mapped in and out.
  - **The address is stable.** The CPU's address passes through untouched, so
    an address inside a page means the same offset whichever page is mapped.
    Code compiled to run at `>8000` runs from any page mapped there.
  - **The compiler never knows.** Overlays are ordinary C compiled to run at
    their window address: no far pointers, no banking annotations.
- **OVL99** is the overlay system the SBC's programs use. The linker
  (`link99 -Y`) reads one overlay map and builds the overlay table and a small
  resident thunk per published function, so a call into an overlay is an
  ordinary C call.
- **Start here:** [`ovl99_c_demo`](../ovl99_c_demo/) — OVLDEMO, the smallest
  complete OVL99 program, with a one-step Windows build.
  [`ovl99_asm_demo`](../ovl99_asm_demo/) is the same thing written in assembler.
- **Full implementations**, in the
  [TMS99105-Native-Toolchain](https://github.com/AlexanderAdelAU/TMS99105-Native-Toolchain):
  - FileEdit — the screen editor
  - LINK99 — the native linker, itself an OVL99 program
  - [SMALLC99](https://github.com/AlexanderAdelAU/SmallC99-TMS99105-Native-C-Compiler) —
    the native C compiler, eight overlays in a 16K window
- **Reference:**
  - [OVL99.md](https://github.com/AlexanderAdelAU/TMS99105-Native-Toolchain/blob/main/OVL99.md) —
    the runtime, the table, the map format and the rules
  - [TMS99105-SBC-V4-Paged-Memory-System](https://github.com/AlexanderAdelAU/TMS99105-SBC-V4-Paged-Memory-System) —
    programming the map registers and PSEL, the EXE chain format, the loader,
    and the SMALLC99 walk-through
