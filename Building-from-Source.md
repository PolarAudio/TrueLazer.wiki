# Building from Source

## Prerequisites

- **Node.js** (LTS recommended) and **npm**
- **Windows build tools** — Visual Studio Build Tools / C++ toolchain plus Python. The
  `postinstall` step compiles the native NDI wrapper with `node-gyp`, so `npm install` fails
  without them.

Windows x64 is the only supported platform; see [Platform Compatibility](Platform-Compatibility)
for why.

## Get the code

```bash
git clone https://github.com/PolarAudio/TrueLazer.git
cd TrueLazer
npm install
```

`npm install` also runs `patch-package` and `npm run build-native` through `postinstall`, so it
builds the NDI addon and applies the patches in `patches/`.

## Run it

```bash
npm run start
```

Starts the Vite dev server and launches an Electron window with a dev console. In most cases
this is already fully functional and supports complete UI interaction.

## Test it

```bash
npm test        # Vitest suite: effects, processors, generators, point optimizer,
                # timeline automation, project routing, DAC point budget
npm run smoke   # Electron main process, native addons and better-sqlite3, outside the renderer
```

`npm run smoke` is the fast way to find out whether the native side is healthy after a rebuild
or a dependency bump.

## Package it

```bash
npm run build
```

Runs `vite build` followed by `electron-builder --publish never`, producing an installer in
`release/`. The installer is named `TrueLazer-Setup-<version>.exe` (no spaces) so the name in
`latest.yml` and the name of the uploaded asset always match.

## Releases

`.github/workflows/build-release.yml` builds on `windows-2022` with Node 22 and publishes a
GitHub release. It is triggered by a push to `dev` **whose `package.json` version changed** — a
no-op push is skipped by design, so bumping the version is the intended way to force a build.
Bump `package-lock.json` in lockstep: the workflow runs `npm ci`, which fails on a lockfile
whose version disagrees with `package.json`.

## Project structure

| Path | Contents |
| --- | --- |
| `src/` | Frontend source: React components, contexts, utilities, workers |
| `src/utils/` | Effect definitions and processors, generators, ILDA parsing/writing and rendering |
| `src/ILDA-FILE-FORMAT-FILES/` | Default ILDA files for testing, unpacked to the install location |
| `main/` + `main.js` + `src/preload.js` | Electron main process, DAC transports and IPC |
| `native/` | Native addon source for the NDI wrapper (`build-native`) |
| `patches/` | `patch-package` patches applied on `postinstall` |
| `docs/` | Feature documentation (`SHAPE_BUILDER.md`, `USER_MANUAL.md`) |
| `sdk/` | DAC/SDK reference material: EtherDream sources, Showbridge protocol docs, NDI 6 SDK |
| `dist/` | Vite production build output |
| `release/` | Packaged installers |

Topic documentation at the repository root: `Timeline_Window.md` (original design spec — read
the status note at the top), `OptimizationPlan.md` (historical render-performance plan),
`ARTNET_MAPPING.md`, `idn.md`, `CONTRIBUTING.md`, `Platform_Compatibility.md`.

## NDI SDK

NDI is integrated through a custom native wrapper linked against the NDI 6 SDK. To keep the
repository size manageable and comply with licensing, only the essential build files are
included: headers in `sdk/NDI 6 SDK/Include/`, the linker library in `Libv6/x64/`, and the
runtime DLL in `Bin/x64/`.

## Common problems

- **`npm install` fails in `build-native`** — the C++ toolchain or Python is missing, or the
  NDI `.lib` is not where `binding.gyp` expects it.
- **`npm ci` fails on a version mismatch** — `package.json` and `package-lock.json` were not
  bumped together.
- **App starts but NDI is missing** — the addon failed to load; the app logs it and continues
  without NDI. Run `npm run build-native` to see the real error.

## Next

- [Contributing](Contributing) — branch, PR and licence rules
- [Roadmap](Roadmap) — where help is most useful
