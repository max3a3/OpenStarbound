# OpenStarbound repository layout

OpenStarbound is an open-source fork of the Starbound 1.4.4 codebase: a C++17 game
engine with a client and a standalone server, built with CMake and vcpkg. This page
orients you in the repository as a whole. The code itself is documented in
[source.md](./source.md).

## What this project is

From [README.md](../README.md): OpenStarbound is derived from the Starbound 1.4.4
source code. It fixes bugs, adds features (Lua asset patching, positional voice
chat, extra Lua syntax, lighting changes, and more) and improves performance. You
still need to own Starbound for the game assets (`packed.pak`); only the code is
open source here.

The project builds two main executables:

- `starbound` - the graphical client (`source/client`).
- `starbound_server` - the standalone dedicated server (`source/server`).

Plus a set of command-line utilities (`source/utility`) and, optionally, Qt-based
GUI tools (`source/json_tool`, `source/mod_uploader`) and tests (`source/test`).

## Directory tree

```
OpenStarbound/
├── .clang-format          # LLVM-based C++ formatting rules
├── .gitattributes        # marks extern/ and lib/ as vendored for GitHub
├── .gitignore
├── README.md             # install + build instructions per platform
├── flake.nix             # Nix flake (client/server apps, dev shell)
├── flake.lock
├── .github/workflows/    # CI (build.yml)
├── assets/               # OpenStarbound's asset patches + data (no packed.pak)
├── attic/                # archived/old material, not built
├── cmake/                # custom Find*.cmake modules used by the build
├── doc/                  # Lua/JSON modding docs and open-source licenses
├── lib/                  # prebuilt third-party libraries per platform
├── nix/                  # Nix packaging (package.nix, launcher.sh)
├── scripts/              # CI, packaging, formatting and IDE helper scripts
├── source/               # all C++ source code and the CMake project
├── toolchains/           # CMake toolchain files (linux-clang, x64-win-llvm)
└── triplets/             # vcpkg custom triplets
```

## Top-level entries

| Entry | Files | Purpose | Details |
| --- | ---: | --- | --- |
| `README.md` | 1 | Player-facing overview, changelog, and per-platform build instructions. | - |
| `source/` | ~1255 | The CMake project and all C++ code: client, server, shared engine, tools, tests. | [source.md](./source.md) |
| `assets/` | ~214 | OpenStarbound's asset overlay in `assets/opensb/` (config patches, fonts, cursors, Lua scripts, UI). Actual game assets come from your Starbound install. | [assets.md](./assets.md) |
| `doc/` | ~134 | Modding documentation: Lua API reference (`doc/lua`), JSON asset schema (`doc/json`), embedded-asset notes, and third-party licenses. | [doc.md](./doc.md) |
| `lib/` | ~149 | Prebuilt third-party binaries and headers for `linux`, `osx` and `windows` (Steam API, Discord SDK, crypto libs). | [lib.md](./lib.md) |
| `cmake/` | ~12 | Custom CMake find modules (`FindSDL2`, `FindLua52`, `FindSteamApi`, `FindDiscordApi`, `GetGitRevisionDescription`, `TargetArch`, ...). | [cmake.md](./cmake.md) |
| `triplets/` | 8 | vcpkg triplet files (`x64-linux-mixed`, `arm64-osx-mixed`, `x64-windows-mixed-md`, ...) tuned for this project. | [triplets.md](./triplets.md) |
| `toolchains/` | 2 | CMake toolchain files for cross/alternate compilers. | [toolchains.md](./toolchains.md) |
| `scripts/` | ~52 | Build/CI assembly, distribution packaging (`inno`), IDE configs, git hooks, formatting. | [scripts.md](./scripts.md) |
| `nix/` | 2 | `package.nix` (the Nix derivation) and `launcher.sh`. | [nix.md](./nix.md) |
| `attic/` | ~17 | Material kept for reference but not part of the build: an old GitLab CI config and `HoboSabien.sfd` (a font source). | [attic.md](./attic.md) |
| `.github/` | 1 | GitHub Actions workflow `workflows/build.yml`. | [github.md](./github.md) |
| `flake.nix` / `flake.lock` | 2 | Nix flake entry point exposing `openstarbound` package, `client`/`server` apps and a dev shell. | [nix.md](./nix.md) |
| `.clang-format` | 1 | Formatting rules: LLVM base, 2-space indent, column limit 0, `PointerAlignment: Left`. | - |
| `.gitattributes` | 1 | Marks `source/extern/**` and `lib/**` as vendored for language statistics. | - |
| `.gitignore` | 1 | Ignores build outputs (`build/`, `dist/`, `out/`), vcpkg installs, and local assets/mods. | - |

## How the build is invoked

The CMake project lives in `source/`, not at the repository root. From `source/`:

```sh
cmake --preset=linux-release
cmake --build --preset=linux-release
```

Presets are defined in [source/CMakePresets.json](../source/CMakePresets.json)
(`windows-release`, `linux-release`, `linux-release-clang`, `linux-arm-release`,
`macos-release`, `macos-arm-release`, and CI variants). Each preset:

- sets the vcpkg toolchain via `$env{VCPKG_ROOT}`,
- points `VCPKG_OVERLAY_TRIPLETS` at the top-level `triplets/`,
- uses a project triplet such as `x64-linux-mixed`,
- configures `RelWithDebInfo` (or `Release` on macOS) with Ninja.

Dependencies are declared in [source/vcpkg.json](../source/vcpkg.json) (SDL3,
imgui, freetype, zlib-ng, cpr, opus, re2, zstd, and allocators like jemalloc or
mimalloc). Binaries are written to `dist/` at the repository root. The README
explains that you then copy the runtime libraries from `lib/<platform>/` and a
`sbinit.config` into `dist/` (or run an assembly script under `scripts/ci/`).

The project also has a Nix path: `nix build` / `nix run` via `flake.nix`, described
in [nix.md](./nix.md).

## Where do I start?

New to the codebase? A reasonable reading order:

1. [README.md](../README.md) - what the project is and how to build it.
2. [source/CMakeLists.txt](../source/CMakeLists.txt) - discovers the platform and
   compiler, then wires up every module. The `add_subdirectory(...)` calls at the
   bottom show the module order.
3. [source.md](./source.md) - the module-by-module tour of `source/`.
4. [source/game/StarRoot.hpp](../source/game/StarRoot.hpp) - the `Root` singleton
   that owns assets, configuration and all the game databases.
5. [source/client/StarClientApplication.cpp](../source/client/StarClientApplication.cpp)
   and [source/server/main.cpp](../source/server/main.cpp) - the two entry points.
6. [doc/](./doc.md) - if you are writing mods rather than engine code.

To build, follow the platform section in the README and use the matching CMake
preset. To run tests, configure with `BUILD_TESTING=ON` (the presets set it) and
run `ctest` from the build directory, or build the `core_tests` and `game_tests`
targets directly.
