# Project documentation

`doc/` contains the hand-written reference material for the game's scripting
and asset formats, plus IDE stubs and third-party licence notices. It is
separate from the build instructions in `README.md` and from the generated
documentation set in `docs/`.

```
doc/
├── embedded.md              # embedded asset paths
├── OPENSOURCE.md            # third-party licences
├── lua/                     # Lua API reference (vanilla Starbound)
│   ├── *.md                 # 34 files
│   ├── openstarbound/       # 30 OpenStarbound-specific files
│   └── stubs/               # EmmyLua/LuaLS stubs
│       ├── *.lua            # 34 files
│       └── openstarbound/   # 24 files
└── json/                    # JSON asset format notes
    ├── animation.md
    ├── species.md
    └── openstarbound/       # 7 files
```

## `doc/lua/` - the base Lua API reference

These documents describe the scripting tables of the original Starbound API.
The OpenStarbound docs in `doc/lua/openstarbound/` extend or update them (they
often call the base behaviour "vanilla").

| File | Covers |
| --- | --- |
| `activeitem.md` | `activeItem` bindings for the held item and its owner (`ToolUser`) |
| `activeitemanimation.md` | Client-side animation scripts for active items |
| `actormovementcontroller.md` | Actor movement methods on `mcontroller` |
| `animator.md` | Attached networked animator functions |
| `celestial.md` | Client sky, ship flight, system positions, celestial database |
| `commandprocessor.md` | Admin check on `CommandProcessor` |
| `config.md` | Access to configuration parameters |
| `containerpane.md` | Container interface pane bindings |
| `entity.md` | Functions common to all entities |
| `item.md` | The `item` table for scripted items |
| `localanimator.md` | Client-side animation drawables and lights |
| `message.md` | `setHandler` for entity messages |
| `monster.md` | Monster-specific bindings |
| `movementcontroller.md` | `mcontroller` movement functions |
| `npc.md` | Bindings available in NPC scripts |
| `object.md` | Object-specific bindings |
| `objectanimator.md` | Client-side object animation scripts |
| `physics.md` | Object collisions and force regions |
| `player.md` | Privileged player access (interface panes, quests, companions) |
| `playercompanions.md` | Pets and crew management |
| `projectile.md` | Projectile-specific bindings |
| `quest.md` | Bindings for a quest's script |
| `root.md` | Loaded assets and global functions |
| `scriptedanimator.md` | `animationConfig` for the base entity and networked animator |
| `scriptpane.md` | Scripted interface pane bindings |
| `stagehand.md` | Stagehand-specific bindings |
| `statuscontroller.md` | The status controller attached to an entity |
| `statuseffect.md` | The `effect` table for status effects |
| `tech.md` | Functions available only in tech scripts |
| `updatablescript.md` | Getting and setting a script's update rate |
| `utility.md` | Miscellaneous functions on the `sb` table |
| `vehicle.md` | Vehicle-specific bindings |
| `widget.md` | Widget manipulation in a script pane |
| `world.md` | World queries and modifications (the largest file, ~1,020 lines) |

## `doc/lua/openstarbound/` - OpenStarbound additions

These files document what OpenStarbound adds or changes relative to the base
API. Many are full replacements of a base document; a few are deltas.

| File | Covers |
| --- | --- |
| `activeitem.md` | Updated `activeItem` bindings |
| `animator.md` | Animator changes: humanoid animation configs, `flipped`, `flippedRelativeCenterLine`, ... |
| `assets.md` | `assets` API available to `onLoad`/`postLoad` mod scripts |
| `camera.md` | Clientside world camera |
| `chat.md` | Interaction with the in-game chat system |
| `clipboard.md` | System clipboard access while the window is focused |
| `datatypes.md` | Extra datatypes such as `Image` |
| `effect.md` | Effect-specific bindings |
| `entityuserdata.md` | The `Entity` userdata returned by `world.entity(...)` |
| `errorHandling.md` | Error-handling scripts defined in a mod's `_metadata` |
| `hooks.md` | New script contexts and callbacks (Player, UniverseServer, UniverseClient, WorldServer, WorldClient) |
| `http.md` | Asynchronous HTTP requests returning promises |
| `input.md` | Clientside user input |
| `interface.md` | Interface bindings such as bottom-of-screen messages |
| `itemdrop.md` | Scripted item drops |
| `localanimator.md` | One changed binding: `playAudio` now returns an `AudioInstance` |
| `npc.md` | OpenStarbound NPC additions |
| `player.md` | Expanded player bindings: identity, mode, aim, emote, save/load |
| `renderer.md` | Shader configuration |
| `root.md` | Extra asset bindings and tile-variant lookup |
| `scriptedanimator.md` | `animationConfig` in client rendering scripts |
| `scriptpane.md` | Extensions to the vanilla pane bindings |
| `songbook.md` | The `songbook` table for players and NPCs |
| `threads.md` | Creating, communicating with and destroying scriptable threads |
| `universe.md` | Universe helpers plus server-side client administration |
| `unsorted.md` | Functions that do not belong to a specific table |
| `utility.md` | Extra utility callbacks |
| `widget.md` | Extra bindings on `widget` |
| `windowpanes.md` | Giving native windows scripts |
| `world.md` | Extra bindings on `world` |

