---
title: "ARCHEMARA.lua"
repo: "ThaDeafaultBoi/Matcha-Scripts"
author: "ThaDeafaultBoi"
source: "https://github.com/ThaDeafaultBoi/Matcha-Scripts/blob/HEAD/ARCHEMARA.lua"
path: "ARCHEMARA.lua"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 304
features: [esp, tracers, teleport, keybinds, notify]
tags: [matcha, script, esp, tracers, teleport, keybinds, notify]
---

# ARCHEMARA.lua

- **Repo:** [[ThaDeafaultBoi - Matcha-Scripts]] ([GitHub](https://github.com/ThaDeafaultBoi/Matcha-Scripts/blob/HEAD/ARCHEMARA.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[tracers]], [[teleport]], [[keybinds]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 304 lines

## Source

```lua
--[[
    ☕ MATCHA | ARCHEMARA v2.0
    ════════════════════════════
    F1 = God Mode    F2 = Inf. Stamina
    F3 = Stat Spoof  F4 = Auto Bring Loot
    HOME = Toggle GUI   DELETE = Kill
]]

-- ═══════════════ Services ═══════════════
local Players   = game:GetService("Players")
local Workspace = game:GetService("Workspace")
local lp        = Players.LocalPlayer

-- ═══════════════ Config ═══════════════
local CHAR_PATH = {"ArchemaraWorkspace", "CORE_FOLDERS", "PlayerCharacters"}
local ITEM_PATH = {"ArchemaraWorkspace", "CORE_FOLDERS", "DroppedItems"}
local BRING_BATCH_LIMIT = 3

local STAT_VALUES = {
    Dexterity    = 99,
    Strength     = 99,
    Stride       = 99,
    Regeneration = 99,
    StrikeGuard  = 99,
    Vitality     = 99,
    Stamina      = 99,
}

-- ═══════════════ VK Codes ═══════════════
local VK = {
    HOME = 0x24, DEL = 0x2E,
    F1 = 0x70, F2 = 0x71, F3 = 0x72, F4 = 0x73,
}

-- ═══════════════ State ═══════════════
local alive   = true
local showGui = true
local prevKey = {}

local godmode      = false
local infstamina   = true   -- ON by default like original
local statspoof    = false
local autobringitem = false

-- ═══════════════ Colours ═══════════════
local COL = {
    bg     = Color3.fromRGB(12, 14, 22),
    head   = Color3.fromRGB(180, 60, 40),
    white  = Color3.fromRGB(240, 240, 245),
    on     = Color3.fromRGB(90, 255, 110),
    off    = Color3.fromRGB(255, 75, 75),
    muted  = Color3.fromRGB(105, 105, 120),
    sep    = Color3.fromRGB(45, 45, 55),
    shadow = Color3.fromRGB(0, 0, 0),
}

-- ═══════════════ Drawing Helpers ═══════════════
local function mkSq(x, y, w, h, col, corner)
    local s = Drawing.new("Square")
    s.Position = Vector2.new(x, y); s.Size = Vector2.new(w, h)
    s.Color = col; s.Filled = true; s.Corner = corner or 0; s.Visible = true
    return s
end
local function mkTxt(x, y, txt, sz, col)
    local t = Drawing.new("Text")
    t.Position = Vector2.new(x, y); t.Text = txt
    t.Size = sz or 14; t.Color = col or COL.white; t.Visible = true
    return t
end
local function mkLine(x1, y1, x2, y2)
    local l = Drawing.new("Line")
    l.From = Vector2.new(x1, y1); l.To = Vector2.new(x2, y2)
    l.Color = COL.sep; l.Thickness = 1; l.Visible = true
    return l
end

-- ═══════════════ Build GUI ═══════════════
local GX, GY, GW = 14, 200, 250
local PAD, ROWH, HDR = 10, 24, 34
local GH = HDR + ROWH * 4 + 36 + PAD

local ui = {}
ui.shadow = mkSq(GX+2, GY+2, GW, GH, COL.shadow, 10)
ui.bg     = mkSq(GX, GY, GW, GH, COL.bg, 10)
ui.stripe = mkSq(GX, GY, GW, 3, COL.head)
ui.title  = mkTxt(GX+PAD, GY+9, "☕ ARCHEMARA", 16, COL.white)

local sy = GY + HDR
ui.sep1 = mkLine(GX+PAD, sy, GX+GW-PAD, sy)

local by = sy + 5
local sX = GX + GW - PAD - 30

ui.lbl1 = mkTxt(GX+PAD, by,          "[F1]  God Mode",     13, COL.white)
ui.sts1 = mkTxt(sX,      by,          "OFF",                13, COL.off)
ui.lbl2 = mkTxt(GX+PAD, by+ROWH,     "[F2]  Inf. Stamina", 13, COL.white)
ui.sts2 = mkTxt(sX,      by+ROWH,     "ON",                 13, COL.on)
ui.lbl3 = mkTxt(GX+PAD, by+ROWH*2,   "[F3]  Stat Spoof",   13, COL.white)
ui.sts3 = mkTxt(sX,      by+ROWH*2,   "OFF",                13, COL.off)
ui.lbl4 = mkTxt(GX+PAD, by+ROWH*3,   "[F4]  Auto Bring",   13, COL.white)
ui.sts4 = mkTxt(sX,      by+ROWH*3,   "OFF",                13, COL.off)

local sy2 = by + ROWH * 4 + 2
ui.sep2  = mkLine(GX+PAD, sy2, GX+GW-PAD, sy2)
ui.debug = mkTxt(GX+PAD, sy2+4, "...", 10, COL.muted)
ui.ctrl  = mkTxt(GX+PAD, sy2+18, "[HOME] GUI  [DEL] Exit", 10, COL.muted)

-- ═══════════════ GUI Functions ═══════════════
local function setVis(v)
    for _, obj in pairs(ui) do obj.Visible = v end
end

local function refreshGui()
    ui.sts1.Text = godmode and "ON" or "OFF"
    ui.sts1.Color = godmode and COL.on or COL.off
    ui.sts2.Text = infstamina and "ON" or "OFF"
    ui.sts2.Color = infstamina and COL.on or COL.off
    ui.sts3.Text = statspoof and "ON" or "OFF"
    ui.sts3.Color = statspoof and COL.on or COL.off
    ui.sts4.Text = autobringitem and "ON" or "OFF"
    ui.sts4.Color = autobringitem and COL.on or COL.off
end

-- ═══════════════ Key Edge Detect ═══════════════
local function pressed(vk)
    local down = iskeypressed(vk)
    if down and not prevKey[vk] then prevKey[vk] = true; return true
    elseif not down then prevKey[vk] = false end
    return false
end

-- ═══════════════ Helper: Walk folder path ═══════════════
local function GetFolder(pathArray)
    local current = Workspace
    for _, name in pairs(pathArray) do
        current = current:FindFirstChild(name)
        if not current then return nil end
    end
    return current
end

local function GetItemRoot(shell)
    return shell:FindFirstChild("Root")
        or shell:FindFirstChildWhichIsA("BasePart")
end

-- ═══════════════════════════════════════════════
--  GOD MODE + INF STAMINA
--  (Identical logic to original script)
-- ═══════════════════════════════════════════════
local debugMsg = "waiting..."

spawn(function()
    while alive do
        wait(0.1)
        pcall(function()
            local charFolder = GetFolder(CHAR_PATH)
            if not charFolder then
                debugMsg = "no CharFolder"
                return
            end

            local myFolder = charFolder:FindFirstChild(lp.Name)
            if not myFolder then
                debugMsg = "no player folder: " .. lp.Name
                return
            end

            local coreAssets = myFolder:FindFirstChild("CoreAssets")
            if not coreAssets then
                debugMsg = "no CoreAssets"
                return
            end

            -- God Mode: set Health to 1000000
            if godmode then
                local hv = coreAssets:FindFirstChild("Health")
                if hv then
                    if hv.Value ~= 1000000 then hv.Value = 1000000 end
                end
            end

            -- Inf Stamina: set Stamina to 999
            if infstamina then
                local sv = coreAssets:FindFirstChild("Stamina")
                if sv then
                    sv.Value = 999
                    debugMsg = "stamina set: " .. tostring(sv.Value)
                else
                    debugMsg = "Stamina obj not found"
                end
            else
                debugMsg = "running"
            end
        end)
    end
end)

-- ═══════════════════════════════════════════════
--  STAT SPOOFING
--  (Identical logic to original script)
-- ═══════════════════════════════════════════════
spawn(function()
    while alive do
        wait(0.1)
        if statspoof then
            pcall(function()
                local playerGui = lp:FindFirstChild("PlayerGui")
                if not playerGui then return end

                local gui = playerGui:FindFirstChild("Gui")
                if not gui then return end

                local playerFolder = gui:FindFirstChild("PlayerFolder")
                if not playerFolder then return end

                local accountStats = playerFolder:FindFirstChild("AccountStats")
                if not accountStats then return end

                local attrFolder = accountStats:FindFirstChild("Attributes")
                if not attrFolder then return end

                for statName, statVal in pairs(STAT_VALUES) do
                    local obj = attrFolder:FindFirstChild(statName)
                    if obj and obj.Value ~= statVal then
                        obj.Value = statVal
                    end
                end
            end)
        end
    end
end)

-- ═══════════════════════════════════════════════
--  AUTO BRING ITEMS
--  (Same logic, Position instead of CFrame)
-- ═══════════════════════════════════════════════
spawn(function()
    while alive do
        wait(0.5)
        if autobringitem then
            pcall(function()
                local char = lp.Character
                local hrp = char and char:FindFirstChild("HumanoidRootPart")
                local itemFolder = GetFolder(ITEM_PATH)

                if hrp and itemFolder then
                    local items = itemFolder:GetChildren()
                    local myPos = hrp.Position
                    local processed = 0

                    for i = 1, #items do
                        if processed >= BRING_BATCH_LIMIT then break end
                        local shell = items[i]
                        local root = GetItemRoot(shell)

                        if root then
                            local distOX = math.abs(root.Position.X - myPos.X)
                            local distOZ = math.abs(root.Position.Z - myPos.Z)

                            if distOX > 3 or distOZ > 3 then
                                root.CanCollide = false
                                root.Velocity = Vector3.new(0, 0, 0)
                                root.Position = myPos
                            end
                            processed = processed + 1
                        end
                    end
                end
            end)
        end
    end
end)

-- ═══════════════ Cleanup ═══════════════
local function cleanup()
    for _, obj in pairs(ui) do
        pcall(function() obj:Remove() end)
    end
end

-- ═══════════════ Main Loop (input + GUI only) ═══════════════
notify("ARCHEMARA loaded!", "☕ Matcha", 3)

while alive do
    if pressed(VK.HOME) then showGui = not showGui; setVis(showGui) end
    if pressed(VK.DEL)  then alive = false; break end

    if pressed(VK.F1) then godmode       = not godmode end
    if pressed(VK.F2) then infstamina    = not infstamina end
    if pressed(VK.F3) then statspoof     = not statspoof end
    if pressed(VK.F4) then autobringitem = not autobringitem end

    if showGui then
        pcall(refreshGui)
        ui.debug.Text = debugMsg
    end

    wait(1/30)
end

cleanup()
notify("ARCHEMARA unloaded.", "☕ Matcha", 2)
```
