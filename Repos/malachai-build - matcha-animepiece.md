---
repo: "malachai-build/matcha-animepiece"
url: "https://github.com/malachai-build/matcha-animepiece"
license: "none (all rights reserved by default)"
updated: "2026-11-01T01:16:53Z"
stars: 0
tags: [matcha, repo]
---

# malachai-build/matcha-animepiece

> Anime Piece - Update 1 automation menu for the Matcha executor (laced.club), ported from matcha-bloxfruits

- **GitHub:** https://github.com/malachai-build/matcha-animepiece
- **License:** none (all rights reserved by default)

## Scripts

- [[loader (malachai-build)]] — `loader.lua` (159 lines)
- [[anime_piece.full (malachai-build)]] — `dist/anime_piece.full.lua` (2507 lines)
- [[00_core (malachai-build)]] — `src/00_core.lua` (1273 lines)
- [[05_uelib (malachai-build)]] — `src/05_uelib.lua` (582 lines)
- [[10_ui (malachai-build)]] — `src/10_ui.lua` (100 lines)
- [[40_combat (malachai-build)]] — `src/40_combat.lua` (178 lines)
- [[60_afq (malachai-build)]] — `src/60_afq.lua` (176 lines)
- [[70_fruit (malachai-build)]] — `src/70_fruit.lua` (192 lines)
- [[90_main (malachai-build)]] — `src/90_main.lua` (12 lines)

## README

## matcha-animepiece

