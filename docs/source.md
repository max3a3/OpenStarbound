# The `source/` tree

`source/` is the CMake project and all C++ code for OpenStarbound. It is a
layered engine: low-level, Starbound-agnostic utilities in `core`, game-agnostic
asset and configuration code in `base`, shared game logic in `game`, and the
client-only UI/rendering layers on top. The two executables are `starbound`
(client) and `starbound_server` (dedicated server).

Everything is C++17, inside `namespace Star`, with one `StarXxx.hpp` / `StarXxx.cpp`
pair per component. See [top-level.md](./top-level.md) for the repository around it.

## At a glance

| Directory | Files | Role |
| --- | ---: | --- |
| `core/` | 215 | General-purpose engine library: containers, JSON, threads, networking, Lua engine, files, images, math, net-state sync. |
| `extern/` | 111 | Vendored third-party code compiled into the build (Lua 5.2, fmt, curve25519, c-emoji, xxhash, rpmalloc, imgui Lua bindings, fast_float). |
| `base/` | 30 | Asset system, configuration, mixers, cellular lighting/liquids, world geometry, `RootBase`. |
| `game/` | 509 | Shared client/server game logic: world, universe, entities, items, scripting bindings, terrain. |
| `frontend/` | 103 | Client UI panes and screens (title, main interface, menus, chat, inventory, crafting...). |
| `windowing/` | 62 | GUI toolkit: widgets, layouts, panes, GUI JSON parsing, widget Lua bindings. |
| `application/` | 52 | SDL3/OpenGL application shell, renderer, platform-service implementations, audio/window loop. |
| `rendering/` | 17 | Painters for the world, tiles, text, drawables, environment. |
| `client/` | 10 | The `starbound` client executable: `ClientApplication`. |
| `server/` | 11 | The `starbound_server` executable, query server, RCON server/client. |
| `platform/` | 5 | Abstract interfaces for platform services (P2P, desktop, statistics, UGC). |
| `utility/` | 18 | Command-line tools (asset packer/unpacker, btree repacker, JSON converters...). |
| `test/` | 96 | GoogleTest unit/integration tests and test harness. |
| `json_tool/` | 5 | Optional Qt JSON editor GUI. |
| `mod_uploader/` | 7 | Optional Qt Steam Workshop uploader. |

Top-level project files: `CMakeLists.txt`, `CMakePresets.json`, `vcpkg.json`,
`vcpkg-configuration.json`.

## Build targets and the module graph

`source/CMakeLists.txt` discovers the platform, architecture, endianness and
compiler, defines `STAR_SYSTEM_*` / `STAR_COMPILER_*` / `STAR_ARCHITECTURE_*`
macros, sets flags, then adds each module with `add_subdirectory(...)` in
dependency order:

```
extern -> core -> base -> platform -> game -> [test] -> server -> utility
       -> [application -> rendering -> windowing -> frontend -> client]
       -> [json_tool, mod_uploader]        (when STAR_BUILD_GUI / STAR_BUILD_QT_TOOLS)
```

Most modules are **object libraries** (`star_extern`, `star_core`, `star_base`,
`star_game`, `star_application`, `star_rendering`, `star_windowing`,
`star_frontend`) whose objects are linked into executables with
`$<TARGET_OBJECTS:...>`. Each module exports an include list consumed by the next
one, e.g.:

- `STAR_CORE_INCLUDES` = `source/core`, `source/core/scripting`
- `STAR_BASE_INCLUDES` = `source/base`, `source/base/scripting`
- `STAR_GAME_INCLUDES` = `source/game` plus `interfaces/`, `items/`, `objects/`,
  `scripting/`, `terrain/`
- `STAR_APPLICATION_INCLUDES`, `STAR_RENDERING_INCLUDES`,
  `STAR_WINDOWING_INCLUDES`, `STAR_FRONTEND_INCLUDES` for the GUI stack.

