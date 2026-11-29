---
title: "FFlagLoaderTest.lua"
repo: "notdqz/Matcha-FFlag-Loader"
author: "notdqz"
source: "https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/FFlagLoaderTest.lua"
path: "FFlagLoaderTest.lua"
game: ""
category: "Tools & Utilities"
license: "none (all rights reserved by default)"
lines: 231
features: [teleport, memory, http, notify, fflags]
tags: [matcha, script, teleport, memory, http, notify, fflags]
---

# FFlagLoaderTest.lua

- **Repo:** [[notdqz - Matcha-FFlag-Loader]] ([GitHub](https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/FFlagLoaderTest.lua))
- **Game:** universal / not game-specific
- **Features:** [[teleport]], [[memory]], [[http]], [[notify]], [[fflags]]
- **License:** none (all rights reserved by default)
- **Size:** 231 lines

## Source

```lua
local UserInputService = game:GetService("UserInputService")
local Base = getbase()
local FFlags = {}
-- 1. Initialize Persistent Storage
if _G.OriginalValues == nil then
    _G.OriginalValues = {}
end
if _G.FFlagEnabled == nil then
    _G.FFlagEnabled = false
end
if _G.UserFFlagsTable == nil then
    _G.UserFFlagsTable = {}
end

-- 2. Core Logic Functions
local function SetFFlag(Name, Type, Value)
    local Address = FFlags[Name]
    if not Address then return false end
    pcall(function()
        if Type == "bool" then
            memory_write("byte", Base + Address, (Value == true or Value == "True" or Value == 1) and 1 or 0)
        elseif Type == "int" then
            memory_write("int", Base + Address, tonumber(Value))
        elseif Type == "string" then
            memory_write("string", Base + Address, tostring(Value))
        end
    end)
    return true
end
local function GetFFlag(Name, Type)
    local Address = FFlags[Name]
    if not Address then return nil end
    local success, result = pcall(function()
        if Type == "bool" then return memory_read("byte", Base + Address) == 1
        elseif Type == "int" then return memory_read("int", Base + Address)
        elseif Type == "string" then return memory_read("string", Base + Address) end
    end)
    return success and result or nil
end
local function StripPrefix(FullName)
    local Prefixes = {"DFFlag", "FFlag", "DFInt", "FInt", "DFLog", "FLog", "DFString", "FString"}
    for _, Prefix in ipairs(Prefixes) do
        if FullName:sub(1, #Prefix) == Prefix then return FullName:sub(#Prefix + 1), Prefix end
    end
    return FullName, ""
end
-- 3. Fetch Offsets
local success, response = pcall(function() return game:HttpGet("https://offsets.ntgetwritewatch.workers.dev/FFlags.hpp") end)
if success and response then
    for Line in response:gmatch("[^\r\n]+") do
        local Name, Offset = Line:match("uintptr_t%s+([%w_]+)%s*=%s*0x([%x]+)")
        if Name and Offset then FFlags[Name] = tonumber(Offset, 16) end
    end
end

-- GUI for dynamic add/remove
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "FFlagManager"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game:GetService("CoreGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 420, 0, 520)
MainFrame.Position = UDim2.new(0.5, -210, 0.5, -260)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Title.Text = "FFlag Manager"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 18
Title.Font = Enum.Font.SourceSansBold
Title.Parent = MainFrame

local AddFrame = Instance.new("Frame")
AddFrame.Size = UDim2.new(0.95, 0, 0, 90)
AddFrame.Position = UDim2.new(0.025, 0, 0.09, 0)
AddFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
AddFrame.Parent = MainFrame

local NameBox = Instance.new("TextBox")
NameBox.Size = UDim2.new(0.48, 0, 0, 30)
NameBox.Position = UDim2.new(0.02, 0, 0.1, 0)
NameBox.PlaceholderText = "FFlagName"
NameBox.BackgroundColor3 = Color3.fromRGB(50,50,50)
NameBox.TextColor3 = Color3.new(1,1,1)
NameBox.Parent = AddFrame

local ValueBox = Instance.new("TextBox")
ValueBox.Size = UDim2.new(0.48, 0, 0, 30)
ValueBox.Position = UDim2.new(0.51, 0, 0.1, 0)
ValueBox.PlaceholderText = "Value"
ValueBox.BackgroundColor3 = Color3.fromRGB(50,50,50)
ValueBox.TextColor3 = Color3.new(1,1,1)
ValueBox.Parent = AddFrame

local AddBtn = Instance.new("TextButton")
AddBtn.Size = UDim2.new(0.95, 0, 0, 30)
AddBtn.Position = UDim2.new(0.025, 0, 0.55, 0)
AddBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 255)
AddBtn.Text = "ADD FFLAG"
AddBtn.TextColor3 = Color3.new(1,1,1)
AddBtn.Parent = AddFrame

local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(0.95, 0, 0, 40)
ToggleBtn.Position = UDim2.new(0.025, 0, 0.28, 0)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
ToggleBtn.Text = _G.FFlagEnabled and "DISABLE" or "ENABLE"
ToggleBtn.TextColor3 = Color3.new(1,1,1)
ToggleBtn.TextSize = 18
ToggleBtn.Parent = MainFrame

local Scrolling = Instance.new("ScrollingFrame")
Scrolling.Size = UDim2.new(0.95, 0, 0, 250)
Scrolling.Position = UDim2.new(0.025, 0, 0.42, 0)
Scrolling.BackgroundColor3 = Color3.fromRGB(25,25,25)
Scrolling.ScrollBarThickness = 8
Scrolling.Parent = MainFrame

local UIList = Instance.new("UIListLayout")
UIList.SortOrder = Enum.SortOrder.LayoutOrder
UIList.Padding = UDim.new(0, 4)
UIList.Parent = Scrolling

local function RefreshList()
    for _, child in ipairs(Scrolling:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end
    for FullName, Val in pairs(_G.UserFFlagsTable) do
        local Item = Instance.new("Frame")
        Item.Size = UDim2.new(1, -10, 0, 40)
        Item.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
        Item.Parent = Scrolling
        
        local Label = Instance.new("TextLabel")
        Label.Size = UDim2.new(0.7, 0, 1, 0)
        Label.BackgroundTransparency = 1
        Label.Text = FullName .. " = " .. tostring(Val)
        Label.TextColor3 = Color3.new(1,1,1)
        Label.TextXAlignment = Enum.TextXAlignment.Left
        Label.Parent = Item
        
        local RemoveBtn = Instance.new("TextButton")
        RemoveBtn.Size = UDim2.new(0.25, 0, 0.7, 0)
        RemoveBtn.Position = UDim2.new(0.73, 0, 0.15, 0)
        RemoveBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
        RemoveBtn.Text = "REMOVE"
        RemoveBtn.TextColor3 = Color3.new(1,1,1)
        RemoveBtn.Parent = Item
        
        RemoveBtn.MouseButton1Click:Connect(function()
            _G.UserFFlagsTable[FullName] = nil
            RefreshList()
        end)
    end
    Scrolling.CanvasSize = UDim2.new(0,0,0,UIList.AbsoluteContentSize.Y)
end

-- Add button logic
AddBtn.MouseButton1Click:Connect(function()
    local name = NameBox.Text:match("^%s*(.-)%s*$")
    local val = ValueBox.Text:match("^%s*(.-)%s*$")
    if name and name ~= "" and val and val ~= "" then
        _G.UserFFlagsTable[name] = val
        NameBox.Text = ""
        ValueBox.Text = ""
        RefreshList()
    end
end)

-- 5. TOGGLE EXECUTION (unchanged logic, now uses dynamic table)
_G.FFlagEnabled = not _G.FFlagEnabled
ToggleBtn.Text = _G.FFlagEnabled and "DISABLE" or "ENABLE"
ToggleBtn.BackgroundColor3 = _G.FFlagEnabled and Color3.fromRGB(170, 0, 0) or Color3.fromRGB(0, 170, 0)

if _G.FFlagEnabled then
    -- APPLYING CUSTOM SETTINGS
    local AppliedCount = 0
    for FullName, Val in pairs(_G.UserFFlagsTable) do
        local Name, Prefix = StripPrefix(FullName)
        local Type = (Prefix:find("Flag") and "bool") or (Prefix:find("Int") and "int") or "string"
       
        -- Save original value only once per session
        if _G.OriginalValues[FullName] == nil then
            _G.OriginalValues[FullName] = {Type = Type, Value = GetFFlag(Name, Type), ShortName = Name}
        end
       
        if SetFFlag(Name, Type, Val) then
            AppliedCount = AppliedCount + 1
        end
    end
    notify("FFlags: ENABLED (" .. AppliedCount .. " applied)", "Matcha", 3)
else
    -- REVERTING TO ROBLOX DEFAULTS
    local RevertCount = 0
    for FullName, Data in pairs(_G.OriginalValues) do
        if SetFFlag(Data.ShortName, Data.Type, Data.Value) then
            RevertCount = RevertCount + 1
        end
    end
    notify("FFlags: DISABLED (Restored defaults)", "Matcha", 3)
end

RefreshList()

-- Draggable
local dragging
MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        local dragStart = input.Position
        local startPos = MainFrame.Position
        
        game:GetService("RunService").RenderStepped:Connect(function()
            if dragging then
                local delta = UserInputService:GetMouseLocation() - dragStart
                MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
            end
        end)
    end
end)
MainFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end
end)

notify("FFlag Manager Loaded - Add/remove via GUI", "Matcha", 5)
```
