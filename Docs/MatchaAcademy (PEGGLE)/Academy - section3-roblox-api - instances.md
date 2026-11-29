---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/instances"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/instances (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Instances

All Roblox objects are call **Instances**. Parts, models, players, humanoids, scripts, and UI elements. Understand Instances is very important to building your foundation in scripting on Roblox.

## What is an Instance?

An instance is any object that exists in the `game` hierarchy. Every Instance has a **class** that defines what it is and what it can do:

```lua
local part = workspace.Part
print(part.ClassName) -- Returns a print of "Part"

local player = game.Players.LocalPlayer
print(player.ClassName) -- Returns a print of "Player"
```

## Properties

Every Instance has unique properties along with values that describe it. You can access the properties with dot notation.

```lua
local part = workspace.Part

print(part.Name) -- returns the string name of the object i.e. workspace.Part = "Part".
print(part.ClassName) -- Returns class name
print(part.Size) -- Returns size
print(part.Position) -- Returns pos
```

Some properties are shared across Instances:

  | Property  | Description
  | `Name`  | The object's name in hierarchy
  | `ClassName`  | The class of the object
  | `Parent`  | The parent above the object

## Methods

Instances also contain their own methods:

```lua
local part = workspace.Part

local children = part:GetChildren()

local descendants = part:GetDescendants()
```

Method Calling

Ensure that when you're calling methods on parts to use `:` instead of `.`.

## Common Instance Methods

  | Method  | Description
  | `:GetChildren()`  | Returns an array of direct children to the part
  | `:GetDescendants()`  | Returns all descendants in an array, recursively
  | `:FindFirstChild(name)`  | Returns a specific child by name
  | `:IsA(className)`  | Checks and returns a `boolean`/`bool` true or false if it's the given class
  | `:GetFullName()`  | Returns the full path from `game` to the Instance

## GetFullName

A great method to get the full path to an Instance:

```lua
print(game.Players.LocalPlayer.Character.HumanoidRootPart:GetFullName())
```

That script will allow you to get the path in `workspace` to your HumanoidRootPart of your local player. No safety included in the above code.

## IsA

This is extremely useful when looping over children to check if the child is a part of that class you're looking for:

```lua
local local_player = game.Players.LocalPlayer
local character = local_player.Character

if character then
    for _, child in ipairs (character:GetChildren()) do
        if child:IsA("Part") then
            print(child.Name)
        end
    end
end
```

The script above will print all `className` "Part" under your local character in `workspace`.

## Summary

- Every object in Roblox is an Instance
- Instances have **properties** which can be accessed with dot notation `.`
- Instances have **methods** which can be accessed using colons `:`
- `GetChildren()` and `GetDescendants()` let you explore and walk the hierarchy
- `IsA()` checks a given Instance's class membership reliably.

When to use : vs .

Use `.` when accessing properties or walking a path. Use `:` when calling an Instance's method.
