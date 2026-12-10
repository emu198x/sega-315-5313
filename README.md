# sega-315-5313

The Sega 315-5313, the Mega Drive's video display processor, stepped slot by
slot from the master clock, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-sega-315-5313`](https://github.com/emu198x/sega-315-5313/tree/main/crates/emu198x-sega-315-5313) | [crates.io](https://crates.io/crates/emu198x-sega-315-5313) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Mega Drive uses it.

The crate is being built in stages, under
[emu198x#2033](https://github.com/emu198x/emu198x/issues/2033), which is still
open.

## What it models

The crate has the chip's bus side and clock, the whole Mode 5 picture, and
Mode 4, the Master System mode that a Power Base Converter uses.

- **Memory:** VRAM, CRAM and VSRAM, with the odd-address byte swap and the
  128 KB mode wiring.
- **Control port:** the two-word command latch and the 24 registers.
- **Write FIFO:** four entries. It drains one access per external slot after
  a three-slot wait, and a VRAM word takes two slots.
- **Read prefetch:** including the CRAM and VSRAM bits that do not exist,
  taken from the FIFO.
- **DMA:** VRAM fill, VRAM copy, and 68000 transfers with the VDP as bus
  master and the source wrapping inside a 128 KB window.
- **Counters and interrupts:** the H and V counters and their latch,
  interlace, the status register, and the V-int, H-int and external
  interrupts.
- **Planes A and B and the window:** full-screen, per-cell and per-line
  horizontal scroll, full-screen and two-cell vertical scroll, plane sizes,
  flips, priority, the column-0 mask, shadow and highlight, and interlace
  mode 2's 16-line tiles.
- **Sprites:** scanned in H-blank, two a slot, and drawn one cell per render
  slot. The limits are 20 sprites and 40 cells a line in H40, and 16 and 32
  in H32. X-0 masking, the overflow and collision flags, flips and the
  shadow and highlight operators are included.
- **Output:** each tile is fetched in its own slot, and pixels go to an ARGB
  framebuffer through CRAM as it is at that moment, so mid-line palette
  changes and CRAM dots appear where they land.
- **Mode 4:** through the Master System's 8-bit ports. It has 256-wide
  pictures of 192, 224 or 240 lines, Master System tiles and scrolling, the
  64-entry sprite table with 8 sprites a line, the line and frame
  interrupts, and 6-bit CRAM. The 315-5313 is not a Master System VDP: it
  has no TMS9918 modes (with neither Mode 4 nor Mode 5 set the picture is
  black), no sprite zoom, and none of the 315-5124's bugs.

A line is 3420 master clocks in both widths: 210 slots in H40 and 171 in
H32. Each slot is one VRAM access. During the picture most slots fetch for
the display, and the CPU gets only the external slots: 18 a line in H40 and
16 in H32. On blank lines, or with the display off, every slot but the
refresh slots is external. The crate steps the line slot by slot, so the
FIFO, DMA and reads happen when the line's external slots come round.

The crate knows nothing about the rest of the machine. It owns no bus and
makes no callbacks.

It models a single 315-5313, for NTSC or PAL machines. The source does not
distinguish silicon revisions, and I have not checked whether any revision
behaves differently.

## Using it

```rust
use emu198x_sega_315_5313::Vdp;

let mut vdp = Vdp::new(false); // an NTSC machine
vdp.write_control(0x8144); // register 1: Mode 5, display on
vdp.write_control(0x8F02); // register 15: auto-increment 2
vdp.write_control(0x4000); // VRAM write at address 0
vdp.write_control(0x0000);
while vdp.write_data(0x1234).is_none() {
    vdp.tick(); // the FIFO is full: let the VDP drain it
}
for _ in 0..3420 * 262 {
    vdp.tick(); // one master clock each
}
assert!(vdp.frames() >= 1);
let pixels = vdp.framebuffer();
assert!(pixels.len() >= vdp.frame_width() * vdp.frame_height());
```

Call `tick()` once per master clock. A full FIFO makes `write_data` return
`None`, and a read that is not ready makes `read_data` return `None`; the
machine holds the CPU's DTACK and retries. During a 68000-to-VDP DMA,
`bus_request()` asks for the 68000's bus. `dma_read()` names the word the VDP
wants, and the machine reads it and passes it to `dma_word()`.

The [API documentation](https://docs.rs/emu198x-sega-315-5313) is on
docs.rs.

## How it is checked

The tests are unit tests inside the crate's
[`src/`](https://github.com/emu198x/sega-315-5313/tree/main/crates/emu198x-sega-315-5313/src).
Their headers name no hardware source. The source comments say where the
chip's facts came from: the slot positions are measurements by Nemesis and by
Mike Pavone for BlastEm, made with a logic analyser and test ROMs. The Mode 4
schedule is BlastEm's, and its port behaviour follows Genesis Plus GX. Both
emulators are implementations, not measurements of hardware.

| Area | Test file | Checked against |
|---|---|---|
| Ports, FIFO, DMA, counters, interrupts | `src/tests.rs` | The file names no source |
| Planes, window, scroll, shadow and highlight, interlace | `src/render_tests.rs` | The file names no source |
| Sprites and their limits | `src/sprite_tests.rs` | The file names no source |
| Mode 4 | `src/mode4_tests.rs` | The file names no source |

No test here compares the crate with a recording from a real Mega Drive.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asega-315-5313),
where this chip's issues carry the `chip:sega-315-5313` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Whether Mode 5 is complete.** The tracking issue says the existence of
  the code and its directed tests do not establish every Mode 5 DMA,
  interrupt and limit requirement. It also leaves machine-level FIFO, DMA
  and timing qualification with a running program still to do.
  ([emu198x#2033](https://github.com/emu198x/emu198x/issues/2033))
- **The end of the H counter in H40.** Some documents give its second run as
  `$E4-$FF`, which would make 211 slots. The crate uses `$E5`, because
  BlastEm's test-ROM-checked counter and the 3420-clock line both say so.
- **Mode 4 byte lanes.** A Mode 4 VRAM address has bits 1 and 9 swapped. The
  source says nobody has measured whether the byte lanes also swap, and the
  crate swaps them too, as BlastEm's write path implies.
- **Mode 4 colours.** The crate uses the Master System's levels. The source
  says the 315-5313 drives Mode 4 through its own DAC tap, which neither
  reference has measured.
- **Mode 4 picture heights.** The crate allows 224 and 240 lines, as Genesis
  Plus GX does. BlastEm allows only 192.

## Not modelled

- **Mode 4 port accesses through the FIFO.** They are served at once, as
  Genesis Plus GX serves them, not in the external slots.
- **The output stage's delay in Mode 4.** A mid-line CRAM write lands a few
  pixels early.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Mega Drive model and VDP revision, include
the program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sega-315-5313/blob/main/crates/emu198x-sega-315-5313/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
