# atlas-114-polez-vst

**Band inspector** · Inspect a frequency range and audition a band.

![Atlas 114 Band inspector CLAP editor with Low, High, Contrast and Monitor controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [audiohacking/polez-vst](https://github.com/audiohacking/polez-vst) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Live DAW audio-watermark & metadata detector/sanitizer wrapping `polez`

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-114-polez-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-114-polez-vst-linux-x86_64.clap.tar.gz` — extract `atlas-114-polez-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-114-polez-vst-macos-arm64.clap.tar.gz` — extract `atlas-114-polez-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=114 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_114_polez_vst.so` to `atlas-114-polez-vst.clap`.
On macOS, package `target/release/libatlas_114_polez_vst.dylib` into `atlas-114-polez-vst.clap/Contents/MacOS/atlas-114-polez-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
