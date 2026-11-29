---
title: "register_utility_usage.lua"
repo: "PEGGLE/utility-register"
author: "PEGGLE"
source: "https://github.com/PEGGLE/utility-register/blob/HEAD/register_utility_usage.lua"
path: "register_utility_usage.lua"
game: ""
category: "Tools & Utilities"
license: "none (all rights reserved by default)"
lines: 80
features: [esp, teleport, http]
tags: [matcha, script, esp, teleport, http]
---

# register_utility_usage.lua

- **Repo:** [[PEGGLE - utility-register]] ([GitHub](https://github.com/PEGGLE/utility-register/blob/HEAD/register_utility_usage.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[teleport]], [[http]]
- **License:** none (all rights reserved by default)
- **Size:** 80 lines

## Source

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/PEGGLE/utility-register/refs/heads/main/register.lua"))()
local utility = _G.utility

local lp = game.Players.LocalPlayer

local cache = {}

local function create_circle()
	local circle = Drawing.new("Circle")
	circle.Visible = false
	circle.Radius = 10
	circle.Filled = true
	return circle
end

local function player_in_cache()
    for address, data in pairs (cache) do
        local found = false

        for _, player in ipairs (game.Players:GetPlayers()) do
            if player.Address == address then
                found = true
                break
            end
        end
        
        if not found then
            data.circle:Remove()
            cache[address] = nil
        end
    end
end

local function cache_players()
    for _, player in ipairs (game.Players:GetPlayers()) do
        if not cache[player.Address] then
            --print("Adding: ", player.Name)
            cache[player.Address] = {
                circle = create_circle(),
                character = nil,
                hrp = nil
            }
        end

        local data = cache[player.Address]

        if not data.character or not data.character.Parent then
            data.character = player.Character
            data.hrp = nil
        end

        if data.character and not data.hrp then
            data.hrp = data.character:FindFirstChild("HumanoidRootPart")
        end
    end

    player_in_cache()
end

local function update_player_esp()
    for player, data in pairs (cache) do
        if not data.hrp or not data.hrp.Parent then
            data.circle.Visible = false
            continue
        end

        local screen_pos, on_screen = WorldToScreen(data.hrp.Position)

        if on_screen then
            data.circle.Position = screen_pos
            data.circle.Visible = true
        else
            data.circle.Visible = false
        end
    end
end

utility.register("onUpdate", cache_players)
utility.register("onPaint", update_player_esp)
```
