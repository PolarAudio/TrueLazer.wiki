# External Control

TrueLazer is designed to sit inside an existing show-control ecosystem. **Shortcuts** in the
application menu enables and configures the integrations below. Each mapping is stored with the
application settings and can be enabled or disabled independently.

## MIDI

- Pre-made mappings for common controllers (the 8×5 deck is laid out for hardware such as the
  Akai APC-40 series) and fully custom mappings.
- Map controls and feedback to almost any parameter.
- **Multi-MIDI devices:** mappings can target a specific input/output device when several
  controllers are connected; legacy mappings match the first available device.
- MIDI input diagnostics are available for debugging a controller that does not respond.

## Keyboard / hotkeys

- Map keys to parameters and clip actions.
- The **Shortcuts** window lists the built-in bindings and lets you add your own.

## Art-Net / DMX

- A fixed **109-channel** DMX footprint with master, transport and per-layer blocks, so lighting
  consoles can create a fixture profile for TrueLazer.
- An **Art-Net timecode** listener runs on UDP 6454.
- Full channel map: [Art-Net Mapping](Art-Net-Mapping).

## OSC

- A listener and settings exist, and messages can be sent and received.
- There is **no mapping editor UI yet** — OSC is the least finished of the integrations. See
  [Roadmap](Roadmap).

## DJ-Link

Pioneer PRO DJ LINK and Denon StageLinq devices can drive tempo and clip triggering. See
[Audio, BPM and DJ-Link](Audio-BPM-and-DJ-Link).

## NDI

NDI video sources are integrated through a native wrapper around the NDI 6 SDK. Discovered
sources can be dragged from the Generator panel onto the clip grid for real-time laser
rendering.

The current implementation has a **big performance impact** — use a workstation with serious
compute power if you plan to use NDI in these early builds. It will be optimized in future
releases.

## Serial / other hardware

Serial-port support ships through `@serialport/bindings-cpp`, and input diagnostics
(`src/utils/inputDiagnostics.js`) exist to trace what a device is actually sending. If you are
reverse-engineering a new device, that is the place to start.

## Related

- [Outputs and DACs](Outputs-and-DACs)
- [Art-Net Mapping](Art-Net-Mapping)
- [Troubleshooting](Troubleshooting)
