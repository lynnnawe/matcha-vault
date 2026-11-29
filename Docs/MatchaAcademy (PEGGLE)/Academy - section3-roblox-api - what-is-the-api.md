---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/what-is-the-api"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/what-is-the-api (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# What is the Roblox API?

The Roblox API is a set of objects, properties, and functions that Roblox exposes to developers for game creation. You can utilize this to create your own scripts for whatever game you want. It is the bridge between your LuaVM code and the game engine itself.

## How It Works

When you join a Roblox game the engine creates a live object tree which shows all services within the game hierarchy. The API will give your script function within that tree to read and manipulate the game world.

```lua
-- Getting players with Roblox API
local players = game:GetService("Players"):GetPlayers()

-- Reading a property with Roblox API
local name = play.Name

-- Calling a method using Roblox API
local character = player.Character
local humanoid = character:FindFirstChild("Humanoid")
```

If it's not a part of Matcha's external API then it is likely a default roblox function or property.

## The global 'game' Object

Everything in a Roblox place stems from the global `game` object. It is the root of the entire hierarchy and starting point of **almost** every script:

From the `game` object you're able to reach every service, object, and instance in the game. This will be explored more in the future.

## The global "workspace" Shortcut

`workspace` is commonly used in place of `game.Workspace` or `game:GetService("Workspace")`. It is also the container for the game world itself, at least visually in 3D space.

So this:

```lua
game.Workspace.CurrentCamera
```

Is the same as this:

```lua
workspace.CurrentCamera
```

## API Documentation

You can either read the official Roblox API (https://create.roblox.com/docs) or also from Matcha API (https://matcha-latte.gitbook.io/matcha).

When unsure, use print

You can always use print to check what is in an object or if an object is valid. Always remember this.

Check documentation

If you're attempting to use a default Roblox API method call and it's failing to work then it's likely that Matcha has not ported that method over. In which case you'll need to either find a work around or make a suggestion.
