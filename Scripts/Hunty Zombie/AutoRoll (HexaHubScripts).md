---
title: "AutoRoll.lua"
repo: "HexaHubScripts/MatchaScripts"
author: "HexaHubScripts"
source: "https://github.com/HexaHubScripts/MatchaScripts/blob/HEAD/HuntyZombie/AutoRoll.lua"
path: "HuntyZombie/AutoRoll.lua"
game: "Hunty Zombie"
category: "Hunty Zombie"
license: "none (all rights reserved by default)"
lines: 68
features: [mouse-input]
tags: [matcha, script, mouse-input]
---

# AutoRoll.lua

- **Repo:** [[HexaHubScripts - MatchaScripts]] ([GitHub](https://github.com/HexaHubScripts/MatchaScripts/blob/HEAD/HuntyZombie/AutoRoll.lua))
- **Game:** [[Hunty Zombie]]
- **Features:** [[mouse-input]]
- **License:** none (all rights reserved by default)
- **Size:** 68 lines

## Source

```lua
_G.rolling = true

local wtime = 0.8
local gui = game.Players.LocalPlayer.PlayerGui
local cwlabel = gui.GUI.Spin_Weapons.Header
local weapon = cwlabel.Text

-- Put any Legendary+ weapons you want to auto skip in this table in ALL CAPS
local whitelisted = {
    "CHAINSAW",
    "SLEDGE HAMMER",
    "GUITAR",
    "DUAL GUN",
    "ZOMBIE CLAWS",
    "KATANA",
    "GREATSWORD",
    "SCISSORS",
    "ANCHOR",
    "HANDFAN",
    "SHOES",
    "GHOST",
    "SPINAL BLADE",
    "WIZARD"
}

local function weaponroll()
    local confirmgui = gui.useraskGUI.USERAGREE.Frame.responseframe
    local confirm = confirmgui and confirmgui:FindFirstChild("askbutton")
    
    if not confirm then return end
  
    local confirmpos = confirm.AbsolutePosition
    local spinpos = gui.GUI.Spin_Weapons.SpinButtons.Holder.Normal.Txt.AbsolutePosition
    
    mousemoveabs(spinpos.X + 100, spinpos.Y + 25)
    mouse1click()
    task.wait(0.1)
    mouse1release()
    task.wait(0.1)
    mouse1click()
    task.wait(0.1)
    mouse1release()

    for _, v in ipairs(whitelisted) do
        if weapon == v then
            wtime = 1.1
            mousemoveabs(confirmpos.X + 100, confirmpos.Y + 25)
            mouse1click()
            task.wait(0.5)
            mouse1release()
            mousemoveabs(spinpos.X + 100, spinpos.Y + 25)
            mouse1click()
            task.wait(0.1)
            mouse1release()
            wtime = 0.8
            break
        end
    end
    weapon = cwlabel.Text
end

task.wait(5)

while _G.rolling and isrbxactive() and not (weapon == "BLINDFOLD" or weapon == "CANDY CANE" or weapon == "KRAMPUS CLAW") do
    weaponroll()
    task.wait(wtime)
end
```
