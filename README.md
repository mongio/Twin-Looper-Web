# Twin Looper Web

**A browser-based loop editor and manager for the "Twin Looper" family of dual looper pedals.**
It replaces the old Windows-only *Looper Software* and runs on **macOS and Windows** (and Linux) in Chrome, Edge or Opera. No installation, no drivers: open the page, connect the pedal over USB, and you are in.

<p align="center"><img src="docs/pedal.svg" width="320" alt="Dual looper pedal (illustration)"></p>

> Tested on a **Rowin Twin Looper (LTL-02)**. The same pedal is sold under other brands and should work the same way — see [Compatible pedals](#compatible-pedals).

![Twin Looper Web](docs/screenshot.png)

## What it does

**Loops in the pedal**
- Shows the current loop and its alternative version (the one you get with undo/redo), with play, edit and WAV download.
- Reads the pedal's internal log and turns it into a readable **history**, grouped by recording: new recording, overdub, undo/redo, cleared, sent from computer. Each entry is marked *recoverable* or *overwritten*.
- **Make current**: bring back any recoverable older version as the active loop.
- **Delete** old history to free memory (erases only audio blocks that do not belong to the current loop).

**Editor**
- Waveform view of both channels (L/R) with time ruler, zoom (Ctrl/Cmd + wheel), scroll (Shift + wheel).
- Selection with draggable borders: extend or shrink it, the view follows.
- Transport: go to start, rewind, play/pause, stop, forward, go to end, play once or in loop.
- Cut, copy, paste, delete, crop, normalize, per-channel volume, undo.
- **Crossfade join** for click-free loop points.
- **Bars and tempo**: select a number of bars at a given BPM, or estimate the BPM from the loop length.
- Opens WAV (16/24/32-bit, float), AIFF, FLAC, MP3, M4A/AAC and OGG, and shows source format, sample rate, bit depth, channels and bitrate.
- Live **fit indicator**: green if the audio (or the selection) fits in the pedal, red if it does not.

**Send to the pedal**
- Converts automatically to the pedal format (46,875 Hz, 24-bit, stereo; mono files are copied to both channels).
- Writes only to empty memory blocks, erasing old unused audio when needed; every page is verified after writing.
- Saves a WAV backup of the current loop before replacing it.
- **Pedal memory** panel: blocks in use, free space for a new loop (max ≈ 10 min 05 s per loop), empty blocks ready to write.

**Library and setlist**
- Keep any number of loops on your computer (stored in the browser), play, edit, rename, export, send.
- Build a **setlist** and send the next loop to the pedal with one click between songs.
- **Archive pedal history**: copy every recoverable version from the pedal into the library.

English and Italian interface.

## How to use

1. Open **[the app](https://mongio.github.io/Twin-Looper-Web/)** (or download `index.html` and open it) in **Chrome, Edge or Opera**. Safari does not support Web MIDI.
2. Press **Enable MIDI** and allow SysEx access.
3. Connect the pedal with USB. It appears as a MIDI port called **DFU**.
4. **Read from pedal** to see the current loop and the history.
5. Edit, then **Send to pedal**.
6. **After any write, unplug and replug the pedal (USB and power) before pressing a footswitch.** The pedal keeps its position in the loop index in memory and reads the new loop only at start-up.

On Windows, close the original Looper Software first: a MIDI port can be used by one program at a time.

## Safety

- The app writes only to the **loop memory** (the external NAND flash). Writing or erasing the pedal's **firmware area is blocked in the code**.
- The blocks of the current loop (both undo/redo versions) and the loop index are never erased.
- Every erase and every written page is read back and verified.
- If the pedal's loop index is full (64 entries), writing is refused: record and clear any loop once on the pedal and it compacts the index by itself.

Use at your own risk. Back up the loops you care about (WAV download or library) before writing.

## Compatible pedals

These pedals share the same hardware and USB protocol (GigaDevice GD32F103 MCU, SPI NAND, MIDI-over-USB SysEx, "DFU" USB name):

| Brand / model | Status |
|---|---|
| **Rowin Twin Looper LTL-02** | ✅ tested |
| Rowin Twin Looper LTL-03 (Rowin Canada) | should work |
| Harley Benton Dual Looper (Thomann) | should work |
| Fame Twin Looper | should work |
| Stax Twin Looper | should work |
| Donner, VSN, Keytars "Twin Looper" rebrands | should work |

If you try one of these, please open an issue and tell how it went.

The original software also handles other pedals of the same maker (*Nano Looper*, *Mini Looper*, *Beat Loop*, *Play Back*, *LM-01*). They use a different memory layout and are **not supported yet**.

## Technical notes

The USB protocol, the memory layout and the loop index format are documented in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Credits

- Protocol research builds on [wdog/ap09-tool](https://github.com/wdog/ap09-tool) (Ammoon AP-09 / Nano Looper) and [mungewell/twinlooper](https://github.com/mungewell/twinlooper) (first Twin Looper experiments). See also [reinerh/loopertrx](https://github.com/reinerh/loopertrx) for the older mini-looper generation.
- Not affiliated with Rowin or any other brand. Brand names are used only to identify compatible hardware.

## License

MIT — see [LICENSE](LICENSE).

---
MTXT
