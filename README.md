<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="resources/images/OpenFrontLogoDark.svg">
    <source media="(prefers-color-scheme: light)" srcset="resources/images/OpenFrontLogo.svg">
    <img src="resources/images/OpenFrontLogo.svg" alt="OpenFront logo (upstream project)" width="300">
  </picture>
</p>

# OpenFrontIO-mainEdit

**A gameplay mod of [OpenFront.io](https://github.com/openfrontio/OpenFrontIO).** It adds click-directed "targeted" attacks, a delayed and contestable encirclement rule, port-based warship repair, a no-naval game mode, armored transport ships, free-text chat and bot-filled public lobbies to the open-source browser RTS.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Assets: CC BY-SA 4.0](https://img.shields.io/badge/Assets-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6)
![Tests](https://img.shields.io/badge/vitest-582%2F587%20passing-yellow)

> **Upstream credit.** The game engine, maps, art, translations and almost all of the code are the work of
> [OpenFront and Contributors](https://github.com/openfrontio/OpenFrontIO). OpenFront is itself a fork/rewrite of
> [WarFront.io](https://github.com/WarFrontIO). This repository starts from a snapshot of upstream `main` taken on
> 2026-02-28 (matching upstream commit `aa451e217f`). Everything listed under [What this mod changes](#what-this-mod-changes)
> was written by me, Samuel Gu, on top of that snapshot. Ignoring whitespace, the diff against that upstream commit is about 450 added and 40 removed lines across 27 files in `src/`.

---

## Contents

- [What this mod changes](#what-this-mod-changes)
  - [1. Targeted attacks](#1-targeted-attacks)
  - [2. Delayed encirclement annexation](#2-delayed-encirclement-annexation)
  - [3. Port-based warship repair](#3-port-based-warship-repair)
  - [4. "Disable Boats" game mode](#4-disable-boats-game-mode)
  - [5. Bot-filled public lobbies](#5-bot-filled-public-lobbies)
  - [6. Armored transport ships](#6-armored-transport-ships)
  - [7. Free-text chat](#7-free-text-chat)
- [How the engine works (upstream architecture)](#how-the-engine-works-upstream-architecture)
- [Quick start](#quick-start)
- [Test status](#test-status)
- [Project structure](#project-structure)
- [Design experiments](#design-experiments)
- [License and credits](#license-and-credits)

---

## What this mod changes

### 1. Targeted attacks

In stock OpenFront, an attack on a neighbour starts along your **whole** shared border and spreads evenly. This mod adds a
**Targeted Attacks** game option (`GameConfig.weightedAttacks`). When it is on, the tile you click becomes the objective, and
the front pushes toward that point instead of spreading everywhere.

How it works:

1. **The click travels with the intent.** `AttackIntentSchema` (zod, [`src/core/Schemas.ts`](src/core/Schemas.ts)) gains an
   optional `targetTile`. The client ([`Transport.ts`](src/client/Transport.ts),
   [`ClientGameRunner.ts`](src/client/ClientGameRunner.ts)) sends the clicked tile, and
   [`ExecutionManager.ts`](src/core/execution/ExecutionManager.ts) passes it into `AttackExecution`.
2. **Seeding at the nearest border tile.** In [`AttackExecution.ts`](src/core/execution/AttackExecution.ts), the attack
   scans your border tiles that touch the target and picks the one with the smallest Manhattan distance to the clicked tile.
   It starts the frontier there instead of along the whole border. If no border tile qualifies, it falls back to the stock
   behaviour.
3. **Biasing the frontier.** Conquest order comes from a min-priority queue. Upstream's priority already mixes a random
   term, terrain weight (plains 1, highland 1.5, mountain 2) and how surrounded the tile is. The mod adds a
   distance penalty:

   ```ts
   distancePenalty = manhattanDist(neighbor, clickedTile) * 2;
   priority = random(10..16) * (1 - ownedNeighbours * 0.5 + terrain / 2) + distancePenalty + tickNow;
   ```

   Tiles closer to the click are popped first, so the front reaches toward the target. The random and terrain terms still
   apply, so the result is a biased push, not a straight line.
4. **AI nations use it too.** When the option is on, AI nations
   ([`AiAttackBehavior.ts`](src/core/execution/utils/AiAttackBehavior.ts)) launch attacks from a random tile on their
   shared border with the target. That gives them a localised front instead of a full-border advance.
5. **UI.** There are toggles in the single-player and host-lobby modals. A **"targeted attack"** item is added to the
   radial menu ([`RadialMenuElements.ts`](src/client/graphics/layers/RadialMenuElements.ts)), and a user setting
   ([`UserSettings.targetedAttacks`](src/core/game/UserSettings.ts), [`SettingsModal.ts`](src/client/graphics/layers/SettingsModal.ts))
   shows or hides it.

```mermaid
flowchart LR
    A["Click / radial menu<br/>(client)"] -->|"SendAttackIntentEvent<br/>+ targetTile"| B["Transport<br/>(WebSocket)"]
    B --> C["zod AttackIntentSchema<br/>(validated on server)"]
    C --> D["Server stamps intent<br/>into a turn"]
    D -->|"same turn broadcast<br/>to every client"| E["ExecutionManager<br/>(intent -> Execution)"]
    E --> F["AttackExecution"]
    F --> G["Seed: own border tile<br/>nearest the click"]
    G --> H["Min-priority frontier<br/>+ 2 x Manhattan distance<br/>to the click"]
```

### 2. Delayed encirclement annexation

Upstream annexes an encircled pocket of territory on the same tick it is detected. In this mod,
[`PlayerExecution.ts`](src/core/execution/PlayerExecution.ts) queues the pocket as a `PendingAnnexation` instead:

- The annexation runs **30 ticks later (3 seconds at 10 ticks/s)**.
- The defending player immediately gets a new `TERRITORY_ENCIRCLED` message: *"Warning: Territory encircled! Annexation in 3 seconds!"*
- When the timer expires, every tile in the pocket is **checked again**. If any tile has changed owner, for example because
  the defender broke out, the annexation is cancelled.

This turns encirclement from an instant consequence into a short window the defender can react to.

### 3. Port-based warship repair

Upstream warships heal a flat 1 HP per tick as long as their owner has any port, wherever the ship is. This mod
([`WarshipExecution.ts`](src/core/execution/WarshipExecution.ts), constants moved into
[`DefaultConfig.ts`](src/core/configuration/DefaultConfig.ts)) adds a proximity bonus:

| Condition | Heal per tick |
|---|---|
| Owner has no ports | 0 |
| Owner has at least one port | 1 (`warshipPortHealAmountBase`) |
| ...and a friendly port within 30 tiles (`warshipPortHealRange`) | 1 + 4 = **5** (`warshipPortHealAmountBonus`), new in this mod |

The nearby-port lookup uses the engine's spatial query `mg.nearbyUnits(tile, 30, [Port])`. This gives ports a defensive
naval role: a damaged fleet has a reason to fall back to the coast.

### 4. "Disable Boats" game mode

A new `disableBoats` game option. `DefaultConfig.isUnitDisabled` then disables **Transport Ships, Warships and Ports**, and
the transport-boat cap (`boatMaxNumber`) returns 0. The result is a land-only mode. It can be toggled from the single-player and host-lobby
screens.

### 5. Bot-filled public lobbies

When a public game starts, [`GameServer.ts`](src/server/GameServer.ts) fills every empty slot up to `maxPlayers` with bot
players (`Bot 1`, `Bot 2`, ...). `PlayerSchema` gains an `isBot` flag, and `GameRunner` maps it to `PlayerType.Bot`, so these
slots join the game as bot-type players rather than humans. I have not yet play-tested whether these slots spawn and
play like upstream's AI bots, so treat this one as experimental.

### 6. Armored transport ships

Upstream transport ships have 1 HP, so a single warship shell sinks them. In this mod the **boat** item in the radial menu
opens a sub-menu with four options: Standard (free) or **+1 / +2 / +3 armor**, each level costing 100,000 gold (times the
game's gold multiplier). Each armor level raises the transport's max HP by 250
([`UnitImpl.ts`](src/core/game/UnitImpl.ts), [`TransportShipExecution.ts`](src/core/execution/TransportShipExecution.ts)),
against warship shells that deal 200-300 damage. The armor level travels in the boat intent (`extraArmor`, validated by zod)
and the gold is charged when the boat launches.

To keep this balanced, [`WarshipExecution.ts`](src/core/execution/WarshipExecution.ts) also changes how warships engage
transports: a warship now fires **one** shell per transport and then moves on, and it pays the normal reload time for that
shot (upstream let warships skip the reload against transports).

### 7. Free-text chat

Upstream chat only allows preset quick-chat phrases. The chat modal ([`ChatModal.ts`](src/client/graphics/layers/ChatModal.ts))
gains a text box for a custom message to a selected player. The quick-chat schema accepts keys of the form `custom.<text>`,
and [`QuickChatExecution.ts`](src/core/execution/QuickChatExecution.ts) and `EventsDisplay.ts` show that text as-is instead
of looking up a translation.

---

## How the engine works (upstream architecture)

This is upstream OpenFront's design, summarised so the changes above make sense. It is not my work.

- **Deterministic lockstep.** Clients never send game state, only *intents* (attack, build, boat, alliance and so on).
  These are validated with zod schemas in `src/core/Schemas.ts`.
- **The server orders, the clients simulate.** The game server collects intents and stamps them into numbered turns, then
  broadcasts each turn. Every client runs the same deterministic simulation (seeded PRNG) on those turns, so all clients
  stay in sync without streaming the map.
- **Executions.** Each intent becomes an `Execution` object (`src/core/execution/*`). The `GameRunner` ticks it at
  **10 ticks per second**. Attacks, units, players and AI nations are all executions. That is why every mod feature above
  is a change to an execution or to the config/schema layer.
- **Client stack.** TypeScript, Vite, Lit web components, Tailwind, Pixi.js 8 rendering. The server is Node with
  Express and `ws`. Maps are produced by a Go map generator (`map-generator/`).

See [`docs/Architecture.md`](docs/Architecture.md) for upstream's own description.

---

## Quick start

Requires Node.js and npm (upstream asks for npm 10.9.2+; tested here with Node 24.12 / npm 11.6).

```bash
git clone https://github.com/SamHamMan7/OpenFrontIO-mainEdit.git
cd OpenFrontIO-mainEdit
npm run inst          # npm ci --ignore-scripts
npm run dev           # Vite client + game server (tsx)
```

Then open the URL Vite prints (`npm run dev` itself was not exercised for this README; the install, type-check, Vite
build and unit tests below were), start a **Single Player** game, and turn on **Targeted Attacks** and/or **Disable Boats**
in the game options.

Other commands:

```bash
npx tsc --noEmit      # type-check (passes with 0 errors)
npm test              # vitest
npm run build-prod    # tsc + production vite build
```

## Test status

I am reporting this honestly rather than showing a green badge. `npx vitest run` gives **582 of 587 tests passing**
(71 of 75 files). The 5 failures are upstream tests that still expect the old behaviour this mod changed:

| Failing test | Why |
|---|---|
| `TranslationSystem` - en.json keys in sync | The targeted-attack setting's label and description (`user_setting.targeted_attacks_label` / `_desc`) are not yet in `resources/lang/en.json` |
| `MessageTypeClasses` | The new `TERRITORY_ENCIRCLED` message type has no CSS class mapping yet |
| `Warship` - heals only if player has port | The test expects upstream's flat 1 HP/tick, but a ship near a friendly port now heals 5 |
| `TrainStation` - City stop, allied trade (2 tests) | The mod dropped the tile argument from `addGold`, and these tests still expect it |

The server test suite (`vitest run tests/server`) and the perf scripts were not run for this README.

---

## Project structure

```
src/
  client/        Lit UI, Pixi renderer, input, radial menu, lobby/solo modals
  core/
    execution/   Per-tick game logic (AttackExecution, PlayerExecution, WarshipExecution, AI ...)
    game/        Game model, map, units, user settings
    configuration/ Balance constants (DefaultConfig)
    Schemas.ts   zod schemas for intents, game config and players
  server/        Express + ws game server, lobbies, turn stamping
resources/       Maps, images, translations (upstream assets, CC BY-SA 4.0)
map-generator/   Go tool that builds the game maps (upstream)
tests/           vitest suites (upstream, plus tests for client Utils)
docs/            Upstream architecture and API docs
```

Files touched by this mod (beyond schemas and UI wiring): `AttackExecution.ts`, `AiAttackBehavior.ts`,
`PlayerExecution.ts`, `WarshipExecution.ts`, `DefaultConfig.ts`, `GameServer.ts`, `GameRunner.ts`,
`TransportShipExecution.ts`, `UnitImpl.ts`, `QuickChatExecution.ts`, `RadialMenuElements.ts`, `ChatModal.ts`,
`EventsDisplay.ts`, `SettingsModal.ts`, `UserSettings.ts`, `SinglePlayerModal.ts`, `HostLobbyModal.ts`.

---

## Design experiments

An earlier version (commit `bf201a3`) prototyped a **resource-extraction economy**. Hand-placed oil and gold deposit
clusters were generated on the World and Europe maps, and a new *Extraction Site* building produced oil or gold every 30
ticks. I removed it in `2ff42ac` to focus on the combat changes. It is kept in history as a design exploration.

---

## License and credits

OpenFront source code is licensed under the **GNU Affero General Public License v3.0**, and this mod inherits that license.

Current copyright notices appear in:

- Footer: "© OpenFront and Contributors"
- Loading screen: "© OpenFront and Contributors"

Modified versions must preserve these notices in reasonably visible locations. This mod keeps them unchanged.

See the [LICENSE](LICENSE) for complete requirements.
For asset licensing, see [LICENSE-ASSETS](LICENSE-ASSETS).
For license history, see [LICENSING.md](LICENSING.md). See also [CREDITS.md](CREDITS.md).

- **Upstream game:** [openfrontio/OpenFrontIO](https://github.com/openfrontio/OpenFrontIO), © OpenFront and Contributors
- **Original project:** [WarFront.io](https://github.com/WarFrontIO)
- **Mod author:** Samuel Gu ([@SamHamMan7](https://github.com/SamHamMan7))

To play the official game, visit [openfront.io](https://openfront.io/). To contribute to the game itself, please
contribute upstream.
