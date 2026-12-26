# Timeline Editor

The Timeline Editor arranges clips on a shared time axis and saves as a `.json` timeline
project. Open it from **TrueLazer ▸ Timeline Editor**; *Back to Show Control* returns.

## Layout

| Area | Purpose |
| --- | --- |
| **Channels / tracks** | Each row is an output channel, usually a DAC or a zone. Clips on a track go to that output. |
| **Ruler** | Drag or click to move the playhead |
| **Transport** | Play, pause, stop, seek, and set the FPS/BPM grid |
| **Inspector** | Right-hand panel for the selected clip: colour, name, timing, looping, source file, generator parameters (with a **Point Colour** picker linked to the R/G/B sliders), output settings and clip-level effect toggles |
| **Automation lanes** | Expand a channel to add lanes holding **effect clips** and **generator-parameter clips**. Keyframes can be dragged, their tension adjusted, and animatable range params shaped with an **Envelope Curve** |
| **File drawer** | The same File Browser as Show Control, so files can be dragged straight onto the timeline |
| **Preview** | Renders the exact compiled frame for the selected track at the playhead; hover-loop preview works while the transport is stopped or paused |

## Shortcuts

| Shortcut | Action |
| --- | --- |
| `Space` | Play / pause (replays from the last parked position) |
| `←` / `→` | Move the playhead by one frame |
| `Shift` + arrows | Jump to the previous / next beat line |
| `Ctrl/Cmd` + arrows | Jump to the previous / next clip boundary |
| `Ctrl/Cmd + A` | Select every clip |
| `Shift` + click / drag | Add to the selection |
| `Ctrl/Cmd + C` / `X` / `V` | Copy / cut / paste selected cues and automation clips |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Alt` + wheel | Vertical zoom (row heights) |
| `Ctrl/Cmd` + wheel | Horizontal zoom (time) |
| `Shift` + wheel on a cue | Nudge the cue by one frame |
| Wheel | Scroll the timeline horizontally |

New, Open, Save and Save As are application-wide commands and always target the active editor.

## How it behaves

- **The document survives page switches.** Unlike the Shape Builder, the timeline store sits
  above the page switch and persists to local storage, so leaving the page does not lose work
  and the unsaved-changes guard is not needed.
- **The playhead is driven by a renderer wall clock (rAF), not by the audio element.** The
  audio is re-seeked to follow the playhead, which guarantees the playhead always advances
  even if audio stalls. This is a deliberate departure from the original design spec — the
  reasoning is in the comment at the top of `src/hooks/useTimelinePlayback.js`.
- **Layer blending** is priority/combine/overlay (`src/utils/layerMerge.js`); there is no
  crossfade and no WebGL blend path.
- **Zones** support multi-output routing with per-output X/Y invert and **TrueGrid**
  Groups/Blocks/Wings distribution for channel-mode effects.
- **Timecode** — an Art-Net timecode listener on UDP 6454 is available, alongside DJ-Link
  clock sources.

## Automation clips and envelope curves

- **Effect clips** on a lane carry their own effect id, curve-driven range param and static
  settings. The Inspector's *Automation Clip* panel offers a preset dropdown, a recolor icon,
  and a curve-driver selector filtered by the effect's current mode. Edited points trigger a
  preview refresh.
- **Envelope Curve** shapes animatable range parameters with per-keyframe easing, beat snapping
  and presets (*Default Linear*, *4 to the Floor*, *FASD*, *Digital / Saw / PWM*, *EasyEase*,
  *Jaws*, *LFO*, *Noise*, *Saw*). It is applied after speed-sync and clamped to the parameter
  range; when quantize is enabled, the envelope overrides quantization.
- **Per-clip effect toggles** override static (non-range) controls for a content clip, e.g. a
  Color effect's mode or palette. A short effect clip only applies while its own time window is
  active; curve-driven params (such as hue) always win over a legacy static colour override.

## Colour in the Timeline

- **Generator point colour**: the Inspector's **Point Colour** picker and the Red / Green / Blue
  sliders are linked as one colour — the picker sets all three channels at once, and moving any
  slider updates the picker. Generator-parameter automation can drive `r/g/b` over time.
- **Clip header colour**: the palette icon on a clip block and the Inspector's *Clip colour*
  field are **display-only** for timeline visibility. Uncoloured clips default to amber for
  generators and blue for ILDA files; clearing a custom colour returns to that type default.
- **Color effect**: solid mode is edited with Hue / Saturation / Brightness sliders (no separate
  hex picker between Mode and TrueGrid); Rainbow and Palette modes provide presets and palette
  colour pickers. The effect overrides the generator's point colour only while its effect clip
  is active.

## Design spec vs shipped code

The original architecture proposal is kept in the repository as `Timeline_Window.md`. Read it
as *what was proposed*, not as documentation of the current behaviour. Naming changed in the
normalised store:

| Spec | Shipped (`src/contexts/TimelineContext.jsx`) |
| --- | --- |
| `tracks` | `channels` |
| `blocks` | `cues` |
| `effects` | `lanes` |
| `trackOrder` | `channelOrder` |

There is no `useTimelineStore` — the store is `useReducer` + Context. `nativeFps` and
`block.assetDuration` were never implemented, and the proposed per-track Delay/Offset chase
property was not built.

## Code map

| Concern | File |
| --- | --- |
| Store and actions | `src/contexts/TimelineContext.jsx` |
| Playback clock | `src/hooks/useTimelinePlayback.js` |
| Frame compilation | `src/utils/timelineCompile.js` |
| Automation | `src/utils/timelineAutomation.js` |
| Transport / zoom / time | `src/utils/timelineTransport.js`, `timelineZoom.js`, `timelineTime.js` |
| Layer blending | `src/utils/layerMerge.js` |
| Which editor owns Open/Save/New | `src/utils/projectRouting.js` |
