---
title: "standalone-example.lua"
repo: "hodvfjcdssdcijjoids-dot/polarize"
author: "hodvfjcdssdcijjoids-dot"
source: "https://github.com/hodvfjcdssdcijjoids-dot/polarize/blob/HEAD/examples/standalone-example.lua"
path: "examples/standalone-example.lua"
game: ""
category: "UI Libraries"
license: "none (all rights reserved by default)"
lines: 2886
features: [esp, teleport, ui-library, keybinds, mouse-input, config-save, json, fly, notify, camera]
tags: [matcha, script, esp, teleport, ui-library, keybinds, mouse-input, config-save, json, fly, notify, camera]
---

# standalone-example.lua

- **Repo:** [[hodvfjcdssdcijjoids-dot - polarize]] ([GitHub](https://github.com/hodvfjcdssdcijjoids-dot/polarize/blob/HEAD/examples/standalone-example.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[teleport]], [[ui-library]], [[keybinds]], [[mouse-input]], [[config-save]], [[json]], [[fly]], [[notify]], [[camera]]
- **License:** none (all rights reserved by default)
- **Size:** 2886 lines

## Source

```lua
local Polarize = {}
Polarize.__index = Polarize

local Window = {}
Window.__index = Window

local Tab = {}
Tab.__index = Tab

local Section = {}
Section.__index = Section

local Element = {}
Element.__index = Element

local floor = math.floor
local max = math.max
local min = math.min

local function clamp(value, low, high)
    if value < low then
        return low
    end

    if value > high then
        return high
    end

    return value
end

local function round(value)
    return floor(value + 0.5)
end

local function safeCall(callback, ...)
    if type(callback) == "function" then
        local ok, message = pcall(callback, ...)
        if not ok then
            warn("[Polarize] callback error:", message)
        end
    end
end

local function safeSet(object, key, value)
    pcall(function()
        object[key] = value
    end)
end

local function safeRemove(object)
    if object then
        pcall(function()
            object:Remove()
        end)
    end
end

local function vec2(x, y)
    return Vector2.new(x, y)
end

local function rgb(r, g, b)
    return Color3.fromRGB(r, g, b)
end

local function pointInRect(point, position, size)
    return point.X >= position.X
        and point.Y >= position.Y
        and point.X <= position.X + size.X
        and point.Y <= position.Y + size.Y
end

local function approxTextWidth(text, fontSize)
    return #tostring(text or "") * fontSize * 0.56
end

local function truncateText(text, maxWidth, fontSize)
    text = tostring(text or "")

    if approxTextWidth(text, fontSize) <= maxWidth then
        return text
    end

    local maxChars = max(0, floor(maxWidth / (fontSize * 0.56)) - 3)
    if maxChars <= 0 then
        return ""
    end

    return string.sub(text, 1, maxChars) .. "..."
end

local function sanitizeName(text)
    text = tostring(text or "Config")
    text = string.gsub(text, "[^%w_%-]", "_")

    if text == "" then
        text = "Config"
    end

    return text
end

local function userHidden()
    if rawget(_G, "hideuser") == true or rawget(_G, "HideUser") == true or rawget(_G, "PolarizeHideUser") == true then
        return true
    end

    local lowerGlobal = rawget(_G, "_g")
    if type(lowerGlobal) == "table" and lowerGlobal.hideuser == true then
        return true
    end

    return false
end

local function hiddenName()
    return "hidden user", "@private"
end

local function displayInitial(name)
    name = tostring(name or "?")

    if name == "" then
        return "?"
    end

    return string.sub(name, 1, 1)
end

local function copyTable(source)
    local result = {}

    for key, value in pairs(source or {}) do
        if type(value) == "table" then
            result[key] = copyTable(value)
        else
            result[key] = value
        end
    end

    return result
end

local function formatNumber(value)
    if floor(value) == value then
        return tostring(value)
    end

    local text = tostring(round(value * 100) / 100)
    return text
end

local function formatDecimal(value)
    if type(value) ~= "number" then
        return "n/a"
    end

    return tostring(round(value * 10) / 10)
end

local function formatVector3(value)
    if not value then
        return "n/a"
    end

    return formatDecimal(value.X) .. ", " .. formatDecimal(value.Y) .. ", " .. formatDecimal(value.Z)
end

local function colorToTable(color)
    return {
        R = color.R,
        G = color.G,
        B = color.B,
    }
end

local function tableToColor(value, fallback)
    if type(value) == "table" and value.R and value.G and value.B then
        return Color3.new(value.R, value.G, value.B)
    end

    return fallback
end

local function colorScale(color, amount)
    return Color3.new(
        clamp(color.R * amount, 0, 1),
        clamp(color.G * amount, 0, 1),
        clamp(color.B * amount, 0, 1)
    )
end

local Fonts = Drawing.Fonts or {}
local FONT_UI = Fonts.System or Fonts.UI
local FONT_BOLD = Fonts.SystemBold or FONT_UI
local FONT_MONO = Fonts.Monospace or FONT_UI

Polarize.Themes = {
    Dark = {
        Background = rgb(15, 17, 23),
        Window = rgb(20, 22, 29),
        Sidebar = rgb(24, 26, 34),
        Panel = rgb(25, 27, 35),
        PanelLight = rgb(31, 33, 42),
        Row = rgb(29, 31, 40),
        RowHover = rgb(36, 38, 49),
        Stroke = rgb(44, 47, 60),
        SoftStroke = rgb(34, 37, 48),
        Text = rgb(238, 240, 247),
        Subtext = rgb(150, 154, 170),
        Muted = rgb(94, 98, 115),
        Accent = rgb(147, 112, 255),
        AccentDim = rgb(92, 76, 150),
        AccentSoft = rgb(55, 48, 82),
        Success = rgb(88, 210, 146),
        Danger = rgb(248, 102, 122),
        White = rgb(255, 255, 255),
        Black = rgb(4, 5, 8),
    },

    Emerald = {
        Background = rgb(13, 18, 18),
        Window = rgb(18, 25, 25),
        Sidebar = rgb(21, 31, 30),
        Panel = rgb(22, 32, 32),
        PanelLight = rgb(27, 40, 39),
        Row = rgb(25, 37, 36),
        RowHover = rgb(31, 48, 46),
        Stroke = rgb(43, 67, 63),
        SoftStroke = rgb(34, 53, 50),
        Text = rgb(235, 246, 242),
        Subtext = rgb(142, 166, 159),
        Muted = rgb(88, 111, 105),
        Accent = rgb(71, 220, 158),
        AccentDim = rgb(39, 135, 99),
        AccentSoft = rgb(28, 70, 58),
        Success = rgb(71, 220, 158),
        Danger = rgb(245, 105, 118),
        White = rgb(255, 255, 255),
        Black = rgb(5, 8, 8),
    },

    Slate = {
        Background = rgb(13, 15, 20),
        Window = rgb(20, 24, 31),
        Sidebar = rgb(24, 29, 38),
        Panel = rgb(25, 30, 39),
        PanelLight = rgb(31, 37, 49),
        Row = rgb(28, 34, 45),
        RowHover = rgb(36, 44, 58),
        Stroke = rgb(47, 57, 73),
        SoftStroke = rgb(37, 45, 58),
        Text = rgb(235, 239, 247),
        Subtext = rgb(147, 157, 174),
        Muted = rgb(91, 101, 119),
        Accent = rgb(96, 165, 250),
        AccentDim = rgb(55, 105, 170),
        AccentSoft = rgb(35, 63, 99),
        Success = rgb(92, 214, 151),
        Danger = rgb(248, 102, 122),
        White = rgb(255, 255, 255),
        Black = rgb(4, 6, 10),
    },

    Midnight = {
        Background = rgb(8, 11, 19),
        Window = rgb(13, 18, 30),
        Sidebar = rgb(16, 22, 36),
        Panel = rgb(17, 24, 39),
        PanelLight = rgb(23, 32, 52),
        Row = rgb(20, 29, 47),
        RowHover = rgb(27, 39, 63),
        Stroke = rgb(39, 56, 86),
        SoftStroke = rgb(28, 42, 66),
        Text = rgb(238, 245, 255),
        Subtext = rgb(139, 155, 182),
        Muted = rgb(80, 96, 126),
        Accent = rgb(75, 198, 255),
        AccentDim = rgb(42, 118, 165),
        AccentSoft = rgb(26, 61, 88),
        Success = rgb(82, 216, 163),
        Danger = rgb(248, 105, 130),
        White = rgb(255, 255, 255),
        Black = rgb(3, 5, 10),
    },

    Rose = {
        Background = rgb(18, 12, 18),
        Window = rgb(26, 18, 28),
        Sidebar = rgb(31, 21, 34),
        Panel = rgb(33, 23, 36),
        PanelLight = rgb(43, 29, 47),
        Row = rgb(38, 27, 42),
        RowHover = rgb(51, 35, 56),
        Stroke = rgb(71, 49, 78),
        SoftStroke = rgb(52, 38, 59),
        Text = rgb(250, 239, 248),
        Subtext = rgb(178, 146, 172),
        Muted = rgb(116, 88, 112),
        Accent = rgb(255, 104, 178),
        AccentDim = rgb(169, 62, 116),
        AccentSoft = rgb(89, 38, 66),
        Success = rgb(91, 216, 150),
        Danger = rgb(255, 98, 120),
        White = rgb(255, 255, 255),
        Black = rgb(8, 4, 8),
    },

    Amber = {
        Background = rgb(18, 16, 11),
        Window = rgb(27, 24, 17),
        Sidebar = rgb(32, 28, 20),
        Panel = rgb(34, 30, 21),
        PanelLight = rgb(45, 39, 27),
        Row = rgb(40, 35, 25),
        RowHover = rgb(53, 45, 31),
        Stroke = rgb(76, 64, 42),
        SoftStroke = rgb(57, 49, 34),
        Text = rgb(250, 244, 232),
        Subtext = rgb(181, 164, 132),
        Muted = rgb(117, 102, 76),
        Accent = rgb(255, 190, 84),
        AccentDim = rgb(170, 116, 45),
        AccentSoft = rgb(88, 61, 31),
        Success = rgb(101, 214, 141),
        Danger = rgb(246, 104, 100),
        White = rgb(255, 255, 255),
        Black = rgb(7, 6, 3),
    },

    Aqua = {
        Background = rgb(9, 17, 20),
        Window = rgb(13, 25, 30),
        Sidebar = rgb(16, 31, 37),
        Panel = rgb(17, 34, 40),
        PanelLight = rgb(22, 45, 53),
        Row = rgb(20, 39, 46),
        RowHover = rgb(26, 53, 62),
        Stroke = rgb(39, 76, 86),
        SoftStroke = rgb(29, 57, 66),
        Text = rgb(235, 250, 252),
        Subtext = rgb(137, 177, 184),
        Muted = rgb(78, 116, 124),
        Accent = rgb(58, 224, 211),
        AccentDim = rgb(33, 145, 138),
        AccentSoft = rgb(24, 79, 77),
        Success = rgb(86, 219, 153),
        Danger = rgb(248, 103, 119),
        White = rgb(255, 255, 255),
        Black = rgb(3, 7, 8),
    },

    Mono = {
        Background = rgb(12, 12, 13),
        Window = rgb(19, 19, 21),
        Sidebar = rgb(23, 23, 26),
        Panel = rgb(25, 25, 28),
        PanelLight = rgb(34, 34, 38),
        Row = rgb(30, 30, 34),
        RowHover = rgb(42, 42, 47),
        Stroke = rgb(58, 58, 64),
        SoftStroke = rgb(43, 43, 49),
        Text = rgb(243, 243, 245),
        Subtext = rgb(163, 163, 171),
        Muted = rgb(103, 103, 112),
        Accent = rgb(218, 218, 224),
        AccentDim = rgb(136, 136, 145),
        AccentSoft = rgb(64, 64, 72),
        Success = rgb(112, 216, 150),
        Danger = rgb(246, 103, 119),
        White = rgb(255, 255, 255),
        Black = rgb(4, 4, 5),
    },
}

local THEME_OPTIONS = { "Dark", "Emerald", "Slate", "Midnight", "Rose", "Amber", "Aqua", "Mono" }

local KEY_CODES = {
    Backspace = 0x08,
    Tab = 0x09,
    Enter = 0x0D,
    Shift = 0x10,
    Control = 0x11,
    Alt = 0x12,
    Escape = 0x1B,
    Space = 0x20,
    PageUp = 0x21,
    PageDown = 0x22,
    End = 0x23,
    Home = 0x24,
    Left = 0x25,
    Up = 0x26,
    Right = 0x27,
    Down = 0x28,
    Insert = 0x2D,
    Delete = 0x2E,
    Zero = 0x30,
    One = 0x31,
    Two = 0x32,
    Three = 0x33,
    Four = 0x34,
    Five = 0x35,
    Six = 0x36,
    Seven = 0x37,
    Eight = 0x38,
    Nine = 0x39,
    A = 0x41,
    B = 0x42,
    C = 0x43,
    D = 0x44,
    E = 0x45,
    F = 0x46,
    G = 0x47,
    H = 0x48,
    I = 0x49,
    J = 0x4A,
    K = 0x4B,
    L = 0x4C,
    M = 0x4D,
    N = 0x4E,
    O = 0x4F,
    P = 0x50,
    Q = 0x51,
    R = 0x52,
    S = 0x53,
    T = 0x54,
    U = 0x55,
    V = 0x56,
    W = 0x57,
    X = 0x58,
    Y = 0x59,
    Z = 0x5A,
    F1 = 0x70,
    F2 = 0x71,
    F3 = 0x72,
    F4 = 0x73,
    F5 = 0x74,
    F6 = 0x75,
    F7 = 0x76,
    F8 = 0x77,
    F9 = 0x78,
    F10 = 0x79,
    F11 = 0x7A,
    F12 = 0x7B,
    LeftShift = 0xA0,
    RightShift = 0xA1,
    LeftControl = 0xA2,
    RightControl = 0xA3,
}

local KEY_NAMES_BY_CODE = {}
for name, code in pairs(KEY_CODES) do
    if not KEY_NAMES_BY_CODE[code] then
        KEY_NAMES_BY_CODE[code] = name
    end
end
KEY_NAMES_BY_CODE[0x20] = "Space"
KEY_NAMES_BY_CODE[0xA1] = "RightShift"
KEY_NAMES_BY_CODE[0xA0] = "LeftShift"

local LISTEN_KEYS = {
    0x1B, 0x0D, 0x20, 0x08, 0x2D, 0x2E,
    0xA0, 0xA1, 0xA2, 0xA3,
    0x30, 0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38, 0x39,
    0x41, 0x42, 0x43, 0x44, 0x45, 0x46, 0x47, 0x48, 0x49, 0x4A,
    0x4B, 0x4C, 0x4D, 0x4E, 0x4F, 0x50, 0x51, 0x52, 0x53, 0x54,
    0x55, 0x56, 0x57, 0x58, 0x59, 0x5A,
    0x70, 0x71, 0x72, 0x73, 0x74, 0x75, 0x76, 0x77, 0x78, 0x79,
    0x7A, 0x7B,
}

local TEXT_KEYS = {
    [0x20] = { " ", " " },
    [0x30] = { "0", ")" },
    [0x31] = { "1", "!" },
    [0x32] = { "2", "@" },
    [0x33] = { "3", "#" },
    [0x34] = { "4", "$" },
    [0x35] = { "5", "%" },
    [0x36] = { "6", "^" },
    [0x37] = { "7", "&" },
    [0x38] = { "8", "*" },
    [0x39] = { "9", "(" },
    [0xBA] = { ";", ":" },
    [0xBB] = { "=", "+" },
    [0xBC] = { ",", "<" },
    [0xBD] = { "-", "_" },
    [0xBE] = { ".", ">" },
    [0xBF] = { "/", "?" },
    [0xC0] = { "`", "~" },
    [0xDB] = { "[", "{" },
    [0xDC] = { "\\", "|" },
    [0xDD] = { "]", "}" },
    [0xDE] = { "'", '"' },
}

for code = 0x41, 0x5A do
    local lower = string.char(code + 32)
    local upper = string.char(code)
    TEXT_KEYS[code] = { lower, upper }
end

local TEXT_KEY_ORDER = {}
for code in pairs(TEXT_KEYS) do
    table.insert(TEXT_KEY_ORDER, code)
end

local function keyCodeFromName(name)
    if type(name) == "number" then
        return name
    end

    name = tostring(name or "")

    for keyName, code in pairs(KEY_CODES) do
        if string.lower(keyName) == string.lower(name) then
            return code
        end
    end

    if #name == 1 then
        local byte = string.byte(string.upper(name))
        if byte then
            return byte
        end
    end

    return nil
end

local function keyNameFromCode(code)
    return KEY_NAMES_BY_CODE[code] or tostring(code or "None")
end

local function makeDrawing(library, drawingType, props)
    local object = Drawing.new(drawingType)

    for key, value in pairs(props or {}) do
        safeSet(object, key, value)
    end

    table.insert(library._drawings, object)
    return object
end

local function setBox(object, position, size, color, visible, corner)
    safeSet(object, "Position", position)
    safeSet(object, "Size", size)
    safeSet(object, "Color", color)
    safeSet(object, "Filled", true)
    safeSet(object, "Transparency", 1)
    safeSet(object, "Visible", visible)

    if corner then
        safeSet(object, "Corner", corner)
    end
end

local function setText(object, text, position, color, visible, fontSize, font, center)
    safeSet(object, "Text", tostring(text or ""))
    safeSet(object, "Position", position)
    safeSet(object, "Color", color)
    safeSet(object, "Visible", visible)
    safeSet(object, "Transparency", 1)
    safeSet(object, "Font", font or FONT_UI)
    safeSet(object, "Outline", false)
    safeSet(object, "Center", center or false)
end

local function setLine(object, from, to, color, visible, thickness)
    safeSet(object, "From", from)
    safeSet(object, "To", to)
    safeSet(object, "Color", color)
    safeSet(object, "Visible", visible)
    safeSet(object, "Transparency", 1)
    safeSet(object, "Thickness", thickness or 2)
end

local function hideObjects(list)
    for _, object in ipairs(list or {}) do
        safeSet(object, "Visible", false)
    end
end

function Polarize.new(options)
    options = options or {}

    local self = setmetatable({}, Polarize)
    self.Name = options.Name or "Polarize"
    self.SaveConfig = options.SaveConfig == true
    self.ConfigFolder = sanitizeName(options.ConfigFolder or self.Name)
    self.Visible = true
    self.Destroyed = false
    self.Windows = {}
    self._drawings = {}
    self._notifications = {}
    self._keybindElements = {}
    self._lastKeys = {}
    self._frameKeys = {}
    self._lastMouseDown = false
    self.MousePosition = vec2(0, 0)
    self.MouseDown = false
    self.MousePressed = false
    self.MouseReleased = false
    self.FocusedTextbox = nil

    local themeName = options.Theme or "Dark"
    self.ThemeName = Polarize.Themes[themeName] and themeName or "Dark"
    self.Theme = copyTable(Polarize.Themes[self.ThemeName])

    self.Config = {}
    self.ConfigPath = self.ConfigFolder .. "/" .. sanitizeName(self.Name) .. ".json"

    self:_refreshServices()
    self:LoadConfig()

    local savedTheme = self:_getConfigValue("__PolarizeTheme", self.ThemeName)
    if Polarize.Themes[savedTheme] then
        self:SetTheme(savedTheme, true)
    end

    local savedAccent = tableToColor(self:_getConfigValue("__PolarizeAccent", nil), nil)
    if savedAccent then
        self:SetAccent(savedAccent, true)
    end

    self:_startRenderLoop()

    _G.Polarize = Polarize

    return self
end

function Polarize:_refreshServices()
    if not self._players then
        local ok, players = pcall(function()
            return game:GetService("Players")
        end)

        if ok then
            self._players = players
        end
    end

    if not self.Mouse and self._players and self._players.LocalPlayer then
        pcall(function()
            self.Mouse = self._players.LocalPlayer:GetMouse()
        end)
    end

    if not self._runService then
        local ok, runService = pcall(function()
            return game:GetService("RunService")
        end)

        if ok then
            self._runService = runService
        end
    end

    if not self._workspace then
        local ok, workspaceService = pcall(function()
            return game:GetService("Workspace")
        end)

        if ok then
            self._workspace = workspaceService
        end
    end

    if not self._httpService then
        local ok, httpService = pcall(function()
            return game:GetService("HttpService")
        end)

        if ok then
            self._httpService = httpService
        end
    end
end

function Polarize:_getUsername()
    if userHidden() then
        return hiddenName()
    end

    self:_refreshServices()

    local name = "local user"

    if self._players and self._players.LocalPlayer and self._players.LocalPlayer.Name then
        name = tostring(self._players.LocalPlayer.Name)
    end

    return name, "@" .. name
end

function Polarize:_getProfileStats()
    self:_refreshServices()

    local userName, userHandle = self:_getUsername()
    local stats = {
        User = userName,
        Handle = userHandle,
        Position = "n/a",
        Speed = "n/a",
        Vertical = "n/a",
        Health = "n/a",
        MaxHealth = "n/a",
        PlaceId = "n/a",
    }

    if game and game.PlaceId then
        stats.PlaceId = tostring(game.PlaceId)
    end

    local player = self._players and self._players.LocalPlayer
    local character = player and player.Character

    if character then
        local humanoid = nil
        pcall(function()
            humanoid = character:FindFirstChildOfClass("Humanoid")
        end)

        if humanoid then
            pcall(function()
                stats.Health = formatDecimal(humanoid.Health)
            end)
            pcall(function()
                stats.MaxHealth = formatDecimal(humanoid.MaxHealth)
            end)
        end

        local part = nil
        pcall(function()
            part = character.PrimaryPart
        end)

        if part then
            local position = nil
            local velocity = nil

            pcall(function()
                position = part.Position
            end)
            pcall(function()
                velocity = part.AssemblyLinearVelocity
            end)

            if not velocity then
                pcall(function()
                    velocity = part.Velocity
                end)
            end

            stats.Position = formatVector3(position)

            if velocity then
                stats.Speed = formatDecimal(velocity.Magnitude)
                stats.Vertical = formatDecimal(velocity.Y)
            end
        end
    end

    return stats
end

function Polarize:_getViewport()
    self:_refreshServices()

    if self._workspace and self._workspace.CurrentCamera then
        local viewport = self._workspace.CurrentCamera.ViewportSize
        if viewport then
            return viewport
        end
    end

    return vec2(1280, 720)
end

function Polarize:_startRenderLoop()
    self:_refreshServices()

    if self._runService and self._runService.RenderStepped then
        self._runService.RenderStepped:Connect(function(deltaTime)
            if self.Destroyed then
                return
            end

            self:_render(deltaTime or 0)
        end)
    else
        task.spawn(function()
            while not self.Destroyed do
                self:_render(0)
                task.wait(0.016)
            end
        end)
    end
end

function Polarize:_beginFrame()
    self:_refreshServices()

    local x = 0
    local y = 0

    if self.Mouse then
        x = self.Mouse.X or 0
        y = self.Mouse.Y or 0
    end

    local mouseDown = false
    pcall(function()
        mouseDown = ismouse1pressed()
    end)

    self.MousePosition = vec2(x, y)
    self.MouseDown = mouseDown
    self.MousePressed = mouseDown and not self._lastMouseDown
    self.MouseReleased = (not mouseDown) and self._lastMouseDown
    self._frameKeys = {}
end

function Polarize:_endFrame()
    self._lastMouseDown = self.MouseDown

    for code, down in pairs(self._frameKeys) do
        self._lastKeys[code] = down
    end
end

function Polarize:_keyDown(code)
    if not code then
        return false
    end

    if self._frameKeys[code] ~= nil then
        return self._frameKeys[code]
    end

    local down = false
    pcall(function()
        down = iskeypressed(code)
    end)

    self._frameKeys[code] = down
    return down
end

function Polarize:_keyPressed(code)
    local down = self:_keyDown(code)
    return down and not self._lastKeys[code]
end

function Polarize:_shiftDown()
    return self:_keyDown(KEY_CODES.Shift)
        or self:_keyDown(KEY_CODES.LeftShift)
        or self:_keyDown(KEY_CODES.RightShift)
end

function Polarize:_render(deltaTime)
    self:_beginFrame()

    for _, window in ipairs(self.Windows) do
        window:_render(deltaTime)
    end

    self:_pollGlobalKeybinds()
    self:_renderNotifications()
    self:_endFrame()
end

function Polarize:_pollGlobalKeybinds()
    for _, element in ipairs(self._keybindElements) do
        if element.SuppressCode then
            if not self:_keyDown(element.SuppressCode) then
                element.SuppressCode = nil
            end
        end

        if element.KeyCode and not element.Listening and not element.SuppressCode and self.FocusedTextbox == nil then
            if self:_keyPressed(element.KeyCode) then
                safeCall(element.Callback, element.KeyName, element.KeyCode)
            end
        end
    end
end

function Polarize:_getConfigValue(flag, default)
    if not flag then
        return default
    end

    if self.Config[flag] ~= nil then
        return self.Config[flag]
    end

    return default
end

function Polarize:_setConfigValue(flag, value, saveNow)
    if not flag then
        return
    end

    self.Config[flag] = value

    if saveNow ~= false then
        self:SaveConfigNow()
    end
end

function Polarize:LoadConfig()
    if not self.SaveConfig then
        return false
    end

    self:_refreshServices()

    local ok, exists = pcall(function()
        return isfile(self.ConfigPath)
    end)

    if not ok or not exists then
        return false
    end

    local readOk, raw = pcall(function()
        return readfile(self.ConfigPath)
    end)

    if not readOk or raw == "" then
        return false
    end

    if self._httpService then
        local decodeOk, data = pcall(function()
            return self._httpService:JSONDecode(raw)
        end)

        if decodeOk and type(data) == "table" then
            self.Config = data
            return true
        end
    end

    return false
end

function Polarize:SaveConfigNow()
    if not self.SaveConfig then
        return false
    end

    self:_refreshServices()

    if not self._httpService then
        return false
    end

    local encodeOk, raw = pcall(function()
        return self._httpService:JSONEncode(self.Config)
    end)

    if not encodeOk then
        return false
    end

    pcall(function()
        makefolder(self.ConfigFolder)
    end)

    local writeOk = pcall(function()
        writefile(self.ConfigPath, raw)
    end)

    return writeOk
end

function Polarize:SetTheme(themeName, deferSave)
    if Polarize.Themes[themeName] then
        self.ThemeName = themeName
        self.Theme = copyTable(Polarize.Themes[themeName])
        self:_setConfigValue("__PolarizeTheme", themeName, deferSave == true and false or true)
    end

    return self
end

function Polarize:SetAccent(color, deferSave)
    if color and color.R and color.G and color.B then
        self.Theme.Accent = color
        self.Theme.AccentDim = colorScale(color, 0.64)
        self.Theme.AccentSoft = colorScale(color, 0.36)
        self:_setConfigValue("__PolarizeAccent", colorToTable(color), deferSave == true and false or true)
    end

    return self
end

function Polarize:SetVisible(visible)
    self.Visible = visible == true
    return self
end

function Polarize:Toggle()
    self.Visible = not self.Visible
    return self.Visible
end

function Polarize:Destroy()
    self.Destroyed = true

    for _, object in ipairs(self._drawings) do
        safeRemove(object)
    end

    self._drawings = {}
    self.Windows = {}
    self._notifications = {}
    self._keybindElements = {}
end

function Polarize:CreateWindow(options)
    options = options or {}

    local viewport = self:_getViewport()
    local requestedSize = options.Size or vec2(760, 500)
    local maxWidth = max(320, viewport.X - 24)
    local maxHeight = max(260, viewport.Y - 24)
    local size = vec2(min(requestedSize.X, maxWidth), min(requestedSize.Y, maxHeight))
    local position = options.Position or vec2(floor((viewport.X - size.X) / 2), floor((viewport.Y - size.Y) / 2))

    local window = setmetatable({
        Library = self,
        Title = options.Title or self.Name,
        Subtitle = options.Subtitle or "",
        Size = size,
        Position = position,
        Minimized = false,
        ProfileOpen = false,
        Dragging = false,
        DragOffset = vec2(0, 0),
        Tabs = {},
        ActiveTab = nil,
        Objects = {},
    }, Window)

    window:_createDrawings()
    window:_createCustomizationTab()
    table.insert(self.Windows, window)
    return window
end

function Polarize:Notify(options)
    options = options or {}

    local notification = {
        Title = options.Title or "Notification",
        Content = options.Content or options.Message or "",
        Duration = options.Duration or 4,
        Started = tick(),
        Objects = {},
    }

    notification.Objects.Shadow = makeDrawing(self, "Square", { Visible = false })
    notification.Objects.Background = makeDrawing(self, "Square", { Visible = false })
    notification.Objects.Accent = makeDrawing(self, "Square", { Visible = false })
    notification.Objects.Title = makeDrawing(self, "Text", { Visible = false })
    notification.Objects.Content = makeDrawing(self, "Text", { Visible = false })
    notification.Objects.Progress = makeDrawing(self, "Square", { Visible = false })

    table.insert(self._notifications, notification)
    return notification
end

function Polarize.demo()
    if _G.PolarizeDemo then
        pcall(function()
            _G.PolarizeDemo:Destroy()
        end)
    end

    local library = Polarize.new({
        Name = "Loveup Style Demo",
        Theme = "Dark",
        SaveConfig = true,
        ConfigFolder = "LoveupStyleDemo"
    })

    _G.PolarizeDemo = library

    local window = library:CreateWindow({
        Title = "LOVEUP",
        Subtitle = "Matcha Drawing UI",
        Size = Vector2.new(820, 520)
    })

    local main = window:CreateTab({ Name = "NoRecoil" })
    local config = window:CreateTab({ Name = "Config" })
    local hotkeys = window:CreateTab({ Name = "Hotkeys" })
    window:CreateTab({ Name = "Miscellaneous" })

    local control = main:CreateSection({ Name = "Control" })
    local sensitivity = main:CreateSection({ Name = "Sensitivity" })
    local weapons = main:CreateSection({ Name = "Weapons" })
    local advanced = main:CreateSection({ Name = "Advanced" })

    control:CreateToggle({
        Name = "Recoil compensation",
        Flag = "Demo_RecoilCompensation",
        Default = false,
        Callback = function(value)
            print("Recoil compensation:", value)
        end
    })

    control:CreateToggle({
        Name = "Auto weapon detection",
        Flag = "Demo_AutoWeaponDetection",
        Default = true,
        Callback = function(value)
            print("Auto weapon detection:", value)
        end
    })

    control:CreateToggle({
        Name = "Auto scope detection",
        Flag = "Demo_AutoScopeDetection",
        Default = false,
        Callback = function(value)
            print("Auto scope detection:", value)
        end
    })

    sensitivity:CreateSlider({
        Name = "X-Control amount",
        Flag = "Demo_XControl",
        Min = 0,
        Max = 100,
        Default = 50,
        Increment = 1,
        Callback = function(value)
            print("X-Control:", value)
        end
    })

    sensitivity:CreateSlider({
        Name = "Y-Control amount",
        Flag = "Demo_YControl",
        Min = 0,
        Max = 100,
        Default = 50,
        Increment = 1,
        Callback = function(value)
            print("Y-Control:", value)
        end
    })

    sensitivity:CreateSlider({
        Name = "X-Randomization",
        Flag = "Demo_XRandomization",
        Min = 0,
        Max = 100,
        Default = 35,
        Increment = 1,
        Callback = function(value)
            print("X-Randomization:", value)
        end
    })

    weapons:CreateDropdown({
        Name = "Enable scope",
        Flag = "Demo_EnableScope",
        Options = { "None", "Red Dot", "Holo", "Scope" },
        Default = "None",
        Callback = function(value)
            print("Scope:", value)
        end
    })

    weapons:CreateDropdown({
        Name = "Enable battle",
        Flag = "Demo_EnableBattle",
        Options = { "None", "Light", "Balanced", "Aggressive" },
        Default = "None",
        Callback = function(value)
            print("Battle:", value)
        end
    })

    weapons:CreateColorPicker({
        Name = "Accent color",
        Flag = "Demo_AccentColor",
        Default = Color3.fromRGB(147, 112, 255),
        Callback = function(color)
            print("Accent:", color.R, color.G, color.B)
        end
    })

    advanced:CreateToggle({
        Name = "Force full auto",
        Flag = "Demo_ForceFullAuto",
        Default = false,
        Callback = function(value)
            print("Force full auto:", value)
        end
    })

    config:CreateSection({ Name = "Profile" }):CreateButton({
        Name = "Save Config",
        Callback = function()
            library:SaveConfigNow()
            library:Notify({
                Title = "Saved",
                Content = "Configuration saved.",
                Duration = 3
            })
        end
    })

    config:CreateSection({ Name = "About" }):CreateParagraph({
        Title = "Polarize",
        Content = "This demo is a visual smoke test for the Drawing-based library."
    })

    hotkeys:CreateSection({ Name = "UI" }):CreateKeybind({
        Name = "Toggle UI",
        Flag = "Demo_ToggleKey",
        Default = "RightShift",
        Callback = function()
            library:Toggle()
        end
    })

    library:Notify({
        Title = "Loaded",
        Content = "Polarize demo is visible.",
        Duration = 5
    })

    return library
end

function Polarize:_renderNotifications()
    local theme = self.Theme
    local viewport = self:_getViewport()
    local now = tick()
    local kept = {}
    local y = 18

    for _, note in ipairs(self._notifications) do
        local elapsed = now - note.Started
        local alive = elapsed <= note.Duration

        if alive then
            local width = min(330, viewport.X - 32)
            local height = 76
            local x = viewport.X - width - 18
            local position = vec2(x, y)
            local progress = clamp(1 - (elapsed / note.Duration), 0, 1)

            setBox(note.Objects.Shadow, vec2(x + 4, y + 5), vec2(width, height), theme.Black, self.Visible, 14)
            setBox(note.Objects.Background, position, vec2(width, height), theme.Panel, self.Visible, 14)
            setBox(note.Objects.Accent, vec2(x, y), vec2(4, height), theme.Accent, self.Visible, 14)
            setText(note.Objects.Title, truncateText(note.Title, width - 30, 14), vec2(x + 16, y + 12), theme.Text, self.Visible, 14, FONT_BOLD)
            setText(note.Objects.Content, truncateText(note.Content, width - 30, 13), vec2(x + 16, y + 38), theme.Subtext, self.Visible, 13, FONT_UI)
            setBox(note.Objects.Progress, vec2(x + 16, y + height - 10), vec2((width - 32) * progress, 3), theme.Accent, self.Visible, 3)

            table.insert(kept, note)
            y = y + height + 10
        else
            for _, object in pairs(note.Objects) do
                safeRemove(object)
            end
        end
    end

    self._notifications = kept
end

function Window:_new(drawingType, props)
    local object = makeDrawing(self.Library, drawingType, props)
    table.insert(self.Objects, object)
    return object
end

function Window:_createDrawings()
    self.Shadow = self:_new("Square", { Visible = false })
    self.Background = self:_new("Square", { Visible = false })
    self.Sidebar = self:_new("Square", { Visible = false })
    self.TopLine = self:_new("Square", { Visible = false })
    self.LogoA = self:_new("Square", { Visible = false })
    self.LogoB = self:_new("Square", { Visible = false })
    self.TitleText = self:_new("Text", { Visible = false })
    self.SubtitleText = self:_new("Text", { Visible = false })
    self.MinButton = self:_new("Square", { Visible = false })
    self.MinIcon = self:_new("Line", { Visible = false })
    self.CloseButton = self:_new("Square", { Visible = false })
    self.CloseIconA = self:_new("Line", { Visible = false })
    self.CloseIconB = self:_new("Line", { Visible = false })
    self.ScrollTrack = self:_new("Square", { Visible = false })
    self.ScrollThumb = self:_new("Square", { Visible = false })
    self.ProfileCard = self:_new("Square", { Visible = false, ZIndex = 20 })
    self.ProfileAvatar = self:_new("Square", { Visible = false, ZIndex = 21 })
    self.ProfileInitial = self:_new("Text", { Visible = false, ZIndex = 22 })
    self.ProfileName = self:_new("Text", { Visible = false, ZIndex = 23 })
    self.ProfileHandle = self:_new("Text", { Visible = false, ZIndex = 23 })
    self.ProfileStatsPanel = self:_new("Square", { Visible = false })
    self.ProfileStatsAccent = self:_new("Square", { Visible = false })
    self.ProfileStatsTitle = self:_new("Text", { Visible = false })
    self.ProfileStatsHint = self:_new("Text", { Visible = false })
    self.ProfileStatsRows = {}

    for index = 1, 8 do
        self.ProfileStatsRows[index] = {
            Background = self:_new("Square", { Visible = false }),
            Label = self:_new("Text", { Visible = false }),
            Value = self:_new("Text", { Visible = false }),
        }
    end
end

function Window:CreateTab(options)
    options = options or {}

    local tab = setmetatable({
        Library = self.Library,
        Window = self,
        Name = options.Name or "Tab",
        Icon = options.Icon,
        Sections = {},
        Scroll = 0,
        MaxScroll = 0,
        Locked = options.Locked == true,
        Internal = options.Internal == true,
        Objects = {},
    }, Tab)

    tab:_createDrawings()
    table.insert(self.Tabs, tab)

    local shouldSelect = options.AutoSelect ~= false
    if shouldSelect and (not self.ActiveTab or (self.ActiveTab == self.CustomizationTab and not tab.Locked)) then
        self.ActiveTab = tab
    end

    return tab
end

function Window:SetActiveTab(tab)
    self.ActiveTab = tab
    self.ProfileOpen = false
    return self
end

function Window:_hideContent()
    for _, tab in ipairs(self.Tabs) do
        tab:_hide()

        for _, section in ipairs(tab.Sections) do
            section:_hide()
        end
    end
end

function Window:_createCustomizationTab()
    if self.CustomizationTab then
        return self.CustomizationTab
    end

    local library = self.Library
    local tab = self:CreateTab({
        Name = "Customization",
        Locked = true,
        Internal = true,
        AutoSelect = false,
    })

    self.CustomizationTab = tab
    if not self.ActiveTab then
        self.ActiveTab = tab
    end

    local themeSection = tab:CreateSection({ Name = "Theme" })
    local layoutSection = tab:CreateSection({ Name = "Window" })
    local privacySection = tab:CreateSection({ Name = "Privacy" })
    local configSection = tab:CreateSection({ Name = "Config" })
    local accentPicker

    themeSection:CreateDropdown({
        Name = "Theme preset",
        Flag = "__PolarizeTheme",
        Options = THEME_OPTIONS,
        Default = library.ThemeName,
        Callback = function(value)
            library:SetTheme(value)
            local accent = library.Theme.Accent
            library:SetAccent(accent)

            if accentPicker then
                accentPicker:Set(accent, true, true)
            end

            library:Notify({
                Title = "theme",
                Content = "changed to " .. tostring(value),
                Duration = 3,
            })
        end,
    })

    accentPicker = themeSection:CreateColorPicker({
        Name = "Accent color",
        Flag = "__PolarizeAccent",
        Default = library.Theme.Accent,
        Callback = function(color)
            library:SetAccent(color)
        end,
    })

    local widthSlider = layoutSection:CreateSlider({
        Name = "Window width",
        Flag = "__PolarizeWindowWidth_" .. sanitizeName(self.Title),
        Min = 360,
        Max = 940,
        Default = self.Size.X,
        Increment = 10,
        Callback = function(value)
            self.Size = vec2(value, self.Size.Y)
        end,
    })

    local heightSlider = layoutSection:CreateSlider({
        Name = "Window height",
        Flag = "__PolarizeWindowHeight_" .. sanitizeName(self.Title),
        Min = 320,
        Max = 720,
        Default = self.Size.Y,
        Increment = 10,
        Callback = function(value)
            self.Size = vec2(self.Size.X, value)
        end,
    })

    self.Size = vec2(widthSlider:Get(), heightSlider:Get())

    local hideUserToggle = privacySection:CreateToggle({
        Name = "Hide username",
        Flag = "__PolarizeHideUser",
        Default = userHidden(),
        Callback = function(value)
            _G.hideuser = value == true
        end,
    })

    _G.hideuser = hideUserToggle:Get() == true

    configSection:CreateButton({
        Name = "Save config",
        Callback = function()
            library:SaveConfigNow()
            library:Notify({
                Title = "saved",
                Content = "configuration saved",
                Duration = 3,
            })
        end,
    })

    configSection:CreateParagraph({
        Title = "built in",
        Content = "this tab belongs to polarize and stays attached to every window.",
    })

    return tab
end

function Window:_ensureCustomizationTab()
    if not self.CustomizationTab then
        self:_createCustomizationTab()
    end

    local customization = self.CustomizationTab
    local kept = {}
    local found = false
    local activeFound = false

    for _, tab in ipairs(self.Tabs) do
        local duplicateCustomization = tab ~= customization and tab.Locked and tab.Internal and tab.Name == "Customization"
        local keptTab = false

        if tab == customization then
            found = true
            keptTab = true
        elseif duplicateCustomization then
            tab:_hide()
        else
            table.insert(kept, tab)
            keptTab = true
        end

        if keptTab and tab == self.ActiveTab then
            activeFound = true
        end
    end

    table.insert(kept, customization)
    self.Tabs = kept

    if not found then
        customization.Scroll = 0
    end

    if not activeFound then
        self.ActiveTab = nil

        for _, tab in ipairs(self.Tabs) do
            if tab ~= customization then
                self.ActiveTab = tab
                break
            end
        end

        if not self.ActiveTab then
            self.ActiveTab = customization
        end
    end
end

function Window:_hideProfileStats()
    safeSet(self.ProfileStatsPanel, "Visible", false)
    safeSet(self.ProfileStatsAccent, "Visible", false)
    safeSet(self.ProfileStatsTitle, "Visible", false)
    safeSet(self.ProfileStatsHint, "Visible", false)

    for _, row in ipairs(self.ProfileStatsRows or {}) do
        safeSet(row.Background, "Visible", false)
        safeSet(row.Label, "Visible", false)
        safeSet(row.Value, "Visible", false)
    end
end

function Window:_renderProfileStats(position, size, visible)
    local theme = self.Library.Theme
    local stats = self.Library:_getProfileStats()
    local rows = {
        { "user", stats.User },
        { "handle", stats.Handle },
        { "position", stats.Position },
        { "speed", stats.Speed },
        { "vertical vel", stats.Vertical },
        { "health", stats.Health },
        { "max health", stats.MaxHealth },
        { "place id", stats.PlaceId },
    }

    setBox(self.ProfileStatsPanel, position, size, theme.Panel, visible, 12)
    setBox(self.ProfileStatsAccent, vec2(position.X + 14, position.Y + 17), vec2(7, 7), theme.Accent, visible, 4)
    setText(self.ProfileStatsTitle, "profile stats", vec2(position.X + 28, position.Y + 11), theme.Text, visible, 14, FONT_BOLD)
    setText(self.ProfileStatsHint, "click the profile card again to close", vec2(position.X + 28, position.Y + 34), theme.Subtext, visible, 12, FONT_UI)

    local rowY = position.Y + 66
    local rowHeight = 36

    for index, row in ipairs(self.ProfileStatsRows) do
        local data = rows[index]
        local rowVisible = visible and data ~= nil and rowY + rowHeight <= position.Y + size.Y - 10

        if data then
            setBox(row.Background, vec2(position.X + 12, rowY), vec2(size.X - 24, rowHeight), theme.Row, rowVisible, 8)
            setText(row.Label, data[1], vec2(position.X + 24, rowY + 10), theme.Subtext, rowVisible, 12, FONT_UI)
            setText(row.Value, truncateText(data[2], size.X - 170, 12), vec2(position.X + 152, rowY + 10), theme.Text, rowVisible, 12, FONT_BOLD)
        else
            safeSet(row.Background, "Visible", false)
            safeSet(row.Label, "Visible", false)
            safeSet(row.Value, "Visible", false)
        end

        rowY = rowY + rowHeight + 8
    end
end

function Window:_ensureContentVisible(screenY, height)
    local tab = self.ActiveTab
    local topY = self._contentTop
    local bottomY = self._contentBottom

    if not tab or not topY or not bottomY then
        return false
    end

    local maxScroll = tab.MaxScroll or 0
    if maxScroll <= 0 then
        return false
    end

    local viewHeight = max(0, bottomY - topY - 8)
    height = min(height or 0, viewHeight)

    local scroll = tab.Scroll or 0
    local nextScroll = scroll
    local paddedTop = topY + 4
    local paddedBottom = bottomY - 8

    if screenY < paddedTop then
        nextScroll = scroll - (paddedTop - screenY)
    elseif screenY + height > paddedBottom then
        nextScroll = scroll + ((screenY + height) - paddedBottom)
    end

    nextScroll = clamp(nextScroll, 0, maxScroll)

    if nextScroll ~= scroll then
        tab.Scroll = nextScroll
        return true
    end

    return false
end

function Window:_keepExpandedControlsVisible(layouts, contentY)
    local activeTab = self.ActiveTab

    if not activeTab then
        return
    end

    for _ = 1, 2 do
        local oldScroll = activeTab.Scroll or 0

        for _, layout in ipairs(layouts) do
            local sectionY = contentY + layout.Offset - (activeTab.Scroll or 0)
            local y = sectionY + 34

            for _, element in ipairs(layout.Section.Elements) do
                local elementHeight = element:_getHeight()

                if element.Expanded then
                    self:_ensureContentVisible(y, elementHeight)
                end

                y = y + elementHeight + 8
            end
        end

        if (activeTab.Scroll or 0) == oldScroll then
            break
        end
    end
end

function Window:_render(deltaTime)
    local library = self.Library
    local theme = library.Theme
    local visible = library.Visible

    if not visible then
        hideObjects(self.Objects)
        self:_hideContent()
        return
    end

    local viewport = library:_getViewport()
    local size = self.Size
    local position = self.Position

    size = vec2(min(size.X, max(320, viewport.X - 24)), min(size.Y, max(260, viewport.Y - 24)))
    self.Size = size

    local closePosition = vec2(position.X + size.X - 42, position.Y + 16)
    local minPosition = vec2(position.X + size.X - 78, position.Y + 16)
    local buttonSize = vec2(26, 24)
    local headerRect = vec2(size.X, 58)

    if library.MousePressed then
        if pointInRect(library.MousePosition, closePosition, buttonSize) then
            library:SetVisible(false)
            return
        elseif pointInRect(library.MousePosition, minPosition, buttonSize) then
            self.Minimized = not self.Minimized
        elseif pointInRect(library.MousePosition, position, headerRect) then
            self.Dragging = true
            self.DragOffset = vec2(library.MousePosition.X - position.X, library.MousePosition.Y - position.Y)
        end
    end

    if self.Dragging then
        if library.MouseDown then
            position = vec2(library.MousePosition.X - self.DragOffset.X, library.MousePosition.Y - self.DragOffset.Y)
            position = vec2(
                clamp(position.X, 8, max(8, viewport.X - size.X - 8)),
                clamp(position.Y, 8, max(8, viewport.Y - 56))
            )
            self.Position = position
        else
            self.Dragging = false
        end
    end

    local renderHeight = self.Minimized and 58 or size.Y

    setBox(self.Shadow, vec2(position.X + 7, position.Y + 8), vec2(size.X, renderHeight), theme.Black, visible, 18)
    setBox(self.Background, position, vec2(size.X, renderHeight), theme.Window, visible, 18)
    setBox(self.TopLine, vec2(position.X, position.Y + 57), vec2(size.X, 1), theme.SoftStroke, visible and not self.Minimized, 0)
    setBox(self.LogoA, vec2(position.X + 18, position.Y + 18), vec2(8, 18), theme.Accent, visible, 3)
    setBox(self.LogoB, vec2(position.X + 30, position.Y + 14), vec2(8, 18), theme.AccentDim, visible, 3)
    setText(self.TitleText, truncateText(self.Title, size.X - 150, 20), vec2(position.X + 52, position.Y + 14), theme.Text, visible, 20, FONT_BOLD)
    setText(self.SubtitleText, truncateText(self.Subtitle, size.X - 170, 12), vec2(position.X + 54, position.Y + 38), theme.Subtext, visible and self.Subtitle ~= "", 12, FONT_UI)

    closePosition = vec2(position.X + size.X - 42, position.Y + 16)
    minPosition = vec2(position.X + size.X - 78, position.Y + 16)
    setBox(self.MinButton, minPosition, buttonSize, theme.PanelLight, visible, 8)
    setLine(self.MinIcon, vec2(minPosition.X + 8, minPosition.Y + 12), vec2(minPosition.X + 18, minPosition.Y + 12), theme.Subtext, visible, 2)
    setBox(self.CloseButton, closePosition, buttonSize, theme.PanelLight, visible, 8)
    setLine(self.CloseIconA, vec2(closePosition.X + 9, closePosition.Y + 8), vec2(closePosition.X + 17, closePosition.Y + 16), theme.Danger, visible, 2)
    setLine(self.CloseIconB, vec2(closePosition.X + 17, closePosition.Y + 8), vec2(closePosition.X + 9, closePosition.Y + 16), theme.Danger, visible, 2)

    if self.Minimized then
        self:_hideContent()
        safeSet(self.Sidebar, "Visible", false)
        safeSet(self.ScrollTrack, "Visible", false)
        safeSet(self.ScrollThumb, "Visible", false)
        safeSet(self.ProfileCard, "Visible", false)
        safeSet(self.ProfileAvatar, "Visible", false)
        safeSet(self.ProfileInitial, "Visible", false)
        safeSet(self.ProfileName, "Visible", false)
        safeSet(self.ProfileHandle, "Visible", false)
        self:_hideProfileStats()
        return
    end

    local sidebarWidth = clamp(floor(size.X * 0.27), 150, 190)
    local sidebarPosition = vec2(position.X + 10, position.Y + 68)
    local sidebarSize = vec2(sidebarWidth - 10, size.Y - 80)
    setBox(self.Sidebar, sidebarPosition, sidebarSize, theme.Sidebar, visible, 14)
    self:_ensureCustomizationTab()

    local profileHeight = 54
    local profilePosition = vec2(sidebarPosition.X + 10, sidebarPosition.Y + sidebarSize.Y - profileHeight - 10)
    local profileSize = vec2(sidebarSize.X - 20, profileHeight)
    local profileTop = profilePosition.Y - 10
    local userName, userHandle = library:_getUsername()
    local initial = userHidden() and "?" or displayInitial(userName)
    local profileHovered = pointInRect(library.MousePosition, profilePosition, profileSize)

    if library.MousePressed and profileHovered then
        self.ProfileOpen = not self.ProfileOpen
        self.ScrollDragging = false
    end

    setBox(self.ProfileCard, profilePosition, profileSize, self.ProfileOpen and theme.PanelLight or (profileHovered and theme.RowHover or theme.Row), visible, 10)
    setBox(self.ProfileAvatar, vec2(profilePosition.X + 10, profilePosition.Y + 12), vec2(30, 30), theme.AccentSoft, visible, 15)
    setText(self.ProfileInitial, initial, vec2(profilePosition.X + 25, profilePosition.Y + 18), theme.Accent, visible, 13, FONT_BOLD, true)
    setText(self.ProfileName, truncateText(userName, profileSize.X - 54, 12), vec2(profilePosition.X + 50, profilePosition.Y + 11), theme.Text, visible, 12, FONT_BOLD)
    setText(self.ProfileHandle, truncateText(userHandle, profileSize.X - 54, 11), vec2(profilePosition.X + 50, profilePosition.Y + 29), theme.Subtext, visible, 11, FONT_UI)

    local tabY = sidebarPosition.Y + 12
    for index, tab in ipairs(self.Tabs) do
        if tabY + 34 <= profileTop then
            tab:_render(index, vec2(sidebarPosition.X + 10, tabY), sidebarSize.X - 20, tab == self.ActiveTab)
        else
            tab:_hide()
        end

        tabY = tabY + 40
    end

    local contentX = position.X + sidebarWidth + 18
    local contentY = position.Y + 76
    local contentW = size.X - sidebarWidth - 42
    local contentBottom = position.Y + size.Y - 12
    local viewHeight = contentBottom - contentY
    local columnCount = contentW >= 500 and 2 or 1
    local gap = 12
    local columnW = columnCount == 2 and floor((contentW - gap) / 2) or contentW
    local activeTab = self.ActiveTab
    local layouts = {}
    local yOffsets = { 0, 0 }

    self._contentTop = contentY
    self._contentBottom = contentBottom

    if self.ProfileOpen then
        for _, tab in ipairs(self.Tabs) do
            for _, section in ipairs(tab.Sections) do
                section:_hide()
            end
        end

        self.ScrollDragging = false
        safeSet(self.ScrollTrack, "Visible", false)
        safeSet(self.ScrollThumb, "Visible", false)
        self:_renderProfileStats(vec2(contentX, contentY), vec2(contentW, viewHeight), true)
        return
    else
        self:_hideProfileStats()
    end

    if activeTab then
        for _, section in ipairs(activeTab.Sections) do
            local column = 1
            if columnCount == 2 then
                column = yOffsets[1] <= yOffsets[2] and 1 or 2
            end

            local height = section:_getHeight()
            table.insert(layouts, {
                Section = section,
                Column = column,
                Offset = yOffsets[column],
                Height = height,
            })
            yOffsets[column] = yOffsets[column] + height + gap
        end
    end

    local contentHeight = max(yOffsets[1], yOffsets[2]) - gap
    if contentHeight < 0 then
        contentHeight = 0
    end

    if activeTab then
        activeTab.MaxScroll = max(0, contentHeight - viewHeight)
        activeTab.Scroll = clamp(activeTab.Scroll or 0, 0, activeTab.MaxScroll)
        self:_keepExpandedControlsVisible(layouts, contentY)
    end

    local hasScroll = activeTab and activeTab.MaxScroll > 0
    local trackPosition = vec2(position.X + size.X - 20, contentY)
    local trackSize = vec2(6, viewHeight)

    if hasScroll then
        local thumbHeight = max(34, viewHeight * (viewHeight / contentHeight))
        local thumbRange = max(1, viewHeight - thumbHeight)
        local thumbY = contentY + (activeTab.Scroll / activeTab.MaxScroll) * thumbRange
        local thumbPosition = vec2(trackPosition.X, thumbY)
        local thumbSize = vec2(trackSize.X, thumbHeight)
        local thumbHovered = pointInRect(library.MousePosition, thumbPosition, thumbSize)
        local trackHovered = pointInRect(library.MousePosition, trackPosition, trackSize)

        if library.MousePressed and thumbHovered then
            self.ScrollDragging = true
            self.ScrollDragOffset = library.MousePosition.Y - thumbY
        elseif library.MousePressed and trackHovered then
            local alpha = clamp((library.MousePosition.Y - contentY - (thumbHeight / 2)) / thumbRange, 0, 1)
            activeTab.Scroll = activeTab.MaxScroll * alpha
            self.ScrollDragging = true
            self.ScrollDragOffset = thumbHeight / 2
        end

        if self.ScrollDragging then
            if library.MouseDown then
                local alpha = clamp((library.MousePosition.Y - contentY - (self.ScrollDragOffset or 0)) / thumbRange, 0, 1)
                activeTab.Scroll = activeTab.MaxScroll * alpha
                thumbY = contentY + alpha * thumbRange
                thumbPosition = vec2(trackPosition.X, thumbY)
            else
                self.ScrollDragging = false
            end
        end

        setBox(self.ScrollTrack, trackPosition, trackSize, theme.Panel, visible, 3)
        setBox(self.ScrollThumb, thumbPosition, thumbSize, theme.AccentSoft, visible, 3)
    else
        self.ScrollDragging = false
        safeSet(self.ScrollTrack, "Visible", false)
        safeSet(self.ScrollThumb, "Visible", false)
    end

    for _, tab in ipairs(self.Tabs) do
        if tab ~= activeTab then
            for _, section in ipairs(tab.Sections) do
                section:_hide()
            end
        end
    end

    if activeTab then
        for _, layout in ipairs(layouts) do
            local x = contentX + ((layout.Column - 1) * (columnW + gap))
            local y = contentY + layout.Offset - activeTab.Scroll
            layout.Section:_render(vec2(x, y), columnW, true, contentY, contentBottom)
        end
    end
end

function Tab:_new(drawingType, props)
    local object = makeDrawing(self.Library, drawingType, props)
    table.insert(self.Objects, object)
    return object
end

function Tab:_createDrawings()
    self.Background = self:_new("Square", { Visible = false })
    self.Indicator = self:_new("Square", { Visible = false })
    self.Text = self:_new("Text", { Visible = false })
end

function Tab:_hide()
    hideObjects(self.Objects)
end

function Tab:_render(index, position, width, active)
    local library = self.Library
    local theme = library.Theme
    local hovered = pointInRect(library.MousePosition, position, vec2(width, 34))
    local color = active and theme.PanelLight or (hovered and theme.RowHover or theme.Sidebar)
    local textColor = active and theme.Text or theme.Subtext

    if library.MousePressed and hovered then
        self.Window:SetActiveTab(self)
    end

    setBox(self.Background, position, vec2(width, 34), color, library.Visible, 8)
    setBox(self.Indicator, vec2(position.X + 6, position.Y + 9), vec2(3, 16), active and theme.Accent or theme.SoftStroke, library.Visible, 3)
    setText(self.Text, truncateText(self.Name, width - 26, 13), vec2(position.X + 18, position.Y + 9), textColor, library.Visible, 13, active and FONT_BOLD or FONT_UI)
end

function Tab:CreateSection(options)
    options = options or {}

    local section = setmetatable({
        Library = self.Library,
        Window = self.Window,
        Tab = self,
        Name = options.Name or "Section",
        Elements = {},
        Objects = {},
    }, Section)

    section:_createDrawings()
    table.insert(self.Sections, section)
    return section
end

function Section:_new(drawingType, props)
    local object = makeDrawing(self.Library, drawingType, props)
    table.insert(self.Objects, object)
    return object
end

function Section:_createDrawings()
    self.Background = self:_new("Square", { Visible = false })
    self.Title = self:_new("Text", { Visible = false })
    self.Icon = self:_new("Square", { Visible = false })
end

function Section:_hide()
    hideObjects(self.Objects)

    for _, element in ipairs(self.Elements) do
        element:_hide()
    end
end

function Section:_getHeight()
    local height = 44

    for _, element in ipairs(self.Elements) do
        height = height + element:_getHeight() + 8
    end

    if #self.Elements > 0 then
        height = height + 4
    end

    return height
end

function Section:_render(position, width, visible, topY, bottomY)
    local theme = self.Library.Theme
    local height = self:_getHeight()
    topY = topY or position.Y
    bottomY = bottomY or (position.Y + height)

    if position.Y >= bottomY or position.Y + height <= topY then
        self:_hide()
        return height
    end

    local clippedTop = max(position.Y, topY)
    local clippedBottom = min(position.Y + height, bottomY)
    local visibleHeight = clamp(clippedBottom - clippedTop, 0, height)
    local headerVisible = visible and position.Y >= topY and position.Y + 34 <= bottomY

    setBox(self.Background, vec2(position.X, clippedTop), vec2(width, visibleHeight), theme.Panel, visible and visibleHeight > 0, 12)
    setBox(self.Icon, vec2(position.X + 12, position.Y + 15), vec2(7, 7), theme.Accent, headerVisible, 3)
    setText(self.Title, truncateText(self.Name, width - 36, 13), vec2(position.X + 26, position.Y + 10), theme.Subtext, headerVisible, 13, FONT_BOLD)

    local y = position.Y + 34
    for _, element in ipairs(self.Elements) do
        local elementHeight = element:_getHeight()
        local elementVisible = visible and y >= topY and (y + elementHeight <= bottomY)

        if elementVisible then
            element:_render(vec2(position.X + 10, y), width - 20, true)
        else
            element:_hide()
        end

        y = y + element:_getHeight() + 8
    end

    return height
end

function Section:_createElement(elementType, options)
    options = options or {}

    local element = setmetatable({
        Type = elementType,
        Library = self.Library,
        Window = self.Window,
        Section = self,
        Name = options.Name or elementType,
        Description = options.Description or "",
        Flag = options.Flag or sanitizeName(self.Name .. "_" .. (options.Name or elementType)),
        Callback = options.Callback,
        Objects = {},
        OptionObjects = {},
        SwatchObjects = {},
        Options = options,
        Expanded = false,
        Listening = false,
        Dragging = false,
    }, Element)

    element:_setup()
    table.insert(self.Elements, element)
    return element
end

function Section:CreateButton(options)
    return self:_createElement("Button", options)
end

function Section:CreateToggle(options)
    return self:_createElement("Toggle", options)
end

function Section:CreateSlider(options)
    return self:_createElement("Slider", options)
end

function Section:CreateDropdown(options)
    return self:_createElement("Dropdown", options)
end

function Section:CreateTextbox(options)
    return self:_createElement("Textbox", options)
end

function Section:CreateKeybind(options)
    return self:_createElement("Keybind", options)
end

function Section:CreateColorPicker(options)
    return self:_createElement("ColorPicker", options)
end

function Section:CreateLabel(options)
    return self:_createElement("Label", options)
end

function Section:CreateParagraph(options)
    return self:_createElement("Paragraph", options)
end

function Element:_new(drawingType, props)
    local object = makeDrawing(self.Library, drawingType, props)
    table.insert(self.Objects, object)
    return object
end

function Element:_setup()
    local options = self.Options
    local configValue

    if self.Type == "Toggle" then
        configValue = self.Library:_getConfigValue(self.Flag, options.Default == true)
        self.Value = configValue == true
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Pill = self:_new("Square", { Visible = false })
        self.Knob = self:_new("Square", { Visible = false })
    elseif self.Type == "Slider" then
        self.Min = options.Min or 0
        self.Max = options.Max or 100
        self.Increment = options.Increment or 1
        configValue = self.Library:_getConfigValue(self.Flag, options.Default or self.Min)
        self.Value = clamp(tonumber(configValue) or self.Min, self.Min, self.Max)
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.ValueText = self:_new("Text", { Visible = false })
        self.Track = self:_new("Square", { Visible = false })
        self.Fill = self:_new("Square", { Visible = false })
        self.Knob = self:_new("Square", { Visible = false })
    elseif self.Type == "Dropdown" then
        self.Choices = options.Options or {}
        self.MultiSelect = options.MultiSelect == true
        configValue = self.Library:_getConfigValue(self.Flag, options.Default)

        if self.MultiSelect then
            self.Value = type(configValue) == "table" and configValue or {}
        else
            self.Value = configValue or self.Choices[1] or "None"
        end

        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Box = self:_new("Square", { Visible = false })
        self.ValueText = self:_new("Text", { Visible = false })
        self.Arrow = self:_new("Text", { Visible = false })
    elseif self.Type == "Textbox" then
        configValue = self.Library:_getConfigValue(self.Flag, options.Default or "")
        self.Value = tostring(configValue or "")
        self.Placeholder = options.Placeholder or "Type..."
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Box = self:_new("Square", { Visible = false })
        self.ValueText = self:_new("Text", { Visible = false })
    elseif self.Type == "Keybind" then
        self.KeyName = options.Default or "RightShift"
        self.KeyCode = keyCodeFromName(self.Library:_getConfigValue(self.Flag, self.KeyName)) or keyCodeFromName(self.KeyName)
        self.KeyName = keyNameFromCode(self.KeyCode)
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Box = self:_new("Square", { Visible = false })
        self.ValueText = self:_new("Text", { Visible = false })
        table.insert(self.Library._keybindElements, self)
    elseif self.Type == "ColorPicker" then
        local default = options.Default or rgb(147, 112, 255)
        configValue = self.Library:_getConfigValue(self.Flag, colorToTable(default))
        self.Value = tableToColor(configValue, default)
        self.Palette = options.Palette or {
            rgb(147, 112, 255),
            rgb(255, 255, 255),
            rgb(248, 102, 122),
            rgb(255, 177, 66),
            rgb(255, 219, 87),
            rgb(88, 210, 146),
            rgb(82, 211, 240),
            rgb(96, 165, 250),
            rgb(203, 126, 255),
            rgb(255, 132, 192),
        }
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Swatch = self:_new("Square", { Visible = false })
        self.ValueText = self:_new("Text", { Visible = false })
    elseif self.Type == "Paragraph" then
        self.TitleTextValue = options.Title or options.Name or "Paragraph"
        self.Content = options.Content or options.Text or ""
        self.Row = self:_new("Square", { Visible = false })
        self.Title = self:_new("Text", { Visible = false })
        self.Line1 = self:_new("Text", { Visible = false })
        self.Line2 = self:_new("Text", { Visible = false })
        self.Line3 = self:_new("Text", { Visible = false })
    elseif self.Type == "Label" then
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
    else
        self.Row = self:_new("Square", { Visible = false })
        self.Label = self:_new("Text", { Visible = false })
        self.Arrow = self:_new("Text", { Visible = false })
    end
end

function Element:_hide()
    hideObjects(self.Objects)

    for _, group in ipairs(self.OptionObjects) do
        hideObjects(group)
    end

    for _, object in ipairs(self.SwatchObjects) do
        safeSet(object, "Visible", false)
    end
end

function Element:_getHeight()
    if self.Type == "Paragraph" then
        return 78
    elseif self.Type == "Label" then
        return 30
    elseif self.Type == "Slider" then
        return 56
    elseif self.Type == "Dropdown" then
        if self.Expanded then
            return 58 + (#self.Choices * 30) + 8
        end

        return 58
    elseif self.Type == "Textbox" then
        return 58
    elseif self.Type == "ColorPicker" then
        if self.Expanded then
            local width = self.LastWidth or 240
            local perRow = max(1, floor((width - 28 + 8) / 32))
            local rows = floor((#self.Palette + perRow - 1) / perRow)
            return 56 + (rows * 32) + 10
        end

        return 46
    elseif self.Type == "Keybind" then
        return 46
    end

    return 40
end

function Element:_formatDropdownValue()
    if self.MultiSelect then
        local selected = {}

        for _, choice in ipairs(self.Choices) do
            if self.Value[choice] then
                table.insert(selected, tostring(choice))
            end
        end

        if #selected == 0 then
            return "None"
        end

        return table.concat(selected, ", ")
    end

    return tostring(self.Value or "None")
end

function Element:_wrapParagraph(maxChars)
    local content = tostring(self.Content or "")
    local words = {}

    for word in string.gmatch(content, "%S+") do
        table.insert(words, word)
    end

    local lines = { "", "", "" }
    local line = 1

    for _, word in ipairs(words) do
        local current = lines[line]
        local nextText = current == "" and word or (current .. " " .. word)

        if #nextText <= maxChars then
            lines[line] = nextText
        elseif line < 3 then
            line = line + 1
            lines[line] = word
        else
            lines[line] = truncateText(lines[line] .. " " .. word, maxChars * 7, 12)
            break
        end
    end

    return lines
end

function Element:_ensureOptionDrawings(count)
    for index = #self.OptionObjects + 1, count do
        self.OptionObjects[index] = {
            self:_new("Square", { Visible = false }),
            self:_new("Text", { Visible = false }),
            self:_new("Text", { Visible = false }),
        }
    end
end

function Element:_ensureSwatches(count)
    for index = #self.SwatchObjects + 1, count do
        table.insert(self.SwatchObjects, self:_new("Square", { Visible = false }))
    end
end

function Element:_processTextboxInput()
    local library = self.Library
    local changed = false

    if library:_keyPressed(KEY_CODES.Backspace) then
        if #self.Value > 0 then
            self.Value = string.sub(self.Value, 1, #self.Value - 1)
            changed = true
        end
    end

    if library:_keyPressed(KEY_CODES.Enter) or library:_keyPressed(KEY_CODES.Escape) then
        library.FocusedTextbox = nil
        safeCall(self.Callback, self.Value)
        self.Library:_setConfigValue(self.Flag, self.Value, true)
        return
    end

    local shift = library:_shiftDown()

    for _, code in ipairs(TEXT_KEY_ORDER) do
        if library:_keyPressed(code) then
            local pair = TEXT_KEYS[code]
            local char = shift and pair[2] or pair[1]
            self.Value = self.Value .. char
            changed = true
        end
    end

    if changed then
        self.Library:_setConfigValue(self.Flag, self.Value, false)
    end
end

function Element:Set(value, silent, deferSave)
    if self.Type == "Toggle" then
        self.Value = value == true
        self.Library:_setConfigValue(self.Flag, self.Value, deferSave ~= true)

        if not silent then
            safeCall(self.Callback, self.Value)
        end
    elseif self.Type == "Slider" then
        local snapped = value
        if self.Increment > 0 then
            snapped = self.Min + round((value - self.Min) / self.Increment) * self.Increment
        end

        snapped = clamp(snapped, self.Min, self.Max)

        if snapped ~= self.Value then
            self.Value = snapped
            self.Library:_setConfigValue(self.Flag, self.Value, deferSave ~= true)

            if not silent then
                safeCall(self.Callback, self.Value)
            end
        end
    elseif self.Type == "Dropdown" then
        if self.MultiSelect then
            self.Value = type(value) == "table" and value or {}
        else
            self.Value = value
        end

        self.Library:_setConfigValue(self.Flag, self.Value, deferSave ~= true)

        if not silent then
            safeCall(self.Callback, self.Value)
        end
    elseif self.Type == "Textbox" then
        self.Value = tostring(value or "")
        self.Library:_setConfigValue(self.Flag, self.Value, deferSave ~= true)

        if not silent then
            safeCall(self.Callback, self.Value)
        end
    elseif self.Type == "Keybind" then
        local code = keyCodeFromName(value)
        if code then
            self.KeyCode = code
            self.KeyName = keyNameFromCode(code)
            self.Library:_setConfigValue(self.Flag, self.KeyName, deferSave ~= true)

            if not silent then
                safeCall(self.Callback, self.KeyName, self.KeyCode)
            end
        end
    elseif self.Type == "ColorPicker" then
        self.Value = value
        self.Library:_setConfigValue(self.Flag, colorToTable(self.Value), deferSave ~= true)

        if not silent then
            safeCall(self.Callback, self.Value)
        end
    end

    return self
end

function Element:Get()
    return self.Value
end

function Element:_render(position, width, visible)
    if self.Type == "Button" then
        self:_renderButton(position, width, visible)
    elseif self.Type == "Toggle" then
        self:_renderToggle(position, width, visible)
    elseif self.Type == "Slider" then
        self:_renderSlider(position, width, visible)
    elseif self.Type == "Dropdown" then
        self:_renderDropdown(position, width, visible)
    elseif self.Type == "Textbox" then
        self:_renderTextbox(position, width, visible)
    elseif self.Type == "Keybind" then
        self:_renderKeybind(position, width, visible)
    elseif self.Type == "ColorPicker" then
        self:_renderColorPicker(position, width, visible)
    elseif self.Type == "Paragraph" then
        self:_renderParagraph(position, width, visible)
    elseif self.Type == "Label" then
        self:_renderLabel(position, width, visible)
    end
end

function Element:_renderButton(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local size = vec2(width, 40)
    local hovered = pointInRect(library.MousePosition, position, size)

    if library.MousePressed and hovered then
        safeCall(self.Callback)
    end

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - 45, 13), vec2(position.X + 14, position.Y + 12), theme.Text, visible, 13, FONT_UI)
    setText(self.Arrow, ">", vec2(position.X + width - 24, position.Y + 12), theme.Accent, visible, 13, FONT_BOLD)
end

function Element:_renderToggle(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local size = vec2(width, 40)
    local hovered = pointInRect(library.MousePosition, position, size)

    if library.MousePressed and hovered then
        self:Set(not self.Value)
    end

    local pillPosition = vec2(position.X + width - 54, position.Y + 10)
    local knobX = self.Value and (pillPosition.X + 22) or (pillPosition.X + 4)

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - 76, 13), vec2(position.X + 14, position.Y + 12), theme.Subtext, visible, 13, FONT_UI)
    setBox(self.Pill, pillPosition, vec2(42, 20), self.Value and theme.AccentSoft or theme.PanelLight, visible, 10)
    setBox(self.Knob, vec2(knobX, pillPosition.Y + 3), vec2(14, 14), self.Value and theme.Accent or theme.Muted, visible, 8)
end

function Element:_renderSlider(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local size = vec2(width, 56)
    local hovered = pointInRect(library.MousePosition, position, size)
    local trackWidth = max(80, width - 156)
    local trackPosition = vec2(position.X + width - trackWidth - 14, position.Y + 35)
    local trackSize = vec2(trackWidth, 6)

    if library.MousePressed and (pointInRect(library.MousePosition, trackPosition, vec2(trackWidth, 16)) or hovered) then
        self.Dragging = true
    end

    if self.Dragging then
        if library.MouseDown then
            local alpha = clamp((library.MousePosition.X - trackPosition.X) / trackWidth, 0, 1)
            local value = self.Min + ((self.Max - self.Min) * alpha)
            self:Set(value, false, true)
        else
            self.Dragging = false
            self.Library:SaveConfigNow()
        end
    end

    local alpha = 0
    if self.Max ~= self.Min then
        alpha = (self.Value - self.Min) / (self.Max - self.Min)
    end

    local fillWidth = max(6, trackWidth * alpha)
    local knobX = trackPosition.X + fillWidth - 5

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - trackWidth - 76, 13), vec2(position.X + 14, position.Y + 11), theme.Subtext, visible, 13, FONT_UI)
    setText(self.ValueText, formatNumber(self.Value), vec2(trackPosition.X - 10, position.Y + 11), theme.Text, visible, 13, FONT_BOLD, true)
    setBox(self.Track, trackPosition, trackSize, theme.PanelLight, visible, 4)
    setBox(self.Fill, trackPosition, vec2(fillWidth, trackSize.Y), theme.Accent, visible, 4)
    setBox(self.Knob, vec2(knobX, trackPosition.Y - 4), vec2(10, 14), theme.White, visible, 5)
end

function Element:_renderDropdown(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local closedHeight = 58
    local rowSize = vec2(width, closedHeight)
    local hovered = pointInRect(library.MousePosition, position, rowSize)
    local boxPosition = vec2(position.X + 12, position.Y + 26)
    local boxSize = vec2(width - 24, 26)

    if library.MousePressed and hovered then
        self.Expanded = not self.Expanded
        if self.Expanded then
            self.Window:_ensureContentVisible(position.Y, self:_getHeight())
        end
    elseif library.MousePressed and self.Expanded then
        local fullSize = vec2(width, self:_getHeight())
        if not pointInRect(library.MousePosition, position, fullSize) then
            self.Expanded = false
        end
    end

    setBox(self.Row, position, vec2(width, self:_getHeight()), hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - 24, 12), vec2(position.X + 14, position.Y + 8), theme.Subtext, visible, 12, FONT_UI)
    setBox(self.Box, boxPosition, boxSize, theme.PanelLight, visible, 8)
    setText(self.ValueText, truncateText(self:_formatDropdownValue(), width - 58, 12), vec2(boxPosition.X + 10, boxPosition.Y + 7), theme.Text, visible, 12, FONT_UI)
    setText(self.Arrow, self.Expanded and "^" or "v", vec2(boxPosition.X + boxSize.X - 18, boxPosition.Y + 6), theme.Subtext, visible, 13, FONT_BOLD)

    self:_ensureOptionDrawings(#self.Choices)

    local optionY = position.Y + 60
    for index, choice in ipairs(self.Choices) do
        local group = self.OptionObjects[index]
        local optionPosition = vec2(position.X + 12, optionY)
        local optionSize = vec2(width - 24, 26)
        local optionHovered = pointInRect(library.MousePosition, optionPosition, optionSize)
        local selected = self.MultiSelect and self.Value[choice] == true or self.Value == choice

        if self.Expanded and library.MousePressed and optionHovered then
            if self.MultiSelect then
                self.Value[choice] = not self.Value[choice]
                self:Set(self.Value)
            else
                self:Set(choice)
                self.Expanded = false
            end
        end

        setBox(group[1], optionPosition, optionSize, optionHovered and theme.PanelLight or theme.Panel, visible and self.Expanded, 7)
        setText(group[2], truncateText(tostring(choice), width - 64, 12), vec2(optionPosition.X + 10, optionPosition.Y + 7), selected and theme.Text or theme.Subtext, visible and self.Expanded, 12, FONT_UI)
        setText(group[3], selected and "*" or "", vec2(optionPosition.X + optionSize.X - 16, optionPosition.Y + 7), theme.Accent, visible and self.Expanded, 12, FONT_BOLD)
        optionY = optionY + 30
    end

    for index = #self.Choices + 1, #self.OptionObjects do
        hideObjects(self.OptionObjects[index])
    end
end

function Element:_renderTextbox(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local size = vec2(width, 58)
    local boxPosition = vec2(position.X + 12, position.Y + 26)
    local boxSize = vec2(width - 24, 26)
    local hovered = pointInRect(library.MousePosition, position, size)
    local boxHovered = pointInRect(library.MousePosition, boxPosition, boxSize)
    local focused = library.FocusedTextbox == self

    if library.MousePressed then
        if boxHovered then
            library.FocusedTextbox = self
        elseif focused then
            library.FocusedTextbox = nil
            safeCall(self.Callback, self.Value)
            self.Library:_setConfigValue(self.Flag, self.Value, true)
        end
    end

    if focused then
        self:_processTextboxInput()
    end

    local display = self.Value
    local textColor = theme.Text

    if display == "" and not focused then
        display = self.Placeholder
        textColor = theme.Muted
    end

    if focused and floor(tick() * 2) % 2 == 0 then
        display = display .. "|"
    end

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - 24, 12), vec2(position.X + 14, position.Y + 8), theme.Subtext, visible, 12, FONT_UI)
    setBox(self.Box, boxPosition, boxSize, focused and theme.AccentSoft or theme.PanelLight, visible, 8)
    setText(self.ValueText, truncateText(display, width - 46, 12), vec2(boxPosition.X + 10, boxPosition.Y + 7), textColor, visible, 12, FONT_UI)
end

function Element:_renderKeybind(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    local size = vec2(width, 46)
    local boxSize = vec2(104, 26)
    local boxPosition = vec2(position.X + width - boxSize.X - 12, position.Y + 10)
    local hovered = pointInRect(library.MousePosition, position, size)
    local boxHovered = pointInRect(library.MousePosition, boxPosition, boxSize)

    if library.MousePressed and boxHovered then
        self.Listening = true
    end

    if self.Listening then
        for _, code in ipairs(LISTEN_KEYS) do
            if library:_keyPressed(code) then
                if code == KEY_CODES.Escape then
                    self.Listening = false
                else
                    self.SuppressCode = code
                    self:Set(keyNameFromCode(code), true)
                    self.Listening = false
                end
            end
        end
    end

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - boxSize.X - 34, 13), vec2(position.X + 14, position.Y + 15), theme.Subtext, visible, 13, FONT_UI)
    setBox(self.Box, boxPosition, boxSize, self.Listening and theme.AccentSoft or theme.PanelLight, visible, 8)
    setText(self.ValueText, self.Listening and "..." or self.KeyName, vec2(boxPosition.X + boxSize.X / 2, boxPosition.Y + 7), theme.Text, visible, 12, FONT_MONO, true)
end

function Element:_renderColorPicker(position, width, visible)
    local library = self.Library
    local theme = library.Theme
    self.LastWidth = width
    local size = vec2(width, self:_getHeight())
    local hovered = pointInRect(library.MousePosition, position, vec2(width, 46))
    local swatchPosition = vec2(position.X + width - 44, position.Y + 12)

    if library.MousePressed and hovered then
        self.Expanded = not self.Expanded
        if self.Expanded then
            self.Window:_ensureContentVisible(position.Y, self:_getHeight())
        end
    end

    size = vec2(width, self:_getHeight())

    setBox(self.Row, position, size, hovered and theme.RowHover or theme.Row, visible, 10)
    setText(self.Label, truncateText(self.Name, width - 74, 13), vec2(position.X + 14, position.Y + 15), theme.Subtext, visible, 13, FONT_UI)
    setText(self.ValueText, "Color", vec2(position.X + width - 110, position.Y + 15), theme.Muted, visible, 12, FONT_UI)
    setBox(self.Swatch, swatchPosition, vec2(24, 22), self.Value, visible, 7)

    self:_ensureSwatches(#self.Palette)

    local x = position.X + 14
    local y = position.Y + 56
    local swatchSize = 24

    for index, color in ipairs(self.Palette) do
        local object = self.SwatchObjects[index]
        local swatchPos = vec2(x, y)
        local isHovered = pointInRect(library.MousePosition, swatchPos, vec2(swatchSize, swatchSize))

        if self.Expanded and library.MousePressed and isHovered then
            self:Set(color)
        end

        setBox(object, swatchPos, vec2(swatchSize, swatchSize), color, visible and self.Expanded, 7)
        x = x + swatchSize + 8

        if x + swatchSize > position.X + width - 12 then
            x = position.X + 14
            y = y + swatchSize + 8
        end
    end
end

function Element:_renderParagraph(position, width, visible)
    local theme = self.Library.Theme
    local lines = self:_wrapParagraph(max(18, floor((width - 28) / 7)))

    setBox(self.Row, position, vec2(width, 78), theme.Row, visible, 10)
    setText(self.Title, truncateText(self.TitleTextValue, width - 28, 13), vec2(position.X + 14, position.Y + 10), theme.Text, visible, 13, FONT_BOLD)
    setText(self.Line1, truncateText(lines[1], width - 28, 12), vec2(position.X + 14, position.Y + 32), theme.Subtext, visible and lines[1] ~= "", 12, FONT_UI)
    setText(self.Line2, truncateText(lines[2], width - 28, 12), vec2(position.X + 14, position.Y + 47), theme.Subtext, visible and lines[2] ~= "", 12, FONT_UI)
    setText(self.Line3, truncateText(lines[3], width - 28, 12), vec2(position.X + 14, position.Y + 62), theme.Subtext, visible and lines[3] ~= "", 12, FONT_UI)
end

function Element:_renderLabel(position, width, visible)
    local theme = self.Library.Theme
    setBox(self.Row, position, vec2(width, 30), theme.Row, visible, 9)
    setText(self.Label, truncateText(self.Name, width - 28, 13), vec2(position.X + 14, position.Y + 8), theme.Subtext, visible, 13, FONT_UI)
end

_G.Polarize = Polarize
Polarize.Window = Window
Polarize.Tab = Tab
Polarize.Section = Section
Polarize.Element = Element

if _G.Polarize_AutoRunDemo == true then
    Polarize.demo()
end

local Polarize = _G.Polarize
if _G.MatchaExampleUI then
    pcall(function()
        _G.MatchaExampleUI:Destroy()
    end)
end

local Library = Polarize.new({
    Name = "Matcha Example",
    Theme = "Dark",
    SaveConfig = true,
    ConfigFolder = "MatchaExample"
})

_G.MatchaExampleUI = Library

local Window = Library:CreateWindow({
    Title = "MATCHA",
    Subtitle = "Drawing UI Library Example",
    Size = Vector2.new(820, 520)
})

local HomeTab = Window:CreateTab({ Name = "Home" })
local ControlsTab = Window:CreateTab({ Name = "Controls" })
local FlyTab = Window:CreateTab({ Name = "Fly Demo" })

local Welcome = HomeTab:CreateSection({ Name = "Welcome" })
local Status = HomeTab:CreateSection({ Name = "Status" })

Welcome:CreateParagraph({
    Title = "Polarize",
    Content = "This is a clean example interface using the documented Matcha Drawing API."
})

Welcome:CreateButton({
    Name = "Send Notification",
    Callback = function()
        Library:Notify({
            Title = "Hello",
            Content = "Notifications are working.",
            Duration = 4
        })
    end
})

Status:CreateLabel({
    Name = "Loaded: yes"
})

Status:CreateLabel({
    Name = "Config: workspace JSON"
})

local Toggles = ControlsTab:CreateSection({ Name = "Toggles" })
local Values = ControlsTab:CreateSection({ Name = "Values" })
local Inputs = ControlsTab:CreateSection({ Name = "Inputs" })

Toggles:CreateToggle({
    Name = "Enable feature",
    Flag = "EnableFeature",
    Default = false,
    Callback = function(Value)
        print("Enable feature:", Value)
    end
})

Toggles:CreateToggle({
    Name = "Compact mode",
    Flag = "CompactMode",
    Default = true,
    Callback = function(Value)
        print("Compact mode:", Value)
    end
})

Values:CreateSlider({
    Name = "Volume",
    Flag = "Volume",
    Min = 0,
    Max = 100,
    Default = 50,
    Increment = 5,
    Callback = function(Value)
        print("Volume:", Value)
    end
})

Values:CreateSlider({
    Name = "Opacity",
    Flag = "Opacity",
    Min = 0,
    Max = 100,
    Default = 85,
    Increment = 1,
    Callback = function(Value)
        print("Opacity:", Value)
    end
})

Inputs:CreateDropdown({
    Name = "Mode",
    Flag = "Mode",
    Options = { "Default", "Focused", "Relaxed", "Custom" },
    Default = "Default",
    MultiSelect = false,
    Callback = function(Value)
        print("Mode:", Value)
    end
})

Inputs:CreateDropdown({
    Name = "Enabled modules",
    Flag = "EnabledModules",
    Options = { "Logger", "Overlay", "Notifier", "Autosave" },
    MultiSelect = true,
    Callback = function(Values)
        for Name, Enabled in pairs(Values) do
            print("Module:", Name, Enabled)
        end
    end
})

Inputs:CreateTextbox({
    Name = "Profile name",
    Flag = "ProfileName",
    Placeholder = "Type a name...",
    Default = "Default",
    Callback = function(Text)
        print("Profile:", Text)
    end
})

local FlyState = {
    Enabled = false,
    Speed = 50
}

local FlyControls = FlyTab:CreateSection({ Name = "Fly Controls" })
local FlyStatus = FlyTab:CreateSection({ Name = "Status" })

local FlyToggle

FlyToggle = FlyControls:CreateToggle({
    Name = "Fly enabled",
    Flag = "FlyDemoEnabled",
    Default = false,
    Callback = function(Value)
        FlyState.Enabled = Value
        print("Fly demo:", Value and "ON" or "OFF")

        Library:Notify({
            Title = "Fly Demo",
            Content = Value and "Demo fly state enabled." or "Demo fly state disabled.",
            Duration = 3
        })
    end
})

FlyControls:CreateSlider({
    Name = "Fly speed",
    Flag = "FlyDemoSpeed",
    Min = 10,
    Max = 150,
    Default = 50,
    Increment = 5,
    Callback = function(Value)
        FlyState.Speed = Value
        print("Fly demo speed:", Value)
    end
})

FlyControls:CreateKeybind({
    Name = "Toggle fly demo",
    Flag = "FlyDemoToggleKey",
    Default = "F",
    Callback = function()
        FlyToggle:Set(not FlyToggle:Get())
    end
})

FlyStatus:CreateParagraph({
    Title = "Safe Test Panel",
    Content = "This panel tests toggle, slider, keybind, notifications, config, and callbacks without moving a character."
})

FlyStatus:CreateButton({
    Name = "Print Fly Demo State",
    Callback = function()
        print("Fly demo enabled:", FlyState.Enabled)
        print("Fly demo speed:", FlyState.Speed)
    end
})

Library:Notify({
    Title = "Example Loaded",
    Content = "Use the Customization tab for themes and config.",
    Duration = 5
})
```
