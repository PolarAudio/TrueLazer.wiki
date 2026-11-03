# Timeline Editor

The Timeline Editor arranges clips on a shared time axis and saves as a `.json` timeline
project. Open it from **TrueLazer ▸ Timeline Editor**; *Back to Show Control* returns.

## Layout

| Area | Purpose |
| --- | --- |
| **Channels / tracks** | Each row is an output channel, usually a DAC or a zone. Clips on a track go to that output. |
| **Ruler** | Drag or click to move the playhead |
| **Transport** | Play, pause, stop, seek, and set the FPS/BPM grid |
| **Inspector** | Right-hand panel for the selected clip: colour, name, timing, looping, source file, generator parameters, output settings and clip-level effects |
| **Automation lanes** | Expand a channel to add lanes that animate an effect or generator parameter over time. Keyframes can be dragged and their tension adjusted. |
| **File drawer** | The same File Browser as Show Control, so files can be dragged straight onto the timeline |
| **Preview** | Renders the exact compiled frame for the selected track at the playhead |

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
- **Zones** support multi-output routing with per-output X/Y invert.
- **Timecode** — an Art-Net timecode listener on UDP 6454 is available, alongside DJ-Link
  clock sources.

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
