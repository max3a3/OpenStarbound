# GitHub configuration

`.github/` contains a single workflow:

```
.github/
└── workflows/
    └── build.yml     # 745 lines
```

There are no issue templates, pull-request templates, `CODEOWNERS`,
`dependabot.yml`, funding metadata or other GitHub configuration in the
repository.

## `build.yml`

Top-level settings:

```yaml
name: Build
permissions:
  actions: read
env:
  GITHUB_TOKEN: ${{ github.token }}
```

The token is exported because `scripts/credits/generate-contributors.sh` reads
the repository's contributors while the assets are packed.

### Triggers

| Trigger | Conditions |
| --- | --- |
| `workflow_dispatch` | Boolean inputs: `linux` (GCC, default false), `linux_clang` (default false), `windows` (default true), `macOS` (default false) |
| `push` | Changes to `assets/**`, `source/**`, `toolchains/**` or `triplets/**`, on any branch |
| `pull_request` | The same four path filters, on any branch |

Because of the path filters, changes to `cmake/`, `scripts/`, `doc/`, `docs/`,
`flake.nix` or `.github/` itself do not start a run; use `workflow_dispatch` for
those.

### What runs when

The job conditions interact with the trigger:

| Job | pull_request | push | workflow_dispatch |
| --- | --- | --- | --- |
| Windows x64 | no | yes | only if `windows` |
| Linux GCC x64 | no | no | only if `linux` |
| Linux Clang x64 | yes | yes | only if `linux_clang` |
| Linux GCC arm64 | no | no | only if `linux` |
| Linux Clang arm64 | yes | yes | only if `linux_clang` |
| macOS Intel | no | yes | only if `macOS` |
| macOS ARM | no | yes | only if `macOS` |

So PRs build only the two Clang Linux jobs, pushes build Windows, Clang Linux
(both architectures) and both macOS jobs, and a manual dispatch runs exactly
the toggled jobs (Windows on by default).

### Jobs

All jobs share the same general shape: recursive checkout (submodules
included), install CMake/Ninja, restore an `sccache` cache, install dependencies
with vcpkg through `lukka/run-vcpkg` (using `source/vcpkg.json` and
`source/vcpkg-configuration.json`), configure and build with `lukka/run-cmake`
against a preset, then package and upload artifacts. The presets are defined in
`source/CMakePresets.json`; see [triplets.md](./triplets.md) for the
triplet/preset mapping.

#### `build_windows` - Windows x64

- Runner: `windows-latest`.
- Toolchain: LLVM 22 via `ZhongRuoyu/setup-llvm@v0`, CMake 3.29.2 via
  `lukka/get-cmake`.
- Preset: `windows-release-ci` (configure, build and test).
- Extra steps:
  - `scripts\ci\windows\post_build.bat` copies `lib\windows\*.dll` into `dist\`
    and deletes non-Starbound PDBs.
  - `scripts/ci/windows/assemble.bat` builds `client.zip` and `server.zip`,
    renamed to `OpenStarbound-Windows-Client.zip` and
    `OpenStarbound-Windows-Server.zip`.
  - A `dist.zip` is created with 7-Zip (Deflate64) as
    `OpenStarbound-Windows-All-DevOnly.zip`.
  - Inno Setup 7 is installed if missing, `scripts/inno/setup.iss` is compiled,
    and `OpenStarbound-Windows-Installer.exe` is uploaded.
- Artifacts: All-DevOnly, Client, Server, Installer.

#### `build_linux` - Linux GCC x86_64

- Runner: `ubuntu-22.04`.
- Installs X11/Wayland/audio dev packages plus `autoconf`, `automake`,
  `libtool`, `patchelf` and `tarlz`.
- Preset: `linux-release`; tests use the `linux-release` test preset.
- Packages `dist` as `OpenStarbound-Linux-GCC.tar.lz`, runs
  `scripts/ci/linux/assemble.sh`, and uploads the full build plus
  `OpenStarbound-Linux-GCC-Client` and `-Server` tarballs.

#### `build_linux_clang` - Linux Clang x86_64

- Runner: `ubuntu-22.04`; `CC=clang`, `CXX=clang++`, LLVM 22 installed.
- Preset: `linux-release-clang`; tests use `linux-release`.
- Produces `OpenStarbound-Linux-Clang`, `-Client` and `-Server` artifacts.

#### `build_linux_arm` - Linux GCC arm64

- Runner: `ubuntu-22.04-arm`.
- Preset: `linux-arm-release`; tests use `linux-arm-release`.
- Produces `OpenStarbound-Linux-ARM-GCC`, `-Client` and `-Server` artifacts.

#### `build_linux_arm_clang` - Linux Clang arm64

- Runner: `ubuntu-22.04-arm`; `CC=clang`, `CXX=clang++`.
- Preset: `linux-arm-release-clang`; tests use `linux-arm-release`.
- Produces `OpenStarbound-Linux-ARM-Clang`, `-Client` and `-Server` artifacts.

The four Linux jobs use `TAServers/vcpkg-cache` with
`VCPKG_FEATURE_FLAGS=binarycaching` and a file-based
`VCPKG_BINARY_SOURCES`, so dependency builds are reused between runs.

#### `build-mac-intel` - macOS x86_64

- Runner: `macos-15-intel`.
- Installs `autoconf`, `automake`, `libtool`, `tarlz` with Homebrew.
- Preset: `macos-release` (configure, build and test).
- Copies `lib/osx/x64/*.dylib` and `lib/osx/libsteam_api.dylib` into `dist`,
  creates `OpenStarbound-macOS-Intel.tar.lz`, then
  `scripts/ci/macos/assemble.sh` and uploads the `-Client` tarball.

#### `build-mac-arm` - macOS arm64

- Runner: `macos-15`.
- Preset: `macos-arm-release` (configure, build and test).
- Copies `lib/osx/arm64/*.dylib` and `lib/osx/libsteam_api.dylib`, creates
  `OpenStarbound-macOS-Silicon.tar.lz`, assembles and uploads the `-Client`
  tarball.

### Notes and oddities

- `actions/upload-artifact@v7.0.1` is used with `archive: false` for most
  artifacts: the files are already archives, so GitHub stores them as-is.
- The Windows job uses `archive: true` with `compression-level: 0` for the
  installer.
- The Linux GCC and ARM GCC jobs are manual-only; the Clang variants are the
  ones exercised on PRs.
- Some `if:` lines have a commented-out stricter alternative next to them
  (for example the Linux GCC job), showing conditions that were tried and
  changed.
- The macOS jobs use different runner images for Intel and ARM and copy
  architecture-specific dylibs from `lib/osx/`.
