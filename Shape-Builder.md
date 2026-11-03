# Shape Builder

The Shape Builder is a vector editor for laser artwork. It saves a working document as a
`.tls` shape project and exports finished artwork as `.ild` (ILDA) or `.clip`.

Open it from **TrueLazer ▸ Shape Builder**. The full design notes live in the repository at
`docs/SHAPE_BUILDER.md`; this page is the working summary.

## The one idea that makes it make sense

**A shape is a recipe, not a picture.** When you draw a square the editor stores
"rectangle, corner at (200,200), 200 wide, 100 tall, red, solid style, scale 1, no rotation" —
not four glowing dots. The recipe is tiny, editable and resolution-independent. Turning it into
laser points happens at the very end, in one fixed order, in one place.

That is why changing a shape is instant and lossless, and why the same document can be
re-rendered at a different point density or budget.

## Drawing and editing

- Draw lines, curves, circles, rectangles and polygons.
- Select points or segments and move, add, remove or adjust them.
- Use frames and onion skinning to build multi-frame animations.
- Apply shape effects (chase, strobe, audio) and preview them before export.
- Scale/rotation is applied around the shape's **pivot** (the crosshair handle). For a group,
  the group transform is applied on top of each child's.

## The pipeline: recipe → laser

Every shape goes through these steps **in this order**, in the preview and in the export:

| # | Step | What it does | Why |
| --- | --- | --- | --- |
| 1 | Hidden check | Skipped if the shape is hidden | Hiding is an authoring idea, not a laser instruction |
| 2 | Density | Resamples the outline so no two points are more than *N* px apart | A 4-corner square has nothing to draw a dashed or dotted style with |
| 3 | Group transform | A group's scale/rotation applied to each child's outline | A scaled group must burn scaled |
| 4 | Budget | Caps the points in this frame, thinning collinear runs | The DAC has a points-per-second clock; overrunning it stutters |
| 5 | Effect bake | Applies a shape effect if enabled | Keeps the effect non-destructive |
| 6 | Beam style | Solid / dashed / dotted / points | This is the actual look |
| 7 | Budget charge | Charges the beam back in **sampled points** | Charging the emitted program over-charges every dotted shape |

The point list is then mapped from editor pixels into ILDA's `-1..1` space and written.

**The single most important property:** steps 1–7 live in exactly one function,
`buildFrameProgram` in `src/utils/frameProgram.js`. The preview calls it and draws the answer;
the export calls it and writes the answer. There is no second implementation to fall out of
sync, which is why the editor can be trusted to be WYSIWYG.

## The four beam styles

| Style | Behaviour |
| --- | --- |
| **Solid** | Draw the whole outline. Internal id is `simple`, which is the button label in the Properties panel — so don't look for the word "Solid". |
| **Dashed** | Draw 16 px, lift, skip 10 px, repeat. Measured by *arc length*, so dashes stay 16 px on a coarse square or a dense curve. |
| **Dotted** | Draw the whole outline *and* dwell on a dot every 8 px. Dots are brighter because the beam sits still. |
| **Points** | Draw nothing but the dwell dots, lifting between them — a constellation. |

A **dwell** is what makes a dot visible: the beam holds the same coordinate for ~20 points.

## The point budget

`Max pts/frame` (default 1200) is the hard ceiling on points in one exported frame, because the
DAC can only fire so many points per second. The budget is **shared across every shape in a
frame** and split evenly; a shape that needs less leaves the rest for the others, and when the
frame is crowded every shape loses density together instead of the last shapes collapsing into
a row of dots.

When a shape cannot afford its pattern, the pattern **stretches** rather than truncating — a
shape that cannot afford a dot every 8 px gets one every 14 px instead of a clipped pattern. A
shape that cannot be afforded at all is left out and the export says so.

`Point density` (`0` by default) keeps solid shapes at their sparse, editable outline; dashed,
dotted and points styles auto-densify to 8 px because those styles need points to work with.
Set a number to resample everything at that spacing. Density is applied *before* the budget.

## Two different kinds of "save"

| | What it is | Extension | Where it goes |
| --- | --- | --- | --- |
| **Project** | Working document: frames, shapes, animation and sync settings | `.tls` | TrueLazer ▸ Save Shape Project, or `Ctrl+S` |
| **Export** | Laser output for use in a clip | `.ild`, `.clip` | The right-hand sidebar's save container |

A `.tls` project reopens in the Shape Builder. An `.ild` does not — it is data for the clip
deck. Saving the project does not replace exporting, and exporting does not save your work.

Not saved in a project (they describe how you are looking at the document, not the document):
tool, zoom, pan, panel collapse state, selections and undo history. Reopening therefore leaves
nothing to undo back into.

### Unsaved-changes guard

The Shape Builder unmounts when you leave its page, so leaving with unsaved work would discard
it silently — `navigateTo()` in `src/App.jsx` asks first. "Dirty" is measured against the
document as last saved, opened or reset, so undoing back to the start is correctly reported as
clean. A cancelled Save As dialog leaves the document dirty, so the guard still fires.

## Shortcuts

Suppressed while you are typing in a text field.

| Keys | Action |
| --- | --- |
| `Ctrl/Cmd+Z` | Undo |
| `Ctrl/Cmd+Y` | Redo |
| `Ctrl/Cmd+C` / `Ctrl/Cmd+V` | Copy / paste shape |
| `Space` | Toggle play |
| `←` / `→` | Previous / next frame (nothing selected) |
| Arrows | Nudge selection 1 px; with `Shift`, 10 px |
| `Delete` / `Backspace` | Delete selected shapes |

`Ctrl+N` / `Ctrl+O` / `Ctrl+S` / `Ctrl+Shift+S` are application-menu accelerators owned by
`main.js`; they fire on every page and are routed to the active editor.

## Checking that the editor is telling the truth

1. Draw a shape, set a style, look at the preview.
2. Export the `.ild`.
3. Reload the `.ild` — it re-imports as frames, drawn by the same code path as the preview.

If preview and reloaded file disagree, that is a bug in the shared program.

## Code map

| Concern | File |
| --- | --- |
| Recipe → laser pipeline (preview and export) | `src/utils/frameProgram.js` |
| Outline → beam behaviour (dashes, dots, dwell, budget fitting) | `src/utils/beamProgram.js` |
| Point budget and collinear thinning | `src/utils/exportOptimizer.js` |
| Editor, sampling, transforms, handles, timeline | `src/components/ShapeBuilder.jsx` |
| Shape effects | `src/utils/shapeEffects.js` |
| ILDA writing | `src/utils/ilda-writer.js` |
| Project IPC handlers | `main.js` (`save-shape-project`, `open-shape-project`) |

When changing how a shape *looks*, change `frameProgram.js` or `beamProgram.js` — never the
preview code, which deliberately has no independent styling logic left to disagree with.
