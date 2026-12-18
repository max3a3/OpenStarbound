# Bundled libraries (`lib/`)

`lib/` contains prebuilt third-party binaries and headers that the build and the
release assembly scripts consume. It is laid out per platform. Source-vendored
libraries (Lua, fmt, xxHash, …) live separately in `source/extern/`; see
[source](./source.md) for those.

There are no `LICENSE` or `README` files anywhere under `lib/`. The repository's
central third-party notice file is `doc/OPENSOURCE.md`; it covers many of the
open-source dependencies but does not mention Steam, Discord or OpenSSL.

## Layout

| Directory | Contents | Consumer |
| --- | --- | --- |
| `lib/linux/` | Steam headers, `libsteam_api.so`, `libdiscord_game_sdk.so`, `libcrypto.a` | Linux presets, `scripts/ci/linux/assemble.sh` |
| `lib/osx/` | Steam headers, universal `libsteam_api.dylib`, per-arch Discord dylibs | macOS presets, CI "Copy Libraries" steps |
| `lib/windows/` | Steam headers, `steam_api64.dll`/`.lib`, Discord DLL/import lib, C99/MSVC compatibility headers | Windows presets, `scripts/ci/windows/post_build.bat` |

## Steamworks SDK

Each platform's `include/steam/` directory holds the same 45 files: the public
Steamworks headers (`steam_api.h`, `steam_gameserver.h`, `steamnetworkingtypes.h`,
the `isteam*.h` interfaces, `matchmakingtypes.h`, `steam_api_common.h`,
`steamtypes.h`, …) plus `steam_api.json`, a machine-readable description of the
API's callbacks and structs. `steam_api.h` is byte-identical across the three
platforms (same MD5), so the headers are a single SDK snapshot duplicated per
platform.

The Steam SDK version is not recorded anywhere in the repository. Interface
version strings compiled into the Linux shared library (for example
`STEAMUGC_INTERFACE_VERSION018` and `STEAMUSERSTATS_INTERFACE_VERSION012`) are
the only version clues.

Runtime binaries:

| Platform | Files | Notes |
| --- | --- | --- |
| Linux | `libsteam_api.so` | ELF x86-64 shared object |
| macOS | `libsteam_api.dylib` | Universal Mach-O: i386, x86_64 and arm64 |
| Windows | `steam_api64.dll`, `steam_api64.lib` | x64 DLL and import library |

CMake locates these through [FindSteamApi.cmake](./cmake.md)
(`find_library(NAMES libsteam_api steam_api steam_api64)` and
`find_path(steam/steam_api.h)`), with `CMAKE_INCLUDE_PATH`/`CMAKE_LIBRARY_PATH`
pointed at the platform directory by `source/CMakePresets.json`. Steam support is
gated by the `STAR_ENABLE_STEAM_INTEGRATION` option (default `OFF`, enabled in the
presets). When enabled, `source/application/` compiles the Steam desktop,
statistics and user-generated-content services, and `mod_uploader` links the
Steam API directly.

## Discord Game SDK

| Platform | Files |
| --- | --- |
| Linux | `libdiscord_game_sdk.so` |
| macOS | `osx/x64/discord_game_sdk.dylib`, `osx/arm64/discord_game_sdk.dylib` |
| Windows | `discord_game_sdk.dll`, `discord_game_sdk.lib` |

The SDK is located by [FindDiscordApi.cmake](./cmake.md)
(`find_library(NAMES discord_game_sdk libdiscord_game_sdk)`). The project does
not ship SDK headers here; its own interface declarations live in
`source/application/discord/` (for example `ffi.h`), which are compiled when
`STAR_ENABLE_DISCORD_INTEGRATION` is on. The `macos-release` preset explicitly
turns Discord integration off, while the Linux and Windows presets inherit it
enabled.

`scripts/ci/linux/assemble.sh` copies `lib/linux/libdiscord_game_sdk.so` into the
client distribution. On macOS, the CI "Copy Libraries" step copies
`lib/osx/<arch>/*.dylib` into `dist/` before `scripts/ci/macos/assemble.sh`
bundles `dist/*.dylib`. On Windows, `post_build.bat` copies every
`lib/windows/*.dll` into `dist/`, and `scripts/ci/windows/files_client.txt`
additionally names `discord_game_sdk.dll`.

No Discord SDK version is recorded in the repository, and there is no license
text for it under `lib/`.

## OpenSSL (`libcrypto.a`)

`lib/linux/libcrypto.a` is a ~4 MB static archive of OpenSSL crypto objects
(`cryptlib.o`, `sha256.o`, `md5_dgst.o`, …). It is present only for Linux. I
found no reference to it in the CMake files, presets or assembly scripts, so its
exact role in the build is unclear; it may be a leftover or a transitive
requirement of the Steam runtime library.

## Windows compatibility headers

`lib/windows/include/` contains, besides Steam's headers:

| File | Purpose |
| --- | --- |
| `C99/stdbool.h` | Provides `_Bool`/`bool`/`true`/`false` for MSVC, which lacks them in C mode |
| `C99/stdint.h` | ISO C99 integer types for older MSVC (Alexander Chemeris' implementation, BSD-style license text in the file) |
| `strings.h` | Supplies `ffs`, `ffsl`, `ffsll` for MSVC (via `_BitScanForward`) and maps them to builtins elsewhere |
| `windows_extra.h` | Tiny header that includes `<errno.h>` for MSVC compatibility |

These are picked up because the Windows preset adds `lib/windows/include` to
`CMAKE_INCLUDE_PATH`.

## Source-vendored third-party code

Not under `lib/`, but worth noting for a complete inventory: `source/extern/`
holds the libraries compiled directly into the engine, including Lua, `fmt`,
xxHash, curve25519/Ed25519, `c-emoji`, `tinyformat`, `fast_float` and rpmalloc.
They are built as the `star_extern` object library. Licensing for several of
them (Lua MIT, xxHash BSD, tinyformat Boost) is reproduced in `doc/OPENSOURCE.md`.
