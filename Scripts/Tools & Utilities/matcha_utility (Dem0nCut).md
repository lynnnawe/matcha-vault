---
title: "matcha_utility.lua"
repo: "Dem0nCut/Matcha-Utility"
author: "Dem0nCut"
source: "https://github.com/Dem0nCut/Matcha-Utility/blob/HEAD/matcha_utility.lua"
path: "matcha_utility.lua"
game: ""
category: "Tools & Utilities"
license: "MIT License"
lines: 979
features: [esp, aimbot, teleport, ui-library, keybinds, config-save, anti-afk, notify, camera]
tags: [matcha, script, esp, aimbot, teleport, ui-library, keybinds, config-save, anti-afk, notify, camera]
---

# matcha_utility.lua

- **Repo:** [[Dem0nCut - Matcha-Utility]] ([GitHub](https://github.com/Dem0nCut/Matcha-Utility/blob/HEAD/matcha_utility.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[aimbot]], [[teleport]], [[ui-library]], [[keybinds]], [[config-save]], [[anti-afk]], [[notify]], [[camera]]
- **License:** MIT License
- **Size:** 979 lines

## Source

```lua
-- Matcha Utility, made by DemonCut

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local TAB_NAME = "Utility"
local FAV_FILE = "MatchaTP/favorites.txt"
local SETTINGS_FILE = "MatchaTP/settings.txt"
local function favLabel(name) return "---- " .. name .. " ----" end

local tweenToken = 0
local tweening = false

local function setStatus(msg)
    pcall(UI.SetValue, "tpc_status", msg)
end

_G.MatchaTPRun = (_G.MatchaTPRun or 0) + 1
local runId = _G.MatchaTPRun
local function isCurrentRun()
    return _G.MatchaTPRun == runId
end

local function toVec(p)
    if p == nil then return nil end
    local ok, x, y, z = pcall(function() return p.X, p.Y, p.Z end)
    if ok and type(x) == "number" and type(y) == "number" and type(z) == "number" then
        return Vector3.new(x, y, z)
    end
    return nil
end

local function read(fn)
    local ok, v = pcall(fn)
    if ok then return toVec(v) end
    return nil
end

local function posOf(inst)
    return read(function() return inst.Position end)
        or read(function() return inst.CFrame.Position end)
end

local function getRoot(player)
    local char = player and player.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function setRootPos(root, pos)
    pcall(function() root.Position = pos end)
    local now = posOf(root)
    if not now or (now - pos).Magnitude > 3 then
        pcall(function() root.CFrame = CFrame.new(pos.X, pos.Y, pos.Z) end)
    end
    pcall(function()
        root.Velocity = Vector3.zero
        root.AssemblyLinearVelocity = Vector3.zero
    end)
end

local function goalOf(anchor)
    local p = anchor()
    if not p then return nil end
    return p + Vector3.new(0, UI.GetValue("tpc_offset") or 3, 0)
end

local function stopTween()
    tweenToken = tweenToken + 1
    tweening = false
end

local lastPos = nil

local function rememberPos()
    if tweening then return end
    local root = getRoot(LocalPlayer)
    local p = root and posOf(root)
    if p then lastPos = p end
end

local function goBack()
    local root = getRoot(LocalPlayer)
    if not root then setStatus("Your character was not found") return end
    if not lastPos then setStatus("Nothing to go back to yet") return end
    stopTween()
    local here = posOf(root)
    setRootPos(root, lastPos)
    lastPos = here
    setStatus("Back to previous position")
end

local function teleportTo(anchor, name)
    rememberPos()
    stopTween()
    local root, goal = getRoot(LocalPlayer), goalOf(anchor)
    if not root then setStatus("Your character was not found") return end
    if not goal then setStatus("Can't read the position of " .. name) return end
    setRootPos(root, goal)
    setStatus("Teleported to " .. name)
end

local function tweenTo(anchor, name)
    rememberPos()
    stopTween()
    local root = getRoot(LocalPlayer)
    local pos = root and posOf(root)
    if not pos then setStatus("Your character was not found") return end

    local token = tweenToken
    tweening = true
    task.spawn(function()
        local last = tick()
        while token == tweenToken and isCurrentRun() do
            task.wait()
            local now = tick()
            local dt = math.min(now - last, 0.1)
            last = now

            local myRoot, goal = getRoot(LocalPlayer), goalOf(anchor)
            if not myRoot or not goal then
                setStatus("Tween cancelled: target or character not found")
                break
            end

            local delta = goal - pos
            local dist = delta.Magnitude
            local step = (UI.GetValue("tpc_speed") or 120) * dt
            if dist <= step then
                setRootPos(myRoot, goal)
                setStatus("Arrived at " .. name)
                break
            end
            pos = pos + delta.Unit * step
            setRootPos(myRoot, pos)
            setStatus("Tweening to " .. name .. ": " .. math.floor(dist) .. " studs")
        end
        if token == tweenToken then tweening = false end
    end)
end

local function orbitTo(anchor, name)
    rememberPos()
    stopTween()
    if not getRoot(LocalPlayer) then setStatus("Your character was not found") return end

    local token = tweenToken
    tweening = true
    setStatus("Orbiting " .. name)
    task.spawn(function()
        local last = tick()
        local angle = 0
        while token == tweenToken and isCurrentRun() do
            task.wait()
            local now = tick()
            local dt = math.min(now - last, 0.1)
            last = now

            local myRoot, center = getRoot(LocalPlayer), goalOf(anchor)
            if not myRoot or not center then
                setStatus("Orbit stopped: target or character not found")
                break
            end

            angle = angle + math.rad(UI.GetValue("tpc_orbit_speed") or 180) * dt
            local radius = UI.GetValue("tpc_orbit_radius") or 8
            setRootPos(myRoot, center + Vector3.new(math.cos(angle) * radius, 0, math.sin(angle) * radius))
        end
        if token == tweenToken then tweening = false end
    end)
end

local function followTo(anchor, name)
    rememberPos()
    stopTween()
    if not getRoot(LocalPlayer) then setStatus("Your character was not found") return end

    local token = tweenToken
    tweening = true
    setStatus("Following " .. name)
    task.spawn(function()
        local back = Vector3.new(0, 0, 1)
        while token == tweenToken and isCurrentRun() do
            task.wait()
            local myRoot = getRoot(LocalPlayer)
            local p, look = anchor()
            if not myRoot or not p then
                setStatus("Follow stopped: target or character not found")
                break
            end

            if look then
                local flat = Vector3.new(look.X, 0, look.Z)
                if flat.Magnitude > 0.01 then back = -flat.Unit end
            end
            local dist = UI.GetValue("tpc_follow_dist") or 5
            local height = UI.GetValue("tpc_offset") or 3
            setRootPos(myRoot, p + back * dist + Vector3.new(0, height, 0))
        end
        if token == tweenToken then tweening = false end
    end)
end

local playerList = {}
local onlineById = {}
local favorites = {}
local selectedId = nil

local function idOf(player)
    return string.format("%.0f", player.UserId)
end

local function loadFavorites()
    favorites = {}
    if not isfile(FAV_FILE) then return end
    local ok, raw = pcall(readfile, FAV_FILE)
    if not ok or type(raw) ~= "string" then return end
    for line in string.gmatch(raw, "[^\r\n]+") do
        local id, name = string.match(line, "^(%d+)|(.+)$")
        if id then favorites[id] = name end
    end
end

local function saveFavorites()
    local lines = {}
    for id, name in pairs(favorites) do
        table.insert(lines, id .. "|" .. name)
    end
    table.sort(lines)
    local ok = pcall(writefile, FAV_FILE, table.concat(lines, "\n"))
    if not ok then setStatus("Error: could not save favorites") end
end

local function sortPlayers()
    table.sort(playerList, function(a, b)
        local fa, fb = favorites[a.id] ~= nil, favorites[b.id] ~= nil
        if fa ~= fb then return fa end
        return string.lower(a.name) < string.lower(b.name)
    end)
end

local function refreshPlayers()
    playerList, onlineById = {}, {}
    local renamed = false
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local entry = { player = p, id = idOf(p), name = p.Name }
            table.insert(playerList, entry)
            onlineById[entry.id] = entry
            if favorites[entry.id] and favorites[entry.id] ~= entry.name then
                favorites[entry.id] = entry.name
                renamed = true
            end
        end
    end
    if renamed then saveFavorites() end
    sortPlayers()
end

local playerCombo = nil
local comboItems = { "(no players)" }
local comboIds = {}

local function syncSelection()
    local ok, idx = pcall(UI.GetValue, "tpc_player")
    if ok and type(idx) == "number" then selectedId = comboIds[idx + 1] end
end

local function rebuildCombo()
    syncSelection()
    comboItems, comboIds = {}, {}
    local keep = 0
    for i, entry in ipairs(playerList) do
        table.insert(comboItems, favorites[entry.id] and favLabel(entry.name) or entry.name)
        table.insert(comboIds, entry.id)
        if entry.id == selectedId then keep = i - 1 end
    end
    if #comboItems == 0 then comboItems = { "(no players)" } end
    if playerCombo then
        pcall(function()
            playerCombo:Clear()
            for _, item in ipairs(comboItems) do playerCombo:Add(item) end
            playerCombo:SetValue(keep)
        end)
    end
    selectedId = comboIds[keep + 1]
end

local favCombo = nil
local favItems = { "(no favorites)" }
local favIds = {}

local function pickedFavorite()
    local ok, idx = pcall(UI.GetValue, "tpc_fav")
    if ok and type(idx) == "number" then return favIds[idx + 1] end
    return nil
end

local function rebuildFavCombo()
    local keepId = pickedFavorite()
    local favs = {}
    for id, name in pairs(favorites) do
        table.insert(favs, { id = id, name = name })
    end
    table.sort(favs, function(a, b)
        local oa, ob = onlineById[a.id] ~= nil, onlineById[b.id] ~= nil
        if oa ~= ob then return oa end
        return string.lower(a.name) < string.lower(b.name)
    end)
    favItems, favIds = {}, {}
    local keep = 0
    for i, fav in ipairs(favs) do
        table.insert(favItems, favLabel(fav.name) .. (onlineById[fav.id] and "" or " (offline)"))
        table.insert(favIds, fav.id)
        if fav.id == keepId then keep = i - 1 end
    end
    if #favItems == 0 then favItems = { "(no favorites)" } end
    if favCombo then
        pcall(function()
            favCombo:Clear()
            for _, item in ipairs(favItems) do favCombo:Add(item) end
            favCombo:SetValue(keep)
        end)
    end
end

local function refreshAll()
    refreshPlayers()
    rebuildCombo()
    rebuildFavCombo()
end

local function toggleFavorite()
    syncSelection()
    local entry = selectedId and onlineById[selectedId]
    if not entry then
        setStatus("Select a player first")
        return
    end
    if favorites[selectedId] then
        favorites[selectedId] = nil
        setStatus(entry.name .. " removed from favorites")
    else
        favorites[selectedId] = entry.name
        setStatus(entry.name .. " added to favorites")
    end
    saveFavorites()
    sortPlayers()
    rebuildCombo()
    rebuildFavCombo()
end

local function removeFavorite()
    local id = pickedFavorite()
    if not id or not favorites[id] then
        setStatus("Pick a favorite first")
        return
    end
    local name = favorites[id]
    favorites[id] = nil
    saveFavorites()
    sortPlayers()
    rebuildCombo()
    rebuildFavCombo()
    setStatus(name .. " removed from favorites")
end

local function anchorFor(entry)
    return function()
        local root = getRoot(entry.player)
        if not root then return nil end
        return posOf(root), read(function() return root.CFrame.LookVector end)
    end, entry.name
end

local function selectedPlayer()
    syncSelection()
    local entry = selectedId and onlineById[selectedId]
    if not entry then
        setStatus("Pick a player first")
        return nil
    end
    return anchorFor(entry)
end

local function selectedFavorite()
    local id = pickedFavorite()
    if not id then
        setStatus("Pick a favorite first")
        return nil
    end
    local entry = onlineById[id]
    if not entry then
        setStatus((favorites[id] or "?") .. " isn't on this server")
        return nil
    end
    return anchorFor(entry)
end

local function splitPath(path)
    local parts, i = {}, 1
    path = string.gsub(path, "^%s+", "")
    path = string.gsub(path, "%s+$", "")
    while i <= #path do
        local name, stop = string.match(path, "^%[%s*[\"'](.-)[\"']%s*%]()", i)
        if not name then
            name, stop = string.match(path, "^%.?([^%.%[]+)()", i)
        end
        if not name then return nil end
        table.insert(parts, name)
        i = stop
    end
    return parts
end

local function resolvePath(path)
    local parts = splitPath(path or "")
    if not parts or #parts == 0 then return nil, "empty path" end

    local current, start = game, 1
    local first = string.lower(parts[1])
    if first == "game" then
        start = 2
    elseif first == "workspace" then
        current, start = workspace, 2
    end

    for i = start, #parts do
        local name = parts[i]
        local child = current:FindFirstChild(name)
        if not child and current == game and string.lower(name) == "workspace" then
            child = workspace
        end
        if not child then return nil, name end
        current = child
    end
    return current
end

local function addressOf(inst)
    local ok, addr = pcall(function() return inst.Address end)
    if not ok then return nil end
    if type(addr) == "string" then addr = tonumber(addr) end
    return addr
end

local resolved = { text = nil, inst = nil }

local SCAN_CHUNK = 300
local addrScan = { text = nil, running = false }

local function startAddressScan(text)
    addrScan.text, addrScan.running = text, true
    local addr = tonumber(text)
    task.spawn(function()
        task.wait()
        local found = nil
        for i, inst in ipairs(workspace:GetDescendants()) do
            if addrScan.text ~= text then return end
            if addressOf(inst) == addr then
                found = inst
                break
            end
            if i % SCAN_CHUNK == 0 then task.wait() end
        end
        addrScan.running = false
        resolved.text, resolved.inst = text, found
        if found then
            setStatus("Found: " .. found.Name .. " (" .. found.ClassName .. ")")
        else
            setStatus("No instance at " .. text .. " in Workspace")
        end
    end)
end

local function resolveTarget(text)
    text = string.gsub(text or "", "^%s*(.-)%s*$", "%1")
    if resolved.text == text and resolved.inst then
        local ok, parent = pcall(function() return resolved.inst.Parent end)
        if ok and parent then return resolved.inst end
    end

    if string.match(text, "^0[xX]%x+$") then
        if addrScan.running and addrScan.text == text then
            return nil, "Still searching for " .. text .. "..."
        end
        startAddressScan(text)
        return nil, "Searching for " .. text .. "..."
    end

    local inst, missing = resolvePath(text)
    resolved.text, resolved.inst = text, inst
    if not inst then return nil, "Not found: \"" .. missing .. "\"" end
    return inst
end

local function sameNameCount(inst)
    local parent = inst.Parent
    if not parent then return 1 end
    local n = 0
    for _, child in ipairs(parent:GetChildren()) do
        if child.Name == inst.Name then n = n + 1 end
    end
    return n
end

local PART_CLASSES = {
    Part = true, MeshPart = true, UnionOperation = true, WedgePart = true,
    CornerWedgePart = true, TrussPart = true, SpawnLocation = true, Seat = true,
    VehicleSeat = true, IntersectOperation = true, NegateOperation = true,
}

local function isPart(inst)
    local ok, class = pcall(function() return inst.ClassName end)
    return ok and PART_CLASSES[class] == true
end

local function findAnchor(inst)
    if isPart(inst) then
        if posOf(inst) then return function() return posOf(inst) end end
        return nil
    end
    local candidates = {}
    local ok, primary = pcall(function() return inst.PrimaryPart end)
    if ok and primary then table.insert(candidates, primary) end
    local hrp = inst:FindFirstChild("HumanoidRootPart")
    if hrp then table.insert(candidates, hrp) end
    for _, part in ipairs(candidates) do
        if posOf(part) then return function() return posOf(part) end end
    end
    for _, d in ipairs(inst:GetDescendants()) do
        if isPart(d) and posOf(d) then
            return function() return posOf(d) end
        end
    end
    return nil
end

local function selectedPath()
    local inst, err = resolveTarget(UI.GetValue("tpc_path"))
    if not inst then setStatus(err) return nil end
    local anchor = findAnchor(inst)
    if not anchor then
        setStatus("Can't read a position for " .. inst.Name .. " (" .. inst.ClassName .. ")")
        return nil
    end
    return anchor, inst.Name
end

local function guarded(fn)
    return function()
        local ok, err = pcall(fn)
        if not ok then setStatus("Error: " .. tostring(err)) end
    end
end

local function action(pick, fn)
    return guarded(function()
        local anchor, name = pick()
        if anchor then fn(anchor, name) end
    end)
end

local function stopMoving()
    if tweening then
        stopTween()
        setStatus("Stopped")
    end
end

local tracers = {}
local drawings = {}

local TRACER_COLORS = {
    { "cyan", Color3.fromRGB(0, 200, 255) },
    { "pink", Color3.fromRGB(255, 80, 200) },
    { "yellow", Color3.fromRGB(255, 220, 0) },
    { "green", Color3.fromRGB(80, 255, 80) },
    { "orange", Color3.fromRGB(255, 140, 0) },
    { "red", Color3.fromRGB(255, 60, 60) },
    { "purple", Color3.fromRGB(170, 110, 255) },
    { "white", Color3.fromRGB(255, 255, 255) },
}

local function newDrawing(class, props)
    local d = Drawing.new(class)
    for k, v in pairs(props) do pcall(function() d[k] = v end) end
    return d
end

local function removeDrawing(id)
    local d = drawings[id]
    if not d then return end
    pcall(function() d:Remove() end)
    drawings[id] = nil
end

local function countTracers()
    local n = 0
    for _ in pairs(tracers) do n = n + 1 end
    return n
end

local function freeColor()
    local used = {}
    for _, c in pairs(tracers) do used[c] = true end
    for i = 1, #TRACER_COLORS do
        if not used[i] then return i end
    end
    return countTracers() % #TRACER_COLORS + 1
end

local function toggleTracer(id, name)
    if not id then
        setStatus("Pick a player first")
        return
    end
    if tracers[id] then
        tracers[id] = nil
        removeDrawing(id)
        setStatus("Tracer off for " .. name .. " (" .. countTracers() .. " active)")
    else
        tracers[id] = freeColor()
        setStatus("Tracer on for " .. name .. ": " .. TRACER_COLORS[tracers[id]][1]
            .. " (" .. countTracers() .. " active)")
    end
end

local function tracerSelectedPlayer()
    syncSelection()
    local entry = selectedId and onlineById[selectedId]
    toggleTracer(selectedId, entry and entry.name or "?")
end

local function tracerSelectedFavorite()
    local id = pickedFavorite()
    toggleTracer(id, id and favorites[id] or "?")
end

local function clearTracers()
    for id in pairs(tracers) do removeDrawing(id) end
    tracers = {}
    setStatus("All tracers removed")
end

local EDGE_MARGIN = 30

local function sub(a, b) return a.X - b.X, a.Y - b.Y, a.Z - b.Z end
local function norm(x, y, z)
    local l = math.sqrt(x * x + y * y + z * z)
    if l < 1e-6 then return nil end
    return x / l, y / l, z / l
end

local function cameraAxes(cam, focus)
    local camPos = read(function() return cam.CFrame.Position end)
    if not camPos then return nil end
    local lx, ly, lz
    if focus then lx, ly, lz = norm(sub(focus, camPos)) end
    if not lx then
        local look = read(function() return cam.CFrame.LookVector end)
        if not look then return nil end
        lx, ly, lz = norm(look.X, look.Y, look.Z)
        if not lx then return nil end
    end
    local rx, ry, rz = norm(-lz, 0, lx)
    if not rx then rx, ry, rz = 1, 0, 0 end
    local ux, uy, uz = ry * lz - rz * ly, rz * lx - rx * lz, rx * ly - ry * lx
    return camPos, { rx, ry, rz }, { ux, uy, uz }
end

local function screenPoint(cam, vp, pos, focus)
    local screen, onScreen = WorldToScreen(pos)
    if onScreen then return screen, true end

    local dx, dy = 0, 1
    pcall(function()
        local camPos, right, up = cameraAxes(cam, focus)
        if not camPos then return end
        local x, y, z = sub(pos, camPos)
        dx = x * right[1] + y * right[2] + z * right[3]
        dy = -(x * up[1] + y * up[2] + z * up[3])
    end)
    local len = math.sqrt(dx * dx + dy * dy)
    if len < 0.001 then dx, dy, len = 0, 1, 1 end
    dx, dy = dx / len, dy / len

    local halfW, halfH = vp.X / 2 - EDGE_MARGIN, vp.Y / 2 - EDGE_MARGIN
    local t = math.min(
        dx ~= 0 and halfW / math.abs(dx) or math.huge,
        dy ~= 0 and halfH / math.abs(dy) or math.huge
    )
    return Vector2.new(vp.X / 2 + dx * t, vp.Y / 2 + dy * t), false
end

local function updateTracers()
    if next(tracers) == nil then return end
    local cam = workspace.CurrentCamera
    local vp = cam and cam.ViewportSize
    if not vp then return end
    local myRoot = getRoot(LocalPlayer)
    local myPos = myRoot and posOf(myRoot)

    local origin = Vector2.new(vp.X / 2, vp.Y)
    if myPos then
        local head, headOnScreen = WorldToScreen(myPos + Vector3.new(0, 3.5, 0))
        if headOnScreen then origin = head end
    end

    for id, color in pairs(tracers) do
        local line = drawings[id]
        if not line then
            line = newDrawing("Line", { Color = TRACER_COLORS[color][2], Thickness = 2, Visible = false })
            drawings[id] = line
        end

        local entry = onlineById[id]
        local root = entry and getRoot(entry.player)
        local pos = root and posOf(root)
        if pos then
            local focus = myPos and (myPos + Vector3.new(0, 1.5, 0))
            line.From = origin
            line.To = screenPoint(cam, vp, pos, focus)
        end
        line.Visible = pos ~= nil
    end
end

local HOTKEYS = {
    { id = "back", label = "Go back", fn = guarded(goBack) },
    { id = "stop", label = "Stop moving", fn = stopMoving },
    { id = "tp_player", label = "TP > player", fn = action(selectedPlayer, teleportTo) },
    { id = "tp_path", label = "TP > path", fn = action(selectedPath, teleportTo) },
    { id = "tracer", label = "Tracer > player", fn = guarded(tracerSelectedPlayer) },
}

local SAVED_WIDGETS = {
    "tpc_speed", "tpc_offset", "tpc_orbit_radius", "tpc_orbit_speed", "tpc_follow_dist",
    "tpc_antiafk", "tpc_afk_mode", "tpc_afk_interval", "tpc_fav_alerts",
}

local saved = {}
local hotkeyWidgets = {}

local function loadSettings()
    saved = {}
    if not isfile(SETTINGS_FILE) then return end
    local ok, raw = pcall(readfile, SETTINGS_FILE)
    if not ok or type(raw) ~= "string" then return end
    for line in string.gmatch(raw, "[^\r\n]+") do
        local k, v = string.match(line, "^([%w_]+)=(.*)$")
        if k then
            if v == "true" then
                saved[k] = true
            elseif v == "false" then
                saved[k] = false
            else
                saved[k] = tonumber(v) or v
            end
        end
    end
end

local function savedOr(id, default)
    local v = saved[id]
    if v == nil or type(v) ~= type(default) then return default end
    return v
end

local function keyToString(key)
    if type(key) == "number" then return tostring(key) end
    local name = key ~= nil and string.match(tostring(key), "([%w_]+)$")
    return name and ("Enum:" .. name) or nil
end

local function keyFromSaved(v)
    if type(v) == "number" then return v end
    local name = type(v) == "string" and string.match(v, "^Enum:([%w_]+)$")
    if name then
        local ok, key = pcall(function() return Enum.KeyCode[name] end)
        if ok and key then return key end
    end
    return 0
end

local function collectSettings()
    local lines = {}
    for _, id in ipairs(SAVED_WIDGETS) do
        local ok, v = pcall(UI.GetValue, id)
        if not ok or v == nil then v = saved[id] end
        if v ~= nil then table.insert(lines, id .. "=" .. tostring(v)) end
    end
    for id, kb in pairs(hotkeyWidgets) do
        local okKey, key = pcall(function() return kb:GetKey() end)
        local keyStr = okKey and keyToString(key)
        if keyStr then table.insert(lines, "hk_key_" .. id .. "=" .. keyStr) end
        local okMode, mode = pcall(function() return kb:GetType() end)
        if okMode and type(mode) == "string" then table.insert(lines, "hk_mode_" .. id .. "=" .. mode) end
    end
    table.sort(lines)
    return table.concat(lines, "\n")
end

local lastSettings = nil

local function saveSettingsIfChanged()
    local data = collectSettings()
    if data == lastSettings then return end
    lastSettings = data
    pcall(writefile, SETTINGS_FILE, data)
end

loadFavorites()
loadSettings()
refreshPlayers()
rebuildCombo()
rebuildFavCombo()

pcall(UI.RemoveTab, TAB_NAME)
UI.AddTab(TAB_NAME, function(tab)
    local list = tab:Section("Players", "Left", { "Server", "Favorites" }, 420)
    if list.page == 0 then
        playerCombo = list:Combo("tpc_player", "Player", comboItems, 0, function(idx)
            selectedId = comboIds[idx + 1]
        end)
        list:Tip("---- name ---- = favorite, favorites are listed first")
        list:Button("Add / remove favorite", guarded(toggleFavorite))
        list:Spacing()
        list:Button("Teleport to player", action(selectedPlayer, teleportTo))
        list:Button("Tween to player", action(selectedPlayer, tweenTo))
        list:Button("Orbit player", action(selectedPlayer, orbitTo))
        list:Button("Follow player", action(selectedPlayer, followTo))
        list:Button("Tracer on / off", guarded(tracerSelectedPlayer))
    else
        favCombo = list:Combo("tpc_fav", "Favorite", favItems, 0)
        list:Tip("Favorites on this server are listed first")
        list:Button("Remove favorite", guarded(removeFavorite))
        list:Spacing()
        list:Button("Teleport to favorite", action(selectedFavorite, teleportTo))
        list:Button("Tween to favorite", action(selectedFavorite, tweenTo))
        list:Button("Orbit favorite", action(selectedFavorite, orbitTo))
        list:Button("Follow favorite", action(selectedFavorite, followTo))
        list:Button("Tracer favorite on / off", guarded(tracerSelectedFavorite))
        list:Spacing()
        list:Toggle("tpc_fav_alerts", "Join / leave alerts", savedOr("tpc_fav_alerts", true))
        list:Tip("Notification when a favorite joins or leaves the server")
    end

    local hk = tab:Section("Hotkeys", "Left")
    for _, h in ipairs(HOTKEYS) do
        hk:Toggle("tpc_hk_" .. h.id, h.label, false)
        hotkeyWidgets[h.id] = hk:Keybind("tpc_hkb_" .. h.id, keyFromSaved(saved["hk_key_" .. h.id]),
            savedOr("hk_mode_" .. h.id, "hold"))
    end
    hk:Tip("Click a key box to bind it (none by default), right-click it to change the mode")

    local afk = tab:Section("Anti-AFK", "Left")
    afk:Toggle("tpc_antiafk", "Enabled", savedOr("tpc_antiafk", false))
    afk:Combo("tpc_afk_mode", "Action", { "Jump", "Mouse jiggle" }, savedOr("tpc_afk_mode", 1))
    afk:SliderInt("tpc_afk_interval", "Every (seconds)", 30, 600, savedOr("tpc_afk_interval", 60))
    afk:Tip("Only acts while Roblox is the active window, so keys never go to another app")

    local path = tab:Section("Path / address", "Right")
    path:InputText("tpc_path", "e.g. game.Workspace.Map or 0x1ED5DA92AF0", "", function(text)
        local inst, err = resolveTarget(text)
        if not inst then
            setStatus(err)
            return
        end
        local msg = "Found: " .. inst.Name .. " (" .. inst.ClassName .. ")"
        local n = sameNameCount(inst)
        if n > 1 and not string.match(text, "0[xX]%x+") then
            msg = msg .. ", " .. n .. " share this path, using the first: paste its address instead"
        end
        setStatus(msg)
    end)
    path:Button("Teleport to path", action(selectedPath, teleportTo))
    path:Button("Tween to path", action(selectedPath, tweenTo))

    local settings = tab:Section("Settings", "Right")
    settings:Button("Back", guarded(goBack))
    settings:Tip("Returns where you were before the last move (press again to undo)")
    settings:Button("Stop tween / orbit / follow", stopMoving)
    settings:Button("Remove all tracers", guarded(clearTracers))
    settings:SliderInt("tpc_speed", "Tween speed (studs/s)", 10, 500, savedOr("tpc_speed", 120))
    settings:SliderInt("tpc_offset", "Height above target", 0, 30, savedOr("tpc_offset", 3))
    settings:SliderInt("tpc_orbit_radius", "Orbit radius (studs)", 2, 50, savedOr("tpc_orbit_radius", 8))
    settings:SliderInt("tpc_orbit_speed", "Orbit speed (deg/s)", 10, 1080, savedOr("tpc_orbit_speed", 180))
    settings:SliderInt("tpc_follow_dist", "Follow distance (studs)", 1, 30, savedOr("tpc_follow_dist", 5))

    local status = tab:Section("Status", "Right")
    status:InputText("tpc_status", "", "Ready")
end)

local function antiAfkPulse()
    if UI.GetValue("tpc_afk_mode") == 1 then
        mousemoverel(1, 0)
        task.wait(0.05)
        mousemoverel(-1, 0)
    else
        keypress(0x20)
        task.wait(0.05)
        keyrelease(0x20)
    end
end

task.spawn(function()
    local lastPulse = tick()
    while isCurrentRun() do
        task.wait(1)
        local due = tick() - lastPulse >= (UI.GetValue("tpc_afk_interval") or 60)
        if UI.GetValue("tpc_antiafk") and due and isrbxactive() then
            lastPulse = tick()
            pcall(antiAfkPulse)
            setStatus("Anti-AFK: input sent")
        end
    end
end)

task.spawn(function()
    local prev = {}
    while isCurrentRun() do
        task.wait()
        for _, h in ipairs(HOTKEYS) do
            local toggleId = "tpc_hk_" .. h.id
            local active = UI.GetValue(toggleId) == true or UI.GetValue("tpc_hkb_" .. h.id) == true
            if active and not prev[h.id] then
                pcall(UI.SetValue, toggleId, false)
                task.spawn(h.fn)
            end
            prev[h.id] = active
        end
    end
end)

local function alert(name, joined)
    if UI.GetValue("tpc_fav_alerts") ~= false then
        notify(name .. (joined and " joined the server" or " left the server"), TAB_NAME, 5)
    end
end

local function checkPlayers()
    local current, changed = {}, false
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer then
            local id = idOf(p)
            current[id] = true
            if not onlineById[id] then
                changed = true
                if favorites[id] then alert(p.Name, true) end
            end
        end
    end
    for id, entry in pairs(onlineById) do
        if not current[id] then
            changed = true
            if favorites[id] then alert(entry.name, false) end
        end
    end
    if changed then refreshAll() end
end

task.spawn(function()
    while isCurrentRun() do
        task.wait(2)
        pcall(checkPlayers)
        pcall(saveSettingsIfChanged)
    end
end)

task.spawn(function()
    while isCurrentRun() do
        task.wait()
        pcall(updateTracers)
    end
    for id in pairs(drawings) do removeDrawing(id) end
end)

notify("\"" .. TAB_NAME .. "\" tab added to the menu.", TAB_NAME, 3)
```
