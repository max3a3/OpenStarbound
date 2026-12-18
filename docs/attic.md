# The attic

`attic/` holds retired material that is kept for reference but is not part of the
current build. Nothing in the active build, CMake presets, GitHub workflow or
docs references it. It contains an old GitLab CI pipeline and a font source file.

```
attic/
├── HoboSabien.sfd
└── gitlab-ci/
    ├── assemble.sh
    ├── repack_steamfree.sh
    ├── linux/
    ├── macos/
    └── windows/
```

## `HoboSabien.sfd`

A FontForge **Spline Font Database** (301,817 bytes, version 3.2) for the "Hobo
Sabien" font. It is a source file, not a compiled font: it is the editable glyph
source from which a font would be generated. It is the most recently touched
file in the attic (`git log` shows a 2026-07-07 commit, "update
HoboSabien.sfd").

Why it is kept: font sources are hard to recreate, and this is the only copy of
the glyph outlines in the repository.

## `gitlab-ci/`

The old continuous-integration setup from before the project moved to GitHub
Actions. It is written for Starbound-era binary names (`starbound.exe`,
`mod_uploader.exe`, `planet_mapgen`, `core_tests`, `game_tests`) and for an
older CMake configuration (`STAR_BUILD_QT_TOOLS`, Qt 5.7, macOS deployment
target 10.9, Visual Studio 2022 `v143`). The current workflow lives in
`.github/workflows/build.yml`; see [github.md](./github.md).

### Packaging scripts

**`assemble.sh`** (84 lines) builds the old distribution layout. It:

- Packs `assets/packed` with `asset_packer` into
  `client_distribution/assets/packed.pak`, copies `assets/user`, `tiled/packed`
  and `doc`.
- Creates a `mods/` directory with a `mods_go_here` placeholder.
- Copies Windows binaries and Qt plugin folders into `win64/`, the macOS app
  bundle plus dylibs into `osx/`, and Linux binaries, `.so` files and run
  scripts into `linux/`.
- Builds a separate `server_distribution` with packed assets and server
  binaries for `win64/` and `linux/`.

**`repack_steamfree.sh`** (42 lines) then splits the distributions into
per-platform, Steam-free folders: `client_win64`, `client_linux`, `client_macos`,
`server_win64`, `server_linux`.

### `linux/`

| File | Purpose |
| --- | --- |
| `build.sh` | Configure with CMake Release, static libgcc/libstdc++, jemalloc and Steam enabled, include/library paths under `lib/linux`, then `make -j2`; rename `dist` to `linux_binaries` and copy `lib/linux/*.so` |
| `run-client.sh` | `cd` to the script directory and launch `./starbound` with the local directory on `LD_LIBRARY_PATH` |
| `run-server.sh` | Try a list of terminal emulators (`x-terminal-emulator`, `konsole`, `gnome-terminal.wrapper`, `xfce4-terminal.wrapper`, `xterm`, ...) until one runs `./starbound_server` |
| `sbinit.config` | Asset directories `../assets/` and `../mods/`, storage `../storage/` |
| `test.sh` | Copy `sbinit.config` and run `core_tests` and `game_tests` |

### `macos/`

| File | Purpose |
| --- | --- |
| `build.sh` | CMake Release, jemalloc off, Steam and Discord on, `lib/osx` paths, sysroot `/`, deployment target 10.9, then `make -j2`; rename `dist` to `macos_binaries` and copy dylibs |
| `run-server.sh` | AppleScript that opens Terminal and runs `starbound_server` |
| `sbinit.config` | Same asset/mod/storage layout as Linux |
| `test.sh` | Copy `sbinit.config`, run `core_tests` and `game_tests` |
| `Starbound.app/Contents/Info.plist` | App-bundle metadata: executable `starbound`, bundle id `com.chucklefish`, icon `starbound`, `SDL_FILESYSTEM_BASE_DIR_TYPE=parent`, `NSHighResolutionCapable=false` |
| `Starbound.app/Contents/Resources/starbound.icns` | 47,576-byte macOS icon |

The plist's `NSHighResolutionCapable` entry was added by a 2026-03-04 commit
about Retina/high-DPI cursor scaling, even though the bundle is archived.

### `windows/`

| File | Purpose |
| --- | --- |
| `build.bat` | Visual Studio 2022 (`v143`), Qt 5.7 `msvc2015_64`, jemalloc off, Steam and Discord on, Qt tools off, `lib/windows` paths, `RelWithDebInfo`; runs `windeployqt` for `mod_uploader.exe` and copies DLLs |
| `sbinit.config` | Windows-style `..\\assets\\`, `..\\mods\\`, `..\\storage\\` |
| `test.bat` | Adds `lib/windows` to `PATH`, copies `sbinit.config`, runs `core_tests` and `game_tests` |

## Why keep it

These scripts document how the game was built and packaged before the current
CMake-preset/GitHub Actions system, including platform-specific workarounds
(terminal emulators, Qt deployment, macOS bundle layout). They are useful
historical reference but should not be used as build instructions: they assume
old binary names, old dependencies and old directory layouts that no longer
exist in this repository. The current instructions are in the top-level
`README.md` and [github.md](./github.md).
