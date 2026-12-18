Several GitHub projects build *Command & Conquer: Red Alert*–style real-time strategy (RTS) engines or original base-building RTS games with **Three.js**:

### Red Alert 2 Reimplementations in Three.js

* **[huangkaoya/ts-redalert2](https://github.com/huangkaoya/ts-redalert2)** — An open-source TypeScript browser reimplementation of *Red Alert 2* (with *Yuri's Revenge* support in development) built with Three.js, React, and Vite under a GPL-3.0 license. It supports skirmish play, replays, and local importing of legally owned *Red Alert 2* art assets rather than bundling copyrighted game data.
* **[harshilmathur/openra2](https://github.com/harshilmathur/openra2)** — A clean-room, open-source RTS engine under GPLv3 that uses a Three.js isometric renderer and supports both classic mode (pointing to your own *Red Alert 2* / *Yuri's Revenge* files) and an original asset mode that runs without owning the game.

### Original Three.js RTS & Base-Building Projects

* **[avihaymenahem/voltmarch](https://github.com/avihaymenahem/voltmarch)** — An original browser-based RTS built in Three.js featuring three factions, an ore economy, base building, and an AI opponent, with art generated from code.
* **[andvolodko/three.js-rts-ecs-engine](https://github.com/andvolodko/three.js-rts-ecs-engine)** — An MIT-licensed TypeScript RTS engine demo using Three.js alongside an Entity Component System (ECS) architecture, pathfinding, and socket-based multiplayer networking.

### Quick Comparison

| Repository | Style / Inspiration | Stack & License | Asset Approach |
| --- | --- | --- | --- |
| `huangkaoya/ts-redalert2` | *Red Alert 2* / *Yuri's Revenge* | TypeScript, React, Vite, Three.js (GPL-3.0) | Bring your own *RA2* assets |
| `harshilmathur/openra2` | *Red Alert 2* / *Yuri's Revenge* | Three.js isometric renderer (GPLv3) | Classic *RA2/YR* files or built-in original assets |
| `avihaymenahem/voltmarch` | Original RTS (ore economy & base building) | Three.js browser RTS | Code-generated art |
| `andvolodko/three.js-rts-ecs-engine` | RTS engine demo / architecture | TypeScript, ECS, Three.js, sockets (MIT) | Demo engine setup |