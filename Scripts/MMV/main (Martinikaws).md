---
title: "main.luau"
repo: "Martinikaws/MMV-ESP-MatchaOnly"
author: "Martinikaws"
source: "https://github.com/Martinikaws/MMV-ESP-MatchaOnly/blob/HEAD/main.luau"
path: "main.luau"
game: "MMV"
category: "MMV"
license: "none (all rights reserved by default)"
lines: 148
features: [esp, teleport]
tags: [matcha, script, esp, teleport]
---

# main.luau

- **Repo:** [[Martinikaws - MMV-ESP-MatchaOnly]] ([GitHub](https://github.com/Martinikaws/MMV-ESP-MatchaOnly/blob/HEAD/main.luau))
- **Game:** [[MMV]]
- **Features:** [[esp]], [[teleport]]
- **License:** none (all rights reserved by default)
- **Size:** 148 lines

## Source

```lua
if _G.Matcha_MM2_ESP_Stop then
    _G.Matcha_MM2_ESP_Stop()
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local lp = Players.LocalPlayer

local POOL = 32
local running = true
local targets = {}
local pool = {}

local COLORS = {
    Murderer = Color3.fromRGB(255, 60, 60),
    Sheriff = Color3.fromRGB(60, 150, 255),
    Innocent = Color3.fromRGB(150, 255, 150)
}

for i = 1, POOL do
    local box = Drawing.new("Square")
    box.Thickness = 1
    box.Filled = false
    box.Visible = false

    local tag = Drawing.new("Text")
    tag.Size = 13
    tag.Center = true
    tag.Outline = true
    tag.Font = 2
    tag.Visible = false

    pool[i] = { box = box, tag = tag }
end

task.spawn(function()
    while running do
        local out = {}
        local myChar = lp and lp.Character
        local myHead = myChar and myChar:FindFirstChild("Head")
        local myPos = myHead and myHead.Position

        local playerList = Players:GetPlayers()
        for _, plr in ipairs(playerList) do
            if plr ~= lp then
                local role = "Innocent"

                local bp = plr:FindFirstChild("Backpack")
                if bp then
                    for _, item in ipairs(bp:GetChildren()) do
                        if item.ClassName == "Tool" then
                            local n = item.Name
                            if n == "Knife" then
                                role = "Murderer"
                                break
                            elseif n == "Gun" or n == "Revolver" then
                                role = "Sheriff"
                            end
                        end
                    end
                end

                local char = plr.Character
                if char then
                    for _, item in ipairs(char:GetChildren()) do
                        if item.ClassName == "Tool" then
                            local n = item.Name
                            if n == "Knife" then
                                role = "Murderer"
                                break
                            elseif n == "Gun" or n == "Revolver" then
                                role = "Sheriff"
                            end
                        end
                    end

                    local head = char:FindFirstChild("Head")
                    local root = char:FindFirstChild("HumanoidRootPart")
                    local hum = char:FindFirstChild("Humanoid")

                    if head and root and (not hum or hum.Health > 0) then
                        local dist = 0
                        if myPos then
                            dist = math.floor((head.Position - myPos).Magnitude)
                        end

                        out[#out + 1] = {
                            name = plr.Name,
                            role = role,
                            dist = dist,
                            head = head,
                            root = root,
                            color = COLORS[role] or COLORS.Innocent
                        }
                    end
                end
            end
        end
        targets = out
        task.wait(0.3)
    end
end)

local conn = RunService.RenderStepped:Connect(function()
    local list = targets
    local n = 0

    for i = 1, #list do
        if n >= POOL then break end
        local t = list[i]

        local top, v1 = WorldToScreen(t.head.Position + Vector3.new(0, 0.7, 0))
        local bot, v2 = WorldToScreen(t.root.Position - Vector3.new(0, 3.2, 0))

        if v1 and v2 then
            n = n + 1
            local e = pool[n]
            local h = bot.Y - top.Y
            local w = h * 0.5

            e.box.Position = Vector2.new(top.X - w * 0.5, top.Y)
            e.box.Size = Vector2.new(w, h)
            e.box.Color = t.color
            e.box.Visible = true

            e.tag.Text = string.format("[%s]\nRole: %s\n[%d]", t.name, t.role, t.dist)
            e.tag.Position = Vector2.new(top.X, top.Y - 36)
            e.tag.Color = t.color
            e.tag.Visible = true
        end
    end

    for i = n + 1, POOL do
        pool[i].box.Visible = false
        pool[i].tag.Visible = false
    end
end)

_G.Matcha_MM2_ESP_Stop = function()
    running = false
    if conn then conn:Disconnect() end
    for i = 1, POOL do
        if pool[i].box then pool[i].box:Remove() end
        if pool[i].tag then pool[i].tag:Remove() end
    end
    _G.Matcha_MM2_ESP_Stop = nil
end
```
