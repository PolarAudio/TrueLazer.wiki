# File Browser

The File Browser appears in Show Control (the **Files** tab) and in the Timeline file drawer.
Both are the same component, so they behave identically.

## What it does

- **Open Folder** — choose a different folder of `.ild` files. The default is
  `Documents/TrueLazer/ILDA-FILES`.
- **List view** — compact filenames.
- **Thumbnail view** — renders the first frame of each file.
- **Hover preview** — rest the pointer on a file for an enlarged preview. In list view the
  preview is generated on demand.
- **Drag** a file onto a clip cell or a timeline track to load it.

## Thumbnail cache

Thumbnails are cached on disk and reused until the file changes. If a file ever shows a stale
image, use **Settings ▸ Clear Thumbnail Cache**.

## Invalid files

The File Browser skips ILDA files it cannot parse. If a file has no preview at all, the file is
probably invalid or uses a format TrueLazer does not support yet.

## Related

- [Show Control](Show-Control) — where files are dropped to become clips
- [Timeline Editor](Timeline-Editor) — the file drawer
- [Troubleshooting](Troubleshooting)
