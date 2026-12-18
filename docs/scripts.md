# Helper scripts (`scripts/`)

`scripts/` collects build/assembly helpers, CI packaging scripts, editor and
IDE integration files, and platform setup scripts. The authoritative automated
user is `.github/workflows/build.yml`, which invokes the `scripts/ci/*` assembly
scripts and (on Windows/Linux) the credits generator. The rest are run manually
or are legacy developer conveniences.

## Top-level files

| File | What it does | When / dependencies |
| --- | --- | --- |
| `distclean.sh` | `cd` to the repo root and `rm -rf build dist` | Manual; no dependencies |
| `format-source.sh` | Runs `clang-format -i` over every `*.cpp`/`*.hpp` under `source/`, skipping `source/extern` | Manual; needs `clang-format` (override with `CLANG_FORMAT`) |
| `join-multiline-source-strings.sh` | Uses `perl -0777` to join adjacent string literals split across lines in `source/` (skips `extern`) | Manual; needs `perl`; the header warns it breaks on an escaped trailing quote |
| `findskippedmatids.sh` | Walks `assets/packed/tiles/*/*.material` and reports gaps in `materialId` numbering | Manual, after extracting vanilla assets; needs `awk`, `grep`, `sort` |
| `packing.config` | Configuration for `asset_packer`: global ignore patterns, server ignore list, and extension ordering | Consumed by `scripts/ci/*/assemble.*` |
| `steam_appid.txt` | Contains `211820`, Starbound's Steam app id | Copied into distributions for Steam integration |

## `ci/` – release assembly

These are the scripts the GitHub Actions workflow runs to produce the client and
server archives. They assume a completed build in `dist/` and the repo root as
the working directory.

### `ci/linux/assemble.sh`

`sh -e` script. It:

1. Creates `client_distribution/assets/user` and `mods/`.
2. Runs `scripts/credits/generate-contributors.sh`.
3. Packs `assets/opensb` with `dist/asset_packer` and `scripts/packing.config`
   into `opensb.pak` (client), and again with `-s` for the server.
4. Copies the game binary, the asset/btree/json utilities, the Discord and Steam
   `.so` files, `sbinit.config`, the run scripts and `steam_appid.txt` into the
   distribution.
5. Copies the Linux icon.
6. Uses `nm` and `patchelf` to clear GLIBC_2.29 symbol versions (`exp`, `exp2`,
   `log`, `log2`, `pow`) on `starbound_server` for older distros.
7. Creates `client.tar.lz` and `server.tar.lz` with `tarlz -c9`.

Dependencies: `asset_packer`, `tarlz`, `patchelf`, `nm`, `sh`. Helper files:
`ci/linux/run-client.sh` (sets `LD_LIBRARY_PATH=.` and execs `starbound`),
`ci/linux/run-server.sh` (tries a list of terminal emulators), and
`ci/linux/sbinit.config`. A prebuilt `ci/linux/patchelf` binary is checked in,
though the script calls `patchelf` from `PATH`.

### `ci/macos/assemble.sh`

`sh -e` script analogous to the Linux one: creates a client distribution, runs
the credits generator, packs `assets/opensb`, copies `Starbound.app` (with its
`Info.plist` and icon from `ci/macos/Starbound.app`), copies the binaries,
`*.dylib`, `sbinit.config`, `run-server.sh` and `steam_appid.txt`, and produces
`client.tar.lz` with `tarlz`. Helpers: `ci/macos/run-client.sh`,
`ci/macos/run-server.sh` (opens Terminal via `osascript`), `ci/macos/sbinit.config`.

### `ci/windows/assemble.bat`

A `cmd.exe` batch script. It recreates `client_distribution` and
`server_distribution`, makes `storage`/`mods`/`logs`/`assets`/`win` folders,
writes `steam_appid.txt`, runs `bash scripts/credits/generate-contributors.sh`,
packs the assets with `asset_packer.exe`, copies the files listed in
`files_client.txt` and `files_server.txt`, mirrors both into a `windows/`
folder, and creates `client.zip`/`server.zip` with `7z`. Dependencies: `7z`,
`bash`, a built `asset_packer.exe`, and the built `dist/` binaries.

