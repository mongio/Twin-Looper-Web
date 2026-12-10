# Twin Looper – USB protocol and memory layout

Reverse engineered from the original *Looper Software* V1.7 and from the pedal itself (Rowin LTL-02, board "LTL-02 MB V05"). Builds on the work of [wdog/ap09-tool](https://github.com/wdog/ap09-tool), whose `docs/PROTOCOL.md` describes the same protocol for the Nano Looper.

## Hardware

- MCU: GigaDevice **GD32F103RET6** (Cortex-M3, 512 KB flash, 64 KB RAM). There is no separate DSP: audio processing runs on the MCU.
- Loop memory: SPI NAND flash (4 KiB pages, 256 KiB blocks).
- USB: class-compliant MIDI device named "DFU". All data transfer is SysEx.

## Transport

```
F0  <packet, packed 8 → 7 bits, LSB first>  F7
```

No manufacturer ID. Packing: bits are taken LSB first from each byte and emitted in groups of 7; any remaining bits are emitted as a last group.

Packet (before packing):

```
00 59 | CMD | LEN (24-bit LE) | PAYLOAD (LEN bytes) | CHK
CHK = NOT(8-bit sum of PAYLOAD)      (0xFF for an empty payload)
```

Status replies use `CMD = 0x00` with a 1-byte payload (`00` = OK).

## Commands

| CMD | Payload | Reply |
|---|---|---|
| `0x11` info | none | 27 bytes on the Twin (static) |
| `0x21` erase block | area (u8), address (u32 LE, block start) | status. **Works on the Twin** (it does not on the Nano Looper) |
| `0x22` write | area, address (u32), length (u24), data | status. NAND pages can only be programmed from `FF` |
| `0x23` read | area, address (u32), length (u24, max `0x3F1`) | echo of the 8 request bytes + data |
| `0x24` checksum | area, address (u32), length (u32) | echo of the 9 request bytes + u16 LE byte sum |

Areas: **0** = MCU flash (firmware and settings — never write), **1** = loop NAND.

Useful checksums: a fully erased block summed over `0x3FFFF` bytes gives `0xFF01`; an erased 4 KiB page gives `0xF000`.

Area 0 notes: reads that start below `0x4000` return a fixed dummy structure (the first 16 KB — bootloader and audio engine — are hidden). Reading 16 bytes at `0x2180` returns the info block; bytes 4–7 hold the model ID (`0x2716` = TWIN LOOPER).

## NAND layout (Twin Looper)

From the model table of the Looper Software:

| Field | Twin Looper | Nano Looper (for comparison) |
|---|---|---|
| index block | 1980 (address `0x1EF00000`) | 1980 |
| max blocks per loop | 650 | 650 |
| block size | `0x40000` (256 KiB) | `0x20000` |
| page size | `0x1000` (4 KiB) | `0x800` |
| pages per block | 64 | 64 |
| audio bytes per page | 4092 | 2046 |
| sample rate | 46,875 Hz | 46,875 Hz |
| channels | 2 (L/R interleaved) | 1 |
| sample format | 24-bit signed LE | 24-bit |
| length unit | 372 bytes (62 stereo frames) | 186 bytes |

Maximum loop: 650 × 64 × 4092 bytes = 605.3 s ≈ 10 min 05 s.

**Page order.** The first block of a loop is rotated by one page: audio chunk 0 is stored in page 63, chunk *k* in page *k−1*. All other blocks store chunk *k* in page *k*.

## Loop index

Block 1980 holds an append-only log: one 0xA40-byte record per 4 KiB page. The newest record is the last one written (not the highest sequence number, which can wrap). When page 64 is reached the pedal erases the block and starts again.

| Offset | Size | Meaning |
|---|---|---|
| `0x000` | 7 | `"looper\0"` |
| `0x007` | 1 | not written by the firmware (leftover byte) |
| `0x008` | 1 | state: 0 = cleared, 1 = list A active, 2 = list B active |
| `0x009` | 1 | 0 |
| `0x00A` | u16 | sequence number (counts operations) |
| `0x00C` | u16 | A |
| `0x00E` | u8 | B |
| `0x00F` | u8 | C (0–10) |
| `0x010` | u16 × 650 | block list A |
| `0x524` | u16 × 650 | block list B |
| `0xA38` | 7 | `"looper\0"` |

Loop length in bytes = (A × 64 + B) × 4092 + (C + 1) × 372. Blocks used = ceil(length / 261888).

The two lists implement undo/redo: while overdubbing, list B changes at every pass and list A keeps the starting version. Blocks shared by both lists are the untouched parts.

The pedal keeps the next index page in RAM: after writing a record over USB, the pedal must be power-cycled before use.

## Free space

The pedal treats every block not used by the current loop as free, but erases it only right before reusing it, so "free" blocks still hold old audio. Writing over USB therefore needs erased blocks: the app erases unused blocks with `0x21` when needed and verifies each one.
