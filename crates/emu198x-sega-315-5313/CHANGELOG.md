# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.4](https://github.com/emu198x/sega-315-5313/compare/emu198x-sega-315-5313-v0.1.3...emu198x-sega-315-5313-v0.1.4) - 2026-12-28

### Added

- let a board leave the VDP behind until it matters

## [0.1.3](https://github.com/emu198x/sega-315-5313/compare/emu198x-sega-315-5313-v0.1.2...emu198x-sega-315-5313-v0.1.3) - 2026-12-28

### Added

- let a board pass over clocks on which the VDP only counts

## [0.1.2](https://github.com/emu198x/sega-315-5313/compare/emu198x-sega-315-5313-v0.1.1...emu198x-sega-315-5313-v0.1.2) - 2026-12-18

### Fixed

- keep a frame's last line out of the border above the next one

## [0.1.1] - 2026-11-30

### Changed

- Released from its own repository, [emu198x/sega-315-5313](https://github.com/emu198x/sega-315-5313), with its history. No change to the code.

## [0.1.0]

### Added

- Sprites: the H-blank scan (two a slot, from the internal attribute cache), the per-column X reads and one cell drawn per render slot, with the 20/16 sprites and 40/32 cells a line, X-0 masking, overflow, collision, flips and shadow/highlight operators.
- The picture: planes A and B and the window, fetched in their own slots, with every scroll mode, priority, the column-0 mask, shadow and highlight, interlace mode 2, and output to an ARGB framebuffer with borders, mid-line CRAM changes and CRAM dots.
- The VDP's bus side, stepped slot by slot: memories, command latch, registers, write FIFO, read prefetch, VRAM fill, VRAM copy and 68000 DMA, the H and V counters, status, and interrupts.
