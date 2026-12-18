# Game assets (`assets/`)

`assets/` holds the game content that ships with the repository. It contains a
single asset source, `assets/opensb/`: a Starbound-style mod directory with 214
files (about 9.4 MB) that patches and extends the vanilla `base` assets. The
proprietary Starbound asset package (`packed.pak`) is *not* in the repository;
`.gitignore` explicitly excludes `/assets/packed.pak`, and the README tells users
to copy it from a Starbound installation they own.

## How assets are delivered

The engine can load assets from a directory or from a packed `.pak`:

- **Directory source** (`source/base/StarDirectoryAssetSource.cpp`): scans
  `assets/opensb/` recursively, reads metadata from `_metadata` (or `.metadata`),
  and honours ignore patterns.
- **Packed source** (`source/base/StarPackedAssetSource.cpp`): the `asset_packer`
  utility writes files with the magic `SBAsset6`, an index pointer, the payloads,
  then an `INDEX` block containing the source metadata and a path → (offset, size)
  map. `asset_unpacker` reverses this.

At startup `Root::scanForAssetSources` (`source/game/StarRoot.cpp`) walks each
directory from `assetDirectories` in `sbinit.config`, plus any mod directories.
Each entry becomes an asset source. `_metadata` fields such as `name`,
`version`, `priority`, `requires` and `includes` are read, duplicate names are
resolved by priority, and sources are dependency-sorted. The OpenStarbound
source declares:

```json
{
  "name" : "opensb_base",
  "priority" : -9999,
  "requires" : ["base"],
  "version" : "0.1.15.1",
  "scripts" : { "postLoad" : ["/scripts/opensb/assets/postload.lua"] }
}
```

Two checks follow from that metadata:

- If `opensb_base`'s version does not equal `OpenStarVersionString`
  (`0.1.15.1`, from `source/core/StarVersion.cpp.in`), startup fails with an
  "assets version mismatch" error.
- If the `base` requirement is missing, startup fails with a message telling the
  user to copy `packed.pak` from Starbound.

`Assets::Assets` (`source/base/StarAssets.cpp`) then loads every source in order.
Files ending in `.patch`, `.patch.<N>`, `.patchlist` or `.patch.lua` are not
treated as standalone assets: they are recorded as patch inputs for the target
file, which can patch JSON and images. After loading, the Lua scripts registered
under `scripts.onLoad` and `scripts.postLoad` in `_metadata` run, and
`preload.config` lists assets to load eagerly and keep resident.

## Inventory of `assets/opensb/`

| Directory | Files | What it holds |
| --- | --- | --- |
| `font/` | 33 | WOFF2/TTF fonts and a provenance list |
| `interface/` | 83 | UI configs, images, shaders, bindings, voice-chat UI |
| `scripts/` | 19 | Lua runtime scripts for the asset and game contexts |
| `sfx/` | 14 | UI and tool sounds (`.wav`, `.ogg`) |
| `rendering/` | 11 | OpenGL config and world/interface GLSL effects |
| `humanoid/` | 11 | Body images, cosmetic animations, Lua builders |
| `items/` | 9 | Armor frames patches, tool icon, item parameters |
| `sky/` | 5 | Star images for the dynamic skybox sun |
| `opensb/` | 3 | Mod icon, credits contributors, coconut image |
| `cursors/` | 2 | HD cursor sheet and frame patch |
| `objects/` | 2 | Object Lua patch |
| `monsters/` | 1 | Pet animation patch |
| `projectiles/` | 1 | Player-loading projectile definition |
| `versioning/` | 1 | `subVersioning.config` |
| `assetmissing/` | 1 | Fallback "missing asset" dance |
| `binds/` | 1 | Default OpenStarbound key bindings |

### Top-level configuration patches

These patch vanilla configuration files (JSON patch documents; some are plain
objects that merge):

| File | Effect (from the file) |
| --- | --- |
| `client.config.patch` | Registers the OpenStarbound universe script context, disables scissoring/letterboxing on warp and deploy cinematics, clears post-process groups, tunes sub-world expiry/update windows |
| `humanoid.config.patch` | Head rotation centre, fullbright body parts, cosmetic animation list, identity frameset tags |
| `interface.config.patch` | Default/fallback/emoji fonts (`hobo`, `unifont`, `twemoji`), nametag and debug text styles, planet-name formatting |
| `itemdrop.config.patch` | Pickup distance, rarity beam, overhead behaviour, movement collision |
| `lighting.config.patch` | Raises brightness limit and point/spread light maxima |
| `player.config.patch` | Registers the OpenStarbound player script context, wire rendering settings, inventory filters |
| `sky.config.patch` | Sun ray colour/scale, dynamic star images and per-star ray colours |
| `universe_server.config.patch` | Adds server command scripts and Lua GC/network settings |
| `worldserver.config.patch` | Registers the OpenStarbound world-server script context |
| `versioning.config.patch` | Declares `UniverseClientSettings` version 1 |
| `help.config.patch`, `highlights.config.patch` | Command help text and highlight directives |

### Fonts

`font/` contains 32 `.woff2` files plus `hobo.ttf`. Families include Iosevka (16
files), Craft (4), Space Mono (4), Barcode (2), Beech, Dotsies, Newspaper,
Pixel Hobo, Twemoji and Unifont. `font/sources.txt` records their origins:

