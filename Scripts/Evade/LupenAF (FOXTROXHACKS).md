---
title: "LupenAF.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Evade/LupenAF.lua"
path: "Evade/LupenAF.lua"
game: "Evade"
category: "Evade"
license: "none (all rights reserved by default)"
lines: 47
features: [teleport]
tags: [matcha, script, teleport]
---

# LupenAF.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Evade/LupenAF.lua))
- **Game:** [[Evade]]
- **Features:** [[teleport]]
- **License:** none (all rights reserved by default)
- **Size:** 47 lines

## Source

```lua
local TP_Cooldown = 0.1

local SafeZoneCD = 0.1 

local FixedSafePos = Vector3.new(-7.570, 380.103, 86.898)

local player = game.Players.LocalPlayer
local siguiendoALupen = false
local enZonaSegura = false

print("------------------------------------------")
print("--- LEPRECHAUN TRACKER ---")
print("------------------------------------------")

task.spawn(function()
    while true do
        local character = player.Character
        local hrp = character and character:FindFirstChild("HumanoidRootPart")

        local gameFolder = workspace:FindFirstChild("Game")
        local playersFolder = gameFolder and gameFolder:FindFirstChild("Players")
        
        if hrp then
            local lupen = playersFolder and playersFolder:FindFirstChild("Lupen")
            local lupenHRP = lupen and lupen:FindFirstChild("HumanoidRootPart")
            if lupenHRP then                if not siguiendoALupen then
                    print("--- LEPRECHAUN found! teleporting..")
                    siguiendoALupen = true
                    enZonaSegura = false
                end
                pcall(function()
                    hrp.Position = lupenHRP.Position + Vector3.new(0, 2, 0)
                end)
            else
                if not enZonaSegura then
                    print("--- LEPRECHAUN not found, returning to Fixed Safe Zone...")
                    enZonaSegura = true
                    siguiendoALupen = false
                end
                hrp.Position = FixedSafePos
                hrp.Velocity = Vector3.new(0, 0.2, 0)
            end
        end
        task.wait(siguiendoALupen and TP_Cooldown or SafeZoneCD)
    end
end)
```
