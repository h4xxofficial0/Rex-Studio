<p align="center">
  <img src="assets/icons/rustudio-256.png" width="128" alt="RexStudio icon">
</p>

<h1 align="center">RexStudio</h1>

**A native Linux, Windows, macOS, Android, iOS & Web Roblox Studio, written in Rust.** Open, edit and save
Roblox places, press Play and run them with real Luau, physics, characters
and GUIs, without Wine.

> **RexStudio is an unofficial fork of [rustudio](https://github.com/rustudio-org/rustudio)**, licensed under GPL-3.0. It is not supported by the rustudio developers.
>
> Changes from upstream (December 2026): app name, Android application ID (`com.rexstudio.app`), documents provider authority, and launcher icon.

## Features

- **Editor:** Explorer, Properties, Output, Asset Manager, move/scale/rotate
  tools, native 2D `ScreenGui` editing gizmos, Animation Editor (with Split
  View), terrain brushes, pop-out panels, Command Palette, Auto-Recovery,
  undo/redo, cross-platform Roblox Studio clipboard interop, and Studio's menus
  and shortcuts.
- **Script Editor:** syntax highlighting, Roblox Studio Code Assist
  autocomplete (`Alt+\`), optional Vim mode, and a live Luau Bytecode &
  Native CodeGen inspector.
- **Mobile & Touch:** official native Android and iOS apps plus a touch-ready
  Web UI, with a dedicated Mobile UI, Virtual Cursor (Box & Full-Screen
  Trackpad modes), floating Virtual Keyboard, two-gizmo & pinch-to-scale touch
  editing, and USB/Bluetooth keyboard and mouse support.
- **Files & File Sync:** `.rbxl` / `.rbxlx` places, `.rbxm` / `.rbxmx` models,
  FBX/OBJ import, Rojo/Argon-style project folders (`File > Save as Project Folder…`),
  and live Rojo/Argon File Sync (including in Team Create sessions).
- **Export** — Select one or more objects and choose **File > Export Model and Assets (.zip)**.
  The ZIP contains `model.rbxm`, available media grouped by type, and a
  `manifest.json` mapping properties to files or download errors. The model keeps
  its original asset references. For individual files, right-click an instance
  in Explorer and open **Save / Export**. Media stays in its original format.
- **Play, Multi-Client & Server Authority:** Play / Run with separate server
  and client, **Server & Clients** local multi-client playtesting (`0–8`
  simulated players), **Server Authority** (60 Hz fixed simulation, client
  prediction, rollback, and instance stitching), Device Simulator, remotes,
  physics following Studio's solver, R15/R6 characters, sounds, tweens, 2D and
  3D GUIs, and teleports between places of the same experience.
- **Luau:** the real Luau VM with most of the engine API real games use
  ([what's missing](docs/ENGINE-GAPS.md)).
- **Rendering:** wgpu (Vulkan, Metal, DX12, OpenGL/GLES, WebGPU/WebGL2), with
  lighting, cached local-light shadows, sky, atmosphere, Fire/Smoke/particles,
  materials, meshes, and terrain tuned against Studio. ReShade FX effects run
  over the 3D view in Edit and Play (Window > 3D > ReShade Effects; bring your
  own `.fx` files; desktop with Vulkan, Metal or DX12).
- **Plugins, Addons & Toolbox:** Studio plugins run in the editor (local or
  from the Creator Store, with two-way Roblox cloud plugin sync and Web
  support), a built-in [Addons & Themes](docs/EDITOR-THEMES.md) system (Studio Dark/Light, Catppuccin
  Mocha, One Dark, Rosé Pine, Monokai, High Contrast, Retro 2013, Modern &
  Classic Studio Icon packs, Modern Color Picker, and custom Luau/declarative
  addons), and Toolbox search for the Creator Store and your inventory.
- **Roblox account & Team Create:** open, save and publish places (including
  sub-places), load assets and avatars, use DataStores, and join live Team
  Create with two-way 3D comments (`AnnotationsService`, `C`).
- **AI Assistant & MCP server:** built-in AI Assistant (Roblox Studio Assistant
  and BYOK providers) that loads your own skills from
  `rustudio/skills/<name>/SKILL.md` in your local data folder (on Linux
  `~/.local/share`) the way Studio's Assistant does (turn each on or off, or
  open the folder, from the Assistant's ⋯ menu), plus an MCP server so
  external AI agents can read and edit an open place, run Luau, inspect
  bytecode, capture profiles, upload assets, press Play and send input
  (`rustudio mcp`).
- **Profiler:** MicroProfiler window (`Ctrl+F6`), Pixel Path Inspector (GPU
  passes, 3D ray stack, and 2D GUI inspection), and command-line captures
  ([docs/PROFILING.md](docs/PROFILING.md)).

## Install (Android)

Open **Actions > Android APK > Run workflow**, pick an ABI (`arm64-v8a` for most phones, `armeabi-v7a` for 32-bit ARM), then download the APK from the finished run's artifacts.

### Build from source

You need Rust 1.95 or newer and a GPU with Vulkan or OpenGL (Metal on macOS).
On Debian/Ubuntu, install `pkg-config`, `libasound2-dev`, and `libudev-dev`.

```sh
git clone https://github.com/h4xxofficial0/Rex-Studio
cd Rex-Studio
cargo build --release
./target/release/rustudio --demo # sample scene
./target/release/rustudio my_place.rbxl # open a place
```

- **Linux:** `./install.sh` builds and installs for your user (`--no-build`
  installs an existing `target/release/rustudio`; `--help` for more).
- **macOS:** `tools/macos/bundle.sh` builds `rustudio.app` (`--universal` for
  Apple Silicon + Intel).
- **Android:** `tools/android/build-apk.sh` builds a signed APK using Android
  SDK 35, NDK 27, and JDK 17 (no Gradle required; supports `--arm64`,
  `--arm32`, `--x86_64`, `--universal`).
- **iOS:** `tools/ios/bundle.sh` builds `rustudio-*-ios.ipa` on macOS with
  Xcode and XcodeGen (`--sim` for the iOS Simulator).
- **Web:** see [docs/WEB.md](docs/WEB.md) (`wasi-sdk` + `trunk`).
- **Standalone player:** not included in release downloads; build it with
  `cargo build -p rustudio-player`.

### Studio content

On first launch rustudio downloads Roblox Studio's built-in content (default
characters, player scripts, fonts, textures, sounds; about 60 MB) from
Roblox's CDN. Run `rustudio --install-studio-content` to fetch or update it
ahead of time. If you already have Studio installed (e.g. through
[Vinegar](https://vinegarhq.org), or `RobloxStudio.app` on a Mac), rustudio
can use that instead:

```sh
export RUSTUDIO_STUDIO_DIR=~/.var/app/org.vinegarhq.Vinegar/data/vinegar/versions/version-XXXX
```

## Platforms

The code base targets Linux, Windows, macOS, Android, iOS and Web, as upstream does. The changes listed above are for the Android build.

## Signing in

Everything above works signed out. To open your own places or private
assets, use the account button at the top right and choose **Sign in with
your browser**, or paste your `.ROBLOSECURITY` cookie. On desktop, rustudio
keeps the session in your system keyring (the Keychain on macOS); on hosted
[web.rustudio.org](https://web.rustudio.org), sign in with `.ROBLOSECURITY`
(stored locally in browser storage). See [docs/AUTH.md](docs/AUTH.md) and
[docs/WEB.md](docs/WEB.md).

## Docs

- [WEB.md](docs/WEB.md): browser build (WASM), self-hosting, and `web.rustudio.org` architecture
- [DEVELOPING.md](docs/DEVELOPING.md): workspace layout, command-line options and tests
- [AUTH.md](docs/AUTH.md): Roblox sign-in, session storage, and publishing
- [ENGINE-GAPS.md](docs/ENGINE-GAPS.md): engine API that's still missing
- [TEAMCREATE.md](docs/TEAMCREATE.md): Team Create
- [PROFILING.md](docs/PROFILING.md): profiler captures and the CLI that reads them
- [MATERIALS.md](docs/MATERIALS.md): where material textures come from
- [STUDIO-PANELS.md](docs/STUDIO-PANELS.md): panels and pop-out windows
- [UI-PARITY.md](docs/UI-PARITY.md): how the UI was matched to Studio

## Not affiliated with Roblox

RexStudio is an independent project. It is not made, endorsed or supported
by Roblox Corporation. "Roblox" and "Roblox Studio" are trademarks of Roblox
Corporation.

This repository doesn't redistribute Roblox Studio or its content. Studio's
built-in content is downloaded from Roblox's own CDN onto your machine on
first launch.

## License

Licensed under the [GNU General Public License v3.0](LICENSE) (`GPL-3.0-only`).
Forks and derivative works must remain under GPL-3.0, preserve copyright and
license notices, and clearly state any changes made. Vendored crates in
`vendor/` keep their own licences.