## `doc/lua/stubs/` - editor stubs

Lua stub files annotated with EmmyLua/LuaLS comments, for IDE autocompletion,
type checking and inline documentation when writing mods. There are 34 stubs
matching the 34 base documents exactly, and 24 stubs under
`stubs/openstarbound/`.

The README explains usage with VS Code's Lua Language Server:

```json
{
  "Lua.workspace.library": [
    "/path/to/OpenStarbound/doc/lua/stubs"
  ]
}
```

Notes and caveats:

- The README's "Contents" section is empty even though the directory has 58
  stub files.
- Six OpenStarbound documents have no OSB stub: `datatypes`, `entityuserdata`,
  `hooks`, `localanimator`, `utility` and `windowpanes`.
- The README asks contributors to update the matching markdown file in
  `doc/lua/openstarbound/` before submitting stub changes.

## `doc/json/` - asset format notes

| File | Covers |
| --- | --- |
| `json/animation.md` | Three lines: what `.animation` files are |
| `json/species.md` | Nine lines: species `humanoidConfig` and `humanoidOverrides` |
| `json/openstarbound/animation.md` | Versioned animator format (retail v0, OSB v1), `includes`, transform properties |
| `json/openstarbound/armorItem.md` | Cosmetic-slot status effects and `humanoidAnimationTags` |
| `json/openstarbound/humanoidConfig.md` | Full humanoid config reference (183 lines) |
| `json/openstarbound/items.md` | Parameters shared by item types, such as `rarityBorder` |
| `json/openstarbound/lighting.md` | Extra `lighting.config` caps (`pointMaxValue`, `spreadMaxValue`) |
| `json/openstarbound/object.md` | `retainObjectParametersInItem` |
| `json/openstarbound/species.md` | Species `buildScripts` and related fields |

## Standalone documents

### `doc/embedded.md`

Describes embedded asset paths. An asset path starting with `/opensb_data;`
carries its data inline, in semicolon-separated parts: `text` for escaped
plaintext (`%c`, `%q`, `%s`, `%b`, `%%`) and `bin` for raw binary encoded as
Base64URL. The feature can be disabled with `safe.allowRemoteAssets`. Scripts and
everything using `assets.bytes`/`root.assetData` are excluded from remote assets
by default. Helpers exist for producing them in game: `sb.embedData`,
`sb.embedJson`, `sb.embedText` and `Image:embed`. The document explicitly warns
that the format is **not vanilla-compatible** and will crash unsupported
clients.

### `doc/OPENSOURCE.md`

A 768-line inventory of third-party open-source software and their licence
texts, in the style of the original Starbound notice (Lua, SDL and many more).
It is a legal/attribution document rather than API documentation.

## Current versus stale

There is no single "current" flag, but the file history and overlap suggest:

- **Actively maintained:** `doc/lua/openstarbound/` and
  `doc/lua/stubs/openstarbound/` (last touched 2026-10-24) and
  `doc/json/openstarbound/` (2026-10).
- **Mixed:** the base `doc/lua/*.md` files. `player.md` was updated 2026-10-19
  and `root.md` in 2026-02, but `world.md` has not changed since 2023-06-20.
- **Superseded or thin:** `doc/json/animation.md` (3 lines) and
  `doc/json/species.md` (9 lines) are much shorter than their
  `doc/json/openstarbound/` counterparts (73 and 23 lines) and describe the
  retail format only.
- **Delta documents:** `doc/lua/openstarbound/localanimator.md` is only 9 lines
  because it documents a single changed binding; the full table is in
  `doc/lua/localanimator.md`.
- `doc/embedded.md` was last updated 2026-10-17; `doc/OPENSOURCE.md` has not
  changed since 2023-06-20 and may lag behind dependency changes.

When the two disagree, prefer `doc/lua/openstarbound/` for OpenStarbound
behaviour and the stub files for exact signatures.
