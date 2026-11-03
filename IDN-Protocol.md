# IDN Protocol

A summary of the ILDA Digital Network (IDN) stream protocol as implemented in
`main/idn-communication.cjs`, based on `ILDA-IDN-Stream-rev002.pdf`.

## Endianness

All multi-octet data words use **network byte order (big-endian)**.

## Message structure

| Octet | 0–1 | 2–3 | 4… |
| --- | --- | --- | --- |
| Field | **Total Size** (16-bit) | **Content ID** (16-bit) | **Data** (optional) |

- **Total Size** — total size of the message in octets (header + data).
- **Content ID** — `0x0000`–`0x7FFF` is control information or metadata; `0x8000`–`0xFFFF` are
  channel messages used for streaming.

## Channel message header

Channel messages (Content ID ≥ `0x8000`) have an extended header.

| Octet | 0–1 | 2 | 3 | 4–7 | 8… |
| --- | --- | --- | --- | --- | --- |
| Field | **Total Size** (16-bit) | **CNL** (8-bit) | **Chunk Type** (8-bit) | **Timestamp** (32-bit, µs) | **Channel Config** (optional) |

### CNL — channel config, last fragment, channel ID

The CNL octet is the most significant octet of the Content ID.

| Bit | 7 (MSB) | 6 | 5–0 |
| --- | --- | --- | --- |
| Field | `1` | **CCLF** | **Channel ID** |

- **Bit 7** is always `1` for channel messages.
- **CCLF** — if `1`, a channel configuration header is present; for fragmented data this also
  marks the last fragment. If `0`, no configuration header is present.
- **Channel ID** — arbitrary id, `0`–`63`.

### Chunk types

| Type | Description |
| --- | --- |
| `0x00` | Void (no data) |
| `0x01` | Laser projector wave samples |
| `0x02` | Laser projector frame samples (entire) |
| `0x03` | Laser projector frame samples (first fragment) |
| `0xC0` | Laser projector frame samples (sequel fragment) |
| `0x10` | Octet segment |
| `0x18` | Dimmer levels |

## Channel configuration header

Present when the CCLF bit is `1`, following the channel message header.

| Octet | 0 | 1 | 2–3 | 4–5 |
| --- | --- | --- | --- | --- |
| Field | **SCWC** (8-bit) | **CFL** (8-bit) | **Service ID** (16-bit) | **Service Mode** (16-bit) |

- **SCWC** — number of 32-bit words of service-specific config data following this header.
- **Service ID** — the service the channel connects to (e.g. `0x80` for laser projector).
- **Service Mode** — how the service should operate.

### CFL — channel and service configuration flags

| Bit | 7–6 | 5–4 | 3–2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- |
| Field | `00` | **SDM** | `00` | **Close** | **Routing** |

- **SDM** (service data match) — a value that must match in data chunks to keep configuration
  compatibility.
- **Close** — if `1`, close the channel after this message.
- **Routing** — if `1`, open and route the channel to the specified Service ID and mode.

### Service modes

| Mode | Description |
| --- | --- |
| `0x01` | Laser projector graphic (continuous) |
| `0x02` | Laser projector graphic (discrete) |
| `0x03` | Laser projector effects (continuous) |
| `0x04` | Laser projector effects (discrete) |
| `0x05` | DMX512 (continuous) |
| `0x06` | DMX512 (discrete) |

## Laser projector service (`Service ID = 0x80`)

### Graphic mode configuration

The configuration is a dictionary of 16-bit tags describing the structure of a single sample
point.

| Nibble | 3 (MSB) | 2 | 1 | 0 (LSB) |
| --- | --- | --- | --- | --- |
| Field | **Category** | **Subcategory** | **Identifier** | **Parameter** |

| Tag (hex) | Description | Category | Data type in sample |
| --- | --- | --- | --- |
| `0x420*` | X coordinate | 4 | Signed 8-bit |
| `0x421*` | Y coordinate | 4 | Signed 8-bit |
| `0x4010` | 16-bit precision modifier | 4 | — |
| `0x5***` | Colour (R, G, B…) | 5 | Unsigned 8-bit |
| `0x4101` | Shutter control in sample | 4 | 1-bit (in an octet) |

A typical X/Y/R/G/B frame is the dictionary `[X, Y, R, G, B]`, so each point is 5 octets. With
16-bit precision the precision tag follows each coordinate: `[X, 16-bit, Y, 16-bit, R, G, B]`.

### Data chunks

#### Frame samples (`Chunk Type = 0x02`) — discrete graphic mode

| Octet | 0–3 | 4… |
| --- | --- | --- |
| Field | **Header** | **Sample Array** |

Header: `Flags` (octet 0) and `Duration` in µs (octets 1–3). Bit 0 of `Flags` is `Once`: draw
the frame only once.

The sample array is a list of points whose layout is defined by the dictionary. The **first
sample is the start position** — an invisible move — and the remaining samples are the frame's
vertices.

#### Wave samples (`Chunk Type = 0x01`) — continuous graphic mode

Same header shape, but `Duration` covers the whole sample array interval, so the point rate is
`(number of samples) / Duration`. The sample array is a gapless stream of points.

## Implementation notes

- TrueLazer uses **UDP port 7255** for both the hello/discovery broadcast and frame data.
- Discovery sends a hello packet, collects replies per network interface, and then opens a
  service channel per DAC.
- Timestamps are deliberately continuous across frames: a receiver that sees the timestamp
  restart at the same number reports an error, so the implementation keeps a running counter.
- Reference material in the repository: `sdk/IDN-Stream-Driver`, `sdk/OpenIDN-Laser-DAC-Framework`
  and the app's own `main/idn-communication.cjs`.

## Related

- [DAC Support](DAC-Support)
- [Showbridge Protocol](Showbridge-Protocol)
