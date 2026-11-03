# Projects and Settings

## Project files

Each editor owns its own document, and New / Open / Save / Save As always target the editor you
are currently in:

| Editor | Extension | Command label |
| --- | --- | --- |
| Show Control | `.tlp` | Save Show Project |
| Timeline Editor | `.json` | Save Timeline Project |
| Shape Builder | `.tls` | Save Shape Project |

Two more formats sit outside that list:

- **`.tlo`** — Output Settings exported on their own (Output Settings ▸ Export… / Import…), so
  one rig configuration can be reused across shows and machines. See
  [Outputs and DACs](Outputs-and-DACs).
- **`.ild`** / **`.clip`** — Shape Builder *exports*, which are laser data rather than a working
  document. See [Shape Builder](Shape-Builder).

## Which editor owns a command

Routing lives in `src/utils/projectRouting.js`. Because all three editors share one Electron
window, they also share one application menu and one set of modal dialogs:

- The menu adapts to the active page. The Layer, Column and Clip menus operate on the clip deck
  and are omitted outside Show Control, as are the clip-deck View entries (Predefined Layouts,
  Render Mode).
- Modals overlay every page: About, Output Settings, Output Processing, Audio, General,
  Link/Sync, Shortcuts and Rename are mounted above the page switch.
- The window title names the active editor and the open project.

## Unsaved work

- **Show Control** and the **Shape Builder** prompt before discarding unsaved work — on window
  close, on restart-for-update, and when leaving the Shape Builder page (which unmounts).
- **Timeline** is exempt: its store sits above the page switch and persists to local storage, so
  it survives a restart untouched.
- A cancelled Save As dialog leaves the document dirty, so the guard still fires.

## Settings

| Setting | Where |
| --- | --- |
| Interface language | Settings ▸ General Settings |
| ILDA parsing mode | Settings ▸ General Settings |
| Master speed / target FPS | Settings ▸ General Settings |
| Thumbnail render mode | View ▸ Render Mode (Show Control only) |
| Clear thumbnail cache | Settings ▸ Clear Thumbnail Cache |
| Audio input/output | Audio Settings |
| Output dimmer, area, transformation, safety zones | Output Settings |
| Scanner timing (dwell, padding, trimming) | Output Processing |
| MIDI / hotkeys / Art-Net / OSC mappings | Shortcuts |

### Languages

The translation table lives in `src/i18n/translations.js`. Adding a language means adding a
block with the same keys; missing entries automatically fall back to English.

## Updates

TrueLazer checks GitHub for a newer release: **Help ▸ Check for Updates…**, or automatically in
the background at most once every six hours.

- The update downloads in the background and is **never installed on its own**. When it is
  ready you get *Restart and install* or *Install on next launch* — use the second one when a
  show is about to begin.
- A version can be skipped.
- Restarting asks the renderer about unsaved work first.
- The feed is the GitHub release itself; the release workflow publishes `latest.yml` next to the
  installer, and the download is verified against its SHA-512.
- Nothing is sent anywhere else. Installers are unsigned, so Windows warns about an unknown
  publisher.

## Logs and diagnostics

- Logs are written to `%APPDATA%/TrueLazer/logs` (`main.log`) by both the main process and the
  renderer, so a UI crash is recorded too. **Help ▸ Open Logs Folder** opens it.
- **Help ▸ Report a Bug…** and **Help ▸ Request a Feature…** build a pre-filled GitHub issue and
  open it in your browser. See [Troubleshooting](Troubleshooting).