Supporting files:

- `ci/windows/post_build.bat` – copies `lib/windows/*.dll` into `dist/` and
  deletes non-`starbound` PDBs.
- `ci/windows/files_client.txt` / `files_server.txt` – file lists for the two
  distributions.
- `ci/windows/sbinit.config` – boot configuration.

## `credits/`

- `generate-contributors.sh` – queries the GitHub contributors API (paginated)
  for `OpenStarbound/OpenStarbound` (override with `CREDITS_REPO`), filters bots
  and excluded logins, sorts and rewrites
  `assets/opensb/opensb/credits/contributors.json`. It is deliberately
  best-effort: on any failure it leaves the committed file unchanged. Requires
  `curl` and `jq`; `GITHUB_TOKEN` is optional but raises the rate limit. Called
  from every assembly script.
- `excluded.txt` – GitHub logins omitted from the credits, one per line, with
  `#` comments.

## `git-hooks/`

- `pre-commit` – rejects commits whose staged `source/*.cpp`/`*.hpp` files are
  not `clang-format` clean (skips `source/extern`). Uses `CLANG_FORMAT`, default
  `clang-format`. Install it manually into `.git/hooks/`.

## `ide/`

Editor integration data, not executable:

- `atom-build.json` – Atom build configuration (`make -C build`).
- `clang_complete` – include paths for Vim's clang_complete.
- `linter-clang-flags` – warning flags for a clang linter.
- `linter-clang-includes` – include directories for the linter.

## `inno/`

Windows installer resources consumed by `scripts/inno/setup.iss`:

- `setup.iss` – Inno Setup script. It packages `windows\*` (produced by
  `ci/windows/assemble.bat`), installs client and server shortcuts, and writes
  `OpenStarbound-Windows-Installer.exe`.
- `openstarbound.ico`, `small.bmp` – wizard/icon art.

The GitHub Actions Windows job installs Inno Setup 7 and runs
`iscc /Oinstaller scripts\inno\setup.iss`.

## `linux/`

Developer setup and tools for Linux (mostly older than the preset-based flow):

| File | Purpose |
| --- | --- |
| `setup.sh` | Manual CMake configure into `build/` with `STAR_USE_JEMALLOC`, include/library paths from `lib/linux`, optional `make -j` |
| `sbinit.config` | Boot config with `../assets/`, `./mods/`, admin-friendly defaults |
| `autotag_objects.sh` | Uses `dist/json_tool` to derive `tags` for every `.object` |
| `find_invalid_tiles.sh` | Runs `dist/map_grep "invalid=true"` over packed/devel dungeon assets |
| `object_tag_editor.sh` | Launches `json_tool` in edit mode for object tags with image previews |
| `ycm_extra_conf.py` | YouCompleteMe configuration (public-domain header) |

## `osx/`

Manual macOS helpers:

| File | Purpose |
| --- | --- |
| `setup.sh`, `setup.command` | Configure CMake in `build/` (the `.command` double-click variant uses RelWithAsserts) |
| `build.command` | `make -j3` in `build/` |
| `run.command` | Runs `dist/starbound` |
| `launch-steam.sh` | Injects Steam's overlay dylib and `DYLD_LIBRARY_PATH` |
| `copy-to-steam.sh` | Packs assets and copies the binary/pak into a local Starbound install |
| `sbinit.config` | Boot config including a keybinding default |
| `ycm_extra_conf.py` | YouCompleteMe configuration |

## `windows/`

Manual Windows helpers:

| File | Purpose |
| --- | --- |
| `setup.bat` | Copies DLLs/config to `dist/`, then configures CMake (VS 2022, optional Qt tools, Steam/Discord on) |
| `build.bat` | `cmake --build . --config %1` in `build/` |
| `find_invalid_tiles.bat` | `map_grep` over dungeon assets |
| `update_tilesets.bat` | Runs `update_tilesets` in `dist/` |
| `showlog.bat` | Tails `dist/starbound.log` with PowerShell |
| `sbinit.config` | Boot config with Windows path separators |

## Related

- [assets](./assets.md) – what `asset_packer` packs.
- [cmake](./cmake.md) – preset-based builds that these scripts complement.
