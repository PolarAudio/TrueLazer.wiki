# Platform Compatibility

**Windows x64 is the only currently supported target.** macOS and Linux are not on the roadmap
right now, but this page records what a cross-platform pass would have to touch so the work is
not rediscovered from scratch. The full, line-referenced version lives in the repository as
`Platform_Compatibility.md`.

## Support matrix

| | Windows x64 | macOS | Linux |
| --- | --- | --- | --- |
| Builds / packages | Yes | No | No |
| Runs | Yes | No | No |
| Native NDI addon | Yes | Fails to build | Fails to build |
| CI coverage | Yes | No | No |
| Runs without the NDI addon | Yes (degrades) | Yes in principle | Yes in principle |

The app is plain JavaScript with one Windows-compiled native addon, so the blockers are
concentrated in packaging and that single addon rather than spread through the application.

## The native addon is the main blocker

`native/binding.gyp` has a single condition, `OS=="win"`, which links
`Processing.NDI.Lib.x64.lib` and copies `Processing.NDI.Lib.x64.dll` next to the built addon.
There is no `mac` or `linux` branch, so `npm run build-native` — wired into `postinstall` —
fails and takes `npm install` down with it.

The C++ in `native/src/ndi_wrapper.cc` contains no Win32 headers, so the source is likely
portable: the blocker is the library linkage in the `.gyp`, not the code.

Runtime loading is already fault-tolerant — `main.js` wraps the addon load in `try`/`catch` and
only logs on failure, and the DLL search-path manipulation is guarded by
`process.platform === 'win32'`. A macOS/Linux build therefore does not strictly need a working
NDI addon to run; it needs `postinstall` to tolerate its absence.

## Other packaging work

- `package.json` `build.files` excludes many prebuilt binaries tuned for Windows. In particular
  `better-sqlite3`'s `prebuilds/darwin-*`, `prebuilds/linux-*`, `build/**`, `deps/**` and
  `src/**` are stripped, which would leave a Linux build with no usable sqlite binary.
  `@serialport/bindings-cpp` and `jazz-midi` prebuilds are pruned the same way.
- The `"preload.js"` entry in `build.files` is a no-op: the file actually lives at
  `src/preload.js` and is already covered by `src/**/*`.
- Only a Windows target exists (`build.win.target: ["nsis"]`), and the icon is a `.ico`. macOS
  needs `.icns`; Linux packaging wants PNG sizes.

## CI

`.github/workflows/build-release.yml` is the only workflow: `windows-2022`, Node 22, triggered by
a push to `dev` whose `package.json` version changed, then `npm ci` → `npm run build` →
publish `v<version>` with the `.exe` and `.blockmap`.

Consequences for a cross-platform pass: the release path is `.exe`-only, and because the trigger
compares versions against the previous push, bumping the version is the intended way to force a
build. `package-lock.json` must be bumped in lockstep, because `npm ci` fails on a lockfile
whose version disagrees with `package.json`.

## The one real code defect: `createWindow()` on macOS

`main.js` re-creates the window when the app is activated with no windows open, and only quits
on `window-all-closed` for non-darwin platforms. So on macOS, closing the window and clicking the
dock icon runs `createWindow()` a second time.

`createWindow()` still contains roughly 65 `ipcMain.handle` / `ipcMain.on` registrations, and
`ipcMain.handle` throws when a channel is registered twice — so the second run aborts part-way
through setup and later registrations never take effect.

The four project-file handlers (`save-`/`open-timeline-project`, `save-`/`open-shape-project`)
have already been hoisted to module scope for this reason. The rest cannot simply be moved,
because they close over window-scoped state: the DAC frame accumulator and send loop, the Art-Net
and TCNet UDP sockets, the Prolink client, and the StageLinq/DJ-Link listeners. None of the
handlers reference the local `win` variable, so the hoist is possible — but it is a real
refactor of the DAC streaming and timecode subsystems, not a cut-and-paste.

**Impact today:** Windows and Linux are unaffected (the app quits, so `createWindow()` runs
once). macOS is broken.

## Checks that came back clean

- No hardcoded drive letters or `%APPDATA%`-style paths in `main.js` or `main/*.cjs`.
- No platform branching in renderer code.
- DAC transports are portable: Showbridge discovery uses `setBroadcast(true)`, EtherDream and
  IDN use TCP/UDP respectively.
- `src/preload.js` has no Node built-ins that would need shimming.

## Suggested order for a future cross-platform pass

1. Make the NDI addon optional at install time, or add mac/linux branches to
   `native/binding.gyp`. Without this, `npm install` fails before the app can start.
2. Split `createWindow()` into window construction plus a `registerIpcHandlers()` called once
   from `app.whenReady()`. This fixes the macOS defect and is worth doing on Windows anyway.
3. Re-tune the `build.files` prebuild exclusions per platform and drop the stale `"preload.js"`
   entry.
4. Add `mac`/`dmg` and `linux` targets with a platform icon set.
5. Extend the workflow with a build matrix — the version-change trigger and the `.exe`-only
   release glob will both need revisiting.
