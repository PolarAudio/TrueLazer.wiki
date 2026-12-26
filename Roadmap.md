# Roadmap

TrueLazer is in active development. The foundation is in place and the core is usable;
performance, DAC communication and the effects system get continuous attention.

**Legend:** `☐` not yet done · `☒` partially done · `☑` finished

## Foundation

- ☑ Project scaffolding and basic file structure
- ☑ Initial UI components for the clip deck, layers and controls
- ☒ ILDA file parsing and rendering
- ☒ Showbridge DAC communication — reverse-engineered and implemented; frames slice one
  contiguous stream at `0x1200` boundaries so chunk-boundary 4/4 point halves are copied into
  the frame buffer (`PTS_MAX = 1150`, `FILL_TARGET = 575`). The 3-chunk mode causes a 6 KB
  overrun read on the last chunk; 5-chunk frames avoid it but have gone silent on some units.
- ☒ EtherDream DAC communication — built on the `@laser-dac/*` packages, needs further
  adjustment
- ☑ IDN communication protocol rewritten in JavaScript; works well with the LaserVR test
  application

## UI

- ☑ Full clip deck with layers, columns and controls (clear clips, blackout, solo, blend mode,
  intensity sliders)
- ☑ Composition label, master intensity slider, laser on/off button
- ☑ Selected Clip Preview and World Preview
- ☑ File browser for ILDA files with drag and drop
- ☑ Dynamic layer and column management (edit / clear / rename)
- ☑ Native application menu (TrueLazer, Settings, Layer, Column, Clip, Output, Shortcuts, View)
  with New/Open/Save/Save As, adapting to the active page

## Generative content

- ☑ Simple set of shape generators (dots, lines, circles, text) as base layers
- ☒ Generator panel (NDI source, clock/countdown/timer)

## Effects

- ☑ Core transform, spatial, temporal/channel and colour effects
- ☑ Drag and drop of effects onto clips and layers
- ☑ Layer effects with effect speed control and per-parameter speed-sync animation
- ☑ Linked X/Y axis controls
- ☑ Effect presets (save/load parameter sets)
- ☑ **Envelope Curve** for animatable range parameters (per-keyframe curves/easing, beat-snap
  editor, presets, applied after speed-sync and clamped to the param range)
- ☑ **TrueGrid** (formerly MAtrix) output distribution for channel-mode effects:
  Groups/Blocks/Wings ordering, mirrored wing pairing, saved layouts, per-slice phase shaping

## Control integration

- ☑ MIDI and hotkey mapping (pre-made and custom), including **multi-MIDI device targeting**
- ☑ DMX/Art-Net mapping, including an Art-Net timecode listener on UDP 6454
- ☒ OSC control — listener and settings exist, no mapping editor UI yet

## DAC communication

- ☑ ILDA standard IDN protocol
- ☑ Drag-and-drop assignment of DAC channels to clips and layers
- ☑ Showbridge DAC implementation
- ☑ DAC relocate / remap workflow (match by type/name/channel, bulk remap, explicit Apply)
- ☑ IDN Locate (experimental identify request; no visible effect until firmware supports it)
- ☒ EtherDream DAC implementation finalised

## Remaining roadmap

- ☐ Global intensity slider (dark-to-light colour fade)
- ☑ Speed select (BPM, manual, MIDI clock)
- ☑ Timeline Editor
- ☑ Show Editor
- ☒ Per-output projector setup (channel name, output transformation, timing target, safety
  zones, test output) per channel/DAC
- ☑ Audio settings (input and output)
- ☒ General settings — currently ILDA parsing mode plus master speed / target FPS; the thumbnail
  render mode lives under View ▸ Render Mode
- ☐ Reset functions (DAC assignment, slider value, speed value, clip deck, effects…)
- ☑ Bug report feature

## How to help

The items marked `☒` are where a contribution moves the needle most. See
[Contributing](Contributing) and [DAC Support](DAC-Support) — new protocols and EtherDream
polish are the highest-value areas, and protocol captures for Showbridge/Showtower are welcome
too.
