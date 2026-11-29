---
title: "keyboardescape.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/TheHollow/keyboardescape.lua"
path: "TheHollow/keyboardescape.lua"
game: "The Hollow"
category: "The Hollow"
license: "none (all rights reserved by default)"
lines: 24
features: [teleport]
tags: [matcha, script, teleport]
---

# keyboardescape.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/TheHollow/keyboardescape.lua))
- **Game:** [[The Hollow]]
- **Features:** [[teleport]]
- **License:** none (all rights reserved by default)
- **Size:** 24 lines

## Source

```lua
local player = game:GetService("Players").LocalPlayer

task.spawn(function()
        local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        local folder = workspace:FindFirstChild("HalloweenHouses")
        print("root:", root, "| folder:", folder)

        if root and folder then
            local count = 0
            for _, d in ipairs(folder:GetDescendants()) do                if d.Name == "DoorEffects" then
                    count = count + 1
                    local ok, pos = pcall(function() return d.Position end)
                    if ok and pos then
                        root.Position = pos + Vector3.new(0, 0, 0)
                        task.wait(0.1)
                    else
                        print("Beacon sin Position:", d.ClassName)
                    end
                end
            end
            print("Beacons encontrados:", count)
        end
end)
```
