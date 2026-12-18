# OpenRA Session Summary

## Enemy skirmish AI / bot system

OpenRA does not have a single "enemy AI" class. It uses a modular bot system:

- Bot controller: [`OpenRA.Mods.Common/Traits/Player/ModularBot.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/Player/ModularBot.cs)
- Skirmish bot creation and assignment: [`OpenRA.Mods.Common/ServerTraits/SkirmishLogic.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/ServerTraits/SkirmishLogic.cs)
- Bot implementations/configuration: [`OpenRA.Mods.Common/Traits/BotModules/`](https://github.com/OpenRA/OpenRA/tree/bleed/OpenRA.Mods.Common/Traits/BotModules)
- Red Alert skirmish personalities: [`mods/ra/rules/ai.yaml`](https://github.com/OpenRA/OpenRA/blob/bleed/mods/ra/rules/ai.yaml)
- Other mod AI configurations: `mods/<mod>/rules/ai.yaml` for CNC, Tiberian Sun, and Dune 2000

Key behavior is split across modules:

- Base construction: `BaseBuilderBotModule.cs`
- Unit production: `UnitBuilderBotModule.cs`
- Attacks and defense squads: `SquadManagerBotModule.cs`
- Harvesting: `HarvesterBotModule.cs`
- MCV deployment: `McvManagerBotModule.cs`
- MCV expansion: `McvExpansionManagerBotModule.cs`
- Support powers: `SupportPowerBotModule.cs`

For example, `mods/ra/rules/ai.yaml` defines the **Rush**, **Normal**, **Turtle**, and **Naval** AI personalities and combines the modules above.

## Rendering code

The rendering code is mainly in C#:

- Core renderer: [`OpenRA.Game/Renderer.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Game/Renderer.cs)
- Sprite batching: [`OpenRA.Game/Graphics/SpriteRenderer.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Game/Graphics/SpriteRenderer.cs)
- World/UI renderables: [`OpenRA.Game/Graphics/`](https://github.com/OpenRA/OpenRA/tree/bleed/OpenRA.Game/Graphics)
- OpenGL implementation: [`OpenRA.Platforms.Default/Shader.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Platforms.Default/Shader.cs)
- World rendering orchestration: [`OpenRA.Mods.Common/Traits/World/WorldRenderer.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/World/WorldRenderer.cs)

### Shader language

OpenRA uses **GLSL**. Vertex and fragment shaders are in [`glsl/`](https://github.com/OpenRA/OpenRA/tree/bleed/glsl).

OpenRA uses:

- GLSL 1.40-style shaders on desktop OpenGL
- GLSL ES 3.0 on embedded platforms

The engine compiles the `#version {VERSION}` placeholder to `140` or `300 es` at runtime.

## 3D assets

OpenRA's 3D assets are **not `.glb` files**. It primarily uses legacy voxel formats:

- `.vxl` — voxel geometry
- `.hva` — voxel limb/animation hierarchy

Relevant locations:

- Mod mappings: [`mods/ts/sequences/voxels.yaml`](https://github.com/OpenRA/OpenRA/blob/bleed/mods/ts/sequences/voxels.yaml)
- Loader: [`OpenRA.Mods.Cnc/Graphics/VoxelLoader.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Cnc/Graphics/VoxelLoader.cs)
- 3D renderer: [`OpenRA.Mods.Cnc/Traits/World/ModelRenderer.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Cnc/Traits/World/ModelRenderer.cs)

The original Tiberian Sun `.vxl` and `.hva` files come from the game content archives and are not stored in this repository. OpenRA reads them from `mods/ts/mod.yaml` content packages and the support directory.
