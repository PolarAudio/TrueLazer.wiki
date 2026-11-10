# Laser Zone Tool

Adjust projector zones from the floor instead of from a fixed desk position. A phone or tablet on the **same LAN** opens a browser page served by the desktop app and drags safety zones with live laser feedback.

## Enable it

1. In TrueLazer: **General Settings > Laser Zone Tool (phone companion) > Enable companion**.
2. Scan the **QR code** (or open the LAN link) with your phone on the same Wi-Fi (e.g. ShowNet).
3. Enter the **6-digit PIN** shown on the desktop. No app to install — it's a browser page.
4. Pick an output, drag safety zones / output area, toggle outlines / test lines, then **Release**.
5. **Disable** (or close the app) stops the server and PIN immediately.

The PIN **rotates on every enable** and on **New PIN**. Rotating disconnects current phones — they re-scan.

## What you can change

- **From the phone:** safety zones, output area (+ Crop/Scale), zone outlines, horizontal/vertical test lines, flips, dimmer, output name.
- **Desktop-only:** PPS / timing target, timeline, clips, effects. (The server rejects PPS fields outright.)

The phone lists **only outputs available in the current project** — the DAC channels from the latest scan on the desktop (plus the channels of the open project). Older entries from previous scans/projects never appear; a scan updates the phone as soon as it finishes, even in an unsaved new project. If one output disappears, only that entry is removed.

## Two phones, one projector

- Each output has a **10-second edit lock**. The first phone to drag owns it; others see *Locked by … — view only*.
- Presence shows device count and revision. The desktop can always edit through a lock.
- **Disconnect keeps the beam:** if a phone drops, zones stay where they were.

## Safety & audit

- LAN only, off by default, PIN required for every read/write. PIN never appears in network discovery (mDNS).
- The desktop **audit list** flags shrinks (amber ⚠) — less blanked area = more beam. Every edit is logged (`[Companion]` in `main.log`).
- Confirm every edge **watching the real beam** from where you stand.

## Pre-show checklist

- Static IP reservation for the TrueLazer laptop on your ShowNet router.
- Windows Firewall (Private) allows TrueLazer.
- Router client isolation off; service advertises as `TrueLazer Zones._truelazer._tcp.local.` (QR/IP fallback).
- Enable per show, fresh PIN, disable between shows.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Camera does nothing | Same Wi-Fi? VPN off? Open the `http://192.168.x.x:5180/?pin=…` link by hand. |
| Wrong PIN | PIN rotated — re-scan the current QR. |
| Locked by … | Wait for release (~10s) or press **Release** on that device. |
| Stale zones | Pull **Refresh** — stale saves self-heal. |

Related: [Outputs and DACs](Outputs-and-DACs) (safety zones, `.tlo`) · [Troubleshooting](Troubleshooting)
