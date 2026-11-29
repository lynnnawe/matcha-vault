---
tags: [matcha, pattern, input]
---

# Input & Keybinds

Matcha reads and injects input at the **OS level** using **Windows virtual-key codes**. It doesn't use Roblox `UserInputService` input objects, except for the `InputBegan`/`InputEnded` events.

Related: [[Console and input]] · [[keybinds]] (84 scripts) · [[mouse-input]]

## Key-code table you'll need

| Key | VK | Key | VK |
|---|---|---|---|
| Left mouse | `0x01` | Right mouse | `0x02` |
| Middle mouse | `0x04` | Tab | `0x09` |
| Enter | `0x0D` | Shift | `0x10` |
| Ctrl | `0x11` | Alt | `0x12` |
| Space | `0x20` | Right Ctrl | `0xA3` |
| `0`–`9` | `0x30`–`0x39` | `A`–`Z` | `0x41`–`0x5A` |
| `F1`–`F12` | `0x70`–`0x7B` | Insert | `0x2D` |
| Delete | `0x2E` | Home / End | `0x24` / `0x23` |

Full list: https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

> [!warning] `Enum.KeyCode` is not a VK code
> `Enum.KeyCode.E.Value == 101`, but VK for E is `0x45` (69). Passing 101 to `keypress` presses **numpad 5**. To convert, map the KeyCode `.Name` to a VK code. `sinnerk/run-restaurant-matcha` (`src/12_keymap.lua`) does this.

## Toggle on key press (edge detection)

`iskeypressed` reports whether a key is *held*. To get a toggle, look for the change from up to down:

```lua
local TOGGLE = 0x2D -- Insert
local enabled, wasDown = false, false

task.spawn(function()
    while true do
        local down = iskeypressed(TOGGLE)
        if down and not wasDown then
            enabled = not enabled
            notify(enabled and "On" or "Off", "My Script", 2)
        end
        wasDown = down
        task.wait(0.03)
    end
end)
```

## Sending input safely

```lua
local function tap(vk, hold)
    if not isrbxactive() then return false end
    keypress(vk)
    wait(hold or 0.05)
    keyrelease(vk)
    return true
end
```

- **Check `isrbxactive()` first.** Otherwise the keys land in whatever window is focused, such as Discord or the browser.
- `mousemoveabs(x, y)` uses the same pixel space as `WorldToScreen` and `GuiObject.AbsolutePosition`. That lets you click a GUI button by its `AbsolutePosition + AbsoluteSize/2`. Several autofarms in the vault do this, for example `Click2UI (FOXTROXHACKS)`.
- `mousemoverel(dx, dy)` is what aim-assist scripts use. They move a fraction of the distance to the target each frame to smooth it.
- `setrobloxinput(false)` stops injected input from reaching the game.

## Keybind widgets in UI libraries

Most UI libraries in the vault store a keybind as a VK number and expose `:GetKey()` / `:GetKeyName()`. That's why searching for "getkey" turns up keybind widgets, not key systems. See [[Drawing UI Libraries]].
