---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/end-script"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/end-script (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# End Script: The Hierarchy Walker

It's time again, what you've been working for since this section started. It walks the `game` hierarchy, finds a specific object by name, reads it's properties, and prints a formatted report into the Matcha console.

## The Goal

Locate all player's characters in `workspace`, find key objects inside, and print a clean report.

Report should include:

- Player name and health (current and max)
- For all children that are in the "Part" class print their name, className, position, size

## The Script (Only Check Once Complete)

 Click to see the complete script

```lua
local function print_div()
    print("--------------------------")
end

local function print_part_info(part)
    print_div()
    print("Name: " .. part.Name)
    print("Class: " .. part.ClassName)
    print("Position: " .. tostring(part.Position))
    print("Size: " .. tostring(part.Size))
    print_div()
end

local function print_humanoid_info(humanoid)
    print_div()
    print("Name: " .. humanoid.Parent.Name)
    print("Health: " .. humanoid.Health .. " / " .. humanoid.MaxHealth)
    print_div()
end

local function check_character(player)
    local character = player.Character
    if not character then print(player.Name .. " has no character") return end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then print(player.Name .. " has no humanoid") return end

    print_humanoid_info(humanoid)

    for _, child in ipairs (character:GetChildren()) do
        if child.ClassName == "Part" then
            print_part_info(child)
        end
    end
end

local players = game.Players:GetPlayers()

for _, player in ipairs (players) do
    check_character(player)
end
```

## Break Down

Click here for a breakdown
