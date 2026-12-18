# CMake configuration (`cmake/`)

`cmake/` holds the project's custom CMake modules: `Find*` modules for
dependencies that CMake or vcpkg do not resolve on their own, plus a few helpers
for version stamping, architecture detection and vendored imgui. The repository
has no top-level `CMakeLists.txt`; the real project root is
`source/CMakeLists.txt`, which adds this directory to `CMAKE_MODULE_PATH`
(`set(CMAKE_MODULE_PATH ${PROJECT_SOURCE_DIR}/../cmake)`).

## Helper modules

### `GetGitRevisionDescription.cmake`

Included by `source/CMakeLists.txt` when `STAR_SOURCE_IDENTIFIER` is not already
defined, to stamp the build with the current git revision. It defines:

- `get_git_head_revision(<refspecvar> <hashvar> [args...])` – walks up from the
  current source dir to find `.git` (including submodule `gitdir:` indirection),
  copies `HEAD` into the build tree, and expands
  `GetGitRevisionDescription.cmake.in` (`grabRef.cmake`) to resolve the ref and
  hash.
- `git_describe(<var> [args...])` – runs `git describe <hash> ...` and appends a
  failure suffix if it fails.
- `git_get_exact_tag(<var> [args...])` – `git describe --exact-match`.

The result becomes `STAR_SOURCE_IDENTIFIER`, substituted into
`source/core/StarVersion.cpp.in` as `StarSourceIdentifierString`. Header notes it
is by Ryan Pavlik, Iowa State University, under the Boost Software License 1.0.

### `TargetArch.cmake`

Defines `target_architecture(<output_var>)`, based on Qt 5's processor detection
code. On macOS it maps `CMAKE_OSX_ARCHITECTURES` (`x86_64`, `arm64`) directly. On
other platforms it writes a small C file full of `#error cmake_ARCH <arch>`
branches and compiles it with `try_run`, parsing the architecture out of the
compiler error output. It handles ARM (v5/v6/v7), arm64, i386, x86_64 and ia64.
Included by `source/CMakeLists.txt` to set `STAR_ARCHITECTURE`.

### `VendorImgui.cmake`

Included only when `STAR_USE_VENDORED_IMGUI` is `ON`. It requires SDL3, builds a
static `imgui` library from `source/extern/imgui/` (core, draw, tables, widgets,
demo, plus the SDL3 and OpenGL3 backends), links SDL3 publicly, adds the imgui
include directories, and appends `imgui` to `STAR_EXT_LIBS`. By default the build
instead uses the vcpkg `imgui::imgui` package.

## `Find*` modules

| Module | Purpose | Used today? |
| --- | --- | --- |
| `FindPkgMacros.cmake` | Shared macros for OGRE-style Find modules | Indirectly, via `FindDirectX` |
| `FindGLEW.cmake` | Locate GLEW headers/library | Yes, `find_package(GLEW REQUIRED)` when building the GUI |
| `FindOggVorbis.cmake` | Locate Ogg, Vorbis and VorbisFile | Yes, `find_package(OggVorbis REQUIRED)` |
| `FindSteamApi.cmake` | Locate Steam API headers/library | Only with `STAR_ENABLE_STEAM_INTEGRATION` |
| `FindDiscordApi.cmake` | Locate the Discord Game SDK | Only with `STAR_ENABLE_DISCORD_INTEGRATION` |
| `FindSDL2.cmake` | Locate SDL2 | No; the build now uses SDL3 from vcpkg |
| `FindLua52.cmake` | Locate Lua 5.2 | No; Lua is vendored in `source/extern/lua` |
| `FindDirectX.cmake` | Locate the legacy DirectX SDK | No; it is not referenced by the current build |

### `FindPkgMacros.cmake`

A set of public-domain macros from the OGRE build system, meant to be included by
other Find modules. Macros: `findpkg_begin`, `pkg_message`, `getenv_path`,
`create_search_paths`, `clear_if_changed`, `use_pkgconfig`, `make_library_set`,
`get_debug_names`, `add_parent_dir`, `findpkg_finish` and `findpkg_framework`.
It standardises printing, cache invalidation when a prefix path changes,
release/debug library pairing, and final `<PREFIX>_FOUND`,
`<PREFIX>_INCLUDE_DIRS`, `<PREFIX>_LIBRARIES` variables. `FindDirectX.cmake`
includes it.

### `FindGLEW.cmake`

