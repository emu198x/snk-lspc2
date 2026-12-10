# snk-lspc2

The SNK LSPC2 video chip and its palette RAM, the Neo Geo's display, as a Rust
crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-snk-lspc2`](https://github.com/emu198x/snk-lspc2/tree/main/crates/emu198x-snk-lspc2) | [crates.io](https://crates.io/crates/emu198x-snk-lspc2) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The SNK Neo Geo uses it.

## What it models

The Neo Geo has no tilemap background. Everything that moves is a sprite: 381
vertical strips, each 16 pixels wide and up to 32 tiles tall, that chain side
by side into larger objects and shrink in both directions. Over them sits the
fix layer, a 40x32 grid of 8x8 tiles for text. A line shows at most 96
sprites.

- **Video RAM:** with its auto-incrementing port and modulo.
- **Sprites:** the attribute tables, chaining, flips, horizontal shrink by
  table, vertical shrink, sprites taller than 32 tiles, wrap-around at the
  left edge, the 96-sprite line limit, and auto-animation.
- **Fix layer:** drawn over the sprites.
- **Timing:** the line counter, the vertical-blank interrupt and the
  display-position timer. One tick is one 24 MHz master clock; a line is 384
  pixels and a frame 264 lines, 320x224 of them visible.
- **Palette:** both banks of palette RAM, the dark bit and the board's shadow
  line. Colours go through the board's resistor DACs to ARGB.

The picture is built a line at a time. At the start of each line the chip
finishes the line before, then parses the sprite table for the new line into
one of two sprite lists in video RAM. Finishing a line draws the sprites that
list names, then the fix layer, from video RAM as it stands at that moment.

Sprite tiles come from the cartridge's C-ROMs, fix tiles from its S-ROM or the
BIOS's SFIX, and vertical shrink from the board's L0 ROM. The caller lends all
three to each tick through `VideoRoms`. The crate knows nothing about the rest
of the machine.

It models a single LSPC2. The source does not distinguish chip revisions, and
I have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_snk_lspc2::{HEIGHT, Lspc2, VideoRoms, WIDTH};

let mut chip = Lspc2::new();
let roms = VideoRoms::default(); // empty slices: no graphics ROMs
chip.write_register(0, 0x0000); // video RAM address
chip.write_register(1, 0x1234); // a word of video RAM
while !chip.take_frame_complete() {
    chip.tick(&roms); // one 24 MHz master clock
}
assert!(chip.framebuffer.len() >= WIDTH * HEIGHT);
```

The [API documentation](https://docs.rs/emu198x-snk-lspc2) is on docs.rs.

## How it is checked

The unit tests are in
[`src/tests.rs`](https://github.com/emu198x/snk-lspc2/blob/main/crates/emu198x-snk-lspc2/src/tests.rs).
They build sprite and fix tiles in synthetic ROM images and check the drawn
pixels. The file's header names no hardware source, so no row below says what
a test is compared with. The crate's documentation says its facts follow
MAME's Neo Geo driver, including the master clocks at which the interrupts
land and the palette levels. MAME is an implementation, not a measurement of
hardware.

| Area | Checked against |
|---|---|
| Video RAM port, line counter, interrupt timing | The test file names no source |
| Sprite drawing, chaining, flips, shrink, the 96-sprite limit, auto-animation | The test file names no source; the tiles come from synthetic ROM images |
| Fix layer and draw order | The test file names no source |
| Palette levels | The test file names no source; the levels are built from the resistor network the source describes |

No test here compares the crate with a recording from a real Neo Geo.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asnk-lspc2),
where this chip's issues carry the `chip:snk-lspc2` label. This list was last
checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Vertical shrink without the L0 ROM.** Without it the crate uses a computed
  table. At full size, the common case, the source says it matches the ROM
  exactly. When shrunk it approximates the ROM, and I do not know how closely.

## Not modelled

- **Drawing partway across a line.** A write to video RAM shows on a line only
  if it lands before the line ends, and never partway across it. The source
  says Neo Geo games change video RAM between lines, not within them, so a
  line is the granularity they observe.
- **Empty sprite-list slots.** The source says the hardware would draw sprite
  0 in every empty slot. The crate ends the list at its last non-zero entry,
  keeping one zero after it as a real sprite 0.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Neo Geo model and board revision, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/snk-lspc2/blob/main/crates/emu198x-snk-lspc2/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
