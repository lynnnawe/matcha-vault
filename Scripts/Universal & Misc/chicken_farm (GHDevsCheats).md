---
title: "chicken_farm.lua"
repo: "GHDevsCheats/Matcha-Luau"
author: "GHDevsCheats"
source: "https://github.com/GHDevsCheats/Matcha-Luau/blob/HEAD/chicken_farm.lua"
path: "chicken_farm.lua"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 30
features: [ui-library]
tags: [matcha, script, ui-library]
---

# chicken_farm.lua

- **Repo:** [[GHDevsCheats - Matcha-Luau]] ([GitHub](https://github.com/GHDevsCheats/Matcha-Luau/blob/HEAD/chicken_farm.lua))
- **Game:** universal / not game-specific
- **Features:** [[ui-library]]
- **License:** none (all rights reserved by default)
- **Size:** 30 lines

## Source

```lua
local remote = game.ReplicatedStorage.Paper.Remotes.__remoteevent

UI.AddTab("Nigga", function(tab)
    local section = tab:Section("Main", "Left")
    section:Toggle("Auto collect eggs", "Auto collect eggs")

end)


task.spawn(function()

    while true do

        if not UI.GetValue("Auto collect eggs") then
            task.wait(1)
            continue
        
        end

        for _, egg in ipairs(game.Workspace.Eggs:GetChildren()) do
            remote:FireServer("Collect Egg", egg.Name)
        --egg:Destroy();
        end

        print("collected")

        task.wait(1)
    end
end)
```
