---
title: "SimClick.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/MISC/SimClick.lua"
path: "MISC/SimClick.lua"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 15
features: [mouse-input]
tags: [matcha, script, mouse-input]
---

# SimClick.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/MISC/SimClick.lua))
- **Game:** universal / not game-specific
- **Features:** [[mouse-input]]
- **License:** none (all rights reserved by default)
- **Size:** 15 lines

## Source

```lua
local function SimClick(posx,posy)
    if mousemoveabs and mouse1click then
        mousemoveabs(posx, posy) -- Movimiento inicial
        task.wait(0.5)
        mousemoveabs(posx +1, posy) --Simualar Hover
        task.wait(0.5)
        mouse1click()--click
        print("[LOG] Click: " .. posx .. ", " .. posy)
    else
        warn("Las funciones de mouse no están disponibles en este entorno.")
    end
end
--task.wait(2)
--SimClick(1585, 551)
```
