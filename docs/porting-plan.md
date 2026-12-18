# Porting plan: cave mining mini-game (`vite/`)

A small, playable browser mining game that ports the behavior of OpenStarbound's
`MiningTool` / `BeamMiningTool` into a Vite + React project, rendered with the
pixelcore WebGL2 pixel-art engine.

The C++ code is the authority for the mining mechanics; the pixelcore skill is the
authority for the pixel-art method. This document records the plan and every choice
made for the port.

## Decisions

| topic | choice |
|---|---|
| Scope | Playable mini-game |
| Rendering | pixelcore engine (WebGL2, ES modules) |
| Stack | React (Vite) |
| Player | Side-view platformer (gravity, run, jump) |
| Setting | Underground cave |
| Frame | 640×360 internal pixel frame, whole-number output scale |
| Sound | None for this demo |
| Mechanics ported | brush radius + Shift alt radius, foreground/background layers, tile damage + harvest level, durability, beam tool mode, break particles |

## What is ported from the C++

Source read: `source/game/items/StarTools.cpp`, `source/game/items/StarTools.hpp`,
`docs/source.md`.

### `MiningTool::fire` (`StarTools.cpp`)

- Fires only when the tool is `ready()`.
- The brush area is `tileAreaBrush(radius, aimPosition, true)`, where
  `radius = blockRadius`, or `altBlockRadius` while shifting.
- Primary fire targets `TileLayer::Foreground`; secondary fire targets
  `TileLayer::Background`.
- The damage descriptor carries:
  - `type` – `tileDamageType` (default `"blockish"`),
  - `amount` – `tileDamage`, or `tileDamageBlunted` when the tool is worn out,
  - `harvestLevel` – the minimum tool level a tile may require.
- `world()->damageTiles(...)` answers `None`, `Protected` or a break.
  `Protected` plays the ding; a break costs `durabilityPerUse`.
- On a successful use: strike sound + block sound, and one material
  `miningParticle` per brush position.

### Durability (`MiningTool` + `DurabilityItem`)

- `durabilityStatus = 1 - durabilityHit / durability` clamped to `[0, 1]`.
- Each use adds `durabilityPerUse` to `durabilityHit`.
- At status 0 the tool is blunted (`tileDamageBlunted`, default 0.1) and is
  consumed when it cannot be repaired.

### `BeamMiningTool`

- Same layer/brush/damage rules, but continuous: damage is applied per tick
  while firing instead of per swing.
- Exposes `previewTiles(shifting)` – the tiles the beam would hit.
- Has its own durability accounting.

### Ported mechanics, concretely

| C++ concept | in the port |
|---|---|
| `blockRadius` / `altBlockRadius` | brush radius 1 tile (3×3), 2 tiles (5×5) while Shift |
| `TileLayer::Foreground` / `Background` | two tile grids; LMB mines foreground, RMB background |
| `tileDamage` / `tileDamageBlunted` | 1.0 per hit, 0.1 when blunted |
| `harvestLevel` | tiles have `minHarvestLevel`; too low → "protected" ding, no damage |
| `durability` / `durabilityPerUse` | 100 / 1, HUD bar, blunted at 0 |
| `miningParticle` | material-colored debris clusters on break |
| `BeamMiningTool` | a toggleable beam mode with preview tiles and per-tick damage |

Not ported: sounds, wiring tools, harvesting tool, item JSON loading, world
permissions, multiplayer.

## Scope

In:

- One cave level, side-view, with a walker that mines into terrain.
- Two tile layers, five tile kinds, ore drops, a small inventory.
- Pickaxe mode and beam mode, durability and harvest-level gating.
- Particles on break, HUD, a restart.

Out:

- Sound (explicitly declined for this demo).
- Crafting trees, enemies, combat, saving, multiple levels.
- Any network or server code.

## Architecture

`vite/` is re-scaffolded as a React Vite project.

```
vite/
  index.html
  package.json
  vite.config.js
  src/
    main.jsx
    App.jsx
    app.css
    engine/            # copied pixelcore engine (ES modules, zero deps)
    game/
      constants.js     # frame, tile size, tool stats, layer enums
      tiles.js         # tile kinds: ramp, hardness, harvest level, drop
      world.js         # two layers of tile grids + level layout
      player.js        # platformer body, input, aim
      tool.js          # pickaxe + beam logic, durability, damage
      particles.js     # break debris
      scene.js         # pixelcore planes, materials, lights, bake stages
      game.js          # app/scene wiring, fixed-step update
    ui/
      Hud.jsx
      Hud.css
```

The pixelcore engine is copied from
`.agents/skills/pixelcore/assets/engine/` into `src/engine/` and imported as
ordinary ES modules. Vite handles the module graph; nothing else is needed.

## Game design

### World

- Frame 640×360 at 8 px tiles → 80×45 tile grid.
- A hand-authored cave: a small open chamber on the left where the player
  spawns, ore seams embedded in walls and floor, a lower ledge reachable by
  digging down, bedrock border.
- Two layers:
  - **Foreground** – solid, collides, painted with full material detail.
  - **Background** – behind the player, mined with RMB, painted darker and
    lower contrast; it never collides.
- Breaking a foreground tile exposes the background tile behind it.

### Tile kinds

