---
repo: "9tmr/aincrad-ui"
url: "https://github.com/9tmr/aincrad-ui"
license: "none (all rights reserved by default)"
updated: "2026-09-21T00:08:45Z"
stars: 0
tags: [matcha, repo]
---

# 9tmr/aincrad-ui

> Original sword-and-gate themed Matcha Drawing UI.

- **GitHub:** https://github.com/9tmr/aincrad-ui
- **License:** none (all rights reserved by default)

## Scripts

- [[aincrad_ui (9tmr)]] — `aincrad_ui.lua` (525 lines)
- [[example (9tmr)]] — `example.lua` (190 lines)

## README

## Aincrad UI

A floor-console interface with an original sword-and-gate visual language: amber system glow, cyan and crimson protocol variants, animated scan lines, a procedural sword emblem, and a Floor 01 landing screen. It is inspired by the virtual-world mood of *Sword Art Online*, without using its character or show artwork.

### Load the library

Run `aincrad_ui.lua` in a Matcha Drawing API environment. The library is then exposed globally as `Aincrad`.

```lua
-- Run aincrad_ui.lua first in the same environment.
local UI = Aincrad
assert(UI and UI.Alive, "Run aincrad_ui.lua first")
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
local UI = Aincrad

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
            Title = "Quest accepted",
            Content = "The route is now marked.",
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

The default `Aincrad` palette is warm amber on deep violet. The other protocol palettes are `Azure`, `Crimson`, and `Night`.

```lua
UI:SetTheme("Azure")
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

Built-in icons: `sword`, `gate`, `script`, `gear`, `spark`, `bolt`, `shield`, `power`, `sliders`, `layers`, `key`, `info`, and arrows.

Custom icons are arrays of `{startX, startY, endX, endY}` line segments drawn in a 20×20 space.

The library lays out four controls per page and adds page navigation automatically. It keeps a maximum of five tabs visible in the compact rail and provides scrolling controls for additional tabs.

### Files

```text
AincradUI/
├─ aincrad_ui.lua  # themed UI library
├─ example.lua     # usage example
└─ README.md       # this guide
```

Version 1.0
