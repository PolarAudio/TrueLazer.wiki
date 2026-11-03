# Showbridge Protocol

TrueLazer's Showbridge support was reverse-engineered from packet captures and firmware
analysis (`sdk/ghidra_reversal_findings.md`, `sdk/ShowBridge.md`,
`sdk/ShowBridge_Firmware_Protocol.md`) — not from vendor documentation. The working
implementation is `main/showbridge-communication.cjs`; `main/showbridge-probe.cjs` is a
standalone probe for testing discovery and frame sending outside the app.

> **Showtower is not implemented.** Only Showbridge has a code path, so the Showtower questions
> are not merely open — they are untested.

## Discovery

- **Broadcast** — 6 bytes: `[our_ip 4 bytes][0xa3][0x1f]`, sent from local port **8099** to
  `255.255.255.255:8089`.
- **Response** — 16 bytes: `[vendor 2][type 1][channel 1][hw_id 4][reserved 8]`.

A captured response, `17 32 01 01 00 48 00 2e 00 00 00 00 00 00 00 00`, decodes as:

| Field | Bytes | Value |
| --- | --- | --- |
| vendor | 2 | `0x3217` |
| type | 1 | `0x01` |
| channel | 1 | `0x01` |
| hardware id | 4 | `0x0048002e` (MAC `02:00:00:48:00:2e`) |

Frames are then sent to **UDP 8089**.

## Frame format

A frame is:

| Field | Type | Meaning |
| --- | --- | --- |
| count | `Int16LE` | Number of points in the frame |
| status | `uint8` | Frame status flags |
| pps | `uint8` | Point rate in **Kpps** |
| points | N × 8 bytes | The sample array |

### Point format (8 bytes)

| Field | Type | Meaning |
| --- | --- | --- |
| X | `Int16LE` | `round((v + 1) * 2047.5)` — 12 bits used inside an int16 |
| Y | `Int16LE` | Same scaling |
| blanking | `uint8` | **Inverted**: `1` = beam ON |
| R | `uint8` | Forced to `0` when dark |
| G | `uint8` | Forced to `0` when dark |
| B | `uint8` | Forced to `0` when dark |

There is **no intensity byte** — the original assumption of `X, Y, R, G, B, I` was wrong.

### Endianness

The protocol is **mixed-endian**: points are little-endian, the discovery response is
big-endian. "Big or little?" does not have a single answer.

## Datagram layout and the trailing-line artefact

A frame is split across **3 datagrams** of `4608` usable bytes each, reassembled by the DAC's DMA
at a fixed `0x1200` stride.

`PTS_FULL = 575` is the bench-verified single-chunk cap:

```
4 + 575 × 8 = 4604 ≤ 4608
```

The 4-byte residue is what mis-aligns a point that straddles a chunk boundary, and that
misalignment produces the visible **"last point → centre → first point"** arc. TrueLazer
mitigates it by keeping every frame inside one data chunk (`FILL_TARGET = PTS_FULL = 575`) —
trading frame density for a clean picture.

## Firmware facts worth knowing

- The DMA reads 3 × 575 = 1725 slots per frame, so roughly 1000 real points plus blanks.
- Blanked points still cost slots: the point budget applies to the emitted stream, not to the
  visible geometry.

## Still open

The unanswered vendor questions are collected in `Showbridge_Showtower_Requirements.md` §5 in
the repository. If you have hardware access and can capture traffic, contributions to that file
are very welcome.

## Related

- [DAC Support](DAC-Support)
- [IDN Protocol](IDN-Protocol) — the standard protocol TrueLazer speaks natively
