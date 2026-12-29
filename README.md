# atlas-052-chowphaser

**Phase ladder** · Sweep a six-stage phaser with a drawn waveform.

![Atlas 052 Phase ladder CLAP editor with Rate, Sweep, Feedback and Blend controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jatinchowdhury18/ChowPhaser](https://github.com/jatinchowdhury18/ChowPhaser) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Schulte Compact Phasing 'A' inspired analog phaser

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-052-chowphaser/releases) page:

- **Linux (`x86_64`)**: `atlas-052-chowphaser-linux-x86_64.clap.tar.gz` — extract `atlas-052-chowphaser.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-052-chowphaser-macos-arm64.clap.tar.gz` — extract `atlas-052-chowphaser.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=52 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_052_chowphaser.so` to `atlas-052-chowphaser.clap`.
On macOS, package `target/release/libatlas_052_chowphaser.dylib` into `atlas-052-chowphaser.clap/Contents/MacOS/atlas-052-chowphaser`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
