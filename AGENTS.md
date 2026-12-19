# Backgammon Wearable

Smart wearable (HarmonyOS watch) Backgammon game. Modes: against an AI (Easy, Medium, Hard) or two players passing the watch. It supports first-to-N match play with a doubling cube, undo, resign, saved games that can be continued, lifetime statistics, a tutorial, board themes and haptic feedback per game event. The board is drawn on a 2D `Canvas`; dice use a cryptographic random source. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page (`Index`) hosting a `Navigation` stack with a `pageMap` builder |
| SDK | Compatible HarmonyOS 6.0.0(20), target 6.0.2(22) (`build-profile.json5`) |
| Kits | ArkUI (`Canvas`, `NavPathStack`), ArkData (`preferences`), Sensor Service Kit (`vibrator`), Crypto Architecture Kit (`@ohos.security.cryptoFramework` random), Ability Kit, Performance Analysis Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Bundle name | `com.hmosdemos.wearable.backgammon` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home (new game, continue, tutorial, settings, stats) and `Navigation` host; `pageMap` routes `GamePage`, `WinPage`, `SettingsPage`, `StatsPage`, `TutorialPage`, `GameSetupPage` |
| `entry/src/main/ets/pages/GamePage.ets` | Game screen; delegates logic to the engine helpers below |
| `entry/src/main/ets/model/GameTypes.ets` | Enums (`Player`, `GamePhase`, `AILevel`, `GameMode`), `GameStateCore`, `THEMES`, `DEFAULT_SETTINGS`, `INITIAL_BOARD`, page param types |
| `entry/src/main/ets/model/GameStateModel.ets` | Observable game state, save and load of the running game in Preferences |
| `entry/src/main/ets/engine/MoveEngine.ets` | Pure rules: valid moves, apply move, bear-off, pip count |
| `entry/src/main/ets/engine/AIEngine.ets` | `selectMoves(state, level)`: Easy random, Medium greedy per step, Hard recursive lookahead over full move sequences |
| `entry/src/main/ets/engine/Game*Logic.ets` | Turn helpers split out of the page: dice, moves, doubling cube, AI turn |
| `entry/src/main/ets/components/BoardCanvas*.ets` | Board drawing (geometry, base layer, overlay with highlights and animation) |
| `entry/src/main/ets/components/DiceComponent.ets`, `GameView.ets` | Dice widget and game layout |
| `entry/src/main/ets/utils/` | `CryptoRandom` (`rollSecureDie`, `getRandomInt`), `SoundHapticManager`, `StatsManager`, `GamePersistLogic` (game over, match score, resign) |

## Game model

- `board` has 26 entries: index 0 to 23 are points 1 to 24 (positive = white checkers, negative = black), 24 is the white bar, 25 the black bar.
- Phases: `FIRST_ROLL`, `ROLLING`, `MOVING`, `PASS_DEVICE` (two-player hand-over), `DOUBLING`, `GAME_OVER`.
- `MoveEngine.detectGameResult` classifies a win as `normal`, `gammon` or `backgammon` for the statistics; `handleGameOver` adds only `cubeValue` to the match score.
- Keep `MoveEngine` and `AIEngine` free of UI state; they work on copies of `GameStateCore`.
- Preferences files: `backgammon_prefs` (settings, saved game with `hasSavedGame`, match score) and `backgammon_stats` (lifetime stats).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests under `entry/src/test` and `entry/src/ohosTest` are the DevEco templates only.

## Conventions

- Use `CryptoRandom` for dice and AI choices, not `Math.random`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
