---
repo: "hodvfjcdssdcijjoids-dot/polarize"
url: "https://github.com/hodvfjcdssdcijjoids-dot/polarize"
license: "none (all rights reserved by default)"
updated: "2026-06-24T12:14:54Z"
stars: 0
tags: [matcha, repo]
---

# hodvfjcdssdcijjoids-dot/polarize

> drawing ui library for matcha luavm

- **GitHub:** https://github.com/hodvfjcdssdcijjoids-dot/polarize
- **License:** none (all rights reserved by default)

## Scripts

- [[Polarize (hodvfjcdssdcijjoids-dot)]] — `Polarize.lua` (2687 lines)
- [[example (hodvfjcdssdcijjoids-dot)]] — `examples/example.lua` (205 lines)
- [[standalone-example (hodvfjcdssdcijjoids-dot)]] — `examples/standalone-example.lua` (2886 lines)

## Not included

- `loadstring-demo.lua` — loader
- `loadstring.lua` — loader

## README

## polarize

a small drawing ui library for matcha. it uses the documented drawing api and keeps everything in one file.

the style is dark, compact, and dashboard-like: sidebar tabs, soft panels, simple rows, purple accents, draggable windows, and small controls.

code names keep their real casing because matcha needs exact function and datatype names.

### files

- `Polarize.lua` loads the library into `_G.Polarize`
- `examples/example.lua` is a small example that runs after the library is loaded
- `examples/standalone-example.lua` has the library and example in one file
- `loadstring.lua` has the raw github loader
- `loadstring-demo.lua` opens the built-in demo through the raw loader

for the easiest test, run:

```lua
examples/standalone-example.lua
```

### loadstring

load the library:

```lua
loadstring(httpget("https://github.com/hodvfjcdssdcijjoids-dot/polarize/raw/refs/heads/main/Polarize.lua"))()
local Polarize = _G.Polarize
```

load the library and open the built-in demo:

```lua
_G.Polarize_AutoRunDemo = true
loadstring(httpget("https://github.com/hodvfjcdssdcijjoids-dot/polarize/raw/refs/heads/main/Polarize.lua"))()
```

hide the username in the sidebar:

```lua
_G.hideuser = true
loadstring(httpget("https://github.com/hodvfjcdssdcijjoids-dot/polarize/raw/refs/heads/main/Polarize.lua"))()
```

### quick start

if you run the library by itself, it only loads the ui system. it will not show a window until you create one.

```lua
local Polarize = _G.Polarize

local Library = Polarize.new({
    Name = "Example",
    Theme = "Dark",
    SaveConfig = true,
    ConfigFolder = "ExampleConfig"
})

local Window = Library:CreateWindow({
    Title = "MATCHA",
    Subtitle = "example ui",
    Size = Vector2.new(820, 520)
})

local Main = Window:CreateTab({
    Name = "Main"
})

local Section = Main:CreateSection({
    Name = "Controls"
})

Section:CreateButton({
    Name = "Notify",
    Callback = function()
        Library:Notify({
            Title = "hello",
            Content = "button clicked",
            Duration = 3
        })
    end
})
```

### library setup

```lua
local Library = Polarize.new({
    Name = "My UI",
    Theme = "Dark",
    SaveConfig = true,
    ConfigFolder = "MyUI"
})
```

options:

- `Name` is used for the ui name and config file name
- `Theme` can be `"Dark"`, `"Emerald"`, `"Slate"`, `"Midnight"`, `"Rose"`, `"Amber"`, `"Aqua"`, or `"Mono"`
- `SaveConfig` saves control values when it is `true`
- `ConfigFolder` is the folder inside the matcha workspace

configs are saved as json:

```text
ConfigFolder/Name.json
```

### windows

```lua
local Window = Library:CreateWindow({
    Title = "Window",
    Subtitle = "optional subtitle",
    Size = Vector2.new(820, 520)
})
```

windows can be dragged. the top-right buttons hide or minimize the window.

the layout switches to two columns when the content area is wide enough. rows outside the visible area stay hidden, and open dropdowns/color pickers scroll themselves back into view instead of dropping off the window.

if a tab is taller than the window, drag the small scrollbar on the right side of the content area. matcha docs do not expose a mouse-wheel read function, so the scrollbar is drag-based.

the sidebar footer shows the local player's `Name`. set `_G.hideuser = true` before loading polarize to show `hidden user` and `@private` instead.

