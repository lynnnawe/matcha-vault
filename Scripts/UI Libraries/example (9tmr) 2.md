---
title: "example.lua"
repo: "9tmr/chrome-hearts-ui"
author: "9tmr"
source: "https://github.com/9tmr/chrome-hearts-ui/blob/HEAD/example.lua"
path: "example.lua"
game: ""
category: "UI Libraries"
license: "none (all rights reserved by default)"
lines: 190
features: [ui-library, notify]
tags: [matcha, script, ui-library, notify]
---

# example.lua

- **Repo:** [[9tmr - chrome-hearts-ui]] ([GitHub](https://github.com/9tmr/chrome-hearts-ui/blob/HEAD/example.lua))
- **Game:** universal / not game-specific
- **Features:** [[ui-library]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 190 lines

## Source

```lua
--[[
======================================================================
                     CHROME HEARTS UI // EXAMPLE
======================================================================

Run chrome_hearts_ui.lua before this file in the same Matcha Lua environment.
It creates the global ChromeHearts library and its built-in Gate and System tabs.

Use this file as a themed starting point. Add your own behavior only in
the Callback functions below.
======================================================================
]]

local UI = ChromeHearts
assert(UI and UI.Alive, "Run chrome_hearts_ui.lua first")

--[[
                         1. QUEST TAB

The string icon names include sword, gate, script, gear, shield, spark,
bolt, power, sliders, layers, key, and info. You can also supply a custom
line-segment icon.
]]

local QuestLog = UI:AddTab({
    Title = "Quest Log",
    Icon = "sword"
})

local Party = UI:AddTab({
    Title = "Party",
    Icon = "shield"
})

QuestLog:AddLabel({
    Title = "Floor 01 briefing",
    Description = "Choose your route before leaving the town."
})

--[[
                         2. TOGGLE

GetValue() reads the current choice. SetValue(value) updates it and fires
the callback. SetValue(value, true) updates silently.
]]

local SignalEnabled = QuestLog:AddToggle({
    Title = "Party signal",
    Description = "Keep your own feature enabled.",
    Default = true,
    Callback = function(enabled)
        print("Party signal:", enabled)
        -- Place your enabled/disabled behavior here.
    end
})

--[[
                         3. SLIDER
]]

local ScanRange = QuestLog:AddSlider({
    Title = "Scan range",
    Description = "Set the distance for your own feature.",
    Min = 0,
    Max = 100,
    Step = 5,
    Default = 50,
    Callback = function(value)
        print("Scan range:", value)
        -- Use value in your own feature here.
    end
})

--[[
                         4. DROPDOWN
]]

local Route = QuestLog:AddDropdown({
    Title = "Route",
    Description = "Select one floor path.",
    Options = {"Town", "Forest", "Labyrinth"},
    Default = "Town",
    Callback = function(value)
        print("Route:", value)
    end
})

--[[
                         5. BUTTON
]]

QuestLog:AddButton({
    Title = "Accept quest",
    Description = "Read the selections and run your own action.",
    ButtonText = "Accept",
    Callback = function()
        local signal = SignalEnabled:GetValue()
        local range = ScanRange:GetValue()
        local route = Route:GetValue()

        print("Quest settings:", signal, range, route)
        -- Run your own quest/action behavior here.

        UI:Notify({
            Title = "Quest accepted",
            Content = "Your route has been marked.",
            Type = "success",
            Duration = 4
        })
    end
})

--[[
                         6. PARTY TAB
]]

Party:AddLabel({
    Title = "Link status",
    Description = "Party members are connected."
})

Party:AddButton({
    Title = "Send signal",
    Description = "Show an in-world system notice.",
    ButtonText = "Ping",
    Callback = function()
        UI:Notify({
            Title = "Signal sent",
            Content = "Your party has been notified.",
            Type = "info",
            Duration = 4
        })
    end
})

--[[
                         7. BUILT-IN TABS

Gate is the landing console. System handles palette selection, the menu
keybind, signal testing, and disconnecting the interface.
]]

UI.Gate:AddLabel({
    Title = "Quest board linked",
    Description = "The quest log is available from the rail."
})

UI.System:AddButton({
    Title = "About this session",
    Description = "Show a custom system notice.",
    ButtonText = "Info",
    Callback = function()
        UI:Notify({
    Title = "Chrome Hearts UI",
    Content = "Silver deck connected.",
            Type = "info",
            Duration = 4
        })
    end
})

--[[
                         8. CUSTOM ICON

Each entry is {startX, startY, endX, endY} in a 20 x 20 space.
]]

local Compass = UI:AddTab({
    Title = "Compass",
    Icon = {
        {10, 1, 19, 10},
        {19, 10, 10, 19},
        {10, 19, 1, 10},
        {1, 10, 10, 1},
        {10, 5, 10, 15},
        {5, 10, 15, 10}
    }
})

Compass:AddLabel({
    Title = "Custom icon",
    Description = "This tab uses a compass made from line segments."
})

-- UI:SetTheme("Sterling") -- also Onyx, Rose, Cathedral
-- UI:SetKeybind(0x2D) -- Insert
-- UI:Destroy() -- safely remove the UI

QuestLog:Select()
```