Executable targets:

| Target | Source | Notes |
| --- | --- | --- |
| `starbound` | `client/` | GUI client, links the full object stack plus GUI libs. |
| `starbound_server` | `server/` | Dedicated server, no GUI modules. |
| `asset_packer`, `asset_unpacker`, `btree_repacker`, `dump_versioned_json`, `make_versioned_json` | `utility/` | CLI tools; other utilities exist but are commented out in the CMake. |
| `core_tests`, `game_tests` | `test/` | Only with `BUILD_TESTING=ON`. |
| `json_tool` | `json_tool/` | Only with `STAR_BUILD_QT_TOOLS`. |
| `mod_uploader` | `mod_uploader/` | Qt + Steam only. |

Key CMake options (from `source/CMakeLists.txt`): `STAR_BUILD_GUI` (default ON),
`STAR_BUILD_QT_TOOLS`, `STAR_ENABLE_STEAM_INTEGRATION`,
`STAR_ENABLE_DISCORD_INTEGRATION`, `STAR_LUA_APICHECK`, `STAR_USE_JEMALLOC`,
`STAR_USE_MIMALLOC`, `STAR_USE_RPMALLOC`, `BUILD_TESTING`,
`STAR_USE_VENDORED_IMGUI`.

Configure presets live in `source/CMakePresets.json`; see [top-level.md](./top-level.md)
for the common commands.

## Entry points

- **Client**: `client/StarClientApplication.cpp` defines the class
  `Star::ClientApplication` and ends with
  `STAR_MAIN_APPLICATION(Star::ClientApplication);`. The macro
  (`application/StarMainApplication.hpp`) expands to `WinMain` on Windows and
  `main` elsewhere, constructs the application and calls
  `Star::runMainApplication(...)` (implemented in
  `application/StarMainApplication_sdl.cpp`).
- **Server**: `server/main.cpp`. It loads `Root` through `RootLoader`, calls
  `root->fullyLoad()`, creates a `UniverseServer` on the `universe` storage path,
  starts it, optionally starts `ServerQueryThread` and `ServerRconThread`, then
  loops until an interrupt signal or shutdown.
- **Tests**: `test/core_tests_main.cpp` and `test/game_tests_main.cpp` are the
  GoogleTest entry points.
- **Tools**: each utility file has its own `main` (e.g.
  `utility/asset_packer.cpp`, `json_tool/json_tool.cpp`,
  `mod_uploader/main.cpp`).

## Module reference

### `core/` - the engine library

The lowest layer and the largest single-purpose collection of primitives. It has
no knowledge of Starbound-specific game concepts. Highlights:

- **Containers and utilities**: `StarArray.hpp`, `StarVector.hpp`, `StarList.hpp`,
  `StarMap.hpp`, `StarSet.hpp`, `StarOrderedMap.hpp`, `StarOrderedSet.hpp`,
  `StarFlatHashMap.hpp`, `StarSmallVector.hpp`, `StarStaticVector.hpp`,
  `StarBTree.hpp`, `StarEither.hpp`, `StarMaybe.hpp`, `StarVariant.hpp`,
  `StarStrongTypedef.hpp`, `StarAlgorithm.hpp`, `StarIterator.hpp`,
  `StarPythonic.hpp`, `StarRect.hpp`, `StarPoly.hpp`, `StarMatrix3.hpp`.
- **Memory**: `StarMemory.hpp` / `StarMemory.cpp` (allocator selection for
  jemalloc/mimalloc/rpmalloc), `StarBlockAllocator.hpp`, `StarRefPtr.hpp`,
  `StarAtomicSharedPtr.hpp`.
- **Strings and text**: `StarString.hpp`, `StarStringView.hpp`, `StarText.hpp`,
  `StarUnicode.hpp`, `StarLexicalCast.hpp`, `StarFormat.hpp`, `StarShellParser.hpp`.
