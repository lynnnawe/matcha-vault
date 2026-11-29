---
title: "main.lua"
repo: "helloiamnotacheater/supercoolscripts"
author: "helloiamnotacheater"
source: "https://github.com/helloiamnotacheater/supercoolscripts/blob/HEAD/main.lua"
path: "main.lua"
game: "Blox Strike"
category: "Blox Strike"
license: "none (all rights reserved by default)"
lines: 10
features: [http]
tags: [matcha, script, http]
---

# main.lua

- **Repo:** [[helloiamnotacheater - supercoolscripts]] ([GitHub](https://github.com/helloiamnotacheater/supercoolscripts/blob/HEAD/main.lua))
- **Game:** [[Blox Strike]]
- **Features:** [[http]]
- **License:** none (all rights reserved by default)
- **Size:** 10 lines

## Source

```lua
local gameId = game.PlaceId

if gameId == 114234929420007 then
    loadstring(game:HttpGet'https://raw.githubusercontent.com/helloiamnotacheater/supercoolscripts/refs/heads/main/BloxStrikeHubFREE.lua')()
elseif gameId == 17625359962 then
    loadstring(game:HttpGet'https://raw.githubusercontent.com/helloiamnotacheater/supercoolscripts/refs/heads/main/KidzHubRivalsFREE.lua')()
elseif gameId == 142823291 then
    loadstring(game:HttpGet'https://raw.githubusercontent.com/helloiamnotacheater/supercoolscripts/refs/heads/main/KidzHubMM2FREE.lua')()
end
```
