# Showbridge Protocol

TrueLazer's Showbridge support was reverse-engineered from packet captures and Ghidra analysis of
`ShowBridge.bin` (`sdk/ShowBridge_Firmware_Protocol.md`, `sdk/session_summary.md`,
`sdk/ShowBridge.md`) — not from vendor documentation. The working implementation is
`main/showbridge-communication.cjs`; `main/showbridge-probe.cjs` is a standalone probe for testing
discovery and frame sending outside the app.

> **Showtower is not implemented.** Only Showbridge has a code path, so the Showtower questions
> are not merely open — they are untested.

## Discovery and heartbeat

- **Discovery broadcast** — 6 bytes `[our_ip 4][0xA3][0x1F]`, sent from local port **8099** to
  `255.255.255.255:8089`.
- **Discovery / heartbeat response** — two 16-byte replies (one per channel, byte[3] set to `01`
  or `02`) sent back to the host's source port on a type `0x03` heartbeat. The packet is copied
  from a configurable RAM template at `0x240031EC`:
  `[vendor 2][type 1][channel 1][device/hardware id 4][reserved 8]`.
  A captured reply is `17 32 01 01 00 48 00 2E 00 …`; other units report vendor `16 1A`, so the
  vendor/device ID is **configurable per unit**, not a fixed constant or MAC-derived ID.
- **Heartbeat** — 6 bytes `[0x03][local_ip 4][0x00]` sent unicast to the device every 1000 ms per
  IP. The firmware takes the sender IP from the UDP header; the payload IP bytes are ignored.
  There is no stream handshake.

Frames are sent to **UDP 8089**.

## Packet types (byte 3)

`FUN_08012310` dispatches **length-first**, then on packet byte 3 for full 4612-byte datagrams.
Eight type codes are handled; everything else is logged as unknown and ignored:

| byte[3] | Size | Meaning |
| --- | --- | --- |
| `0x00` | 0x1204 | CH1 frame data (stored in `DAT_080127E0`) |
| `0x01` | 0x1204 | CH2 frame data (stored in `DAT_08012804`) |
| `0x02` | 0x9A8 | Settings / IP config (`[0]` action, `[4..7]` new IP, `[8..11]` current IP; `FF×4` → DHCP) |
| `0x03` | 6 | Heartbeat (stores sender IP, sends two 16-byte replies) |
| `0x04` | 0x10 | IP conflict / discovery (compares `[4..7]` with local IP; match → conflict flag + MCU reset) |
| `0x06` | 0x1204 | GPIO write (`[0]` port `'A'..'G'`, `[1]` pin, `[2]` level; `'P'`+`'0'` resets MCU) |
| `0xFD` | 0x1204 | File / internal storage write |
| `0xFE` | 0x1204 | Reserved / ignored |

For 2472-, 6- and 16-byte packets the type is forced to `0x02`, `0x03`, `0x04` by length,
regardless of byte[3]. Types `0x06`, `0xFD`, `0xFE` require a full 4612-byte datagram.

## Frame and point format

Each 0x1204-byte datagram has a **4-byte packet header** `[total_chunks][chunk_index][seq][type]`
followed by up to **0x1200 (4608) payload bytes**, which the firmware copies verbatim from
`packet_buf + 4` to `frame_buffer + chunk_index * 0x1200` (plain byte-wise `memcpy`, no padding
skipped).

- **Packet byte[2]** is the frame sequence counter used for duplicate detection (last 5 seqs per
  channel).
- **Packet bytes 4–7 of chunk 0** land at `frame_buffer[0..3]` — the 4-byte control header. The
  DMA starts at `frame_buffer + 4`, so **the firmware never reads or transmits these 4 bytes**:
  `FUN_08012310` only overwrites `frame_buffer[2]` (packet byte 6) with `0xFA` when all chunks
  have arrived. TrueLazer writes `[point_count LO][point_count HI][status][PPS]` there by
  convention; Truwave captures show `00 00 00 <Kpps>`. PPS is a sender convention, and whether it
  is one byte at byte 7 or a 16-bit big-endian value at bytes 6–7 is still unconfirmed (16-bit
  LE is ruled out by captures).