- **JSON and data**: `StarJson.hpp`, `StarJsonParser.hpp`, `StarJsonBuilder.hpp`,
  `StarJsonPath.hpp`, `StarJsonPatch.hpp`, `StarJsonRpc.hpp`, `StarFormattedJson.hpp`,
  `StarDataStream.hpp`, `StarByteArray.hpp`, `StarVlqEncoding.hpp`, `StarEncode.hpp`.
- **Files and IO**: `StarFile.hpp` (+ `_unix`/`_windows`), `StarIODevice.hpp`,
  `StarIODeviceCallbacks.hpp`, `StarBuffer.hpp`, `StarPathEmbed.hpp`,
  `StarDynamicLib.hpp`, `StarAssetPath.hpp`.
- **Threads and time**: `StarThread.hpp` (+ `_unix`/`_windows`), `StarWorkerPool.hpp`,
  `StarTime.hpp`, `StarPeriodic.hpp`, `StarTickRateMonitor.hpp`, `StarListener.hpp`.
- **Networking**: `StarSocket.hpp`, `StarTcp.hpp`, `StarUdp.hpp`,
  `StarHostAddress.hpp` (address/port types), `StarNetCompatibility.hpp`.
- **Net-state replication**: `StarNetElement*.hpp` (`StarNetElementSystem`,
  `StarNetElementGroup`, `StarNetElementBasicFields`, `StarNetElementSyncGroup`,
  `StarNetElementContainers`, `StarNetImpl.hpp`) - a framework for fields that
  synchronize between client and server.
- **Lua**: `StarLua.hpp`, `StarLuaConverters.hpp`, plus `scripting/StarUtilityLuaBindings.*`.
- **Graphics data**: `StarImage.hpp`, `StarImageProcessing.hpp`, `StarImageScaling.hpp`,
  `StarColor.hpp`, `StarFont.hpp`.
- **Misc**: `StarCompression.hpp`, `StarZSTDCompression.hpp`, `StarSha256.hpp`,
  `StarCurve25519.hpp`, `StarSecureRandom.hpp`, `StarRandom.hpp`, `StarUuid.hpp`,
  `StarLogging.hpp`, `StarException.hpp`, `StarDirectives.hpp`, `StarBTreeDatabase.hpp`,
  `StarHttpClient.hpp`, `StarConfig.hpp`, `StarPch.hpp`.

`StarConfig.hpp` defines the ubiquitous `STAR_CLASS(Name)` / `STAR_STRUCT(Name)`
macros that forward-declare a type and generate `NamePtr`, `NameConstPtr`,
`NameWeakPtr`, `NameUPtr`, etc.

### `extern/` - vendored code

Third-party sources compiled into `star_extern`. Contains Lua 5.2 (`lua/`,
`lauxlib.h`, `lua.h`, `luaconf.h`, `lualib.h`), `fmt/`, `curve25519/`, `c-emoji/`,
`xxhash.c`/`xxhash.h`/`xxh3.h`, `rpmalloc`, `fast_float.h`, `tinyformat.h`, and the
imgui Lua bindings (`imgui_lua_bindings.*`, `imgui_iterator.inl`). Marked
`linguist-vendored` in `.gitattributes`.

### `base/` - assets, configuration and world primitives

Starbound-aware but not game-logic-specific. Key pieces:

- **Asset system**: `StarAssets.*` (the asset manager), `StarAssetSource.hpp`,
  `StarDirectoryAssetSource.*`, `StarPackedAssetSource.*`,
  `StarMemoryAssetSource.*`. This is what loads `assets/` and `packed.pak`.
- **Configuration**: `StarConfiguration.*`, `StarRootBase.*`.
- **Audio mixing**: `StarMixer.*`.
- **Lighting/liquids**: `StarCellularLightArray.*`, `StarCellularLighting.*`,
  `StarCellularLiquid.*`.
