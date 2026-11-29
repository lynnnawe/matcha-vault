---
title: "Fallen_Mod_Detector.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Fallen_Scripts/Fallen_Mod_Detector.lua"
path: "Fallen_Scripts/Fallen_Mod_Detector.lua"
game: "Fallen"
category: "Fallen"
license: "none (all rights reserved by default)"
lines: 29
features: [http, notify]
tags: [matcha, script, http, notify]
---

# Fallen_Mod_Detector.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Fallen_Scripts/Fallen_Mod_Detector.lua))
- **Game:** [[Fallen]]
- **Features:** [[http]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 29 lines

## Source

```lua
local watch = {}

do
    local data = game:HttpGet("https://raw.githubusercontent.com/s2rce/idk/main/names.lua", true)
    for name in data:gmatch('"([^"]+)"') do
        watch[name] = true
    end
end

local function scan()
    local found = {}

    for _, p in ipairs(game:GetService("Players"):GetPlayers()) do
        if watch[p.Name] then
            found[#found + 1] = p.Name
        end
    end

    if #found > 0 then
        table.sort(found)
        notify("MOD DETECTOR", #found .. " online: " .. table.concat(found, ", "), 10)
    end
end

while true do
    scan()
    wait(10)
end
```
