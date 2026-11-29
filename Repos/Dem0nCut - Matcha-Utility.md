---
repo: "Dem0nCut/Matcha-Utility"
url: "https://github.com/Dem0nCut/Matcha-Utility"
license: "MIT License"
updated: "2026-10-29T19:41:26Z"
stars: 0
tags: [matcha, repo]
---

# Dem0nCut/Matcha-Utility

> All-in-one Utility tab for the Matcha Roblox executor: teleport, tween, orbit and follow players, path/address TP, multi-color tracers, favorites with join alerts, hotkeys and anti-AFK.

- **GitHub:** https://github.com/Dem0nCut/Matcha-Utility
- **License:** MIT License

## Scripts

- [[matcha_utility (Dem0nCut)]] — `matcha_utility.lua` (979 lines)

## README

## Matcha Utility

An all-in-one **Utility** tab for the [Matcha](https://huoadf.github.io/matcha-docs/) Roblox executor. It adds the everyday tools Matcha doesn't have: teleporting to players or to any object, orbit and follow, multi-color tracers, favorites with join alerts, hotkeys and anti-AFK.

Works without Matcha Pro / hybrid mode.

### Install

Paste this into Matcha and run it:

```lua
loadstring(httpget("https://raw.githubusercontent.com/YOUR_USERNAME/matcha-utility/main/matcha_utility.lua"))()
```

The script is always loaded from this repository, so you get updates automatically the next time you run it. GitHub can take a few minutes to serve a new version.

Running it again reloads the tab cleanly: the previous run's loops, tracers and movements are stopped first.

### Features

#### Players
- **Server** page: pick any player on the server from the dropdown, then **Teleport**, **Tween**, **Orbit** or **Follow** them, or toggle a **Tracer** on them.
- **Favorites** page: the same actions on your favorites, plus **Remove favorite** and **Join / leave alerts**.
- Favorites show as `---- name ----` and are listed first. They are saved by UserId, so they survive name changes.
- The player lists update automatically when someone joins or leaves.

#### Path / address
Paste an instance path or a memory address, then **Teleport** or **Tween** to it:
- Path: `game.Workspace.Map.Builds.Dungeon` (names with spaces: `game.Workspace["My Model"]`)
- Address: `0x1ED5DA92AF0`. Useful when several objects share the same path. The search runs in the background, so the game doesn't freeze.

Models are reached through their parts, so it works even when the model has no readable PrimaryPart.

#### Settings
- **Back**: returns to where you were before the last teleport, tween, orbit or follow. Press it again to undo.
- **Stop tween / orbit / follow** and **Remove all tracers**.
- Tween speed, height above the target, orbit radius and speed, and follow distance.

#### Tracers
A line from above your head to each traced player, one color per player. When the player is off-screen, the line points to the edge of the screen in their direction, so you know which way to turn. You can trace several players at once.

#### Hotkeys
Go back, Stop moving, TP to the selected player, TP to the path, and toggle a tracer on the selected player. No key is bound by default: click a key box to bind one, and right-click it to change the mode.

#### Anti-AFK
Sends a mouse jiggle (or a jump) at a set interval to avoid the idle kick. It only acts while Roblox is the active window, so no input ever goes to another app.

#### Status
The last action or error is shown at the bottom of the right column.

### Saved data

Saved locally in your Matcha workspace folder (for example `C:\matcha\workspace\MatchaTP\`):
- `favorites.txt`: your favorite players
- `settings.txt`: sliders, anti-AFK and hotkey bindings

Updating the script never touches these files.

### Notes

- Teleporting moves your own character on your client. Whether a game accepts it depends on that game's own checks.
- Use it at your own risk and respect the rules of the games you play in.