Anime Piece - Update 1 automation menu for the Matcha Luau executor (laced.club UI).
Ported from [matcha-bloxfruits](https://github.com/malachai-build/matcha-bloxfruits): same loader,
core (Matcha shims, fling-free root control, `tweenTo`, run-bound shutdown) and UE menu library;
the game features are new. Game map, remotes and the live checks behind them:
[docs/ANIME_PIECE.md](docs/ANIME_PIECE.md).

### Load (one line)

```lua
loadstring(httpget("https://raw.githubusercontent.com/malachai-build/matcha-animepiece/main/loader.lua"))()
```

Single-file fallback (same code, one chunk, no loader cleanup on failure):

```lua
loadstring(httpget("https://raw.githubusercontent.com/malachai-build/matcha-animepiece/main/dist/anime_piece.full.lua"))()
```

To load from a mirror or a dev build, set `_G.LACED_BASE = "https://.../src/"` before running the loader.
Remotes (`FireServer`) need Matcha Pro / Hybrid mode.

### Features

| Control | What it does | Live tested |
|---|---|---|
| Auto Farm Quest | Takes the highest regular kill quest for your level (001 Bandit Lv 0 ... 026 Special Student Lv 190), quits any other active quest, accepts remotely, flies to the quest area and attacks with remote M1. Quests complete at N/N and the game repeats them; on level-up it switches tier. Boss quests are not included. | Yes (quest 001: a kill every ~3 s, repeats on its own) |
| Auto Farm Fruits | Flies to a spawned world fruit, stands on it and presses E. Pauses Auto Farm Quest meanwhile. | No (no fruit spawned while testing) |
| Auto Store Fruits | Stores every fruit tool in the backpack or hand. | No |
| Auto Fruit Gacha / Roll Gacha Now | Sends Luzefe's spin request whenever the game allows a roll (money and cooldown). | No (a roll spends money) |
| Settings | Fly speed (flights over 300 studs are capped at 250 studs/s), attack distance, swings per second. | |

### Layout

| File | Contents |
|---|---|
| `loader.lua` | Fetches and runs the chunks below in order; validates each download, pcalls each chunk, checks its load markers, cleans up on failure. |
| `src/00_core.lua` | Shared core from the Blox Fruits build (some of its Blox Fruits state remains, unused here). |
| `src/05_uelib.lua` | UE library download (3 tries) and adapter. |
| `src/10_ui.lua` | Window, unload hook, Main and Settings tabs. |
| `src/40_combat.lua` | `AP`: player data (`PlayerStats`), enemies, remote M1, flight. |
| `src/60_afq.lua` | Auto Farm Quest: quest table and loop. |
| `src/70_fruit.lua` | World fruit farm, auto store, fruit gacha. |
| `src/90_main.lua` | Keep-alive loop (must stay last). |
| `dist/anime_piece.full.lua` | The chunks concatenated (single-chunk fallback; `build.sh`). |
| `tools/matcha_mcp.py` | Minimal client for the local Matcha MCP server, for live probing. |

### Rebuild and check

```bash
bash check.sh
```

`check.sh` rebuilds `dist/anime_piece.full.lua`, runs luau-lsp on every file (0 syntax errors required)
and checks every chunk is listed in the loader and has its end marker.

### Matcha notes (this game)

`GetAttribute` on a non-empty string attribute kills the thread even inside `pcall` (read the
`PlayerStats` StringValues instead), `CFrame.lookAt` is not bound, `GuiObject.Visible` reads `nil`.
The general Matcha rules from the Blox Fruits build still apply: `error()` does not raise (use
`assert`), `task.delay`/`task.defer` never run, `task.spawn` forwards no arguments, `IsA` always returns
true (compare `ClassName`), and a CFrame write is thousands of memory writes (never per frame).

## Doc: docs/ANIME_PIECE.md

### Anime Piece - Update 1: game map for the port

PlaceId `134039915751463`. Mapped live through the Matcha MCP on 2026-10-31.

#### Matcha quirks found in this game

- `Instance:GetAttribute(name)` on a **non-empty string attribute kills the whole exec**, even inside
  `pcall` (seen on the player's `ActualQuest`, `LastQuest`, `CurrentLocation`, `Title`, `ActualTool`).
  Boolean/number attributes read fine (`InQuest`, `CanGacha`, `FirstFruitSpin`). Use the
  `PlayerStats` StringValues below instead: `StringValue.Value` reads fine.
- `GuiObject.Visible` reads `nil` (unsupported). `TextLabel.Text` reads fine.
- `CFrame.lookAt` is not bound. Build facing with `CFrame.new(x,y,z) * CFrame.fromOrientation(0, math.atan2(-dx, -dz), 0)`.
- An MCP `matcha_exec` returns at the first yield; output after a `task.wait` shows up in `matcha_logs`.
- Enemies and NPCs far from the player are streamed out: the model exists but has no `HumanoidRootPart`.

#### Player data

`ReplicatedStorage.Shared.PlayerStats[<player name>]`:

| Path | Type | Meaning |
|---|---|---|
| `Infos.Level` | IntValue | real level (the `Level` attribute lags) |
| `Infos.Money` | IntValue | money |
| `Quest.QuestId` | StringValue | current quest id without zero padding (`"2"` for quest `002`); `""` or missing when none |
| `Quest.Progress` | IntValue | kills/items done on the current quest |
| `Build.ActualFruit` | StringValue | eaten fruit, `"None"` when none |
| `Build.ActualFightingStyle` | StringValue | e.g. `"Melee"` |
| `Unlockeds.Fruits` | Folder | stored fruits |
| `Infos.LastFruitTimeSpin` | (appears after the first spin) | gacha cooldown stamp |

Player attribute `InQuest` (bool). Quest UI: `PlayerGui.Interfaces.Screen.Quest.Current.Header.Title`
and `.Description` (`"... (9/10)"`).

#### Remotes (`ReplicatedStorage.Remotes`)

| Remote | Call | Use |
|---|---|---|
| `Combat Event` | `FireServer(combo)` with combo 1..4 | M1 with the equipped tool. Server hit box in front of the root; standing 3 studs in front of an enemy, facing it, hits. Verified: Bandit 20 HP, 5 per hit. `Balancing Data.M1Cooldown` = 0.38 s. |
| `Dialogue Event` | `FireServer({"Quest", "001"})` | accept a quest (what the Yes button sends) |
| `Dialogue Event` | `FireServer({"SpinFruit", ""})` | fruit gacha roll (Luzefe, Foosha 250,13,-1205); needs money >= price and the cooldown over |
| `Quest Event` | `FireServer("Quit")` / `FireServer("Repeat")` | abandon / repeat the current quest |
| `Physical Fruits Event` | `FireServer("Eat"|"Drop"|"Storage", fruitName)` | act on a fruit tool you hold |
| `Fruit Notifier Event` | server -> client `(fruitName, position)` / `("Colleted")` | world fruit spawned / taken |

#### World

- Enemies: `Workspace.World.Playability.Enemys`, models named `"<Name> [<level>+]"` (bosses have no tag).
- Quest areas: `Workspace.World.IgnoreList["Quest Indicator"]`, one Part per quest, named by the quest
  number without padding (`"1"`, `"13"`). Its position is the **target area**, not the giver.
- Quest givers: `Workspace.World.IgnoreList.Npcs.Interactive.<Island>.<NPC>` (streamed per island).
- World fruit spawn points: `Workspace.World.IgnoreList["Fruits Spawn"]` (19 `Point` parts).
- Fruits in the game: Copy, Kilo, Warrior, Bomb, Flame, Emperor, Scarlet, Quake, Beast, Light, Infinity, Vessel.

#### Kill quests

| Id | Giver | Target model name | Level | Kind |
|---|---|---|---|---|
| 001 | Zack | Bandit [0+] | 0 | mob |
| 003 | Robe | Higaro's bandit [20+] (curly apostrophe) | 20 | mob |
| 006 | Relouneibor | Higaro | ? | boss |
| 007 | Adventurer | Warrior Monkey [45+] | 45 | mob |
| 009 | Melancio | Knight Monkey [60+] | 60 | mob |
| 010 | Adventurer Girl | King Monkey | ? | boss |
| 011 | Luna | Red Brawler [75+] | 75 | mob |
| 013 | Kairon | Robot [90+] / Robot [100+] | 90 | mob |
| 014 | Shiro | Robot King | ? | boss |
| 016 | Yoko | Robot 15, Robot 16 | ? | boss |
| 017 | Kaito | Crimson King | ? | boss |
| 019 | Naori | Frieza | ? | boss |
| 020 | Noob Player | Corrupted Player [150+] | 150 | mob |
| 021 | Master Player | Pro Player [150+] | 150 | mob |
| 024 | Novice Sorcerer | Jujutsu Student [165+] | 165 | mob |
| 026 | Yaz | Special Student [190+] | 190 | mob |
| 027 | Nando | Overtime Sorcerer | ? | boss |
| 029 | Lito | White Panda | ? | boss |

The other ids (002, 004, 005, 008, 012, 015, 018, 022, 023, 025, 028, 030) are collect/deliver quests.
