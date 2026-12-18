# Nix packaging

OpenStarbound ships a Nix flake that builds the client and server on Linux. It is
made of four files:

| File | Purpose |
| --- | --- |
| `flake.nix` | Flake inputs and outputs (packages, apps, overlay, dev shell) |
| `flake.lock` | Pinned revision of the single `nixpkgs` input |
| `nix/package.nix` | The actual `stdenv.mkDerivation` package definition |
| `nix/launcher.sh` | Wrapper script that gives the game a writable data directory |

It only targets Linux: `x86_64-linux` and `aarch64-linux` are the two systems
declared in the flake.

## `flake.nix`

```nix
inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
```

There is exactly one input, `nixpkgs`, tracking `nixos-unstable`. The `outputs`
function generates everything for the two supported systems with
`nixpkgs.lib.genAttrs`.

### Outputs

| Output | Attribute | What it is |
| --- | --- | --- |
| `packages` | `openstarbound` | The package built from `./nix/package.nix` |
| `packages` | `default` | Alias for `openstarbound` |
| `apps` | `client` | Runs `${pkg}/bin/openstarbound` |
| `apps` | `server` | Runs `${pkg}/bin/openstarbound-server` |
| `apps` | `default` | Alias for `client` |
| `overlays` | `default` | Adds `openstarbound` to a nixpkgs set |
| `devShells` | `default` | Shell with the package's build inputs plus `gdb` |

The package is called with a `rev` argument taken from `self.shortRev`,
`self.dirtyShortRev`, or the literal `"unknown"`. That string becomes part of the
package version and is passed to CMake as `STAR_SOURCE_IDENTIFIER`. Note that the
overlay calls `package.nix` without `rev`, so overlay builds get the default
`"unknown"`.

### Dev shell

```nix
devShells.default = pkgs.mkShell {
  inputsFrom = [ self.packages.${pkgs.stdenv.hostPlatform.system}.openstarbound ];
  packages = [ pkgs.gdb ];
};
```

It reuses the package's build inputs, so the same compiler, libraries and
`pkg-config` setup are available while working on the source, with `gdb` added
for debugging.

## `flake.lock`

The lock file pins `nixpkgs` to:

- `rev`: `151fa4e8ddfdd8dd25d945ad94ed54a13de9f6e4`
- `narHash`: `sha256-Miqqk/ammqnTUxaoCyvtwoPeLbI1ksFyLxi/CazZpWY=`
- `lastModified`: `1791260994`

The lock is what makes builds reproducible; update it with `nix flake update`
(or `nix flake lock --update-input nixpkgs`).

## `nix/package.nix`

A `stdenv.mkDerivation` named `openstarbound`, version `unstable-${rev}`.

### Source selection

```nix
src = lib.fileset.toSource {
  root = ../.;
  fileset = lib.fileset.unions [
    ../source ../cmake ../assets
    ../scripts/packing.config ../scripts/linux
  ];
};
sourceRoot = "source/source";
```

Only `source/`, `cmake/`, `assets/`, `scripts/packing.config` and `scripts/linux`
are copied into the Nix store. Everything else (docs, CI files, flake files,
triplets, toolchains) is deliberately excluded. `sourceRoot = "source/source"` selects the repo's
`source/` directory inside the unpacked source tree.

### Dependencies

Build tools: `cmake`, `ninja`, `pkg-config`, `makeWrapper`.

Libraries: `glew`, `libGL`, `sdl3`, `imgui`, `libcpr`, `cpptrace`, `libvorbis`,
`libogg`, `zlib-ng`, `freetype`, `libpng`, `opus`, `zstd`, `jemalloc`, `re2`,
`abseil-cpp`, `openssl`, `curl`, `wayland`, `libxkbcommon`.

### The `imgui` override

nixpkgs' `imgui` is overridden because the project's vcpkg manifest asks for the
SDL3/OpenGL3/freetype bindings:

