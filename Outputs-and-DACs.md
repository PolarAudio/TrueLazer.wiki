# Outputs and DACs

Everything that leaves TrueLazer goes through a **DAC** (digital-to-analogue converter). The DAC
panel discovers supported hardware on the network; each output can be given a channel, grouped
with other outputs, and configured individually.

Supported protocols and their status are listed on [DAC Support](DAC-Support).

## Assigning outputs

- Drag a DAC channel onto a clip or a layer to route it there (the same drag-and-drop used for
  files and effects).
- Channel order is editable, and **Delay** and **Chase** use that order to decide which DAC
  fires first.
- **DAC groups** treat several projectors as one logical output.
- **DAC relocate / remap** — when a DAC's IP changes on the network, the Relocate tool matches
  saved outputs by type/name/channel rather than IP, supports bulk remapping, flags unresolved
  outputs, and applies changes only when you press **Apply** before saving.

## Output Settings

Per output you can set the **dimmer**, the **output area**, and the **transformation mode**
(including per-output X/Y invert for zones).

**Safety zones** are rectangular areas where the beam is forced off — use them to keep the
beam out of the audience, off the truss, or away from anything reflective.

**Test Output** draws a known pattern so you can check geometry and orientation without
loading a clip.

**IDN Locate (experimental):** the *Locate* button sends an IDN-Hello control identify request
(TLLC unit-parameter + ping compatibility) without laser output. It has no visible effect on
existing IDN hardware until firmware implements the locate/LED response.

### Reusing a rig configuration (`.tlo`)

Output Settings can be exported and imported as a standalone `.tlo` document. They otherwise
ride inside the show project, so a new project clears them — a `.tlo` lets one rig
configuration be reused across shows and machines.

Import **merges**: only outputs whose `ip:channel` address matches a currently detected DAC are
updated, and entries with no detected output are reported rather than silently applied.

## Output Processing

Output Processing holds the scanner-timing controls that change physical beam behaviour, and
they should be tuned per projector:

- blanking start/end dwell
- path dwell
- corner dwell
- padding and trimming

If a beam draws unwanted lines between shapes, blanking dwell is usually the first thing to
increase — a DAC cannot draw a line between two points, so the galvo flies from one sample to
the next. See [Troubleshooting](Troubleshooting).

## The point budget

A frame must fit the DAC's point clock. `main/dac-budget.cjs` and the point-budget logic shared
with the Shape Builder (`src/utils/exportOptimizer.js`) keep frames inside that limit, and the
previews show the resulting point count / scan rate. A frame that overruns the hardware's
points-per-second visibly stutters or drops.

## Per-output projector setup

The per-channel projector setup (channel name, output transformation, timing target, safety
zones, test output) is **partially implemented** — see [Roadmap](Roadmap).

## Related

- [DAC Support](DAC-Support) — IDN, Showbridge and EtherDream, with ports and status
- [Laser Zone Tool](Laser-Zone-Tool) — adjust zones from a phone on the same LAN (QR + PIN)
- [External Control](External-Control) — driving outputs from MIDI, Art-Net or OSC
- [Troubleshooting](Troubleshooting) — no output, unwanted lines, stale previews
