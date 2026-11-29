---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/breaking-it-down"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/breaking-it-down (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Breaking It Down (End Script Project)

## The Script (Reference)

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

### get_properties(player)

- Takes a `player` as the parameter
- Checks if the player has a character, if not then return
- Checks if the player has a humanoid, which stores health and max health, if not then return
- If all conditionals pass it returns a **table** containing the name, health, and max health which is set to a local variable

### print_properties(properties_table)

- Takes a properties table in as a parameter
- Formats the table into a readable print and then prints

### Player Loop

- `game:GetService("Players"):GetPlayers()` is called and set to a `local` variable that holds all players in a table
- `ipairs` is used to iterate over all players
- `get_properties(player)` is called on each player in the table
- If the properties table is returned from the `get_properties(player)` function then it calls `print_properties(properties_table)` and prints the player's properties

## Concepts Used

  | Concept  | Where?
  | Variables & Types  | `local character`, `local humanoid`, strings and numbers in the properties table
  | Operators  | `..` for joining strings, `/` for health display
  | Conditionals  | `if not character`, `if not humanoid`, `if properties`
  | Loops  | `for _, player in ipairs (players)`
  | Functions  | `get_properties(player)`, `print_properties(properties_table)`
  | Tables  | `local properties` is returned a table from `get_properties(player)`
  | Scope  | All variables declared with local in their respective code blocks

## Summary

You've fully completed section 2. If you're uncomfortable with any of these newly learned concepts feel free to revisit and make your own projects. If you feel as though you've built a solid Lua fundamental skill set then feel free to move on to the next section!

**Continue to Section 3: Roblox API**

Extend your learning!

Try adding more properties and eventually begin tracking the current position of the player as well.