- **World geometry**: `StarWorldGeometry.*`, `StarBlocksAlongLine.*`.
- **Animation and CLI**: `StarAnimatedPartSet.*`, `StarVersionOptionParser.*`.
- Lua bindings for images live in `base/scripting/StarImageLuaBindings.*`.

### `game/` - shared game logic

The heart of the game, used by both client and server. `game/CMakeLists.txt`
builds `star_game` from ~240 `.cpp` files. Broadly:

- **Root and bootstrapping**: `StarRoot.hpp/.cpp` (the `Root` singleton owning
  `Assets`, `Configuration` and every database), `StarRootLoader.*`,
  `StarVersioningDatabase.*`, `StarModStorage.*`.
- **World model**: `interfaces/StarWorld.hpp` (abstract `World`),
  `StarWorldImpl.hpp` (templated shared implementation),
  `StarWorldTiles.*`, `StarWorldLayout.*`, `StarWorldStructure.*`,
  `StarWorldTemplate.*`, `StarWorldParameters.*`, `StarCollisionGenerator.*`,
  `StarEntityMap.*`, `StarTileModification.*`, `StarTileSectorArray.hpp`.
- **Client/server world**: `StarWorldClient.*` + `StarWorldClientThread.*`
  (client-side world) and `StarWorldServer.*` + `StarWorldServerThread.*`
  (authoritative world), both implementing `World`.
- **Universe**: `StarUniverseServer.*`, `StarUniverseClient.*`,
  `StarUniverseConnection.*`, `StarUniverseSettings.*`, `StarSystemWorld.*`
  and its client/server/thread variants, `StarCelestialDatabase.*`,
  `StarCelestialCoordinate.*`, `StarWarping.*`.
- **Networking**: `StarNetPackets.*` (the `PacketType` enum and packet
  serialization), `StarNetPacketSocket.*`, `StarServerClientContext.*`.
- **Entities**: `interfaces/StarEntity.hpp` and the other entity interfaces,
  `StarEntityFactory.*`, `StarPlayer.*`, `StarMonster.*`, `StarNpc.*`,
  `StarObject.*`, `StarProjectile.*`, `StarHumanoid.*`, `StarStagehand.*`,
  `StarVehicle.*`, `StarSpawner.*`, `StarDamageManager.*`, `StarStatusController.*`,
  `StarMovementController.*`, `StarActorMovementController.*`.
- **Items**: `StarItem.*`, `StarItemDescriptor.*`, `StarItemDatabase.*`,
  `StarItemBag.*`, `StarItemDrop.*`, plus concrete item types in `items/`
  (`StarActiveItem`, `StarTools`, `StarConsumableItem`, `StarArmors`, ...).
- **Assets and databases**: `StarMaterialDatabase.*`, `StarObjectDatabase.*`,
  `StarItemDatabase.*`, `StarMonsterDatabase.*`, `StarNpcDatabase.*`,
  `StarBiomeDatabase.*`, `StarTerrainDatabase.*`, `StarParticleDatabase.*`,
  `StarQuestTemplateDatabase.*`, and many more.
- **Rendering helpers**: `StarEntityRendering.*`, `StarTileDrawer.*`,
  `StarWorldRenderData.hpp`, `StarSky.*`, `StarParallax.*`.
- **Scripting**: see below.

#### `game/interfaces/`

Abstract entity and world interfaces: `StarEntity.hpp`, `StarWorld.hpp`,
`StarUniverse.hpp`, `StarPhysicsEntity.hpp`, `StarInteractiveEntity.hpp`,
`StarContainerEntity.hpp`, `StarTileEntity.hpp`, `StarScriptedEntity.hpp`,
`StarToolUserEntity.hpp`, `StarWireEntity.hpp`, and item capability interfaces such
as `StarFireableItem.hpp`, `StarSwingableItem.hpp`, `StarPointableItem.hpp`,
`StarBeamItem.hpp`.

#### `game/items/`

