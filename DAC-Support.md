# DAC Support

TrueLazer talks to laser hardware over three protocols. All of them are implemented in the
Electron main process, so the renderer only sends frames over IPC.

| Protocol | Transport | Implementation | Status |
| --- | --- | --- | --- |
| **IDN** (ILDA Digital Network) | UDP 7255 | `main/idn-communication.cjs` | ☑ Working — validated against the LaserVR test application |
| **Showbridge** | UDP 8089 (discovery broadcast to 8089, replies to 8099) | `main/showbridge-communication.cjs` | ☒ Reverse-engineered and implemented; usable (3-chunk stream with copied 4/4 chunk-boundary points) |
| **EtherDream** | TCP 7765 | `main/etherdream-communication.cjs` on `@laser-dac/core` + `@laser-dac/ether-dream` | ☒ Implemented, still needs adjustment |

`main/dac-communication.cjs` is the orchestrator that routes a frame to the right module, and
`main/dac-budget.cjs` enforces the per-frame point budget.

## IDN

The ILDA standard protocol, re-written in JavaScript from the specification. It is the reference
implementation in this codebase and the one to copy when adding new hardware.

- Discovery is a UDP hello broadcast on port **7255**; frames are streamed over UDP to the same
  port.
- Supports discrete frame samples and continuous wave samples, 8- and 16-bit coordinates, and
  the standard colour/shutter sample dictionaries.
- Full packet layout: [IDN Protocol](IDN-Protocol).
- **IDN Locate (experimental, 0.3.5):** the *Locate* button in Output Settings sends an IDN-Hello
  control identify request (TLLC unit-parameter + ping compatibility) without laser output. It has
  no visible effect on existing IDN hardware until firmware implements the locate/LED response.

## Showbridge

A proprietary Truwave protocol, reverse-engineered from packet captures and firmware analysis
rather than from vendor documentation.

- Discovery: 6-byte broadcast, two 16-byte replies containing a configurable vendor/device ID,
  type, channel and hardware id.
- Frames: 8 bytes per point (`Int16LE` X/Y, blanking `0 = lit`, RGB), split across three
  4608-byte datagrams; the 4/4 bytes at chunk boundaries are copied contiguously into the frame
  buffer as one complete point. Byte 3 of each datagram is a multi-function packet type
  (`0x00`/`0x01` frame data, `0x02` settings, `0x03` heartbeat, `0x04` IP conflict, `0x06` GPIO,
  `0xFD` file write, `0xFE` ignored).
- The 3-chunk last-chunk `memcpy` reads ~6 KB past the reassembly buffer; the valid prefix still
  displays correctly. 5-chunk frames avoid the overrun but have gone silent on some units.
- Full details: [Showbridge Protocol](Showbridge-Protocol).

**Showtower is not implemented.** There is no code path for it, so those questions are not
merely open — they are untested.

## EtherDream

Built on the community `@laser-dac/core` and `@laser-dac/ether-dream` packages, with a
hand-written point conversion and padding layer in `main/etherdream-communication.cjs`.

EtherDream is the most widely available hobbyist DAC, so getting it fully right is high on the
list — see [Roadmap](Roadmap). Reference material lives in `sdk/j4cDAC/driver/libetherdream/`
(the original C client) and `sdk/etherdream-driver/` (protocol header and driver).

## Third-party hardware

If you need to drive another brand before native support exists, the community tool
[libera-link](https://github.com/sebleedelisle/libera-link) (by the maker of Liberation) can
stream IDN from TrueLazer to other hardware.

## Adding a new protocol

The shape of the work:

1. A module in `main/` that owns its socket, discovery and frame encoding.
2. A branch in `main/dac-communication.cjs` to route frames to it.
3. Discovery results surfaced through `src/utils/dacDiscovery.js` so outputs appear in the DAC
   panel.
4. Frame data shaped by the point budget in `main/dac-budget.cjs`.

Use `main/showbridge-probe.cjs` as a model for a standalone probe script — it can be run
outside the app to test discovery and frame sending without the UI.

## Related

- [Outputs and DACs](Outputs-and-DACs) — routing, settings, safety zones, output processing
- [Platform Compatibility](Platform-Compatibility) — what the transports require per OS
