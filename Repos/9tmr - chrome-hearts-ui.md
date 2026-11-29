---
repo: "9tmr/chrome-hearts-ui"
url: "https://github.com/9tmr/chrome-hearts-ui"
license: "none (all rights reserved by default)"
updated: "2026-09-21T01:20:58Z"
stars: 0
tags: [matcha, repo]
---

# 9tmr/chrome-hearts-ui

> Standalone gothic-silver Matcha Drawing UI.

- **GitHub:** https://github.com/9tmr/chrome-hearts-ui
- **License:** none (all rights reserved by default)

## Scripts

- [[chrome_hearts_ui (9tmr)]] — `chrome_hearts_ui.lua` (559 lines)
- [[example (9tmr) 2]] — `example.lua` (190 lines)

## README

## Chrome Hearts UI

A standalone gothic-silver console with polished metal cards, black-glass panels, engraved line work, and a pulsing, rotating heart-and-crest emblem. It uses original procedural artwork only; it is not affiliated with or an official Chrome Hearts product.

### Load the library

Run `chrome_hearts_ui.lua` in a Matcha Drawing API environment. The library is then exposed globally as `ChromeHearts`.

```lua
-- Run chrome_hearts_ui.lua first in the same environment.
local UI = ChromeHearts
assert(UI and UI.Alive, "Run chrome_hearts_ui.lua first")
```

`Gate` and `System` are built in. Use them directly rather than making duplicates:

```lua
UI.Gate:AddLabel({
    Title = "Floor briefing",
    Description = "The gate is ready."
})
```

### Quick start

```lua
local UI = ChromeHearts

local Quest = UI:AddTab({
    Title = "Quest Log",
    Icon = "sword"
})

Quest:AddLabel({
    Title = "First objective",
    Description = "Select an option before entering the field."
})

Quest:AddButton({
    Title = "Begin",
    Description = "Run your own action here.",
    ButtonText = "Start",
    Callback = function()
        UI:Notify({
    Title = "Oath accepted",
    Content = "The silver route is now marked.",
            Type = "success",
            Duration = 4
        })
    end
})

Quest:Select()
```

### Controls

```lua
local Enabled = Quest:AddToggle({
    Title = "Party signal",
    Description = "Enable the feature in your own script.",
    Default = false,
    Callback = function(value)
        print("Enabled:", value)
    end
})

local Range = Quest:AddSlider({
    Title = "Scan range",
    Description = "Choose a value.",
    Min = 0,
    Max = 100,
    Step = 1,
    Default = 50,
    Callback = function(value)
        print("Range:", value)
    end
})

local Route = Quest:AddDropdown({
    Title = "Route",
    Description = "Choose one path.",
    Options = {"Town", "Forest", "Labyrinth"},
    Default = "Town",
    Callback = function(value)
        print("Route:", value)
    end
})
```

Each control supports `GetValue()` and `SetValue(value)`. Pass `true` as the second argument to `SetValue` to update it without firing its callback.

### Themes and system controls

The default `Sterling` finish pairs polished silver with deep graphite glass. The other finishes are `Onyx`, `Rose`, and `Cathedral`.

```lua
UI:SetTheme("Sterling")
UI:SetKeybind(0x2D) -- Insert
UI:Notify({
    Title = "System message",
    Content = "Link status is stable.",
    Type = "info",
    Duration = 4
})
```

The System tab lets people switch palettes, set the menu key, test a status alert, and disconnect the UI. Use `UI:Destroy()` to close it from code.

### Icons and layout

Built-in icons: `heart`, `crest`, `sword`, `gate`, `script`, `gear`, `spark`, `bolt`, `shield`, `power`, `sliders`, `layers`, `key`, `info`, and arrows.

Custom icons are arrays of `{startX, startY, endX, endY}` line segments drawn in a 20×20 space.

The library lays out four controls per page and adds page navigation automatically. It keeps a maximum of five tabs visible in the compact rail and provides scrolling controls for additional tabs.

### Files

```text
ChromeHeartsUI/
├─ chrome_hearts_ui.lua  # gothic-silver UI library
├─ example.lua     # usage example
└─ README.md       # this guide
```

Version 1.0
