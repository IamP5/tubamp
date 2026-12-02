# tubamp

A guitar amp plugin for Logic Pro that plays neural captures of real amplifiers through a signal chain you build yourself.

![The tubamp editor: a split chain with an amp in each lane, and the panel of the selected amp](docs/readme/editor-dual-rig.png)

[Website](https://tubamp.vercel.app) · [Try the editor in your browser](https://tubamp.vercel.app/demo/index.html) · [Download the latest release](https://github.com/IamP5/tubamp/releases/latest)

## What it is

tubamp is an Audio Unit effect for Logic Pro on macOS, in the spirit of ToneX, HX Stomp, and Kemper. You plug in a guitar, and tubamp plays it through a capture of a real amplifier. A capture is a small neural network trained on recordings of one amp, in the open Neural Amp Modeler (NAM) format. A cabinet impulse response (IR) adds the speaker, and gate, compressor, drive, EQ, modulation, delay, and reverb blocks go around the amp in any order you choose.

The plugin searches and downloads captures from the TONE3000 catalog. Its editor is a React app that runs inside the plugin window.

## Technical highlights

- **Engine swaps that are safe on the audio thread.** The message thread builds a NAM model or a convolver completely (file IO, allocation, prewarm). It then hands the engine to the audio thread through an atomic exchange, with no lock. Retired engines go back to the message thread to be destroyed. An audible swap fades out over 25 ms, swaps in silence, and fades in over 25 ms, so a model change never clicks (`src/dsp/EngineHandoff.h`, `src/dsp/SwapFade.h`).
- **Resampling around the model.** A capture runs at its native sample rate whatever rate the host uses. The engine wraps the model in a Lanczos resampler pair and reports the measured latency to the host (`src/dsp/NamEngine.cpp`).
- **Hosting third-party Audio Units.** Three FX slots load AUv2 effects through JUCE's `AudioPluginFormatManager`. Each hosted plugin's state is saved inside the Logic project and is kept intact on a machine that does not have that plugin (`src/dsp/FxHost.cpp`, `docs/AU-SLOTS.md`).
- **OAuth 2.0 with PKCE.** Sign-in to TONE3000 opens the system browser and receives the code on a loopback redirect. The C++ client exchanges the code with an S256 PKCE verifier (`src/library/Tone3000Client.cpp`).
- **A web UI inside a native plugin.** Vite builds the React 19 and TypeScript editor at configure time. CMake zips the build into the binary, and a `juce::WebBrowserComponent` loads it from a resource provider. A mock bridge runs the same editor in a normal browser, which is how the website demo works (`src/WebEditor.cpp`, `docs/REACT-UI.md`).
- **Tests and a release pipeline.** Every pull request builds arm64 and x86_64 installers in GitHub Actions and runs a headless smoke test that drives the real processor with a real model. The workflow then installs the arm64 package and validates it with `auval`. The in-plugin updater checks an ECDSA P-256 signature before it installs a release, and its disk tests kill the update process at fault points to check that a half-finished update recovers (`.github/workflows/`, `src/update/README.md`).

### How an engine swap works

![Sequence diagram: the message thread builds an engine and stages it with an atomic exchange, the audio thread picks it up at the top of a block, fades out over 25 ms, swaps on a silent sample, and fades in over 25 ms, then the message thread destroys the old engine](docs/readme/engine-swap.svg)

The diagram source is [`docs/readme/engine-swap.mmd`](docs/readme/engine-swap.mmd), rendered with [Pele](https://pele.run).

## Tech stack

- C++20, JUCE 8, NeuralAmpModelerCore v0.5.4 with Eigen and AudioDSPTools, CMake.
- Editor: React 19, TypeScript, Vite, zustand, Motion.
- Website: Next.js 16 on Vercel (`site/`).
- CI and releases: GitHub Actions on macOS runners, Node release scripts (`scripts/release/`), `.pkg` installers.

## Signal chain

Blocks can be reordered, removed, and re-added. Chain order is state, not a parameter. The default order is:

```
Input Trim → Gate → Comp → Drive → [NAM MODEL] → Cab IR → EQ → Mod → Delay → Reverb → Output
```

Three **FX slots** are not in the default order. Add one anywhere in the chain and load a third-party AudioUnit effect into it.

## Features

- **NAM engine**: NeuralAmpModelerCore v0.5.4 with the A2 fast path enabled
  (`NAM_ENABLE_A2_FAST`). Loads A1, A2, slimmable-container and LSTM `.nam` files;
  automatic resampling when the host rate differs from the model's native rate;
  optional loudness normalization to −18 dB from model metadata. Models swap without
  a click (25 ms out, swap in silence, 25 ms in).
- **Cab IRs** load and sit at the same level as in the TONE3000 plugin: unit-energy
  normalization, a −18 dB pad for cabinets and none for rooms, true stereo for stereo
  IRs wherever the path stays stereo, zero latency, and a dry/wet mix
  (`docs/NAM-IR.md`). The amp and the cab can each be placed twice, so a split chain
  can run a dual rig: an amp and a cab, each with its own capture and IR, in both
  lanes (`docs/SPLIT.md`).
- **Split paths**: one fork per chain, with two lanes between a splitter (copy, L/R or
  crossover) and a mixer, and a one-click dual-amp stereo rig (`docs/SPLIT.md`).
- **Sessions carry their files**: the loaded model and IR are saved inside the
  project, so it opens on a machine that does not have them; a file that cannot be
  found is reported as missing instead of silently dropped.
- **TONE3000**: search and browse the catalog in the plugin (OAuth 2.0 + PKCE,
  A2-first: `architecture=2`), load a tone with one click, and keep the creator's
  credit with every downloaded file.
  The TONE3000 key is built in, so there is nothing to configure: sign in with a
  TONE3000 account and browse. Manual `.nam`/IR import works with no account.
- **FX slots**: three blocks that host your own AudioUnit effects (AUv2, effects
  only) anywhere in the chain. The slot menu never instantiates a plugin to build
  itself. Each slot is saved with the project, including the hosted plugin's own
  settings, and is preserved intact when you open the project on a machine that does
  not have the plugin. Each slot's bypass is automatable; the hosted plugin's own
  parameters are not (design notes: `docs/AU-SLOTS.md`).
- **Presets**: JSON presets with model + IR references, favorites, tags,
  and true A/B compare slots.

## Build (macOS)

Requires Xcode, CMake ≥ 3.24, and Node ≥ 20 (the editor is a Vite/React SPA
hosted in a `WebBrowserComponent`; the configure step runs `npm ci` +
`npm run build` in `ui/` and bakes the result into the binary).

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES=arm64
cmake --build build --target tubamp_AU -j 8
```

The AU is auto-copied to `~/Library/Audio/Plug-Ins/Components/tubamp.component`
unless you configure with `-DTUBAMP_COPY_AFTER_BUILD=OFF`.
Then:

```sh
codesign --force --deep --sign - ~/Library/Audio/Plug-Ins/Components/tubamp.component
killall -9 AudioComponentRegistrar   # force Logic to rescan
auval -v aufx Tamp Tuba              # validate
```

Open Logic Pro → insert **Audio Units → t0audio → tubamp** on an audio track.
A Standalone app target (`tubamp_Standalone`) is also available for quick testing.

### Editor (web UI)

The editor lives in `ui/`. See `docs/REACT-UI.md`.

```sh
cd ui && npm install
npm run dev        # mock bridge in a normal browser, http://localhost:5173
npm run typecheck && npm run lint && npm run build
```

Iterating on the UI against a *running* plugin instead of the mock bridge:

```sh
cmake -B build-dev -DTUBAMP_BUNDLED_UI=OFF   # no Node at build time; loads the dev server
cmake --build build-dev -j
cd ui && npm run dev                          # port 5173 is pinned on both sides
```

A dev build is not copied into `~/Library/Audio/Plug-Ins/Components`, because it would
overwrite the installed shipping plugin with one that shows a WebKit error page
whenever Vite is not running. Load `build-dev/.../tubamp.component` explicitly, or
run the Standalone target from that build tree.

`TUBAMP_BUNDLED_UI=ON` (the default) is the shipping path: the built `ui/dist`
is zipped into the binary and served from `juce://juce.backend/`, and the plugin
*is* installed after each build.

The two concerns are separate options. `TUBAMP_BUNDLED_UI` controls whether npm
runs and the bundle is baked in; `TUBAMP_WEBUI_DEV` controls where the editor
loads its HTML from and defaults to the complement of the former. Setting both
off (`-DTUBAMP_BUNDLED_UI=OFF -DTUBAMP_WEBUI_DEV=OFF`) builds without Node and
shows the "UI bundle missing" page instead of pointing at an absent dev server.

## Releasing

A push to `main` that contains a `feat`, `fix`, `perf`, or breaking Conventional
Commit publishes a GitHub Release with an Apple Silicon and an Intel `.pkg`
installer. Each installer installs for the current user only: it puts
`tubamp.component` in `~/Library/Audio/Plug-Ins/Components` and asks for no
password. The version comes from the commit messages and git tags. See
`docs/RELEASING.md` for the commit convention, reruns, the in-plugin update
keys, and how to build an installer locally
(`scripts/release/build-installer.sh`).

## If an update goes wrong

When tubamp updates itself, it keeps the version you had before in
`~/Library/Audio/Plug-Ins/.tubamp/previous/tubamp.component`, exactly as it was
on disk. Logic never loads that copy, because it is outside the folders that
Logic scans.

If tubamp is missing from Logic after an update, or Logic says it failed
validation:

1. Quit Logic and start it again. Logic validates a new version once, at the
   first start after the update.
2. If tubamp is still missing, open **Logic Pro** > **Settings** >
   **Plug-in Manager**, select tubamp, and click **Reset & Rescan Selection**.
3. If tubamp still fails, quit Logic and put the previous version back. This
   command moves the new version to the Trash and the previous one into place:

	```sh
	mv ~/Library/Audio/Plug-Ins/Components/tubamp.component ~/.Trash/tubamp-update-"$(date +%s)".component &&
		mv ~/Library/Audio/Plug-Ins/.tubamp/previous/tubamp.component ~/Library/Audio/Plug-Ins/Components/
	```

4. Start Logic. It validates the previous version and lists it again.

tubamp offers the update again after the restore. To stop that, turn off
**Check for updates automatically** in tubamp's Settings, and install a later
release from the release page when one is out.

## Library layout

```
~/Library/Application Support/tubamp/
  models/    *.nam captures
  irs/       *.wav impulse responses
  presets/   *.json presets
```

## Licenses

- JUCE 8 (Starter/AGPL terms apply to distribution)
- NeuralAmpModelerCore — MIT © Steven Atkinson
- Geist Sans / Geist Mono — SIL Open Font License 1.1 © Vercel
  (`ui/src/theme/fonts/OFL.txt`)
- React, Vite, Motion, zustand — MIT
- TONE3000 API usage subject to the TONE3000 API Terms of Service
  (per-user downloads only, no bulk/scraping, "Powered by TONE3000" attribution).
