# Audio, BPM and DJ-Link

## Audio

- The audio player follows the show clock and supports **FFT** analysis, so effects and
  generators can react to the music.
- Audio input and output devices are configured in **Audio Settings**.
- A clip can carry its own **audio track** (see the Clip settings panel).

## Sync sources

Effects, generators and clips can sync to:

| Source | Meaning |
| --- | --- |
| **FPS** | The project's frame rate — animation advances one step per rendered frame |
| **BPM** | Musical time; the tempo can be tapped, received over Art-Net timecode, or read from DJ hardware |
| **Timeline** | A fixed duration on the shared timeline |
| **FFT** | Audio energy |

Each speed-synced parameter also has a **style** (Loop / Bounce / Once) and a **direction**
(Forward / Backward / Pause). Layer effects additionally let you choose between global BPM,
global FPS target and a fixed timeline duration.

**Speed** is selectable in the interface: BPM, manual, or MIDI clock.

## DJ-Link

TrueLazer can read track and playback information from **Pioneer PRO DJ LINK** and **Denon
StageLinq** devices.

- Loaded tracks appear in the DJ-Link display.
- Drag a song from that display onto a clip to bind the clip to that track; the clip then
  follows deck playback.
- **Clip DJ-Link settings** control follow mode, loop length and trigger behaviour.

This is how a laser show stays glued to a DJ set that is being improvised: the tempo and the
track position come from the player, not from a timeline.

## Art-Net timecode

An Art-Net timecode listener runs on **UDP 6454**, so a console can drive the show clock. See
[Art-Net Mapping](Art-Net-Mapping) for the DMX footprint and [External Control](External-Control)
for the rest of the integration options.

## Troubleshooting audio

- No reaction to audio: check the input device in Audio Settings and that the sync source is
  set to FFT or BPM rather than FPS.
- Tempo drifts: prefer MIDI clock or DJ-Link over manual tapping for long sets.
