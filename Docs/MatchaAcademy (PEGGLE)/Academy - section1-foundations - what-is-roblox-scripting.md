---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/what-is-roblox-scripting"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/what-is-roblox-scripting (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# What is Roblox Scripting?

Roblox is built on the idea of scripting. The games/places themselves are created using script files, which contain code instructing the game on what to do. Without scripts, a Roblox place would just be a static baseplate with no interactions or behavior.

## Lua and Luau

Roblox scripts are written in the **Lua** language, a simple and beginner-friendly language; however, Roblox uses an extended version called **Luau** which adds more features to the language itself.

- Additional safety features
- Performance improvements

For beginners the differences won't be easily noticeable, but when referring to **Lua** in future cases relating to Roblox it will almost always be referencing **Luau**.

## How Scripts Fit Into Roblox

Roblox scripts execute Lua code, which allows you to interact with parts of the game using their **Roblox API**.

The Roblox API includes objects in Workspace, properties of objects, attributes, and other functions:

```lua
-- Moving a part (Future: Setting your HumanoidRootPart to a position to teleport).
workspace.Part.Position = Vector3.new(0, 10, 0) -- You can either set the part's position to another part's position directly or create your own Vector3 to set it to.

-- Giving a player leaderstats points (General example, not very useful for future scripting).
player.leaderstats.Points.Value += 1
```

Keep in mind there will be some limited functionality due to the current LuaVM limitations. However, as more functionality is added to Matcha the expanse of what we can make in scripts will grow.

## What Scripting Unlocks

This will again be more on the side of generally inside Roblox scripting, not the Matcha LuaVM from here down:

- Game mechanics - combat, movement, collection of items, completing a task.
- Leaderboard stats being updated and data being saved.
- NPC pathing, interaction, and other actions.
- Dynamic environments - doors opening and closing, traps on the ground, and day/night cycling throughout playtime.
- UI - menus, HUDs, or other elements.

## Summary

- Roblox scripts are written in **Luau**, a variant of the original Lua language.
- Scripts can modify objects, properties or other attributes in-game.
- The **Roblox API** is how the scripts interact with the game world, the functionality in the **Matcha API** is very similar to how it works in Roblox itself.
- Lack of scripting would mean no games work in Roblox.

Tip

Lua is not exclusive to Roblox - Learning the basics of Lua can transfer to other game engines or apps. The fundamentals you learn here can be transferred to other languages as well.
