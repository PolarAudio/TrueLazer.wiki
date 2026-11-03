# Effects

Effects are applied **per clip** or **per layer**. Drag an effect from the Effects tab of the
bottom panel onto a clip cell or a layer, then select it to edit its parameters. Definitions
live in `src/utils/effectDefinitions.js`; processing lives in `src/utils/effects.js`.

## Categories

| Category | Examples |
| --- | --- |
| **Colour** | Solid colour, rainbow, palette presets and colour cycling |
| **Transform** | Translate, scale, rotate, move (bounce), invert, mirror, grow |
| **Spatial / point** | Wave, warp, noise, threshold |
| **Temporal / channel** | Delay, chase with a configurable channel order for assigned DACs |
| **Output** | Blanking, strobe |

### Notes on specific effects

- **Warp** is a "black hole": signed positional gravity that pulls points toward, or pushes them
  away from, its centre within a radius, with a distance falloff. It is not time-based by
  itself.
- **Invert** has every option off by default, so adding it does nothing until you choose what
  to invert. Asking for an inverted colour does not also mirror the geometry. In the Timeline
  it is selected by dropping it on an automation track and ticking its checkboxes.
- **Chase** uses the same channel order used for Delay, so the two effects agree on which DAC is
  first.

## Blanking

Blanking divides a shape into segments and turns the beam off between them, producing dashed,
dotted or broken outlines without changing the underlying geometry.

| Parameter | Meaning |
| --- | --- |
| **Blanking Interval** | Number of blanking segments spread across the shape. `0` disables the effect. |
| **Spacing** | Width of each blanked gap in points. `0` produces the smallest cut. |
| **Position** | Where the blank sits inside each segment: `0` at the segment start, `0.5` in the middle, `1` at the segment end (the default). |

Because the gap is kept inside its own segment, the first and last segments look like the ones
in between. Use **Position** to make dashes travel along the shape or to align gaps with
corners and joins.

## Animating parameters

Every parameter can be animated with **speed-sync**:

- **Source** — FPS, Timeline, BPM or FFT.
- **Style** — Loop, Bounce or Once.
- **Direction** — Forward, Backward or Pause.

**Linked X/Y axes:** effects with paired axis parameters (Warp Position, Grow Center, Move
Speed, Translate, Scale) keep both axes in lockstep by default. A chain icon on the second axis
unlinks them.

**Layer effect speed control:** layer effects can be timed from the global BPM, the global FPS
target or a fixed timeline duration, so clip effects and layer effects play in sync.

## Presets

Effect parameter sets can be saved and loaded as presets, so a look can be reused across clips,
layers and projects.

## Output-timing effects are separate

Blanking and strobe change what is drawn. Scanner timing — blanking start/end dwell, path dwell,
corner dwell, padding, trimming — lives in **Output Processing** and changes how the physical
galvos behave. See [Outputs and DACs](Outputs-and-DACs).

## Related

- [Show Control](Show-Control) — where clip and layer effects are applied
- [Timeline Editor](Timeline-Editor) — automation lanes for effect parameters
- [Shape Builder](Shape-Builder) — shape effects, which use the shared frame program