- **Point format (8 bytes):**

| Field | Type | Meaning |
| --- | --- | --- |
| X | `Int16LE` | `round((v + 1) * 2047.5)` — 12 bits (0–4095, centre 2048) used inside an int16 |
| Y | `Int16LE` | Same scaling |
| blanking | `uint8` | **Wire polarity: `0 = lit`, non-zero = blanked** (empirically confirmed on hardware) |
| R | `uint8` | Forced to `0` when dark |
| G | `uint8` | Forced to `0` when dark |
| B | `uint8` | Forced to `0` when dark |

There is **no intensity byte** — the original assumption of `X, Y, R, G, B, I` was wrong. Note
that the wire blanking polarity is **inverted** relative to Truwave's internal/SDK point struct
(`0 = dark, 1 = lit`), which is a common source of confusion in older protocol notes.

## Chunk boundaries and frame layout

- Non-last chunk copy size: `0x1200`; last chunk: `0x4E24 - chunk_index * 0x1200`.
- Frame buffer: `0x4E24` bytes = 4 control bytes + **2500 × 8-byte slots** (2496 real points +
  4 boundary points).
- Because the full `0x1200` payload is copied contiguously at a `0x1200` stride, **the last 4
  bytes of chunk N (X/Y of a split point) and the first 4 payload bytes of chunk N+1 (packet
  bytes 4..7 = blanking/R/G/B) are adjacent in the frame buffer and form one complete 8-byte
  point**. They are **copied, not dropped as padding**.
- Chunk 0 additionally has the 4 control bytes at packet[4..7], so real point data starts at
  packet offset **8** on every chunk. TrueLazer (`main/showbridge-communication.cjs:374-409`)
  builds one contiguous point stream and slices it at 0x1200 boundaries, relying on the copied
  4/4 boundary point; the content of those boundary bytes is sender-defined (a blanked hold point
  in the SDK layout, a real split point in TrueLazer's layout).
- **3-chunk mode** (Truwave / TrueLazer): 3 chunks × 575 points = 1725 points + 2 boundary points;
  `PTS_MAX = 1150` data points across 2 data chunks + 1 completion/home chunk. The last-chunk
  `memcpy` reads ~6 KB past the `0x1204` reassembly buffer; the first 4608 bytes of valid data
  still produce correct laser output. **5-chunk mode** avoids the overrun (2496 real + 4 boundary
  points), but has caused silence on some units — see `sdk/ShowBridge_Firmware_Protocol.md`.

## Firmware facts worth knowing

- STM32H750/F750 running uC/OS-II + LWIP netconn UDP; SysTick = **1 kHz** (1 ms/tick).
- SPI2 (`0x40003800`) and SPI3 (`0x40003C00`), plus conditional SPI1/SPI4: 16-bit master,
  half-duplex, CPOL=1, /4 prescaler. DMA streams 8-byte point elements (`0x608` per cycle,
  double-buffered) verbatim to the external SPI hardware — **there is no DAC80501 register-write
  sequence and no internal H7 DAC (`0x400074xx`) in the firmware**; coordinate/voltage scaling is
  external hardware.
- Status responses are raw IPv4/UDP packets from port 8089 to **broadcast `255.255.255.255:0x43`
  (port 67)**, built by `FUN_0800ABBC` (0x134-byte pbuf with data starting at `+0xF0`) — `0x43`
  is the UDP destination port, not a payload byte, which is why host captures on port 8099 never
  saw them.

## Still open

- External DAC chip identity, SPI word → voltage transfer, VREF and galvo amplifier gain.
- PPS single-byte (byte 7) vs 16-bit BE (bytes 6–7).
- Consequences of the 3-chunk 6 KB overrun read and why 5-chunk frames went silent on some units.
- Vendor questions for Showbridge/Showtower: see `Showbridge_Showtower_Requirements.md` §5 in
  the repository. If you have hardware access and can capture traffic, contributions are welcome.

## Related

- [DAC Support](DAC-Support)
- [IDN Protocol](IDN-Protocol) — the standard protocol TrueLazer speaks natively
