---
repo: "arquezwin/mm2"
url: "https://github.com/arquezwin/mm2"
license: "none (all rights reserved by default)"
updated: "2026-10-21T21:59:11Z"
stars: 0
tags: [matcha, repo]
---

# arquezwin/mm2

> Murder Mystery 2 script for Matcha

- **GitHub:** https://github.com/arquezwin/mm2
- **License:** none (all rights reserved by default)

## Not included

- `mm2.lua` — obfuscated

## README

## MM2 for Matcha

A modular Murder Mystery 2 script for the Matcha executor with an INS UI menu.

### Early release notice

This project is in an early stage. It was built with help from AI, it has not been fully optimized, and there can be bugs or errors. If you run into one, please send me a DM about it. I would be glad to hear it and fix it.

### Run

Execute this in Matcha while you are in Murder Mystery 2:

```lua
loadstring(httpget("https://raw.githubusercontent.com/arquezwin/mm2/main/mm2.lua"))()
```

Press **P** to open or close the menu. Settings are saved per account (`mm2-settings-<userid>.json`) in your Matcha workspace. Colors reset on each launch.

### Features

#### Visuals
- **Live roles:** current Murderer, Sheriff, your own role, distance to the murderer, coins left on the map.
- **Player ESP:** box, name and role tag, distance, tracer. Murderer, Sheriff and innocents each have their own color.
- **Extras:** dropped gun ESP, coin ESP, murderer proximity alert with adjustable range.
- **Options:** show innocents, show yourself, max distance, text size, line thickness.
- Handles several murderers at once (zombie mode).

#### Automation
- **Auto farm coins:** glides to the nearest coin at an adjustable speed (8 to 24), optional noclip while farming.
- **Bag limit (0 to 100):** when full, hold position, reset your character, or try to finish the round with your equipped weapon.
- **Gun grab:** picks up a dropped gun and returns you to where you were, with an auto mode.
- **Anti-AFK:** sends an unused key press every 10 minutes.

#### Combat
- **Auto knife:** knife all, knife the sheriff, knife aura (range 7), auto end round.
- **Auto shoot:** with the Gun equipped, briefly aims the cursor at the nearest murderer (line of sight, range and delay adjustable), clicks, and restores the cursor. Not a true silent aim, since Matcha runs outside the game.
- **Sequences:** knife everyone, knife the sheriff, teleport / aim / shoot / return, end round.
- Never targets other murderers or players outside the round map.

#### Movement
- Noclip, infinite jump (adjustable power), anti fling.
- Local enemy hitbox expansion (adjustable size).
- Auto dodge when the murderer gets close (adjustable range).

#### Misc
- **Teleport:** to the murderer, to the sheriff, to a selected player, save and return to a location, aim the camera at a player.
- **Interface:** theme presets, opacity, rounding, background effects, status line, one-click unload.

#### Keybinds
Key chips are on the main actions only: left-click to rebind, right-click to change mode (Hold, Toggle, Always). Defaults: **F1** ESP, **F2** knife everyone, **F3** auto shoot, **F4** auto farm, **C** teleport / shoot / return, **G** grab gun, **N** noclip, **P** menu.

### Notes
- Roblox must stay focused for reset, knife clicks, shooting and anti-AFK.
- Auto farm and auto knife pause each other and other exclusive actions automatically.
- `mm2.lua` is an obfuscated build; the readable source is not published.
- Using scripts like this in a live game can get your account banned. Use at your own risk.
