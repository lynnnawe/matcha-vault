---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/end-script"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/end-script (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# End Script: Properties Reader Project

This is where you will see if you understand the concepts explained in this section. This is the goal you've been building toward since beginning section 2, time to put your knowledge to the test! This script will involve variables, types, operators, conditionals, loops, functions, tables, and even scope.

## The Goal

Find all players in the current game you're in, read their character properties (name, humanoid health, humanoid max health) and print them out in console!

## The Script (Only Check Once Complete)

 Click to see the complete script

```lua
local function get_properties(player)
    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid then return end

    return {
        name = player.Name,
        health = humanoid.Health,
        max_health = humanoid.MaxHealth
    }
end

local function print_properties(properties_table)
    print("------- Properties --------")
    print("Name: " .. properties_table.name)
    print("Health: " .. properties_table.health .. " / " .. properties_table.max_health)
    print("---------------------------")
end

local players = game:GetService("Players"):GetPlayers()

for _, player in ipairs (players) do
    local properties = get_properties(player)

    if properties then
        print_properties(properties)
    else
        print(player.Name .. " has no character or humanoid")
    end
end
```

## Break Down

Click here for a breakdown
