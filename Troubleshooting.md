# Troubleshooting

## Nothing reaches the laser

Check, in this order:

1. The clip is assigned to a DAC (drag the DAC channel onto the clip or layer).
2. The output is started, and the laser is on.
3. Master intensity and the layer intensity are above zero.
4. The DAC was discovered at all — see [DAC Support](DAC-Support) for the protocol-specific
   ports and discovery behaviour.

## A DAC is not found

- The computer and the DAC must be on the same network.
- TrueLazer discovers per network interface, so make sure the correct interface is selected when
  you have more than one (Wi-Fi plus Ethernet, VPN adapters, virtual switches).
- Check that a firewall is not blocking the UDP/TCP ports used by your DAC protocol.
- For **Showbridge**, discovery broadcasts from local port **8099** to `255.255.255.255:8089`;
  a multi-channel unit answers once per channel. The app logs the channel-to-firmware-constant
  map on discovery (`[Showbridge] <ip>: N channel(s) - ch 1 = 0x00, ch 2 = 0x01`). Only the
  first two channels (`0x00`, `0x01`) carry frame data.

## The beam draws unwanted lines

- Increase **blanking dwell** in Output Processing. A DAC cannot draw a line between two points;
  the galvo flies from one sample to the next, so short blanking leaves visible travel lines.
- Check **safety zones** and the **output area** — a zone boundary can look like a stray line.
- Increase **corner dwell** if corners overshoot or round off.

## A file has no preview

The ILDA file may be invalid or use an unsupported format. The File Browser skips files it
cannot parse. If the same file loads elsewhere, it is worth reporting with the file attached.

## A thumbnail looks stale

Use **Settings ▸ Clear Thumbnail Cache**. Thumbnails are cached on disk and reused until the file
changes, so a cache clear is the reliable reset.

## The show runs slow or frames stutter

- A frame must fit the DAC's point clock. Reduce the number of points per frame — fewer shapes,
  lower point density, or a lower `Max pts/frame` — and check the scan-rate readout in the
  previews.
- **NDI sources have a significant performance impact** in these early builds. Turn NDI off
  first when profiling.
- Very high **Live Render** thumbnail counts also cost frame time; switch to *Hover Render* or
  *Still Frame*.

## Showbridge diagnostics

`main/showbridge-communication.cjs` logs the values it actually puts on the wire, which are
useful when a Showbridge channel is dark or a frame is clipped:

- `[Showbridge] <ip> channel N -> firmware channel constant 0x00 (CH1)` — discovery order and
  which of the two frame buffers the channel uses. If a second channel stays dark, check this
  mapping first.
- `[Showbridge] <ip> channel N: M points/frame, point count word 0x…, header byte 3 = 0x…` —
  the sender's point count and channel constant. The point count word is a display-only
  convention: the firmware skips those 4 control bytes and reads points from `frame_buffer + 4`.
- `[Showbridge] clipping frame from X to 1150 points (2-chunk hardware limit)` — the frame
  exceeded the usable data capacity of the 3-chunk format (two data chunks + one completion
  chunk). Reduce point density or split the content.
- `[Showbridge] send error on <ip>: …` — the UDP socket failed to send a chunk.

The application log is in `%APPDATA%/TrueLazer/logs/main.log` (open with **Help ▸ Open Logs
Folder**). See [Showbridge Protocol](Showbridge-Protocol) for the wire format and
[DAC Support](DAC-Support) for protocol status.

## The Shape Builder export looks sparser than the preview

That is a bug, not a setting. The preview and the export share one program
(`buildFrameProgram`), so any disagreement is worth reporting — see
[Shape Builder](Shape-Builder) for the pipeline it should follow.

## Something crashed

### Report it from inside the app

**Help ▸ Report a Bug…** (or **Help ▸ Request a Feature…**) collects:

- the description and the area of the app involved,
- optionally an environment block: app version, OS, CPU, GPU, the page you were on, and the DACs
  that were found,
- a tail of the application log.

It then opens a **pre-filled GitHub issue** in your browser. Nothing is submitted automatically —
you always get to read and edit the report before filing it.

**Copy report** puts the whole report, log included, on the clipboard — useful when the log is too
long to travel in an issue link. **Open logs folder** reveals `%APPDATA%/TrueLazer/logs`, which
holds `main.log`.

### Privacy

Personal paths, e-mail addresses and MAC addresses are redacted by default; switch redaction off
in the window only if a raw path is needed to diagnose the problem. IP addresses are deliberately
left in, because DAC troubleshooting depends on them.

The log is written by both the main process and the renderer, so a crash in the UI is recorded
too.

### File it by hand

The repository has matching issue templates under `.github/ISSUE_TEMPLATE/` if you prefer to
write the report yourself.

## Updates

If an update is offered but installing it is not convenient, choose **Install on next launch**
rather than *Restart and install* — restarting during a show is exactly what that option exists
to avoid. A version can also be skipped.

Windows shows an *Unknown publisher* prompt on every install and update because the installers
are not code-signed. That is expected.

**Experimental builds and final releases:** a final `0.3.x` release is always offered as newer
than the matching `0.3.x-experimental` build, so experimental users are prompted to move to the
final version. `-patch` and `-experimental` versions are offered only if you opted into
pre-release checks, and always ask for approval before installing.

## Related

- [Outputs and DACs](Outputs-and-DACs)
- [DAC Support](DAC-Support)
- [Projects and Settings](Projects-and-Settings) — logs, settings and updates
