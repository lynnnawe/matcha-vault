---
title: "script.lua"
repo: "Z1xed/Unknown-Threat-ESP"
author: "Z1xed"
source: "https://github.com/Z1xed/Unknown-Threat-ESP/blob/HEAD/script.lua"
path: "script.lua"
game: "Unknown Threat"
category: "Unknown Threat"
license: "none (all rights reserved by default)"
lines: 301
features: [esp, tracers, teleport, ui-library, http, camera]
tags: [matcha, script, esp, tracers, teleport, ui-library, http, camera]
---

# script.lua

- **Repo:** [[Z1xed - Unknown-Threat-ESP]] ([GitHub](https://github.com/Z1xed/Unknown-Threat-ESP/blob/HEAD/script.lua))
- **Game:** [[Unknown Threat]]
- **Features:** [[esp]], [[tracers]], [[teleport]], [[ui-library]], [[http]], [[camera]]
- **License:** none (all rights reserved by default)
- **Size:** 301 lines

## Source

```lua
-- [[ MATCHA ESP - GUI + WORKING HASH LOGIC ]] --

-- 1. ЗАГРУЗКА БИБЛИОТЕКИ
local LibraryLoad = loadstring(game:HttpGet("https://raw.githubusercontent.com/zee-7654/UI/refs/heads/main/UI.lua"))
if not LibraryLoad then return end
LibraryLoad()

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Workspace = game:GetService("Workspace")

-- === ГЛОБАЛЬНЫЕ НАСТРОЙКИ ===
local CONFIG = {
    Enabled = true,
    
    ShowPlayers = true,
    ShowCivilians = true,
    ShowBox = true,
    ShowInfo = true,
    ShowHealth = true,
    ShowTracers = false,
    ShowAlert = true,
    
    ShowItems = true,
    ShowDrops = true,
    
    BoxThickness = 1.5,
    TextSize = 13,
    
    Colors = {
        SEEKER = Color3.fromRGB(255, 0, 0),
        ARMED = Color3.fromRGB(255, 140, 0),
        CIVILIAN = Color3.fromRGB(0, 255, 0),
        ITEM = Color3.fromRGB(255, 255, 255),
        DROP = Color3.fromRGB(170, 85, 255),
        HEALTH = Color3.fromRGB(0, 255, 0)
    }
}

-- === МЕНЮ ===
local Window = UI:Window({ Title = "Matcha ESP", Size = Vector2.new(600, 450), Flags = {} })

local TabPlayers = Window:Tab({ Title = "Players" })
local SecMain = TabPlayers:Section({ Title = "Main Settings" })
SecMain:Checkbox({ Title = "Enable ESP", Default = true }, function(v) CONFIG.Enabled = v end)
SecMain:Checkbox({ Title = "Show Players", Default = true }, function(v) CONFIG.ShowPlayers = v end)
SecMain:Checkbox({ Title = "Show Civilians (Green)", Default = true }, function(v) CONFIG.ShowCivilians = v end)

local SecVisuals = TabPlayers:Section({ Title = "Visuals" })
SecVisuals:Checkbox({ Title = "Show Boxes", Default = true }, function(v) CONFIG.ShowBox = v end)
SecVisuals:Checkbox({ Title = "Show Info", Default = true }, function(v) CONFIG.ShowInfo = v end)
SecVisuals:Checkbox({ Title = "Show Health Bar", Default = true }, function(v) CONFIG.ShowHealth = v end)
SecVisuals:Checkbox({ Title = "Show Tracers", Default = false }, function(v) CONFIG.ShowTracers = v end)
SecVisuals:Checkbox({ Title = "Seeker Alert", Default = true }, function(v) CONFIG.ShowAlert = v end)

local TabItems = Window:Tab({ Title = "Items" })
local SecItems = TabItems:Section({ Title = "Item ESP" })
SecItems:Checkbox({ Title = "Show Map Items", Default = true }, function(v) CONFIG.ShowItems = v end)
SecItems:Checkbox({ Title = "Show Drops (Loot)", Default = true }, function(v) CONFIG.ShowDrops = v end)

local TabSettings = Window:Tab({ Title = "Settings" })
local SecConfig = TabSettings:Section({ Title = "Config" })
SecConfig:Slider({ Title = "Box Thickness", Min = 1, Max = 5, Step = 0.5, Default = 1.5 }, function(v) CONFIG.BoxThickness = v end)
SecConfig:Slider({ Title = "Text Size", Min = 10, Max = 24, Step = 1, Default = 13 }, function(v) CONFIG.TextSize = v end)
SecConfig:Keybind({ Title = "Menu Keybind", Key = Enum.KeyCode.RightShift }, function() Window:Toggle() end)
SecConfig:Button({ Title = "Unload Script" }, function() Window:Unload(); CONFIG.Enabled = false end)

-- ============================================================================
-- === ЛОГИКА ===
-- ============================================================================

local NameCache = {} 
local ItemCache = {}
local CurrentSeeker = nil
local AlertText = Drawing.new("Text"); AlertText.Visible = false; AlertText.Text = "SEEKER NEARBY!"; AlertText.Size = 30; AlertText.Center = true; AlertText.Outline = true; AlertText.Color = Color3.fromRGB(255, 0, 0)

-- === ФУНКЦИИ ===

local function CreateVisuals()
    local box = Drawing.new("Square"); box.Filled = false; box.Visible = false
    local text = Drawing.new("Text"); text.Center = true; text.Outline = true; text.Visible = false
    local bar = Drawing.new("Line"); bar.Visible = false; bar.Color = CONFIG.Colors.HEALTH
    local line = Drawing.new("Line"); line.Visible = false; line.Transparency = 0.6
    return {Box = box, Text = text, Bar = bar, Line = line}
end

local function GetWeapon(player)
    if not player.Character then return false, nil end
    for _, item in pairs(player.Character:GetChildren()) do
        if item:IsA("Tool") and item:FindFirstChild("Ammo") then return true, item.Name end
    end
    return false, nil
end

local function GetHealth(player)
    if player.Character then
        local hum = player.Character:FindFirstChild("Humanoid")
        if hum then return hum.Health, hum.MaxHealth end
    end
    return 100, 100
end

local function GetPosSafe(inst)
    if not inst then return nil end
    if inst:IsA("BasePart") then return inst.Position end
    if inst:IsA("Model") then
        local p = inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true)
        if p then return p.Position end
    end
    return nil
end

-- === ТА САМАЯ ЛОГИКА ПОИСКА ПРЕДМЕТОВ (ИЗ РАБОЧЕЙ ВЕРСИИ) ===
local function ScanItems()
    for _, data in pairs(ItemCache) do data.Text:Remove() end
    ItemCache = {}

    if not CONFIG.ShowItems and not CONFIG.ShowDrops then return end

    local function Add(obj, color, suffix)
        -- 1. ИЩЕМ ИМЯ (StringValue)
        -- Мы просто берем первый попавшийся StringValue внутри объекта
        local name = nil
        local strVal = obj:FindFirstChildWhichIsA("StringValue")
        
        if strVal and strVal.Value ~= "" then
            name = strVal.Value -- Берем "Bottle" из хешированного StringValue
        elseif suffix == " (Drop)" then
            name = obj.Name -- Для дропов берем имя папки
        end
        
        -- Если StringValue нет, пробуем Prompt
        if not name then
            local pp = obj:FindFirstChildWhichIsA("ProximityPrompt", true)
            if pp and pp.ObjectText ~= "" then name = pp.ObjectText end
        end

        -- 2. ДОБАВЛЯЕМ ЕСЛИ НАШЛИ ИМЯ
        if name then
            local pos = GetPosSafe(obj)
            if pos then
                local t = Drawing.new("Text")
                t.Center = true; t.Outline = true; t.Size = CONFIG.TextSize - 1
                t.Color = color
                t.Text = name .. (suffix or "")
                t.Visible = false
                table.insert(ItemCache, {Text = t, Obj = obj}) 
            end
        end
    end

    -- ДРОПЫ
    if CONFIG.ShowDrops then
        local sph = Workspace:FindFirstChild("SPH_Workspace")
        if sph and sph:FindFirstChild("Drops") then
            for _, d in pairs(sph.Drops:GetChildren()) do Add(d, CONFIG.Colors.DROP, " (Drop)") end
        end
    end

    -- КАРТА (Ищем папку по маркерам)
    if CONFIG.ShowItems then
        local mapFolder = nil
        for _, c in pairs(Workspace:GetChildren()) do
            if (c:IsA("Model") or c:IsA("Folder")) and c.Name ~= "Lobby" and c.Name ~= "Camera" then
                if c:FindFirstChild("Door") or c:FindFirstChild("Toilet") or c:FindFirstChild("TrashPile") then
                    mapFolder = c
                    break
                end
            end
        end

        if mapFolder then
            for _, item in pairs(mapFolder:GetChildren()) do
                -- Проверка: Есть ли внутри StringValue (даже с хеш-именем) или Prompt
                if item:FindFirstChildWhichIsA("StringValue") or item:FindFirstChildWhichIsA("ProximityPrompt", true) then
                    Add(item, CONFIG.Colors.ITEM)
                end
            end
        end
    end
end

-- === ГЛАВНЫЙ ЦИКЛ ===
local lastItemScan = 0
local CameraObj = Workspace.CurrentCamera

spawn(function()
    while Window.Internal.Running do
        if task then task.wait() else wait() end
        
        if not CONFIG.Enabled then
            AlertText.Visible = false
            for _, v in pairs(NameCache) do v.Box.Visible=false; v.Text.Visible=false; v.Bar.Visible=false; v.Line.Visible=false end
            for _, v in pairs(ItemCache) do v.Text.Visible=false end
            continue
        end

        -- Сканирование
        if os.time() - lastItemScan > 2 then
            pcall(ScanItems)
            lastItemScan = os.time()
        end
        
        if not CameraObj then CameraObj = Workspace.CurrentCamera end
        local camSize = CameraObj.ViewportSize
        local bottomCenter = Vector2.new(camSize.X/2, camSize.Y)
        
        AlertText.Position = Vector2.new(camSize.X/2, camSize.Y/4)
        local isSeekerNear = false

        -- ИГРОКИ
        if CONFIG.ShowPlayers then
            local players = Players:GetPlayers()
            for _, pl in pairs(players) do
                if pl ~= LocalPlayer then
                    local name = pl.Name
                    local root = pl.Character and pl.Character:FindFirstChild("HumanoidRootPart")
                    
                    if root then
                        if not NameCache[name] then NameCache[name] = CreateVisuals() end
                        local v = NameCache[name]
                        v.Box.Thickness = CONFIG.BoxThickness; v.Text.Size = CONFIG.TextSize; v.Line.Thickness = 1
                        
                        local top = root.Position + Vector3.new(0, 3.5, 0)
                        local bot = root.Position - Vector3.new(0, 3.5, 0)
                        local sTop, vis1 = WorldToScreen(top)
                        local sBot, vis2 = WorldToScreen(bot)
                        
                        if vis1 and vis2 then
                            local h = math.abs(sBot.Y - sTop.Y)
                            local w = h / 1.8
                            local x, y = math.floor(sTop.X - w/2), math.floor(sTop.Y)
                            v.Box.Size = Vector2.new(w, h); v.Box.Position = Vector2.new(x, y)
                            
                            local isArmed, weapon = GetWeapon(pl)
                            local col = CONFIG.Colors.CIVILIAN
                            local txt = ""
                            local show = true
                            local dist = (LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Head")) and (LocalPlayer.Character.Head.Position - root.Position).Magnitude or 100
                            
                            if isArmed then
                                if not CurrentSeeker then CurrentSeeker = pl end
                                if CurrentSeeker == pl then 
                                    col = CONFIG.Colors.SEEKER; txt = "SEEKER\n"..weapon; if dist < 20 then isSeekerNear = true end
                                else col = CONFIG.Colors.ARMED; txt = "ARMED\n"..weapon end
                            elseif CurrentSeeker == pl then
                                col = CONFIG.Colors.SEEKER; txt = "HIDDEN"; if dist < 20 then isSeekerNear = true end
                            elseif not CONFIG.ShowCivilians then show = false end
                            
                            v.Box.Color = col; v.Box.Visible = show and CONFIG.ShowBox
                            v.Text.Color = col; v.Text.Text = txt; v.Text.Position = Vector2.new(math.floor(sTop.X), math.floor(sBot.Y + 5))
                            v.Text.Visible = (txt ~= "" and show and CONFIG.ShowInfo)
                            
                            if CONFIG.ShowHealth and show then
                                local hp, max = GetHealth(pl)
                                v.Bar.From = Vector2.new(x-4, y+h); v.Bar.To = Vector2.new(x-4, y+h - (h*(hp/max)))
                                v.Bar.Color = Color3.fromHSV((hp/max)*0.3, 1, 1); v.Bar.Visible = true
                            else v.Bar.Visible = false end
                            
                            if CONFIG.ShowTracers and show and (isArmed or CurrentSeeker == pl) then
                                v.Line.From = bottomCenter; v.Line.To = Vector2.new(math.floor(sBot.X), math.floor(sBot.Y))
                                v.Line.Color = col; v.Line.Visible = true
                            else v.Line.Visible = false end
                        else
                            v.Box.Visible = false; v.Text.Visible = false; v.Bar.Visible = false; v.Line.Visible = false
                        end
                    else
                        if NameCache[name] then NameCache[name].Box.Visible = false; NameCache[name].Text.Visible = false; NameCache[name].Bar.Visible = false; NameCache[name].Line.Visible = false end
                    end
                end
            end
        else
            for _, v in pairs(NameCache) do v.Box.Visible=false; v.Text.Visible=false; v.Bar.Visible=false; v.Line.Visible=false end
        end
        
        AlertText.Visible = isSeekerNear and CONFIG.ShowAlert and CONFIG.Enabled

        -- Очистка кэша игроков
        for n, v in pairs(NameCache) do
            if not Players:FindFirstChild(n) then
                v.Box:Remove(); v.Text:Remove(); v.Bar:Remove(); v.Line:Remove(); NameCache[n] = nil
            end
        end

        -- ПРЕДМЕТЫ
        for _, data in pairs(ItemCache) do
            local freshPos = GetPosSafe(data.Obj)
            if freshPos then
                local sPos, onScr = WorldToScreen(freshPos)
                if onScr then
                    data.Text.Size = CONFIG.TextSize - 1
                    data.Text.Visible = true
                    data.Text.Position = Vector2.new(math.floor(sPos.X), math.floor(sPos.Y))
                else data.Text.Visible = false end
            else data.Text.Visible = false end
        end
    end
    -- Выгрузка
    AlertText:Remove(); for _, v in pairs(NameCache) do v.Box:Remove(); v.Text:Remove(); v.Bar:Remove(); v.Line:Remove() end; for _, v in pairs(ItemCache) do v.Text:Remove() end
end)
```
