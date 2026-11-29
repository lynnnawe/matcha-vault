---
title: "90_main.lua"
repo: "malachai-build/matcha-animepiece"
author: "malachai-build"
source: "https://github.com/malachai-build/matcha-animepiece/blob/HEAD/src/90_main.lua"
path: "src/90_main.lua"
game: "Anime Piece"
category: "Anime Piece"
license: "none (all rights reserved by default)"
lines: 12
features: [autofarm, notify]
tags: [matcha, script, autofarm, notify]
---

# 90_main.lua

- **Repo:** [[malachai-build - matcha-animepiece]] ([GitHub](https://github.com/malachai-build/matcha-animepiece/blob/HEAD/src/90_main.lua))
- **Game:** [[Anime Piece]]
- **Features:** [[autofarm]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 12 lines

## Source

```lua
-- @chunk 90_main  (Anime Piece: keep-alive)
local LACED_LOAD = type(_G.__lacedLoad) == "table" and _G.__lacedLoad or nil -- load marker (loader.lua)
if LACED_LOAD and type(LACED_LOAD.started) == "table" then LACED_LOAD.started["90_main"] = true end
local alive = alive

SCRIPT_LIBRARY = Library
notify("Anime Piece loaded: Auto Farm Quest and Fruits are on the Main tab", "laced.club", 4)

-- Load marker before the keep-alive loop (it does not end while loaded).
if LACED_LOAD and type(LACED_LOAD.done) == "table" then LACED_LOAD.done["90_main"] = true end
while alive() do task.wait(1) end
```
