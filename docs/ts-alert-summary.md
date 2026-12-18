# Session Summary

## Question

**Does the `huangkaoya/ts-redalert2` repository have AI-controlled players for skirmish?**

## Answer

Yes. `ts-redalert2` has AI-controlled skirmish players.

- It includes a built-in bot that builds bases, collects resources, expands, produces units, scouts, defends, and attacks.
- Skirmish can also use custom uploaded AI bot scripts.
- AI players are identified and managed by [`BotManager`](https://github.com/huangkaoya/ts-redalert2/blob/main/src/game/BotManager.ts).
- The built-in behavior is implemented in [`BuiltInBot`](https://github.com/huangkaoya/ts-redalert2/blob/main/src/game/ai/thirdpartbot/builtIn/bot/bot.ts).

## Evidence Summary

- The repository README describes selecting a map, faction, and computer opponent for skirmish mode.
- `src/game/BotManager.ts` creates a bot for every combatant where `isAi` is true.
- `src/game/ai/thirdpartbot/builtIn/bot/bot.ts` implements the built-in AI's base building, missions, strategy, unit production, awareness, attacks, defense, and retreat behavior.
- `src/gui/screen/mainMenu/lobby/SkirmishScreen.ts` includes an interface for uploading custom AI bot scripts.
- The repository also contains AI mission, squad, threat, strategy, map, and queue-controller implementations.