NVIDIA-authored (MIT license text in the file). Searches for `GL/glew.h` and a
GLEW library, with different default paths on Windows and Unix, and sets
`GLEW_FOUND`, `GLEW_INCLUDE_DIR` and `GLEW_LIBRARY`. `source/CMakeLists.txt`
includes `${GLEW_INCLUDE_DIR}` and links `${OPENGL_LIBRARY}` together with
GLEW when `STAR_BUILD_GUI` is on.

### `FindOggVorbis.cmake`

By Richard Laerkaeng, BSD-licensed. Finds `vorbis/vorbisfile.h`, `ogg/ogg.h`,
and the `ogg`, `vorbis` and `vorbisfile` libraries. Sets `OGGVORBIS_FOUND`,
`OGGVORBIS_LIBRARIES`, and the individual `OGG_LIBRARY`, `VORBIS_LIBRARY`,
`VORBISFILE_LIBRARY`, `OGG_INCLUDE_DIR`, `VORBIS_INCLUDE_DIR` variables that
`source/CMakeLists.txt` consumes.

### `FindSteamApi.cmake`

Defines `STEAM_API_LIBRARY` (searching `libsteam_api`, `steam_api`,
`steam_api64`) and `STEAM_API_INCLUDE_DIR` (for `steam/steam_api.h`). Both are
marked advanced. The platform `lib/` directories are put on the search paths by
the presets.

### `FindDiscordApi.cmake`

Defines `DISCORD_API_LIBRARY`, searching `discord_game_sdk` and
`libdiscord_game_sdk`, and marks it advanced.

### Legacy modules

- **`FindSDL2.cmake`** – Kitware/BSD-licensed SDL2 finder. Handles `SDL2main`,
  Apple frameworks, threads and MinGW, and defines `SDL2_LIBRARY`,
  `SDL2_INCLUDE_DIR` and `SDL2_FOUND`. The project now uses SDL3, so it is not
  called.
- **`FindLua52.cmake`** – Kitware/BSD-licensed Lua finder (`lua52`, `lua5.2`,
  `lua-5.2`, `lua`), producing `LUA_LIBRARIES`, `LUA_INCLUDE_DIR` and
  `LUA_VERSION_STRING`. The engine builds its own Lua from `source/extern/lua`
  instead.
- **`FindDirectX.cmake`** – OGRE-derived public-domain finder for the Windows
  DirectX SDK (`DXSDK_DIR` and common install paths). It looks for d3d9, d3dx9,
  dxerr, dxguid, dinput8, xinput, dxgi, d3dcompiler, and optionally D3D10.1 and
  D3D11 components. It depends on `FindPkgMacros.cmake`. Nothing in the current
  CMake files calls `find_package(DirectX)`.

## Root build files elsewhere

### `source/CMakeLists.txt`

The project entry point (minimum CMake 3.23, `project(starbound)`). Its major
jobs:

1. **Compiler launcher** – prefers `sccache`, then `ccache`; when ccache is in
   use it disables precompiled headers (`STAR_PRECOMPILED_HEADERS`), otherwise
   enables them.
2. **Environment detection** – sets `STAR_SOURCE_IDENTIFIER` (git),
   `STAR_ARCHITECTURE`, `STAR_LITTLE_ENDIAN`, `STAR_SYSTEM` (windows, macos,
   linux, freebsd, netbsd, haiku, unix), `STAR_SYSTEM_FAMILY` and `STAR_COMPILER`
   (gnu, clang, msvc). Each is turned into `-DSTAR_*` preprocessor definitions
   through the local `SET_FLAG` function.
3. **Options** – `STAR_BUILD_GUI` (ON), `STAR_BUILD_QT_TOOLS` (OFF),
   `STAR_ENABLE_STEAM_INTEGRATION` / `STAR_ENABLE_DISCORD_INTEGRATION` (OFF),
   `STAR_LUA_APICHECK`, `STAR_USE_JEMALLOC` / `STAR_USE_MIMALLOC` /
   `STAR_USE_RPMALLOC`, `STAR_USE_VENDORED_IMGUI`, `BUILD_TESTING`, and
   compiler-specific options such as `STAR_ENABLE_STATIC_LIBGCC_LIBSTDCXX` and
   `STAR_ENABLE_STATIC_MSVC_RUNTIME`.
4. **Compiler flags** – per-compiler and per-configuration flags for the custom
   `Debug`, `RelWithAsserts`, `RelWithDebInfo` and `Release` configuration types.
5. **Dependencies** – `PkgConfig`, imgui (vcpkg or vendored), optional jemalloc/
   mimalloc, zlib-ng, PNG, Freetype, cpr, OggVorbis, zstd, Opus, re2, optional
   Wayland, cpptrace, and (GUI only) SDL3, OpenGL, GLEW, Steam and Discord.