Concrete item behavior: `StarActiveItem.*` (the base for usable items),
`StarTools.*` (matter manipulator, tools), `StarArmors.*`, `StarConsumableItem.*`,
`StarInstrumentItem.*`, `StarMaterialItem.*`, `StarObjectItem.*`,
`StarThrownItem.*`, `StarLiquidItem.*`, `StarCurrency.*`, `StarBlueprintItem.*`,
and others.

#### `game/objects/`

Object behavior: `StarContainerObject.*`, `StarFarmableObject.*`,
`StarLoungeableObject.*`, `StarPhysicsObject.*`, `StarTeleporterObject.*`.

#### `game/scripting/`

The Lua integration for gameplay: `StarLuaRoot.*` (script cache and context
factory, wrapping a `LuaEngine`), `StarLuaEntityContext.*`, `StarLuaComponents.*`,
`StarLuaGameConverters.*`, `StarScriptableThread.*`, and per-system binding files
(`StarEntityLuaBindings`, `StarWorldLuaBindings`, `StarPlayerLuaBindings`,
`StarItemLuaBindings`, `StarInputLuaBindings`, `StarCameraLuaBindings`,
`StarCelestialLuaBindings`, `StarUniverseClientLuaBindings`,
`StarUniverseServerLuaBindings`, `StarLuaHttpBindings`, ...). The modding API these
expose is documented in `doc/lua` (see [doc.md](./doc.md)).

#### `game/terrain/`

Terrain generation selectors and noise: `StarPerlinSelector`, `StarConstantSelector`,
`StarMaxSelector`, `StarMixSelector`, `StarRotateSelector`, `StarDisplacementSelector`,
`StarWormCave`, `StarKarstCave`, `StarRidgeBlocksSelector`, `StarCacheSelector`,
`StarFlatSurfaceSelector`, `StarIslandSurfaceSelector`, `StarMinMaxSelector`.

### `client/` - the client executable

Small directory with the executable's identity: `StarClientApplication.hpp/.cpp`
(the `ClientApplication : Application` state machine: `Startup`, `Mods`, `Splash`,
`Error`, `Title`, `SinglePlayer`, `MultiPlayer`, `Quit`), `StarRenderingLuaBindings.*`
(Lua access to post-processing layers/groups), icon resources (`openstarbound.ico`,
`openstarbound.png`, `starbound-circle.ico`, `starbound.exe.manifest`,
`starbound.rc`) and `CMakeLists.txt` producing the `starbound` target. The class
owns `Root`, `UniverseClient`, `TitleScreen`, `MainInterface`, `WorldPainter`,
`UniverseServer` (for single-player) and the player.

### `server/` - the server executable

`main.cpp` plus `StarServerQueryThread.*` (public server-info query protocol) and
`StarServerRconThread.*` / `StarServerRconClient.*` (remote console). Builds the
`starbound_server` target with `star_extern`, `star_core`, `star_base` and
`star_game`.

### `application/` - window, input, audio and the platform layer

The SDL3/OpenGL shell:

- `StarApplication.hpp` - the `Application` base class with lifecycle hooks
  (`startup`, `applicationInit`, `renderInit`, `processInput`, `update`, `render`,
  `getAudioData`, `shutdown`).
- `StarApplicationController.hpp` - window, cursor, clipboard, audio and input
  control interface.
- `StarMainApplication.hpp` / `StarMainApplication_sdl.cpp` - SDL platform
  implementation and `runMainApplication`, the update/render loop.
- `StarRenderer.hpp` / `StarRenderer_opengl.cpp` - the `Renderer` interface and
  OpenGL implementation.
- `StarPlatformServices_pc.*`, `StarP2PNetworkingService_pc.*` - PC
  implementations of the `platform/` services.
- Steam-backed services (`StarDesktopService_pc_steam.*`,
  `StarStatisticsService_pc_steam.*`, `StarUserGeneratedContentService_pc_steam.*`)
  compiled only with `STAR_ENABLE_STEAM_INTEGRATION`.
