# River Studio

<p align="center">
  <img src="misc/logo/river.png" width="128" alt="River logo">
</p>

<p align="center"><b>A game editor built on Godot, powered by River's Rust engine.</b></p>

River Studio is a fork of [Godot Engine](https://godotengine.org) 4.7.2. You get Godot's editor, scene tree, inspector, animation and asset tools. River adds a Rust runtime for simulation, rewind and deterministic replay, and a Metal 3D renderer that draws straight into the editor.

![River Studio editing the Harbor scene with River's 3D renderer](misc/logo/river_studio.png)

## Why River

- **Lower memory use.** River used less peak memory than Godot in all 18 rendering workloads we tested, usually about a fifth as much.
- **Fast 2D drawing.** Redrawing 20,000 shapes every frame ran at 94 FPS in River and 12 FPS in Godot.
- **Fast physics queries.** 10,000 2D raycasts took 1.8 ms in River and 59 ms in Godot, and both returned the same hits.
- **Rewind and replay.** River can rewind a running game and replay it, and the replayed frames match the originals byte for byte.
- **Native Metal 3D.** On macOS, River's renderer shares its GPU textures with the editor, so frames aren't copied back to the CPU. It supports PBR materials, 4× MSAA, frustum culling and mesh LOD.

## Benchmarks

All results come from an Apple M3. Tables show **River / Godot 4.7.2**. FPS counts application loop iterations per second, so it doesn't show how many frames reached the display.

### Games

Each row is the median of ten uncapped runs on Metal, alternating which engine launched first.

| Scene | Loop FPS ↑ | CPU seconds ↓ | Peak memory (MiB) ↓ |
|---|---:|---:|---:|
| Lanterns, 128 sprites | 457.7 / 434.8 | 2.85 / 2.97 | 82.8 / 208.7 |
| Lanterns, 2,048 sprites | 136.3 / 139.4 | 3.92 / 5.51 | 80.2 / 194.6 |
| Slalom | 118.2 / 108.2 | 3.56 / 4.08 | 80.1 / 193.6 |
| Gorge, quality 1 | 72.4 / 79.8 | 3.91 / 3.72 | 82.1 / 210.4 |

### Rendering workloads from [Godot Benchmarks](https://github.com/godotengine/godot-benchmarks)

Both engines ran at 1920 × 1080 on Metal with VSync off, and Godot used its Mobile renderer. River ran its own Rust versions of these scenes.

| Workload | Loop FPS ↑ | p99 frame (ms) ↓ | Peak memory (MiB) ↓ |
|---|---:|---:|---:|
| 20,000 shapes, redrawn | 94.0 / 11.8 | 35.2 / 95.0 | 94.0 / 524.9 |
| 10,000 shapes, redrawn | 103.4 / 25.5 | 34.4 / 46.0 | 92.9 / 439.1 |
| 5,000 shapes, cached | 104.9 / 77.2 | 32.8 / 41.4 | 90.6 / 500.3 |
| 500 sprites | 77.5 / 72.6 | 35.7 / 30.0 | 90.1 / 440.3 |
| 1,000 polygons | 83.6 / 100.7 | 34.4 / 30.8 | 90.0 / 425.5 |
| 5,000 sprites | 64.3 / 65.2 | 28.1 / 21.4 | 91.6 / 467.2 |

Godot was faster with 100 and 1,000 polygons and with 5,000 sprites. It also had shorter slow frames in several workloads where River had higher average FPS.

### Physics

| Workload | Median time ↓ |
|---|---:|
| 10,000 stationary 2D raycasts | 1.79 / 59.32 ms per batch |

### 3D in River Studio

These are editor frame intervals for River's renderer in a 2556 × 1948 viewport, before and after the shared-texture change. They don't measure when frames reached the display.

| Scene | Triangles | Before | After |
|---|---:|---:|---:|
| Harbor | 3,144 | 21.4 ms | 16.7 ms |
| Mannequin | 13,932 | 21.7 ms | 16.7 ms |
| Sponza | 262,267 | 23.0 ms | 16.7 ms |

## Status

River Studio is early and currently runs on macOS with Apple silicon. This branch contains River's branding. The River runtime and renderer are developed separately and aren't public yet. Windows and Linux builds haven't been tested.

## Building

Build it the same way as Godot. See [compiling Godot](https://docs.godotengine.org/en/latest/engine_details/development/compiling).

## Credits and license

River Studio is built on Godot Engine, which is © 2014-present Godot Engine contributors and © 2007-2014 Juan Linietsky and Ariel Manzur. Godot is released under the [MIT license](LICENSE.txt). River Studio is an independent project and isn't affiliated with or endorsed by the Godot Foundation. Godot's documentation at [docs.godotengine.org](https://docs.godotengine.org) applies to the editor.
