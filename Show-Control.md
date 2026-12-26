# Show Control

Show Control is the live performance page: an 8×5 grid of clips with layers, columns, pages,
effects and DAC assignment. It is the page TrueLazer opens on.

## Layers, columns and pages

- **Layer** — one horizontal row of clips. Each layer has its own effects, intensity, blend
  mode, blackout/solo and DAC assignment.
- **Column** — one vertical stack of clips. The column header can trigger every clip in that
  column at once.
- **Page** — a complete grid. Use pages to keep different songs, looks or performers separate
  without rebuilding the deck.

Layer and column management (edit / clear / rename) lives in the **Layer** and **Column** menus
and in the headers themselves.

## Clips

A clip cell can hold an ILDA file, a generator, or a generated shape, and can carry its own
effects and playback settings.

| Action | Result |
| --- | --- |
| Click the thumbnail | Trigger the clip according to its trigger style |
| Hover the thumbnail | Preview it, when *Thumbnail Hover Render* is the active render mode |
| Right-click | Trigger style, thumbnail, cut/copy/paste, rename, clear |
| Drag a file from the File Browser | Load it into the clip |
| Drag a generator or effect from the bottom panel | Load the generator / apply the effect |
| Drag a song from the DJ-Link display | Bind the clip to that track |

### Trigger styles

| Style | Behaviour |
| --- | --- |
| Normal | Starts on click and stays active until another clip takes the layer |
| Toggle | Click to start, click again to stop |
| Flash | Active only while the mouse button is held |
| Temp | Held like Flash, but keeps running briefly after release |

The **Clip** settings panel controls volume, playback speed, sync source, looping, start/end
frames and trigger behaviour. Layer settings are separate and apply to the whole row.

### Clip transport and play style

- **Transport** — FPS, Timeline or BPM sync.
- **Play style** — Loop, Once, or Bounce (experimental).
- **Audio track** — attach audio to a clip; the audio player follows the show clock and
  supports FFT analysis.

## Bottom panel

Three tabs:

- **Files** — the File Browser (see [File Browser](File-Browser)).
- **Generators** — built-in animated generators, clock/countdown/timer sources and NDI
  sources.
- **Effects** — effect definitions to drag onto clips or layers (see [Effects](Effects)).

## Previews and render modes

**Selected Preview** renders the clip under the cursor or the selected clip. **World Preview**
renders the combined output of every active layer, and shows the scan-rate/point count so you
can see when a frame is running out of budget.

The View menu offers three thumbnail render modes:

| Mode | Cost | Behaviour |
| --- | --- | --- |
| Still Frame | Cheapest | Cached still image per clip |
| Live Render | Highest | Every thumbnail animates at the project frame rate |
| Hover Render | Middle | Thumbnails stay still until you hover them |

The same menu holds the beam display options (points, lines or both) and beam alpha. These
affect the on-screen preview only, never the laser output.

## Composition controls

- **Master intensity** slider, **Laser On/Off** button and composition label.
- Per-layer **intensity** slider, **blend mode**, **blackout**, **solo** and assigned DACs.
- **Layer effects** with their own speed control, so clip effects and layer effects can be
  timed from the global BPM, the global FPS target or a fixed timeline duration.
- **Master Effects** (Master Settings tab) run after clip and layer effects on every active clip
  and DAC channel; their on/off toggles and parameters can be dragged to quick-assign controls.

## Predefined layouts

View ▸ Predefined Layouts arranges the deck for common performance setups. This entry only
exists on the Show Control page — the Layer, Column and Clip menus are omitted elsewhere.

## Related pages

- [Effects](Effects) — what the effects do and how to animate them
- [Outputs and DACs](Outputs-and-DACs) — routing clips and layers to projectors
- [Audio, BPM and DJ-Link](Audio-BPM-and-DJ-Link) — sync sources