click the sidebar footer to open the profile stats view. it shows user, handle, position, velocity speed, vertical velocity, health, max health, and place id. direct `WalkSpeed` and `JumpPower` are not used because they are not listed in the matcha docs.

every window gets a locked `Customization` tab. it stays pinned to the end of the sidebar and gets restored if something removes it from `Window.Tabs`. it includes theme presets, accent color, window size sliders, the hide-username toggle, and a config save button.

### tabs and sections

```lua
local Tab = Window:CreateTab({
    Name = "Main"
})

local Section = Tab:CreateSection({
    Name = "General"
})
```

sections are where controls go.

### button

```lua
Section:CreateButton({
    Name = "Click Me",
    Callback = function()
        print("clicked")
    end
})
```

### toggle

```lua
local Toggle = Section:CreateToggle({
    Name = "Enabled",
    Flag = "Enabled",
    Default = false,
    Callback = function(Value)
        print(Value)
    end
})

Toggle:Set(true)
print(Toggle:Get())
```

### slider

```lua
Section:CreateSlider({
    Name = "Amount",
    Flag = "Amount",
    Min = 0,
    Max = 100,
    Default = 50,
    Increment = 5,
    Callback = function(Value)
        print(Value)
    end
})
```

### dropdown

```lua
Section:CreateDropdown({
    Name = "Mode",
    Flag = "Mode",
    Options = { "Default", "Focused", "Relaxed" },
    Default = "Default",
    MultiSelect = false,
    Callback = function(Value)
        print(Value)
    end
})
```

multi-select returns a table:

```lua
Section:CreateDropdown({
    Name = "Modules",
    Flag = "Modules",
    Options = { "Logger", "Overlay", "Notifier" },
    MultiSelect = true,
    Callback = function(Values)
        for Name, Enabled in pairs(Values) do
            print(Name, Enabled)
        end
    end
})
```

### textbox

```lua
Section:CreateTextbox({
    Name = "Profile",
    Flag = "Profile",
    Placeholder = "type here...",
    Default = "",
    Callback = function(Text)
        print(Text)
    end
})
```

the textbox is simple. it uses `iskeypressed`, so it supports basic ascii keys, backspace, enter, and escape. it does not do paste, selection, ime input, or cursor movement.

### keybind

```lua
Section:CreateKeybind({
    Name = "Toggle UI",
    Flag = "ToggleUI",
    Default = "RightShift",
    Callback = function()
        Library:Toggle()
    end
})
```

keybinds use matcha's documented `iskeypressed` function with windows virtual-key codes.

### color picker

```lua
Section:CreateColorPicker({
    Name = "Sample Color",
    Flag = "SampleColor",
    Default = Color3.fromRGB(147, 112, 255),
    Callback = function(Color)
        print(Color.R, Color.G, Color.B)
    end
})
```

this is a palette picker, not a full hsv picker. it stores colors as `{ R, G, B }`.

### labels and paragraphs

```lua
Section:CreateLabel({
    Name = "status: ready"
})

Section:CreateParagraph({
    Title = "note",
    Content = "short text blocks fit nicely in compact rows."
})
```

### notifications

```lua
Library:Notify({
    Title = "saved",
    Content = "config saved",
    Duration = 3
})
```

### themes

```lua
Library:SetTheme("Dark")
Library:SetTheme("Emerald")
Library:SetTheme("Slate")
Library:SetTheme("Midnight")
Library:SetTheme("Rose")
Library:SetTheme("Amber")
Library:SetTheme("Aqua")
Library:SetTheme("Mono")
Library:SetAccent(Color3.fromRGB(147, 112, 255))
```

the built-in `Customization` tab calls these for you. theme and accent choices are stored in the config when `SaveConfig` is enabled.

### useful methods

```lua
Library:Toggle()
Library:SetVisible(true)
Library:SaveConfigNow()
Library:LoadConfig()
Library:Destroy()
```

controls with saved values support:

```lua
Element:Set(value)
Element:Get()
```

### notes

- `Polarize.lua` publishes `_G.Polarize`
- this is needed because matcha drops top-level returns from `loadstring`
- drawing has no real ui tree, so every square/text/line is its own drawing object
- drawing has no documented text measurement, so text trimming is approximate
- some matcha builds reject the documented `Text.FontSize` property, so the library does not set it
- `task.defer` and `task.delay` are documented as no-ops, so the library uses `RenderStepped`
- `require` does not load workspace files, so the library is meant to be pasted, loaded directly, or bundled into one file