| kind | hardness (hits) | min harvest level | drop | ramp |
|---|---|---|---|---|
| dirt | 3 | 1 | dirt | warm brown |
| stone | 6 | 1 | stone | cool grey-blue |
| copper ore | 8 | 2 | copper | grey with copper flecks |
| iron ore | 12 | 3 | iron | grey with iron flecks |
| bedrock | ∞ | – | none | very dark, indestructible |

Ore tiles embed flecks of a metal ramp inside a stone body so the palette
carries the glint.

### Tool

- Pickaxe: harvest level 1, brush 1 (Shift: 2), damage 1/hit, durability 100.
- Beam: unlocked from the start for the demo, harvest level 1, continuous
  damage, preview highlight, costs durability per break.
- Swing cadence: ~0.28 s between pickaxe hits; the beam ticks damage at
  ~10 Hz while held.
- Blunted at durability 0: damage drops to 0.1, the HUD warns.
- Harvest-level upgrade: collecting ore raises the tool's level at fixed
  thresholds (copper → level 2, iron → level 3), so the deeper seams open up.

### Player

- 8 px body, ~14 px drawn figure, gravity, run, jump.
- Uses the pixelcore platformer mover on the foreground collision tilemap.
- Aim direction from the mouse; the pickaxe arm swings toward it.
- Spawn on the left chamber floor; camera follows with a dead zone.

### Controls

| input | action |
|---|---|
| A / D or ← / → | walk |
| Space | jump |
| mouse | aim |
| LMB (hold) | mine foreground |
| RMB (hold) | mine background |
| Shift | larger brush |
| B | toggle pickaxe / beam |
| R | restart |

### HUD (React)

- Durability bar with a blunted state.
- Inventory: dirt, stone, copper, iron counts.
- Tool mode (pick / beam) and harvest level.
- A compact controls hint.

### Particles

- On break, 4–8 square debris marks in the tile's ramp colors with gravity
  and a short life, drawn as pixelcore fx or simple world-space marks.
- One cluster per broken tile, not per brush cell, to avoid speckle.

## Rendering and art direction (pixelcore)

Following the pixelcore `game` route:

- **Planes**: sky/void back wall (haze), background tile layer, foreground
  terrain, near vignette/foreground rock strips.
- **Light**: one cool key light from above (the cave mouth), one warm lantern
  pool near the spawn, ore glints as small emissive accents with something to
  land on. Every emitter is a real light; no drawn halos.
- **Forms**: rock faces use relief with bumps; tile surfaces are pitched planes
  where the wall turns. Ore flecks are a material pattern in `u, v`, not
  stamped copies.
- **Materials**: each tile kind gets a ramp and a repeating unit (strata,
  grain, flecks) at a size tied to the short side.
- **Occlusion**: baked where tiles touch; the ground casts.
- **Palette**: a tight cave palette plus the metal ramps, snapped after
  lighting; ore glints are the rare accent.
- **Re-bake on change**: the scene is baked from the tile grids. When a tile
  breaks, the affected region is re-baked (full re-bake first; dirty-region
  re-bake if the measured cost is too high). The collision tilemap is updated
  in the same step.

## React integration

- `App.jsx` renders `<canvas>` plus `<Hud>`.
- `useEffect` creates the pixelcore app with the canvas, starts it, and
  disposes it on unmount.
- The game exposes a `subscribe(listener)` state channel; the HUD state
  (durability, inventory, mode, level) is throttled to ~10 updates/s so React
  never re-renders per frame.
- Input is read by the engine's input system; React handles only the HUD and
  a restart button.

## Implementation milestones

1. Re-scaffold `vite/` as React; copy the pixelcore engine; import it cleanly.
2. Block out the cave (planes, tile grids, key light, lantern) in a pixelcore
   debug view; check the views (`albedo`, `normal`, `light`).
3. Collision tilemap + player controller + camera.
4. Pickaxe mining: brush, layers, staged damage, harvest gate, durability.
5. Break particles, ore drops, inventory.
6. Beam mode with preview tiles.
7. HUD, restart, polish pass on light and materials.
8. Final capture and checks.

## QA

- `shot.mjs --strict`: 0 console errors, 0 exceptions, 0 failed requests,
  0 GL errors.
- Views: `albedo` flat and mid-tone; `normal` readable; `light` shows the
  structure alone; depth shows distinct planes.
- Mining behavior checks:
  - LMB mines foreground only; RMB mines background only.
  - Shift enlarges the brush.
  - A level-1 tool cannot damage a copper tile (it dings).
  - Durability falls per use; at 0 damage drops and the HUD warns.
  - Beam mode previews and damages the same tiles the pickaxe would.
- Determinism: same seed and time produce the same frame bytes.

## Risks

- **Re-bake cost**: per-break re-baking may be too slow on a big cave;
  fallback is a dirty-rect re-bake or painting tile changes as small surface
  patches.
- **Tilemap layering**: the pixelcore tilemap is one collision grid; the
  background layer is visual plus its own mining grid, not a second collider.
- **React/engine lifecycle**: the app must be created after the canvas mounts
  and disposed on unmount to avoid a second WebGL context on HMR.
- **Engine copy drift**: the engine is vendored, not a dependency; note the
  skill version when copying.
