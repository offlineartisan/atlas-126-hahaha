# atlas-126-hahaha

**Treadle roll** · Latch, bend and roll a captured beat.

![Atlas 126 Treadle roll CLAP editor with Pedal, Brake, Speed and Width controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [starzonmyarmz/hahaha](https://github.com/starzonmyarmz/hahaha) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Pedal-style tempo-synced stutter/beat-repeat & tape-stop — hold the treadle to roll on grid

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-126-hahaha/releases) page:

- **Linux (`x86_64`)**: `atlas-126-hahaha-linux-x86_64.clap.tar.gz` — extract `atlas-126-hahaha.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-126-hahaha-macos-arm64.clap.tar.gz` — extract `atlas-126-hahaha.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=126 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_126_hahaha.so` to `atlas-126-hahaha.clap`.
On macOS, package `target/release/libatlas_126_hahaha.dylib` into `atlas-126-hahaha.clap/Contents/MacOS/atlas-126-hahaha`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
