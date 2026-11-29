---
title: "matcha spinbot.luau"
repo: "Asianicky7777/matcha-spinbot"
author: "Asianicky7777"
source: "https://github.com/Asianicky7777/matcha-spinbot/blob/HEAD/matcha%20spinbot.luau"
path: "matcha spinbot.luau"
game: ""
category: "Universal & Misc"
license: "none (all rights reserved by default)"
lines: 296
features: [esp, teleport, ui-library, json, memory, http]
tags: [matcha, script, esp, teleport, ui-library, json, memory, http]
---

# matcha spinbot.luau

- **Repo:** [[Asianicky7777 - matcha-spinbot]] ([GitHub](https://github.com/Asianicky7777/matcha-spinbot/blob/HEAD/matcha%20spinbot.luau))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[teleport]], [[ui-library]], [[json]], [[memory]], [[http]]
- **License:** none (all rights reserved by default)
- **Size:** 296 lines

## Source

```lua
-- matcha luau: memory-based spinbot + safe slider probe + tung tung sahur tag in matcha ui

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local HttpService = game:GetService("HttpService")
local LocalPlayer = Players.LocalPlayer

local CONFIG = {
    SpinDefault = false,
    SafeMoveDefault = false,
    SliderDefault = 15, -- 15 * 3 = 45
    SliderMin = 0,
    SliderMax = 100,
    SpeedMultiplier = 3,
    TagDefault = false,
    TickRate = 0.01,
}

local spinbotReady = false
local isInitializing = false
local loopConnection = nil
local apiOffsets = nil
local primitiveOffset = nil
local character, rootPart, humanoid
local savedAutoRotate = nil
local wasSpinning = false
local activeSliderId = "sb_speed_slider"

local function safeCall(fn, ...)
    local ok, a, b, c = pcall(fn, ...)
    if ok then
        return true, a, b, c
    end
    return false, nil, nil, nil
end

local function getUi(id, fallback)
    local ok, val = safeCall(UI.GetValue, id)
    if ok and val ~= nil then
        return val
    end
    return fallback
end

local function addSpeedSlider(section)
    local attempts = {
        { id = "sb_speed_float", fn = function() return section:SliderFloat("sb_speed_float", "Spin Speed", CONFIG.SliderMin, CONFIG.SliderMax, CONFIG.SliderDefault, "%.0f") end },
        { id = "sb_speed_int",   fn = function() return section:SliderInt("sb_speed_int", "Spin Speed", CONFIG.SliderMin, CONFIG.SliderMax, CONFIG.SliderDefault) end },
        { id = "sb_speed_raw",   fn = function() return section:Slider("sb_speed_raw", "Spin Speed", CONFIG.SliderMin, CONFIG.SliderMax, CONFIG.SliderDefault) end },
    }

    for _, item in ipairs(attempts) do
        local ok = pcall(item.fn)
        if ok then
            activeSliderId = item.id
            pcall(function() print("[SPINBOT] Registered slider using: " .. item.id) end)
            return true
        end
    end

    pcall(function() print("[SPINBOT] No slider method (SliderFloat/SliderInt/Slider) found on section") end)
    return false
end

local tagDrawing = nil
do
    local ok, d = safeCall(Drawing.new, "Text")
    if ok and d then
        tagDrawing = d
        safeCall(function()
            d.Visible = false
            d.Center = true
            d.Outline = true
            d.Color = Color3.fromRGB(255, 215, 165)
            d.Text = "Tung Tung Sahur"
        end)
    end
end

local function setTagVisible(vis)
    if tagDrawing then
        safeCall(function() tagDrawing.Visible = vis end)
    end
end

local function updateTag(hrp, enabled)
    if not enabled or not hrp or not tagDrawing then
        setTagVisible(false)
        return
    end

    local headPos = hrp.Position + Vector3.new(0, 3.2, 0)
    local ok, screenPos, onScreen = safeCall(WorldToScreen, headPos)
    if not ok or not screenPos or onScreen == false then
        setTagVisible(false)
        return
    end

    safeCall(function()
        tagDrawing.Position = Vector2.new(screenPos.X, screenPos.Y)
        tagDrawing.Visible = true
    end)
end

local function restoreAutoRotate()
    if savedAutoRotate ~= nil and humanoid and humanoid.Address and apiOffsets and apiOffsets.Humanoid then
        safeCall(memory_write, "byte", humanoid.Address + apiOffsets.Humanoid.AutoRotate, savedAutoRotate)
    end
    savedAutoRotate = nil
end

local function stopSpinbot()
    spinbotReady = false
    wasSpinning = false
    restoreAutoRotate()

    if loopConnection then
        safeCall(function() loopConnection:Disconnect() end)
        loopConnection = nil
    end
end

local function initSpinbot()
    local waited = 0
    while (not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") or not LocalPlayer.Character:FindFirstChild("Humanoid")) and waited < 2 do
        task.wait(0.1)
        waited = waited + 0.1
    end

    character = LocalPlayer.Character
    if not character then return false end
    rootPart = character:FindFirstChild("HumanoidRootPart")
    humanoid = character:FindFirstChild("Humanoid")
    if not rootPart or not humanoid then return false end

    if not apiOffsets then
        local ok, response = safeCall(httpget, "https://imtheo.lol/Offsets/Offsets.json")
        if not ok or not response then return false end

        local decOk, decoded = safeCall(function()
            return HttpService:JSONDecode(response)
        end)
        if not decOk or not decoded or not decoded.Offsets then return false end
        apiOffsets = decoded.Offsets
    end

    if not rootPart.Address or not humanoid.Address then return false end

    local readOk, originalValue = safeCall(memory_read, "byte", humanoid.Address + apiOffsets.Humanoid.AutoRotate)
    if readOk and originalValue ~= nil then
        savedAutoRotate = originalValue
    else
        savedAutoRotate = 1
    end

    safeCall(memory_write, "byte", humanoid.Address + apiOffsets.Humanoid.AutoRotate, 0)

    primitiveOffset = nil
    for offset = 8, 1024, 8 do
        local okPtr, ptr = safeCall(memory_read, "uintptr_t", rootPart.Address + offset)
        if okPtr and ptr and ptr > 10000 then
            local posOk, posX = safeCall(memory_read, "float", ptr + apiOffsets.Primitive.Position)
            if posOk and type(posX) == "number" and math.abs(posX - rootPart.Position.X) < 0.1 then
                primitiveOffset = offset
                break
            end
        end
    end

    if not primitiveOffset then
        restoreAutoRotate()
        return false
    end

    spinbotReady = true
    return true
end

local function isMoving()
    if not humanoid then return false end
    local ok, dir = safeCall(function() return humanoid.MoveDirection end)
    return ok and dir and dir.Magnitude > 0.05
end

local function startLoop(getSpinEnabled, getSafeMove, getSpeed)
    if loopConnection then return end
    if not spinbotReady or not apiOffsets or not primitiveOffset then return end

    local angVelOffset = apiOffsets.Primitive.AssemblyAngularVelocity

    loopConnection = RunService.Stepped:Connect(function()
        local enabled = getSpinEnabled()
        if not enabled then
            if wasSpinning then
                restoreAutoRotate()
                wasSpinning = false
            end
            return
        end

        if not character or not character:IsDescendantOf(workspace) or not rootPart or not humanoid then
            stopSpinbot()
            return
        end

        local hpOk, hp = safeCall(function() return humanoid.Health end)
        if not hpOk or (hp and hp <= 0) then
            stopSpinbot()
            return
        end

        if getSafeMove() and isMoving() then
            if wasSpinning then
                restoreAutoRotate()
                wasSpinning = false
            end
            return
        end

        if not wasSpinning then
            local readOk, orig = safeCall(memory_read, "byte", humanoid.Address + apiOffsets.Humanoid.AutoRotate)
            if readOk and orig ~= nil and savedAutoRotate == nil then
                savedAutoRotate = orig
            end
            safeCall(memory_write, "byte", humanoid.Address + apiOffsets.Humanoid.AutoRotate, 0)
            wasSpinning = true
        end

        local okPrim, prim = safeCall(memory_read, "uintptr_t", rootPart.Address + primitiveOffset)
        if okPrim and prim and prim > 10000 then
            local targetX = prim + angVelOffset
            local speed = getSpeed()
            for _ = 1, 2000 do
                memory_write("float", targetX, 0)
                memory_write("float", targetX + 4, speed)
                memory_write("float", targetX + 8, 0)
            end
        end
    end)
end

safeCall(function()
    UI.AddTab("Spin & Tag", function(tab)
        local left = tab:Section("Spinbot", "Left")
        left:Toggle("sb_enabled", "Spinbot", CONFIG.SpinDefault)
        addSpeedSlider(left)
        left:Toggle("sb_safe_move", "Safe Move (Still Only)", CONFIG.SafeMoveDefault)

        local right = tab:Section("Tung Tung Sahur", "Right")
        right:Toggle("tts_tag", "Tung Tung Sahur Tag", CONFIG.TagDefault)
    end)
end)

local function getSpinState()
    return getUi("sb_enabled", CONFIG.SpinDefault) == true
end

local function getSafeMoveState()
    return getUi("sb_safe_move", CONFIG.SafeMoveDefault) == true
end

local function getSpinSpeedValue()
    local raw = tonumber(getUi(activeSliderId, CONFIG.SliderDefault))
    if raw == nil then raw = CONFIG.SliderDefault end
    return raw * CONFIG.SpeedMultiplier
end

task.spawn(function()
    while true do
        local spinOn = getSpinState()
        local tagOn = getUi("tts_tag", CONFIG.TagDefault) == true

        if spinOn then
            if not spinbotReady and not isInitializing then
                isInitializing = true
                local ok = initSpinbot()
                if ok then
                    startLoop(getSpinState, getSafeMoveState, getSpinSpeedValue)
                end
                isInitializing = false
            elseif spinbotReady and not loopConnection then
                startLoop(getSpinState, getSafeMoveState, getSpinSpeedValue)
            end
        else
            if spinbotReady or loopConnection or savedAutoRotate ~= nil then
                stopSpinbot()
            end
        end

        local hrp = (LocalPlayer and LocalPlayer.Character) and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") or nil
        updateTag(hrp, tagOn)

        task.wait(CONFIG.TickRate)
    end
end)
```
