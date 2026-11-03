# Getting Started

## 1. Install

Download the latest installer from the
[releases page](https://github.com/PolarAudio/TrueLazer/releases) and run it.

- The installers are **not code-signed**, so Windows shows an *Unknown publisher* prompt on
  every install and every update. That is expected.
- The download is verified against the SHA-512 in `latest.yml` before an automatic update is
  applied.
- Windows x64 is the only supported target — see [Platform Compatibility](Platform-Compatibility).

Prefer to run from source? See [Building from Source](Building-from-Source).

## 2. First steps

1. Start TrueLazer. **Show Control** opens by default.
2. The **Files** tab at the bottom lists the ILDA files in your user folder
   (`Documents/TrueLazer/ILDA-FILES`).
3. Drag a file from the file browser onto a clip cell in the grid.
4. Click the clip thumbnail to trigger it. The **Selected Preview** and **World Preview**
   panels show what the laser will draw.
5. Connect a DAC in the DAC panel and enable output when you are ready — see
   [Outputs and DACs](Outputs-and-DACs).

Editing is non-destructive while you work: unsaved changes are guarded when you close the
window or switch away from the Shape Builder.

## 3. Know which editor you are in

The window title names the active editor and the open project. The application menu adapts to
the page: the Layer, Column and Clip menus only exist in Show Control, and the Open/Save labels
say which document they touch ("Save Show Project" vs "Save Timeline Project" vs "Save Shape
Project").

| Editor | Open it from | Saves as |
| --- | --- | --- |
| Show Control | opens by default | `.tlp` |
| Timeline Editor | TrueLazer ▸ Timeline Editor | `.json` |
| Shape Builder | TrueLazer ▸ Shape Builder | `.tls` (export separately to `.ild`) |

Each editor has a *Back to Show Control* button.

## 4. Where to go next

- New to laser show software? Read [Show Control](Show-Control) top to bottom — it explains
  layers, columns, pages and trigger styles.
- Building a song-length show? Use the [Timeline Editor](Timeline-Editor).
- Want your own graphics? The [Shape Builder](Shape-Builder) is a vector editor that exports
  laser-grade ILDA.
- Driving everything from a console or controller? [External Control](External-Control).

## 5. If something goes wrong

**Help ▸ Report a Bug…** collects the description, the app area involved and, optionally, an
environment block (version, OS, CPU, GPU, page, detected DACs) plus a tail of the application
log. It then opens a **pre-filled GitHub issue** in your browser — nothing is submitted
automatically, so you can read and edit it first.

More help: [Troubleshooting](Troubleshooting).