- `discord/` - Discord Game SDK wrappers compiled only with
  `STAR_ENABLE_DISCORD_INTEGRATION`.
- `StarTextureAtlas.hpp` - texture atlas helper.

### `platform/` - service interfaces

Header-only abstract APIs implemented by `application/`:

- `StarDesktopService.hpp` - open URLs.
- `StarP2PNetworkingService.hpp` - `P2PSocket` and `P2PNetworkingService` for
  peer-to-peer multiplayer (join requests, presence, accepting connections).
- `StarStatisticsService.hpp` - achievement/statistics reporting.
- `StarUserGeneratedContentService.hpp` - Steam Workshop-style UGC.

### `rendering/` - painters

Rendering independent of the widget system: `StarWorldPainter.*` (orchestrates
the frame), `StarTilePainter.*`, `StarTextPainter.*`, `StarDrawablePainter.*`,
`StarEnvironmentPainter.*`, `StarAnchorTypes.*`, `StarAssetTextureGroup.*`,
`StarFontTextureGroup.*`.

### `windowing/` - GUI toolkit

Widgets and panes on top of the renderer: `StarWidget.*`, `StarPane.*`,
`StarPaneManager.*`, `StarGuiContext.*`, layouts (`StarLayout`, `StarFlowLayout`,
`StarVerticalLayout`, `StarStackWidget`), concrete widgets
(`StarButtonWidget`, `StarLabelWidget`, `StarTextBoxWidget`, `StarItemSlotWidget`,
`StarItemGridWidget`, `StarScrollArea`, `StarSliderBar`, `StarTabSet`,
`StarProgressWidget`, `StarCanvasWidget`, ...), GUI JSON parsing
(`StarGuiReader`, `StarGuiTypes`, `StarWidgetParsing`), key bindings
(`StarKeyBindings`), and `StarWidgetLuaBindings.*` exposing widgets to Lua.

### `frontend/` - client screens and interfaces

All the player-facing UI panes: `StarTitleScreen.*`, `StarMainInterface.*`
(the in-game HUD and pane registry), `StarCharCreation.*`, `StarCharSelection.*`,
`StarOptionsMenu.*`, `StarGraphicsMenu.*`, `StarKeybindingsMenu.*`,
`StarBindingsMenu.*`, `StarModsMenu.*`, `StarInventory.*`, `StarCraftingInterface.*`,
`StarChat.*` / `StarChatBubbleManager.*`, `StarCodexInterface.*`,
`StarQuestInterface.*`, `StarSongbookInterface.*`, `StarWireInterface.*`,
`StarVoice.*` / `StarVoiceSettingsMenu.*`, `StarTeleportDialog.*`,
`StarErrorScreen.*`, `StarCinematic.*`, and the Lua bindings
(`StarInterfaceLuaBindings`, `StarClipboardLuaBindings`, `StarVoiceLuaBindings`).

### `test/` - GoogleTest suites

Two executables. `core_tests` covers `core` (JSON, strings, containers, file,
thread, Lua, btree, hashing, ...). `game_tests` covers game-level behavior
(`assets_test`, `item_test`, `world_geometry_test`, `server_test`, `spawn_test`,
`mod_storage_test`, `root_test`, `weather_test`, `universe_connection_test`, ...)
and uses `StarTestUniverse.*` as a harness. `test/gtest/` vendors GoogleTest.

### `utility/` - command-line tools

Only some are built by default: `asset_packer.cpp`, `asset_unpacker.cpp`,
`btree_repacker.cpp`, `dump_versioned_json.cpp`, `make_versioned_json.cpp`.
Others (`game_repl`, `planet_mapgen`, `render_terrain_selector`,
`update_tilesets`, `fix_embedded_tilesets`, `world_benchmark`,
`generation_benchmark`, `dungeon_generation_benchmark`, `map_grep`, `word_count`)
are present but commented out in `utility/CMakeLists.txt`.

