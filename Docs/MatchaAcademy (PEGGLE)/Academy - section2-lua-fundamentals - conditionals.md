---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/conditionals"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/conditionals (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Conditionals

Conditionals lets your script make decisions on it's own based on given data. Usually through the usage of `booleans`/`bools`, taking different paths for `true` and `false`.

## if

The most basic and first conditional you should learn to use. Though basic it is extremely useful in future projects! Decides to run a code block if a certain condition is true:

```lua
local health = 50

if health > 0 then
    print("Player is alive")
end
```

Output from Matcha's Debug Console

- [21:03:11] : Player is alive

## if / else

The else conditional allows you to add a fallback/default to your if condition:

```lua
local health = 0

if health > 0 then
    print("Player is alive")
else
    print("Player is dead")
end
```

Output from Matcha's Debug Console

- [21:05:05] : Player is dead

## if / elseif / else

The elseif conditional allows multiple conditional checks in order, stopping along the way if a condition is met:

```lua
local health = 75

if health == 100 then
    print("Player is full health")
elseif health >= 50 then
    print("Player is moderate health")
elseif health > 0 then
    print("Player is low health")
else
    print("Player is dead")
end
```

Output from Matcha's Debug Console

- [21:07:15] : Player is moderate health

## Combining Conditionals

Using the logical operators from the last lesson you can check multiple variables at the same time:

```lua
local health = 75
local is_alive = true

if is_alive and health > 50 then
    print("Healthy and alive")
end

if health < 0 or not is_alive then
    print("Player is dead")
end
```

Output from Matcha's Debug Console

- [21:09:25] : Healthy and alive

## Checking for Nil

This was glossed over previously when talking about safety checks. It's common to confirm an object in the game is not nil before performing a call to it:

```lua
local local_player = game:GetService("Players").LocalPlayer
local character = local_player.Character

if character then
    print("Character exists")
end
```

Output from Matcha's Debug Console, If Local Character Is In Workspace

- [21:12:45] : Character exists

Nil is falsy

In lua `nil` and `false` are the only falsy type values. Using `0` and `""` empty strings are still considered truthy. So the check above using `if character then` is a valid and clean way to check if something isn't nil.

## Summary

- `if` runs code when a condition is true
- `else` is a defaulted fallback for if the `if` is false
- `elseif` checks additional conditions after the original `if` conditional
- `nil` and `false` are fasly, everything else is truthy

Keep conditionals readable

If a conditional is getting longer and hard to read/comprehend, store parts of it in local variables to make it readable.