- GLFW binding off, SDL3 binding on, freetype on.
- `version = "1.92.0"`, fetched from upstream, because the Lua bindings need
  `ImGuiCol_InputTextCursor` (>= 1.92.0).
- `freetype` is added to `propagatedBuildInputs`.
- `postPatch` rewrites `find_package(freetype CONFIG REQUIRED)` to
  `find_package(Freetype REQUIRED)` and the corresponding `freetype)` /
  `find_dependency(freetype CONFIG)` references, since nixpkgs ships the stock
  CMake freetype package rather than vcpkg's lowercase config package.
- `meta.broken` is cleared.

### Build configuration

```nix
cmakeFlags = [
  (lib.cmakeFeature "STAR_SOURCE_IDENTIFIER" rev)
  (lib.cmakeBool "STAR_USE_JEMALLOC" true)
  (lib.cmakeBool "STAR_ENABLE_STEAM_INTEGRATION" false)
  (lib.cmakeBool "STAR_ENABLE_DISCORD_INTEGRATION" false)
  (lib.cmakeBool "BUILD_TESTING" false)
];
```

`cmakeBuildType = "Release"`, parallel building is enabled, and the `format`
hardening flag is disabled because the imgui Lua bindings pass non-literal
format strings.

`preConfigure` runs `chmod u+w .. && mkdir ../dist` because the CMake build
writes its binaries to `../dist` relative to the source tree, which is read-only
in the Nix store.

### Install phase

The install phase does not use CMake's install rules. Instead it:

1. Creates `$out/libexec/openstarbound`, `$out/bin` and
   `$out/share/openstarbound/assets`.
2. Copies `starbound`, `starbound_server`, `asset_packer`, `asset_unpacker`,
   `btree_repacker`, `dump_versioned_json` and `make_versioned_json` into
   `libexec`.
3. Packs `assets/opensb` with `scripts/packing.config` into
   `share/openstarbound/assets/opensb.pak` (the `opensb.pak` loaded alongside the
   user's `packed.pak`).
4. Generates the `openstarbound` and `openstarbound-server` wrappers from
   `nix/launcher.sh`.
5. Installs `source/client/openstarbound.png` as a 256x256 hicolor icon.

### Metadata

`meta` declares the description, the GitHub homepage, the two Linux platforms,
`mainProgram = "openstarbound"`, and notes the project is unlicensed.

## `nix/launcher.sh`

The wrapper runs the real binary from `libexec` with `-bootconfig` pointing at a
generated config. Its behaviour:

- Data directory: `$OPENSTARBOUND_DATA`, else
  `${XDG_DATA_HOME:-$HOME/.local/share}/OpenStarbound`.
- Creates `assets/`, `mods/`, `storage/` and `logs/`.
- Symlinks the packaged `opensb.pak` into `assets/opensb.pak`.
- Writes `sbinit.config` with those asset, storage and log directories.
- Warns if `assets/packed.pak` is missing. You must copy the `packed.pak` from a
  Starbound install you own; the flake does not ship game assets.
- `exec`s the selected binary (`@binary@`, substituted per wrapper).

## Using the flake

With flakes enabled:

```sh
# Build and run
nix build
nix run .#client
nix run .#server

# Development shell
nix develop

# Update the pinned nixpkgs
nix flake update
```

Using the overlay in another flake:

```nix
inputs.openstarbound.url = "github:OpenStarbound/OpenStarbound";
# ...
pkgs = import nixpkgs {
  overlays = [ openstarbound.overlays.default ];
};
# pkgs.openstarbound
```

The first launch will stop with a message until a legitimate `packed.pak` is
placed in the data directory's `assets/` folder. Mods can be dropped into
`mods/`, and saves/logs live under `storage/` and `logs/`.

## Limitations

- Linux only (`x86_64-linux`, `aarch64-linux`); there is no Darwin or Windows
  package in the flake.
- Steam and Discord integration are explicitly disabled.
- Tests are not built or run.
- Game assets are not packaged; a user-supplied `packed.pak` is required.
