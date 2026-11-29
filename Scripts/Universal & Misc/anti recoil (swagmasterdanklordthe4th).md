---
title: "anti recoil.txt"
repo: "swagmasterdanklordthe4th/basic-mtcha-anti"
author: "swagmasterdanklordthe4th"
source: "https://github.com/swagmasterdanklordthe4th/basic-mtcha-anti/blob/HEAD/anti%20recoil.txt"
path: "anti recoil.txt"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 425
features: [esp, aimbot, teleport, keybinds, mouse-input]
tags: [matcha, script, esp, aimbot, teleport, keybinds, mouse-input]
---

# anti recoil.txt

- **Repo:** [[swagmasterdanklordthe4th - basic-mtcha-anti]] ([GitHub](https://github.com/swagmasterdanklordthe4th/basic-mtcha-anti/blob/HEAD/anti%20recoil.txt))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[aimbot]], [[teleport]], [[keybinds]], [[mouse-input]]
- **License:** none (all rights reserved by default)
- **Size:** 425 lines

## Source

```lua
-- =====================================================
-- UNIVERSAL ANTI RECOIL - Latest UI + Full Logic
-- 0.1 increments + Negative/Positive Horizontal
-- =====================================================

local Mouse = game.Players.LocalPlayer:GetMouse()

-- ==================== UI (your latest generated code) ====================
-- Square1 (Square)
local Square1 = Drawing.new("Square")
Square1.Visible = true
Square1.Transparency = 1
Square1.ZIndex = 10
Square1.Color = Color3.fromHex("#595959")
Square1.Position = Vector2.new(534, 17)
Square1.Size = Vector2.new(247, 244)
Square1.Filled = true

-- Keybind2 (End - GUI Toggle)
local Keybind2 = Drawing.new("Square")
Keybind2.Visible = true
Keybind2.Transparency = 1
Keybind2.Color = Color3.fromHex("#FFFFFF")
Keybind2.Filled = true
Keybind2.Size = Vector2.new(86, 25)
Keybind2.Position = Vector2.new(543, 217)
Keybind2.ZIndex = 20

local Keybind2_Text = Drawing.new("Text")
Keybind2_Text.Text = "[ End ]"
Keybind2_Text.Size = 16
Keybind2_Text.Center = true
Keybind2_Text.Outline = true
Keybind2_Text.Font = 4
Keybind2_Text.Color = Color3.fromHex("#000000")
Keybind2_Text.Position = Keybind2.Position + Vector2.new(86/2, 25/2)
Keybind2_Text.Visible = true
Keybind2_Text.ZIndex = 22

local Keybind2_Key = 0x23
local Keybind2_IsListening = false

-- Slider4 (Horizontal -40 to +40)
local Slider4 = Drawing.new("Square")
Slider4.Visible = true
Slider4.Transparency = 1
Slider4.Color = Color3.fromHex("#444444")
Slider4.Filled = true
Slider4.Size = Vector2.new(200, 10)
Slider4.Position = Vector2.new(557.5, 90)
Slider4.ZIndex = 40

local Slider4_Value = 0
local Slider4_Knob = Drawing.new("Square")
Slider4_Knob.Visible = true
Slider4_Knob.Transparency = 1
Slider4_Knob.Color = Color3.fromHex("#FFFFFF")
Slider4_Knob.Filled = true
Slider4_Knob.Size = Vector2.new(20, 20)
Slider4_Knob.Position = Slider4.Position + Vector2.new(200 * 0.5 - 10, 5 - 10)  -- start at 0 (neutral)
Slider4_Knob.ZIndex = 41
Slider4_Knob.Corner = 100

local Slider4_ValueText = Drawing.new("Text")
Slider4_ValueText.Visible = true
Slider4_ValueText.Text = "0"
Slider4_ValueText.Size = 16
Slider4_ValueText.Center = true
Slider4_ValueText.Outline = true
Slider4_ValueText.Color = Color3.new(1, 1, 1)
Slider4_ValueText.Position = Slider4.Position + Vector2.new(200/2, -10)
Slider4_ValueText.ZIndex = 42

-- Keybind5 (V - Recoil Toggle)
local Keybind5 = Drawing.new("Square")
Keybind5.Visible = true
Keybind5.Transparency = 1
Keybind5.Color = Color3.fromHex("#FFFFFF")
Keybind5.Filled = true
Keybind5.Size = Vector2.new(86, 25)
Keybind5.Position = Vector2.new(543, 182)
Keybind5.ZIndex = 20

local Keybind5_Text = Drawing.new("Text")
Keybind5_Text.Text = "[ V ]"
Keybind5_Text.Size = 16
Keybind5_Text.Center = true
Keybind5_Text.Outline = true
Keybind5_Text.Font = 4
Keybind5_Text.Color = Color3.fromHex("#000000")
Keybind5_Text.Position = Keybind5.Position + Vector2.new(86/2, 25/2)
Keybind5_Text.Visible = true
Keybind5_Text.ZIndex = 22

local Keybind5_Key = 0x56
local Keybind5_IsListening = false

-- Slider6 (Vertical 0 to 40)
local Slider6 = Drawing.new("Square")
Slider6.Visible = true
Slider6.Transparency = 1
Slider6.Color = Color3.fromHex("#444444")
Slider6.Filled = true
Slider6.Size = Vector2.new(200, 10)
Slider6.Position = Vector2.new(556.5, 147)
Slider6.ZIndex = 40

local Slider6_Value = 0
local Slider6_Knob = Drawing.new("Square")
Slider6_Knob.Visible = true
Slider6_Knob.Transparency = 1
Slider6_Knob.Color = Color3.fromHex("#FFFFFF")
Slider6_Knob.Filled = true
Slider6_Knob.Size = Vector2.new(20, 20)
Slider6_Knob.Position = Slider6.Position + Vector2.new(200 * 0 - 10, 5 - 10)
Slider6_Knob.ZIndex = 41
Slider6_Knob.Corner = 100

local Slider6_ValueText = Drawing.new("Text")
Slider6_ValueText.Visible = true
Slider6_ValueText.Text = "0"
Slider6_ValueText.Size = 16
Slider6_ValueText.Center = true
Slider6_ValueText.Outline = true
Slider6_ValueText.Color = Color3.new(1, 1, 1)
Slider6_ValueText.Position = Slider6.Position + Vector2.new(200/2, -10)
Slider6_ValueText.ZIndex = 42

-- Button7 (m2 grip)
local Button7 = Drawing.new("Square")
Button7.Visible = true
Button7.Transparency = 1
Button7.ZIndex = 60
Button7.Color = Color3.fromHex("#FFFFFF")
Button7.Position = Vector2.new(670.5, 182)
Button7.Size = Vector2.new(86, 24)
Button7.Filled = true

local Button7_Text = Drawing.new("Text")
Button7_Text.Text = "m2 grip"
Button7_Text.Size = 18
Button7_Text.Center = true
Button7_Text.Outline = true
Button7_Text.Font = 0
Button7_Text.Color = Color3.fromHex("#000000")
Button7_Text.Position = Button7.Position + Vector2.new(86/2, 24/2)
Button7_Text.Visible = true
Button7_Text.ZIndex = 62

-- Button8 (m2)
local Button8 = Drawing.new("Square")
Button8.Visible = true
Button8.Transparency = 1
Button8.ZIndex = 60
Button8.Color = Color3.fromHex("#FFFFFF")
Button8.Position = Vector2.new(670.5, 217)
Button8.Size = Vector2.new(86, 24)
Button8.Filled = true

local Button8_Text = Drawing.new("Text")
Button8_Text.Text = "m2"
Button8_Text.Size = 18
Button8_Text.Center = true
Button8_Text.Outline = true
Button8_Text.Font = 0
Button8_Text.Color = Color3.fromHex("#000000")
Button8_Text.Position = Button8.Position + Vector2.new(86/2, 24/2)
Button8_Text.Visible = true
Button8_Text.ZIndex = 62

-- Labels
local Text9 = Drawing.new("Text")
Text9.Visible = true
Text9.Transparency = 1
Text9.ZIndex = 80
Text9.Color = Color3.fromHex("#FFFFFF")
Text9.Position = Vector2.new(613, 108)
Text9.Text = "vertical"
Text9.Size = 22
Text9.Center = false
Text9.Outline = true
Text9.Font = Drawing.Fonts.UI

local Text10 = Drawing.new("Text")
Text10.Visible = true
Text10.Transparency = 1
Text10.ZIndex = 80
Text10.Color = Color3.fromHex("#FFFFFF")
Text10.Position = Vector2.new(623, 48)
Text10.Text = "horizontal"
Text10.Size = 22
Text10.Center = false
Text10.Outline = true
Text10.Font = Drawing.Fonts.UI

-- Title (fixed variable name)
local TitleText = Drawing.new("Text")
TitleText.Visible = true
TitleText.Transparency = 1
TitleText.ZIndex = 100
TitleText.Color = Color3.fromHex("#FFFFFF")
TitleText.Position = Vector2.new(571, 23)
TitleText.Text = "Universal Anti Recoil"
TitleText.Size = 22
TitleText.Center = false
TitleText.Outline = true
TitleText.Font = Drawing.Fonts.UI

-- Key Names table
local KeyNames = {
    [48] = "0", [49] = "1", [50] = "2", [51] = "3", [52] = "4",
    [53] = "5", [54] = "6", [55] = "7", [56] = "8", [57] = "9",
    [1] = "LeftMouse", [2] = "RightMouse", [4] = "MiddleMouse",
    [8] = "Backspace", [9] = "Tab", [13] = "Enter", [16] = "Shift",
    [17] = "Ctrl", [18] = "Alt", [19] = "Pause", [20] = "CapsLock",
    [27] = "Esc", [32] = "Space", [33] = "PageUp", [34] = "PageDown",
    [35] = "End", [36] = "Home", [37] = "Left", [38] = "Up",
    [39] = "Right", [40] = "Down", [45] = "Insert", [46] = "Delete",
    [65] = "A", [66] = "B", [67] = "C", [68] = "D", [69] = "E",
    [70] = "F", [71] = "G", [72] = "H", [73] = "I", [74] = "J",
    [75] = "K", [76] = "L", [77] = "M", [78] = "N", [79] = "O",
    [80] = "P", [81] = "Q", [82] = "R", [83] = "S", [84] = "T",
    [85] = "U", [86] = "V", [87] = "W", [88] = "X", [89] = "Y", [90] = "Z",
    [112] = "F1", [113] = "F2", [114] = "F3", [115] = "F4", [116] = "F5",
    [117] = "F6", [118] = "F7", [119] = "F8", [120] = "F9", [121] = "F10",
    [122] = "F11", [123] = "F12",
}

-- ==================== STATE ====================
local recoilEnabled = true
local guiVisible = true
local pulling = false
local verticalPull = 0.0
local horizontalPull = 0.0

-- ==================== PULLING LOOP ====================
task.spawn(function()
    while true do
        if recoilEnabled and pulling then
            mousemoverel(horizontalPull, verticalPull)
        end
        task.wait(0.007)
    end
end)

-- ==================== UPDATE FUNCTIONS (0.1 increments) ====================
local function updateHorizontal(value)
    horizontalPull = math.floor(value * 10 + 0.5) / 10
    Slider4_Value = horizontalPull
    Slider4_ValueText.Text = tostring(horizontalPull)
end

local function updateVertical(value)
    verticalPull = math.floor(value * 10 + 0.5) / 10
    Slider6_Value = verticalPull
    Slider6_ValueText.Text = tostring(verticalPull)
end

-- ==================== PRESETS ====================
local function onM2GripClick()
    updateVertical(5.1)
    updateHorizontal(0)  -- neutral
    print("M2 Grip preset → Vertical: 5.1 | Horizontal: 0 (neutral)")
end

local function onM2Click()
    updateVertical(8.3)
    updateHorizontal(0)  -- neutral
    print("M2 preset → Vertical: 8.3 | Horizontal: 0 (neutral)")
end

-- ==================== MAIN INPUT LOOP ====================
local dragging = nil
local dragStart = nil
local startPos = nil
local lastMouse1 = false

while true do
    wait(0.01)
    if isrbxactive() then
        local mouse1 = ismouse1pressed()
        local mPos = Vector2.new(Mouse.X, Mouse.Y)

        -- === KEYBIND LISTENERS ===
        if Keybind2_IsListening then
            for i = 1, 255 do
                if iskeypressed(i) and not ismouse1pressed() then
                    Keybind2_Key = i
                    Keybind2_IsListening = false
                    local keyName = KeyNames[i] or "Unknown"
                    Keybind2_Text.Text = "[ " .. keyName .. " ]"
                    Keybind2_Text.Color = Color3.fromHex("#000000")
                    wait(0.2)
                    break
                end
            end
        else
            if iskeypressed(Keybind2_Key) then
                guiVisible = not guiVisible
                local state = guiVisible
                Square1.Visible = state
                TitleText.Visible = state
                Keybind2.Visible = state
                Keybind2_Text.Visible = state
                Slider4.Visible = state
                Slider4_Knob.Visible = state
                Slider4_ValueText.Visible = state
                Keybind5.Visible = state
                Keybind5_Text.Visible = state
                Slider6.Visible = state
                Slider6_Knob.Visible = state
                Slider6_ValueText.Visible = state
                Button7.Visible = state
                Button7_Text.Visible = state
                Button8.Visible = state
                Button8_Text.Visible = state
                Text9.Visible = state
                Text10.Visible = state
                wait(0.25)
            end
        end

        if Keybind5_IsListening then
            for i = 1, 255 do
                if iskeypressed(i) and not ismouse1pressed() then
                    Keybind5_Key = i
                    Keybind5_IsListening = false
                    local keyName = KeyNames[i] or "Unknown"
                    Keybind5_Text.Text = "[ " .. keyName .. " ]"
                    Keybind5_Text.Color = Color3.fromHex("#000000")
                    wait(0.2)
                    break
                end
            end
        else
            if iskeypressed(Keybind5_Key) then
                recoilEnabled = not recoilEnabled
                print("Anti Recoil: " .. (recoilEnabled and "ENABLED ✅" or "DISABLED ❌") ..
                      " | V: " .. tostring(verticalPull) .. " | H: " .. tostring(horizontalPull))
                wait(0.25)
            end
        end

        -- === MOUSE DOWN ===
        if mouse1 and not lastMouse1 then
            -- Rebind End
            if Keybind2.Visible and mPos.X >= Keybind2.Position.X and mPos.X <= Keybind2.Position.X + Keybind2.Size.X and
               mPos.Y >= Keybind2.Position.Y and mPos.Y <= Keybind2.Position.Y + Keybind2.Size.Y then
                Keybind2_IsListening = true
                Keybind2_Text.Text = "..."
                Keybind2_Text.Color = Color3.fromHex("#FFFF00")
            end

            -- Rebind V
            if Keybind5.Visible and mPos.X >= Keybind5.Position.X and mPos.X <= Keybind5.Position.X + Keybind5.Size.X and
               mPos.Y >= Keybind5.Position.Y and mPos.Y <= Keybind5.Position.Y + Keybind5.Size.Y then
                Keybind5_IsListening = true
                Keybind5_Text.Text = "..."
                Keybind5_Text.Color = Color3.fromHex("#FFFF00")
            end

            -- Preset buttons
            if Button7.Visible and mPos.X >= Button7.Position.X and mPos.X <= Button7.Position.X + Button7.Size.X and
               mPos.Y >= Button7.Position.Y and mPos.Y <= Button7.Position.Y + Button7.Size.Y then
                onM2GripClick()
            end
            if Button8.Visible and mPos.X >= Button8.Position.X and mPos.X <= Button8.Position.X + Button8.Size.X and
               mPos.Y >= Button8.Position.Y and mPos.Y <= Button8.Position.Y + Button8.Size.Y then
                onM2Click()
            end

            -- Dragging knobs
            if Slider4_Knob.Visible and mPos.X >= Slider4_Knob.Position.X and mPos.X <= Slider4_Knob.Position.X + Slider4_Knob.Size.X and
               mPos.Y >= Slider4_Knob.Position.Y and mPos.Y <= Slider4_Knob.Position.Y + Slider4_Knob.Size.Y then
                dragging = Slider4_Knob
                dragStart = mPos
                startPos = Slider4_Knob.Position
            end
            if Slider6_Knob.Visible and mPos.X >= Slider6_Knob.Position.X and mPos.X <= Slider6_Knob.Position.X + Slider6_Knob.Size.X and
               mPos.Y >= Slider6_Knob.Position.Y and mPos.Y <= Slider6_Knob.Position.Y + Slider6_Knob.Size.Y then
                dragging = Slider6_Knob
                dragStart = mPos
                startPos = Slider6_Knob.Position
            end
        end

        -- Mouse Up
        if not mouse1 and lastMouse1 then
            dragging = nil
        end

        -- === DRAGGING (with 0.1 snap) ===
        if dragging and mouse1 then
            local delta = mPos - dragStart
            dragging.Position = startPos + delta

            if dragging == Slider4_Knob then
                local minX = Slider4.Position.X
                local maxX = Slider4.Position.X + Slider4.Size.X
                if dragging.Position.X < minX then dragging.Position = Vector2.new(minX, dragging.Position.Y) end
                if dragging.Position.X > maxX then dragging.Position = Vector2.new(maxX, dragging.Position.Y) end
                dragging.Position = Vector2.new(dragging.Position.X, Slider4.Position.Y + 5 - dragging.Size.Y/2)

                local percent = (dragging.Position.X - minX) / Slider4.Size.X
                local value = -40 + 80 * percent          -- -40 to +40
                updateHorizontal(value)
            end

            if dragging == Slider6_Knob then
                local minX = Slider6.Position.X
                local maxX = Slider6.Position.X + Slider6.Size.X
                if dragging.Position.X < minX then dragging.Position = Vector2.new(minX, dragging.Position.Y) end
                if dragging.Position.X > maxX then dragging.Position = Vector2.new(maxX, dragging.Position.Y) end
                dragging.Position = Vector2.new(dragging.Position.X, Slider6.Position.Y + 5 - dragging.Size.Y/2)

                local percent = (dragging.Position.X - minX) / Slider6.Size.X
                local value = 0 + 40 * percent            -- 0 to 40
                updateVertical(value)
            end
        end

        pulling = mouse1
        lastMouse1 = mouse1
    end
end
```
