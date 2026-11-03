# Art-Net Mapping

The fixed DMX footprint for TrueLazer. Use this to create fixture profiles for lighting
consoles such as grandMA2, Hog or Onyx.

- **Default universe:** 0
- **Total footprint:** 109 channels
- **Addressing:** 1-indexed (standard DMX)

## Master section (channels 1–9)

| Channel | Parameter | DMX range | Function |
| --- | --- | --- | --- |
| **1** | **Master Intensity** | 0–255 | Overall application brightness |
| **2** | **Global Blackout** | 0–127<br>128–255 | Blackout OFF<br>Blackout ON |
| **3** | **Page Select** | 0–31<br>32–63<br>64–95<br>96–127<br>128–159<br>160–191<br>192–223<br>224–255 | Page 1<br>Page 2<br>Page 3<br>Page 4<br>Page 5<br>Page 6<br>Page 7<br>Page 8 |
| **4** | **Transport** | 0<br>1–85<br>86–170<br>171–255 | No action<br>Play<br>Pause<br>Stop |
| **5–9** | Reserved | — | Future use (dummy channels) |

## Layer section (20 channels per layer)

TrueLazer supports 5 layers, each occupying a 20-channel block starting at channel 10:

| Layer | Channels |
| --- | --- |
| Layer 1 | 10–29 |
| Layer 2 | 30–49 |
| Layer 3 | 50–69 |
| Layer 4 | 70–89 |
| Layer 5 | 90–109 |

### Layer internal mapping (relative to the block start)

| Offset | Channel | Parameter | DMX range | Function |
| --- | --- | --- | --- | --- |
| +0 | 1 | **Layer Intensity** | 0–255 | Individual layer opacity |
| +1 | 2 | **Layer Controls** | 0<br>1–64<br>65–128<br>129–192<br>193–255 | No action<br>Blackout toggle<br>Solo toggle<br>Autopilot forward<br>Autopilot OFF |
| +2 | 3 | **Clip Trigger** | 0–10<br>11–20<br>21–30<br>31–40<br>41–50<br>51–60<br>61–70<br>71–80<br>81–90<br>91–255 | Clear layer<br>Trigger clip 1<br>Trigger clip 2<br>Trigger clip 3<br>Trigger clip 4<br>Trigger clip 5<br>Trigger clip 6<br>Trigger clip 7<br>Trigger clip 8<br>No action |
| +3 | 4 | **Layer Speed** | 0–255 | Playback speed of the active clip |
| +4…+19 | 5–20 | Reserved | — | **Hybrid area:** free for custom modular patching of effect or generator parameters via the *Learn* mode in TrueLazer |

## Setup tips for grandMA2

1. Create a **"Server"** fixture type with 110 channels.
2. Map channel 1 to `DIM` and each layer's first channel to `DIM`.
3. Map channel 13 (Layer 1 Clip Trigger) to a `CONTROL` or `GO` attribute with 10-unit steps.
4. Make sure TrueLazer listens on the same network interface as your console (e.g.
   `192.168.x.x`).

## Related

- [External Control](External-Control) — MIDI, OSC and hotkeys
- [Audio, BPM and DJ-Link](Audio-BPM-and-DJ-Link) — Art-Net timecode on UDP 6454