```
m6x11: managore.itch.io/m6x11
beech: 04.jp.org
twemoji: github.com/jdecked/twemoji + github.com/win98se/twemoji-colr
unifont: github.com/stgiga/UnifontEX
dotsies: dotsies.org
newspaper: onlygfx.com/newspaper-cutout
pixelhobo: Chucklefish
```

At runtime `TextPainter::reloadFonts` (`source/rendering/StarTextPainter.cpp`)
scans all `ttf` and then `woff2` assets, registers each under its file name, and
uses `interface.config`'s `font.defaultFont`, `font.fallbackFont` and
`font.emojiFont` as the fixed fonts. Inline switching uses `^font=name;`
directives.

### Interface

`interface/` supplies UI pieces for the bindings editor, shader-options menu,
voice chat, character creation, options menus, title screen and various window
configs (`interface/windowconfig/`). It mixes `.config`/`.config.patch` JSON,
`.lua` scripts, and `.png` sprites. Notable items:

- `interface/opensb/bindings/` – keybinding UI plus `bindings.config` and
  `bindings.lua`.
- `interface/opensb/shaders/` – shader-selection UI (`shaders.config`,
  `shaders.lua`) and widget art.
- `interface/opensb/voicechat/` – voice-chat UI, `voicechat.config`,
  `voicechat.lua`, `locale.json`.
- `interface/title/title.lua`, `credit.txt`, and alternate title art
  (`starraria.png`, `barstound.png`).
- `interface/windowconfig/` – patches for action bar, crafting, graphics,
  keybindings, merchant, multiplayer, songbook, inventory cosmetics, etc.

### Rendering and shaders

`rendering/opengl.config` enables HDR on the main framebuffer (`"hdr":
"FromSetting"`) and sets the light map texture to clamp/linear.
`rendering/effects/` contains the world and interface effect definitions
(`world.config`, `interface.config`) with their GLSL sources:

| File | Role |
| --- | --- |
| `world.vert` / `world.frag` | Batched quad rendering with texture-index selection, vertex rounding, and bicubic light-map sampling |
| `interface.vert` / `interface.frag` | Same batching for UI quads without lighting |
| `basic.vert` | Minimal position-only vertex shader |

The shaders are `#version 140` GLSL. `world.config` exposes `lightMapEnabled`,
`lightMapScale`, `lightMapOffset`, `lightMapMultiplier` and `vertexRounding` as
effect parameters.

### Scripts

`scripts/opensb/` contains 19 Lua files grouped by context:

- `assets/onload.lua` (empty) and `assets/postload.lua` – the post-load asset
  script actually registered in `_metadata`; it fixes cursor scaling, applies the
  object patch to every `.object`, patches the songbook/inventory configs, and
  relocates `.abc` songs into `/songs/`.
- `player/` – `player.lua`, `commands.lua`, `copy_paste.lua`, `identity.lua`.
- `universeclient/` – `universeclient.lua`, `loadconfig.lua`, `voicemanager.lua`.
- `worldserver/` – `worldserver.lua`, `messages.lua`.
- `servercommands/servercommands.lua`, `util/modules.lua`, and example
  `errorHandling/*.lua` handlers (commented out in `_metadata`).

### Other content

- **Humanoid**: male/female body PNGs and cosmetic animation files, plus
  `build.lua` / `create.lua`.
- **Items**: armor `*.frames.patch` files, an inspection-mode icon, and
  `defaultParameters.config.patch`.
- **Sky**: five star sprites (`bluestar`, `orangestar`, `redstar`, `whitestar`,
  `yellowstar`) used by the dynamic sun.
- **SFX**: button clicks/hovers and voice-chat/tool sounds in WAV and OGG.
- **Cinematics**: `cinematics/story/finale/finale.cinematic.patch.lua`.
- **Cursors**: an HD `cursors.png` plus `cursors.frames.patch`.
- **`opensb/credits/contributors.json`**: generated by
  `scripts/credits/generate-contributors.sh`; shown at the end of the credits.

## Asset formats

| Extension | Meaning |
| --- | --- |
| `.config`, `.patch`, `.object`, `.projectile`, `.animation`, `.dance`, `.binds` | JSON-based Starbound asset definitions or patches |
| `.patch.lua`, `.lua` | Lua code: asset patches, context scripts, UI logic |
| `.frames.patch` | Patch of an image's frame grid/aliases |
| `.png` | Images (UI, sprites, cursors, stars) |
| `.woff2`, `.ttf` | Fonts |
| `.wav`, `.ogg` | Sound effects |
| `.vert`, `.frag` | GLSL shaders |

## Packing and installation

The build produces `asset_packer`, and CI runs it to turn the directory into a
`.pak`:

```sh
# client
./dist/asset_packer -c scripts/packing.config assets/opensb client_distribution/assets/opensb.pak
# server
./dist/asset_packer -c scripts/packing.config -s assets/opensb server_distribution/assets/opensb.pak
```

`scripts/packing.config` controls what is packed: it globally ignores dotfiles,
`~` files, thumbnails and backup/temp/zip/psd/tmx files, excludes nothing extra
from the server archive (audio exclusion is commented out), and defines an
`extensionOrdering` list so related asset types land near each other inside the
pak.

The assembled distributions also contain an `assets/user/` directory for user
files and a `mods/` directory. The generated `opensb.pak` is placed next to the
user-supplied vanilla `packed.pak`, and `sbinit.config` lists `../assets/` and
`../mods/` as asset directories.
