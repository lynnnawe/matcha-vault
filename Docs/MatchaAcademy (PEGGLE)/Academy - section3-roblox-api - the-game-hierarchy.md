---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/the-game-hierarchy"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/the-game-hierarchy (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# The Game Hierarchy

As mention on the previous page, the game hierarchy is a live tree object that contains other objects inside making up the game space. Everything from players, parts, scripts, UI, and even lighting lives somewhere within the `game` object. Knowing where to look is essential to be successful in making your own scripts.

## The Root: game

`game` is the root of everything. Everything is a descendant of it, all parts and services.

## Key Services

Direct children of `game` are called **services**. They're special containers that organize the game making it easy to explore.

  | Service  | What does it contain?
  | `game.Workspace`  | All objects making up the visual world space
  | `game.Players`  | All currently connected players, this does not store the character model
  | `game.ReplicatedStorage`  | Shared assets that can be replicated and are accessible by server or client
  | `game.Lighting`  | Lighting and atmosphere - Stay away from this, it'll likely crash you a few times

You can access all of these directly from `game`.

```lua
local players = game.Players
local workspace = game.Workspace
```

## Workspace

`workspace` contains everything that you're seeing in the currently game in 3D space - parts, models, terrain, and other objects:

```lua
-- Same thing for both vars, either works
local ws = game.Workspace
local ws = workspace
```

## Players

`game.Players` contains a player object for all players currently connected:

```lua
local players = game.Players:GetPlayers()

for _, player in ipairs (players) do
    print(player.Name)
end
```

Player is NOT the character in Workspace

Player is not the physical representation of the the player in the game. That would be the character which is easily accessed by player.Character to get the `game.Workspace` representation of the player model.

```lua
local players = game.Players:GetPlayers()

for _, player in ipairs (players) do
    local player_character = player.Character
    if player_character then
        print("Player Character In Workspace: " .. player_character.Name)
    end
end
```

The Lua script above will print the player character's name if they're in `workspace`

## Navigating the Hierarchy

You can navigate using dot notation as you've likely seen above:

```lua
local door = game.Workspace.Door
```

Unsafe To Always Use Dot Notation

It's always a smart idea to use the Roblox `:FindFirstChild()` method from the API. If you use that and assign it to a local variable then check for validity it is much safer. Dot notation will cause errors if one part of the path is missing from `workspace`.

```lua
local door = game.Workspace:FindFirstChild("Door")

if door then
    print("Door found, no errors!")
else
    print("Door not found, no errors!")
end
```

## Viewing the Hierarchy with Matcha

Matcha makes it very easy to view the `game` hierarchy with their explorer tab at the top of the overlay.

- Open the overlay
- Press the **Explorer** tab at the top
- Press the drop down on different services such as Workspace or Players

## Summary

- `game` is the root of the place's hierarchy
- Services like `Workspace` and `Players` organize different parts of the game
- Navigation can be done with dot notation, but be careful of errors
- Use the Matcha explorer tab to your advantage to speed up scripting

Explorer in unfamiliar games

Use the explorer in a game you've never played and try to locate something within `workspace`.
