---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/breaking-it-down"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/breaking-it-down (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Breaking It Down (End Script Project)

## The Script (Reference)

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

### print_div()

- Creates a reusable function that draws a divider using print

### print_part_info(part)

- Takes in a part
- Gets part properties using dot notation
- Prints all part properties
- Uses the `print_div()` function to draw dividers at the top and bottom of the print

### print_humanoid_info(humanoid)

- Takes in a humanoid
- Gets humanoid properties such as name character name from `humanoid.Parent.Name`, health, and max health too
- Prints all humanoid properties
- Uses the `print_div()` function to draw dividers at the top and bottom of the print

### check_character(player)

- Takes in a player
- Checks for character and humanoid being valid
- Calls `print_humanoid_info(humanoid)` to print after validation
- Loops all children with a `className` equal to "Part"
- If a valid child of `className` equal to "Part" is found it calls `print_part_info(child)` to print all part information

### Player Loop

- Uses a `local` for `:GetPlayers()` to hold all players currently connected
- Puts the player array into a for loop where we call `check_character(player)` on all connected players

## Summary

If you made the script without trouble then great job! This section was packed with a lot of information, so I'm glad you made it to the end. Congrats again! In the next section we will begin a new topic.
