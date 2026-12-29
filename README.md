# atlas-114-polez-vst

**Band inspector** · Inspect a frequency range and audition a band.

![Atlas 114 Band inspector Rational Hi-Fi CLAP editor with Low, High, Contrast and Monitor controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [audiohacking/polez-vst](https://github.com/audiohacking/polez-vst) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Rational Hi-Fi UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Live DAW audio-watermark & metadata detector/sanitizer wrapping `polez`

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-114-polez-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-114-polez-vst-linux-x86_64.clap.tar.gz` — extract `atlas-114-polez-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-114-polez-vst-macos-arm64.clap.tar.gz` — extract `atlas-114-polez-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Rational Hi-Fi** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