### `json_tool/` and `mod_uploader/`

Optional Qt5 GUI tools. `json_tool` is a JSON editor (`json_tool.cpp`,
`editor_gui.cpp`). `mod_uploader` uploads mods to Steam Workshop (`main.cpp`,
`StarModUploader.*`, `StarSPlainTextEdit.*`, `StarStringConversion.hpp`).

## Conventions

- **Namespace**: everything lives in `namespace Star`.
- **File naming**: `Star` + PascalCase component, one header and one source, e.g.
  `StarWorldClient.hpp` / `StarWorldClient.cpp`. Subdirectories group by role
  (`interfaces`, `items`, `objects`, `scripting`, `terrain`), not by type.
- **Headers**: `#pragma once`.
- **Pointer typedefs**: use `STAR_CLASS(Foo)` / `STAR_STRUCT(Foo)` from
  `core/StarConfig.hpp` rather than writing `std::shared_ptr<Foo>` by hand.
- **Exceptions**: `STAR_EXCEPTION(MyException, StarException)` declares a
  project exception type.
- **Precompiled header**: `core/StarPch.hpp` is the PCH; every module uses
  `TARGET_PRECOMPILE_HEADERS(... REUSE_FROM star_core)` when
  `STAR_PRECOMPILED_HEADERS` is on (which is disabled when ccache is found).
- **Platform splits**: same-named files with `_unix`, `_windows`, `_sdl`,
  `_opengl`, `_pc` or `_steam` suffixes are selected in CMake by platform or
  build option (`StarThread_unix.cpp` vs `StarThread_windows.cpp`,
  `StarMainApplication_sdl.cpp`, `StarRenderer_opengl.cpp`, ...).
- **Formatting**: `.clang-format` at the repository root (LLVM style, 2-space
  indentation, no column limit).
- **Dependencies**: vcpkg manifest mode (`vcpkg.json`), with the vendored subset
  in `extern/` always compiled in.

## How the pieces fit together

1. **Bootstrapping**: `Root` (`game/StarRoot.*`) is created by `RootLoader`,
   which reads `sbinit.config` and command-line options via
   `VersionOptionParser`. `Root` owns `Assets` (`base/StarAssets.*`),
   `Configuration`, and every game database; it is the singleton accessed through
   `Root::singleton()`.
2. **Server**: `UniverseServer` is a `Thread` that listens for TCP connections
   (or accepts in-process ones), owns `WorldServerThread`s and
   `SystemWorldServerThread`s, and marshals `Packet`s between worlds and
   `UniverseConnection`s. `UniverseConnection` is a symmetric packet queue over a
   `PacketSocket` (`StarUniverseConnection.hpp`).
3. **Client**: `ClientApplication` starts `Root`, then a `UniverseClient`
   (`game/StarUniverseClient.*`). In single-player it also spins up a local
   `UniverseServer` and connects over `addLocalClient()`. The `UniverseClient`
   owns a `WorldClient` (which runs in a `WorldClientThread`), a
   `PlayerStorage`, `QuestManager`, `TeamClient` and the script contexts.
4. **Replication**: `game/StarNetPackets.hpp` defines `PacketType` and packet
   (de)serialization; `core/StarNetElement*.hpp` provides the field-level
   synchronization used by entities and worlds.
5. **Rendering**: the client's `WorldPainter` (`rendering/`) draws a
   `WorldRenderData` snapshot; UI is built from `windowing/` widgets and
   `frontend/` panes on the SDL/OpenGL renderer in `application/`.
6. **Scripting**: `LuaRoot` (`game/scripting/StarLuaRoot.*`) loads scripts from
   assets, creates `LuaContext`s and registers bindings; the same Lua engine
   (`core/StarLua.*`) also backs asset-time and interface scripts.
