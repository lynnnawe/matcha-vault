---
title: "Cactuslib.lua"
repo: "GrodiCode/MatchaUILIB"
author: "GrodiCode"
source: "https://github.com/GrodiCode/MatchaUILIB/blob/HEAD/Cactuslib.lua"
path: "Cactuslib.lua"
game: ""
category: "UI Libraries"
license: "none (all rights reserved by default)"
lines: 588
features: [esp, teleport, ui-library, mouse-input, notify]
tags: [matcha, script, esp, teleport, ui-library, mouse-input, notify]
---

# Cactuslib.lua

- **Repo:** [[GrodiCode - MatchaUILIB]] ([GitHub](https://github.com/GrodiCode/MatchaUILIB/blob/HEAD/Cactuslib.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[teleport]], [[ui-library]], [[mouse-input]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 588 lines

## Source

```lua
-- UI Library for LuaU (Roblox Exploit Environment)
-- Created by DeepSeek
-- Version: 1.2.0

local UI_Library = {}
UI_Library.__index = UI_Library

-- Colors and Themes
UI_Library.Themes = {
    Dark = {
        Background = Color3.fromRGB(30, 30, 40),
        Secondary = Color3.fromRGB(40, 40, 50),
        Accent = Color3.fromRGB(100, 150, 255),
        Text = Color3.fromRGB(240, 240, 240),
        Border = Color3.fromRGB(60, 60, 70),
        Success = Color3.fromRGB(80, 200, 120),
        Warning = Color3.fromRGB(255, 180, 40),
        Error = Color3.fromRGB(255, 80, 80)
    },
    Light = {
        Background = Color3.fromRGB(240, 240, 245),
        Secondary = Color3.fromRGB(220, 220, 230),
        Accent = Color3.fromRGB(80, 130, 230),
        Text = Color3.fromRGB(40, 40, 50),
        Border = Color3.fromRGB(200, 200, 210),
        Success = Color3.fromRGB(60, 180, 100),
        Warning = Color3.fromRGB(230, 160, 30),
        Error = Color3.fromRGB(230, 60, 60)
    }
}

-- Current theme
UI_Library.CurrentTheme = UI_Library.Themes.Dark
UI_Library.Objects = {}

-- Drawing pool for cleanup
UI_Library.DrawingPool = {}

-- Utility functions
local function CreateDrawing(type, properties)
    local drawing = Drawing.new(type)
    if properties then
        for property, value in pairs(properties) do
            drawing[property] = value
        end
    end
    table.insert(UI_Library.DrawingPool, drawing)
    return drawing
end

local function Round(num)
    return math.floor(num + 0.5)
end

local function TweenColor(obj, property, targetColor, duration)
    -- Simple color interpolation
    local startColor = obj[property]
    local startTime = tick()
    
    spawn(function()
        while tick() - startTime < duration do
            local alpha = (tick() - startTime) / duration
            obj[property] = Color3.new(
                startColor.R + (targetColor.R - startColor.R) * alpha,
                startColor.G + (targetColor.G - startColor.G) * alpha,
                startColor.B + (targetColor.B - startColor.B) * alpha
            )
            wait()
        end
        obj[property] = targetColor
    end)
end

-- Window Class
local Window = {}
Window.__index = Window

function Window.new(title, size, position)
    local self = setmetatable({}, Window)
    
    self.Title = title or "Window"
    self.Size = size or Vector2.new(400, 300)
    self.Position = position or Vector2.new(100, 100)
    self.Visible = true
    self.Active = true
    self.Minimized = false
    self.Dragging = false
    self.DragOffset = Vector2.new(0, 0)
    self.Children = {}
    
    -- Create window elements
    self.Background = CreateDrawing("Square", {
        Color = UI_Library.CurrentTheme.Background,
        Filled = true,
        Position = self.Position,
        Size = self.Size,
        Visible = true
    })
    
    self.Border = CreateDrawing("Square", {
        Color = UI_Library.CurrentTheme.Border,
        Filled = false,
        Position = self.Position,
        Size = self.Size,
        Thickness = 2,
        Visible = true
    })
    
    self.TitleBar = CreateDrawing("Square", {
        Color = UI_Library.CurrentTheme.Secondary,
        Filled = true,
        Position = self.Position,
        Size = Vector2.new(self.Size.X, 30),
        Visible = true
    })
    
    self.TitleText = CreateDrawing("Text", {
        Color = UI_Library.CurrentTheme.Text,
        Text = self.Title,
        Position = self.Position + Vector2.new(10, 8),
        Size = 16,
        Center = false,
        Outline = true,
        Visible = true
    })
    
    -- Close button
    self.CloseButton = CreateDrawing("Square", {
        Color = UI_Library.CurrentTheme.Error,
        Filled = true,
        Position = self.Position + Vector2.new(self.Size.X - 25, 5),
        Size = Vector2.new(20, 20),
        Visible = true
    })
    
    self.CloseText = CreateDrawing("Text", {
        Color = Color3.new(1, 1, 1),
        Text = "X",
        Position = self.Position + Vector2.new(self.Size.X - 20, 5),
        Size = 14,
        Center = true,
        Visible = true
    })
    
    -- Minimize button
    self.MinimizeButton = CreateDrawing("Square", {
        Color = UI_Library.CurrentTheme.Warning,
        Filled = true,
        Position = self.Position + Vector2.new(self.Size.X - 50, 5),
        Size = Vector2.new(20, 20),
        Visible = true
    })
    
    self.MinimizeText = CreateDrawing("Text", {
        Color = Color3.new(1, 1, 1),
        Text = "_",
        Position = self.Position + Vector2.new(self.Size.X - 45, 5),
        Size = 14,
        Center = true,
        Visible = true
    })
    
    -- Set up dragging
    spawn(function()
        while true do
            wait()
            if self.Active then
                local mousePos = Vector2.new(Mouse.X, Mouse.Y)
                local titleBarBounds = {
                    Position = self.Position,
                    Size = Vector2.new(self.Size.X, 30)
                }
                
                -- Check for drag start
                if ismouse1pressed() then
                    if mousePos.X >= titleBarBounds.Position.X and
                       mousePos.X <= titleBarBounds.Position.X + titleBarBounds.Size.X and
                       mousePos.Y >= titleBarBounds.Position.Y and
                       mousePos.Y <= titleBarBounds.Position.Y + titleBarBounds.Size.Y then
                        self.Dragging = true
                        self.DragOffset = mousePos - self.Position
                    end
                    
                    -- Check close button
                    local closeBounds = {
                        Position = self.Position + Vector2.new(self.Size.X - 25, 5),
                        Size = Vector2.new(20, 20)
                    }
                    if mousePos.X >= closeBounds.Position.X and
                       mousePos.X <= closeBounds.Position.X + closeBounds.Size.X and
                       mousePos.Y >= closeBounds.Position.Y and
                       mousePos.Y <= closeBounds.Position.Y + closeBounds.Size.Y then
                        TweenColor(self.CloseButton, "Color", Color3.new(1, 0.5, 0.5), 0.1)
                        wait(0.1)
                        self:Destroy()
                        return
                    end
                    
                    -- Check minimize button
                    local minimizeBounds = {
                        Position = self.Position + Vector2.new(self.Size.X - 50, 5),
                        Size = Vector2.new(20, 20)
                    }
                    if mousePos.X >= minimizeBounds.Position.X and
                       mousePos.X <= minimizeBounds.Position.X + minimizeBounds.Size.X and
                       mousePos.Y >= minimizeBounds.Position.Y and
                       mousePos.Y <= minimizeBounds.Position.Y + minimizeBounds.Size.Y then
                        self:Minimize()
                    end
                else
                    self.Dragging = false
                end
                
                -- Handle dragging
                if self.Dragging then
                    self.Position = mousePos - self.DragOffset
                    self:Update()
                end
            end
        end
    end)
    
    table.insert(UI_Library.Objects, self)
    return self
end

function Window:AddTab(name)
    local tab = {
        Name = name,
        Active = false,
        Buttons = {},
        Toggles = {},
        Sliders = {},
        Labels = {}
    }
    
    if #self.Children == 0 then
        tab.Active = true
    end
    
    table.insert(self.Children, tab)
    return tab
end

function Window:Update()
    if self.Minimized then
        self.Background.Visible = false
        self.Border.Visible = false
        for _, child in pairs(self.Children) do
            for _, element in pairs(child.Buttons or {}) do
                if element.Background then element.Background.Visible = false end
                if element.Text then element.Text.Visible = false end
            end
        end
        return
    end
    
    self.Background.Visible = self.Visible
    self.Border.Visible = self.Visible
    self.TitleBar.Visible = self.Visible
    self.TitleText.Visible = self.Visible
    self.CloseButton.Visible = self.Visible
    self.CloseText.Visible = self.Visible
    self.MinimizeButton.Visible = self.Visible
    self.MinimizeText.Visible = self.Visible
    
    self.Background.Position = self.Position
    self.Border.Position = self.Position
    self.TitleBar.Position = self.Position
    self.TitleText.Position = self.Position + Vector2.new(10, 8)
    self.CloseButton.Position = self.Position + Vector2.new(self.Size.X - 25, 5)
    self.CloseText.Position = self.Position + Vector2.new(self.Size.X - 20, 5)
    self.MinimizeButton.Position = self.Position + Vector2.new(self.Size.X - 50, 5)
    self.MinimizeText.Position = self.Position + Vector2.new(self.Size.X - 45, 5)
    
    self.Background.Size = self.Size
    self.Border.Size = self.Size
    self.TitleBar.Size = Vector2.new(self.Size.X, 30)
end

function Window:Minimize()
    self.Minimized = not self.Minimized
    self:Update()
end

function Window:Destroy()
    self.Visible = false
    self.Background:Remove()
    self.Border:Remove()
    self.TitleBar:Remove()
    self.TitleText:Remove()
    self.CloseButton:Remove()
    self.CloseText:Remove()
    self.MinimizeButton:Remove()
    self.MinimizeText:Remove()
    
    for _, tab in pairs(self.Children) do
        for _, button in pairs(tab.Buttons or {}) do
            if button.Background then button.Background:Remove() end
            if button.Text then button.Text:Remove() end
        end
    end
end

-- Button Class
function Window:AddButton(tabIndex, text, callback)
    local tab = self.Children[tabIndex]
    if not tab then return end
    
    local buttonY = 40 + (#tab.Buttons * 35)
    
    local button = {
        Background = CreateDrawing("Square", {
            Color = UI_Library.CurrentTheme.Secondary,
            Filled = true,
            Position = self.Position + Vector2.new(10, buttonY),
            Size = Vector2.new(self.Size.X - 20, 30),
            Visible = self.Visible and tab.Active
        }),
        Text = CreateDrawing("Text", {
            Color = UI_Library.CurrentTheme.Text,
            Text = text,
            Position = self.Position + Vector2.new(self.Size.X / 2, buttonY + 10),
            Size = 14,
            Center = true,
            Outline = true,
            Visible = self.Visible and tab.Active
        }),
        Callback = callback
    }
    
    -- Click detection
    spawn(function()
        while button.Background and button.Background.Visible do
            wait()
            if ismouse1pressed() then
                local mousePos = Vector2.new(Mouse.X, Mouse.Y)
                local bounds = {
                    Position = self.Position + Vector2.new(10, buttonY),
                    Size = Vector2.new(self.Size.X - 20, 30)
                }
                
                if mousePos.X >= bounds.Position.X and
                   mousePos.X <= bounds.Position.X + bounds.Size.X and
                   mousePos.Y >= bounds.Position.Y and
                   mousePos.Y <= bounds.Position.Y + bounds.Size.Y then
                    TweenColor(button.Background, "Color", UI_Library.CurrentTheme.Accent, 0.1)
                    wait(0.15)
                    TweenColor(button.Background, "Color", UI_Library.CurrentTheme.Secondary, 0.1)
                    
                    if callback then
                        spawn(callback)
                    end
                    wait(0.3)
                end
            end
        end
    end)
    
    table.insert(tab.Buttons, button)
    return button
end

-- Toggle Class
function Window:AddToggle(tabIndex, text, defaultValue, callback)
    local tab = self.Children[tabIndex]
    if not tab then return end
    
    local toggleY = 40 + (#tab.Toggles * 35)
    local value = defaultValue or false
    
    local toggle = {
        Background = CreateDrawing("Square", {
            Color = UI_Library.CurrentTheme.Secondary,
            Filled = true,
            Position = self.Position + Vector2.new(10, toggleY),
            Size = Vector2.new(30, 30),
            Visible = self.Visible and tab.Active
        }),
        Text = CreateDrawing("Text", {
            Color = UI_Library.CurrentTheme.Text,
            Text = text,
            Position = self.Position + Vector2.new(50, toggleY + 10),
            Size = 14,
            Center = false,
            Outline = true,
            Visible = self.Visible and tab.Active
        }),
        Value = value,
        Callback = callback
    }
    
    -- Toggle indicator
    toggle.Indicator = CreateDrawing("Square", {
        Color = value and UI_Library.CurrentTheme.Success or UI_Library.CurrentTheme.Error,
        Filled = true,
        Position = self.Position + Vector2.new(15, toggleY + 5),
        Size = Vector2.new(20, 20),
        Visible = self.Visible and tab.Active
    })
    
    -- Click detection
    spawn(function()
        while toggle.Background and toggle.Background.Visible do
            wait()
            if ismouse1pressed() then
                local mousePos = Vector2.new(Mouse.X, Mouse.Y)
                local bounds = {
                    Position = self.Position + Vector2.new(10, toggleY),
                    Size = Vector2.new(30, 30)
                }
                
                if mousePos.X >= bounds.Position.X and
                   mousePos.X <= bounds.Position.X + bounds.Size.X and
                   mousePos.Y >= bounds.Position.Y and
                   mousePos.Y <= bounds.Position.Y + bounds.Size.Y then
                    value = not value
                    toggle.Value = value
                    
                    TweenColor(toggle.Indicator, "Color", 
                        value and UI_Library.CurrentTheme.Success or UI_Library.CurrentTheme.Error, 0.1)
                    
                    if callback then
                        spawn(function() callback(value) end)
                    end
                    wait(0.3)
                end
            end
        end
    end)
    
    table.insert(tab.Toggles, toggle)
    return toggle
end

-- Slider Class
function Window:AddSlider(tabIndex, text, min, max, defaultValue, callback)
    local tab = self.Children[tabIndex]
    if not tab then return end
    
    local sliderY = 40 + (#tab.Sliders * 50)
    local value = defaultValue or min
    local sliding = false
    
    local slider = {
        Background = CreateDrawing("Square", {
            Color = UI_Library.CurrentTheme.Secondary,
            Filled = true,
            Position = self.Position + Vector2.new(10, sliderY),
            Size = Vector2.new(self.Size.X - 20, 10),
            Visible = self.Visible and tab.Active
        }),
        Text = CreateDrawing("Text", {
            Color = UI_Library.CurrentTheme.Text,
            Text = text .. ": " .. tostring(value),
            Position = self.Position + Vector2.new(10, sliderY - 15),
            Size = 14,
            Center = false,
            Outline = true,
            Visible = self.Visible and tab.Active
        }),
        Fill = CreateDrawing("Square", {
            Color = UI_Library.CurrentTheme.Accent,
            Filled = true,
            Position = self.Position + Vector2.new(10, sliderY),
            Size = Vector2.new(((value - min) / (max - min)) * (self.Size.X - 20), 10),
            Visible = self.Visible and tab.Active
        }),
        Handle = CreateDrawing("Circle", {
            Color = UI_Library.CurrentTheme.Text,
            Filled = true,
            Position = self.Position + Vector2.new(10 + ((value - min) / (max - min)) * (self.Size.X - 20), sliderY + 5),
            Radius = 8,
            NumSides = 16,
            Visible = self.Visible and tab.Active
        }),
        Min = min,
        Max = max,
        Callback = callback
    }
    
    -- Drag detection
    spawn(function()
        while slider.Background and slider.Background.Visible do
            wait()
            local mousePos = Vector2.new(Mouse.X, Mouse.Y)
            local bounds = {
                Position = self.Position + Vector2.new(10, sliderY - 10),
                Size = Vector2.new(self.Size.X - 20, 30)
            }
            
            if ismouse1pressed() then
                if mousePos.X >= bounds.Position.X and
                   mousePos.X <= bounds.Position.X + bounds.Size.X and
                   mousePos.Y >= bounds.Position.Y and
                   mousePos.Y <= bounds.Position.Y + bounds.Size.Y then
                    sliding = true
                end
            else
                sliding = false
            end
            
            if sliding then
                local relativeX = mousePos.X - bounds.Position.X
                relativeX = math.clamp(relativeX, 0, bounds.Size.X)
                value = min + (relativeX / bounds.Size.X) * (max - min)
                value = Round(value)
                
                slider.Text.Text = text .. ": " .. tostring(value)
                slider.Fill.Size = Vector2.new(relativeX, 10)
                slider.Handle.Position = self.Position + Vector2.new(10 + relativeX, sliderY + 5)
                
                if callback then
                    spawn(function() callback(value) end)
                end
            end
        end
    end)
    
    table.insert(tab.Sliders, slider)
    return slider
end

-- Label Class
function Window:AddLabel(tabIndex, text)
    local tab = self.Children[tabIndex]
    if not tab then return end
    
    local labelY = 40 + (#tab.Labels * 25)
    
    local label = CreateDrawing("Text", {
        Color = UI_Library.CurrentTheme.Text,
        Text = text,
        Position = self.Position + Vector2.new(10, labelY),
        Size = 14,
        Center = false,
        Outline = true,
        Visible = self.Visible and tab.Active
    })
    
    table.insert(tab.Labels, label)
    return label
end

-- Theme switching function
function UI_Library:SetTheme(themeName)
    if self.Themes[themeName] then
        self.CurrentTheme = self.Themes[themeName]
        -- Update all existing objects
        for _, obj in pairs(self.Objects) do
            if obj.UpdateTheme then
                obj:UpdateTheme()
            end
        end
    end
end

-- Cleanup function
function UI_Library:DestroyAll()
    for _, drawing in pairs(self.DrawingPool) do
        drawing:Remove()
    end
    self.DrawingPool = {}
    self.Objects = {}
end

-- Create a new window
function UI_Library:CreateWindow(title, size, position)
    return Window.new(title, size, position)
end

-- Notify function
function UI_Library:Notify(title, message, duration)
    duration = duration or 3
    
    local notifyWindow = self:CreateWindow(title, Vector2.new(300, 100), 
        Vector2.new(Camera.ViewportSize.X / 2 - 150, 50))
    
    notifyWindow:AddLabel(1, message)
    
    spawn(function()
        wait(duration)
        notifyWindow:Destroy()
    end)
end

return UI_Library
```
