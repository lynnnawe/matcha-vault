---
title: "Auto_Collect.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Random/Auto_Collect.lua"
path: "Random/Auto_Collect.lua"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 28
features: [teleport]
tags: [matcha, script, teleport]
---

# Auto_Collect.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Random/Auto_Collect.lua))
- **Game:** universal / not game-specific
- **Features:** [[teleport]]
- **License:** none (all rights reserved by default)
- **Size:** 28 lines

## Source

```lua
local player = game.Players.LocalPlayer
--game.Workspace.DebrisClient.Pickup116840.HitDetect
task.spawn(function()
    while true do
        task.wait(0.1)
        
        local character = player.Character
        local hrp = character and character:FindFirstChild("HumanoidRootPart")
        
        if hrp then
            local spawnablesFolder = workspace:FindFirstChild("DebrisClient")
            
            if not spawnablesFolder then
                task.wait(0.5)
                continue
            end

            for i, v in pairs(spawnablesFolder:GetChildren()) do
                local touchPart = v:FindFirstChild("HitDetect")
                if touchPart and touchPart:IsA("Part") then
                    touchPart.CFrame = hrp.CFrame
            task.wait(0.2)
                end
            end
        end
    end
end)
```
