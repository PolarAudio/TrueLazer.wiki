# TrueLazer Wiki

**Free to use, source-available show laser control software** for Windows, built with
JavaScript (Electron + React) and inspired by the deck-based workflow of Resolume — but for ILDA.

| | |
| --- | --- |
| Source | <https://github.com/PolarAudio/TrueLazer> |
| Downloads | <https://github.com/PolarAudio/TrueLazer/releases> |
| Web demo | <https://polaraudio.github.io/TrueLazerDemo/> |
| Issues | <https://github.com/PolarAudio/TrueLazer/issues> |
| License | Source available, free of charge — see [Contributing](Contributing) and `LICENSE` |

## Start here

| I want to… | Read |
| --- | --- |
| Install it and trigger a first clip | [Getting Started](Getting-Started) |
| Learn the live performance page | [Show Control](Show-Control) |
| Build a timecoded show | [Timeline Editor](Timeline-Editor) |
| Draw my own laser artwork | [Shape Builder](Shape-Builder) |
| Understand the effects system | [Effects](Effects) |
| Get a beam out of my projector | [Outputs and DACs](Outputs-and-DACs) |
| Adjust zones from my phone | [Laser Zone Tool](Laser-Zone-Tool) |
| Use MIDI, Art-Net, OSC or hotkeys | [External Control](External-Control) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |
| Build from source or contribute | [Building from Source](Building-from-Source) · [Contributing](Contributing) |
| See what is still missing | [Roadmap](Roadmap) |

## The three editors

TrueLazer runs in a single Electron window that hosts three editors. The application menu
switches between them, and each editor owns its own document type — so a show project can
never be mistaken for a timeline or shape project.

| Editor | Document | What it is for |
| --- | --- | --- |
| **Show Control** | Show project (`.tlp`) | Live triggering: the 8×5 clip deck, layers, effects, DAC assignment |
| **Timeline Editor** | Timeline project (`.json`) | Timecoded shows: cues on channels, automation lanes, DJ-Link |
| **Shape Builder** | Shape project (`.tls`) | Drawing vector artwork and exporting it as `.ild` / `.clip` |

Output Settings can also be exported on their own as a `.tlo` file, so one projector
configuration can be reused across shows and machines.

## What it does

- **Clip deck & composition** — 8×5 deck, dynamic layers and columns, pages, layer
  blackout/solo/blend/intensity, master intensity, laser on/off, clip and world previews.
- **Generative content** — shape generators (dots, lines, circles, text…), clock/countdown/
  timer sources, and NDI sources dragged from the Generator panel onto the grid.
- **Effects** — transform, wave, warp, noise, grow, threshold, delay, chase, colour modes,
  blanking and strobe, applied per clip, per layer or as Master Effects. Every range parameter
  can be speed-synced to FPS, BPM, timeline or FFT and shaped with an **Envelope Curve**;
  channel-mode effects use **TrueGrid** output distribution (Groups/Blocks/Wings and phase
  shaping).
- **DAC communication** — IDN (ILDA Digital Network) written from scratch in JavaScript,
  Showbridge, and EtherDream. Channels are assigned to clips and layers by drag and drop, with
  a DAC relocate/remap workflow and an experimental IDN Locate request.
- **Control integration** — multi-device MIDI, hotkeys, Art-Net/DMX, OSC listener, Art-Net
  timecode and Pioneer PRO DJ LINK / Denon StageLinq.
- **Editors** — Timeline Editor with effect/generator automation clips and envelope curves,
  Shape Builder with beam-accurate ILDA export.

## Development status

TrueLazer is in active development. Core functionality is implemented and usable; DAC
communication, performance and the effects system are being improved continuously.

Progress legend: `☐` not yet done · `☒` partially done · `☑` finished. The live list lives in
[Roadmap](Roadmap).

## Hardware notes

- **Windows is the primary target; macOS and Linux builds are produced by CI.** The NDI native
  addon is the main cross-platform caveat. See [Platform Compatibility](Platform-Compatibility)
  and [Building from Source](Building-from-Source).
- NDI support has a significant performance cost in these early builds; a fast workstation is
  recommended.
- To drive third-party hardware that only speaks IDN, the community tool
  [libera-link](https://github.com/sebleedelisle/libera-link) can stream from TrueLazer to
  other brands before native support for them exists.

## Contributing

Contributions are welcome — bugs, features, docs and protocol findings alike. Start with
[Contributing](Contributing) (this project is source-available, **not** open-source, and the
distribution rules matter), then [Building from Source](Building-from-Source).