6. **Output layout** – all binaries go to `../dist` (next to the repo root).
7. **Subdirectories** – `extern`, `core`, `base`, `platform`, `game`, optional
   `test`, `server`, `utility`, then (GUI) `application`, `rendering`,
   `windowing`, `frontend`, `client`, and optional `json_tool`/`mod_uploader`.

### `source/CMakePresets.json`

Defines the supported build configurations. The hidden `base` preset uses Ninja,
the vcpkg toolchain from `VCPKG_ROOT`, C++17, `BUILD_TESTING=ON`, Steam and
Discord integration on, and `VCPKG_OVERLAY_TRIPLETS` pointing at
`../triplets`. Configure presets:

| Preset | Platform / compiler | Notable settings |
| --- | --- | --- |
| `windows-release` | Windows x64, clang | RelWithDebInfo, `x64-windows-mixed-md-clang` triplet, rpmalloc |
| `windows-release-ci` | Same, CI LLVM paths | no vendor settings |
| `windows-release-VS2022` | Visual Studio 17 2022 | multi-config |
| `linux-release` | Linux x64, GCC | `x64-linux-mixed`, jemalloc |
| `linux-arm-release` | Linux arm64 | `arm64-linux-mixed`, Steam/Discord off |
| `linux-release-clang` | Linux x64, clang | `x64-linux-mixed-clang` |
| `linux-arm-release-clang` | Linux arm64, clang | `arm64-linux-mixed-clang` |
| `macos-release` | macOS x64 | `x64-osx-mixed`, Discord off |
| `macos-arm-release` | macOS arm64 | `arm64-osx-mixed` |

Matching `buildPresets` exist, and `testPresets` run tests filtered to the
`NoAssets` label (so only asset-independent tests run in CI). For the overlay
triplets see [triplets](./triplets.md); for the toolchain files see
[toolchains](./toolchains.md).

### `source/vcpkg.json` and `vcpkg-configuration.json`

`vcpkg.json` lists the manifest dependencies: glew, SDL3 (with wayland/x11/alsa/
ibus/dbus features on Linux), cpptrace (non-Windows), libvorbis, zlib-ng,
freetype, libpng, opus, zstd, mimalloc, jemalloc (Linux), re2, abseil, imgui
(SDL3/OpenGL3/Freetype bindings) and cpr (>= 1.10.5, with SSL).
`vcpkg-configuration.json` pins the default registry to a specific vcpkg git
baseline commit.

### Subdirectory `CMakeLists.txt` files and main targets

The build is organised as object libraries that executables link together via
`$<TARGET_OBJECTS:...>`:

| Directory | Target(s) | Role |
| --- | --- | --- |
| `source/extern` | `star_extern` (OBJECT) | Vendored Lua, fmt, xxHash, curve25519, c-emoji, optional rpmalloc |
| `source/core` | `star_core` (OBJECT) | Platform/utility layer; also generates `StarVersion.cpp` |
| `source/base` | `star_base` (OBJECT) | Assets, configuration, audio mixer, world geometry |
| `source/platform` | none | Interface headers for platform services |
| `source/game` | `star_game` (OBJECT) | Core game logic shared by client and server |
| `source/application` | `star_application` (OBJECT) | SDL application/renderer plus Steam/Discord services |
| `source/rendering` | `star_rendering` (OBJECT) | Rendering code independent of widgets |
| `source/windowing` | `star_windowing` (OBJECT) | GUI panes and widgets |
| `source/frontend` | `star_frontend` (OBJECT) | Client interface code |
| `source/client` | `starbound` (executable) | Game client |
| `source/server` | `starbound_server` (executable) | Standalone server |
| `source/utility` | `asset_packer`, `asset_unpacker`, `btree_repacker`, `dump_versioned_json`, `make_versioned_json` | Command-line tools; several more targets are commented out |
| `source/test` | `core_tests`, `game_tests` | GoogleTest suites (only with `BUILD_TESTING`) |
| `source/json_tool` | `json_tool` | Qt GUI JSON editor (only with `STAR_BUILD_QT_TOOLS`) |
| `source/mod_uploader` | `mod_uploader` | Qt + Steam GUI uploader (Qt tools + Steam integration) |

### Configuring a build

From `source/` (per the README): set `VCPKG_ROOT`, then run a preset, e.g.
`cmake --preset=linux-release` followed by `cmake --build --preset=linux-release`.
Binaries land in `dist/`; copy the platform libraries from `lib/` and an
`sbinit.config` there, or run `scripts/ci/<platform>/assemble.*` to build a
distribution. See [scripts](./scripts.md).
