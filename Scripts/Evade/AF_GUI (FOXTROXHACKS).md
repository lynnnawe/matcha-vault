---
title: "AF_GUI.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Evade/AF_GUI.lua"
path: "Evade/AF_GUI.lua"
game: "Evade"
category: "Evade"
license: "none (all rights reserved by default)"
lines: 148
features: [autofarm, teleport, ui-library, notify]
tags: [matcha, script, autofarm, teleport, ui-library, notify]
---

# AF_GUI.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Evade/AF_GUI.lua))
- **Game:** [[Evade]]
- **Features:** [[autofarm]], [[teleport]], [[ui-library]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 148 lines

## Source

```lua
--[[
[+] EVADE AutoFarm GUI v1.2
- Removed NPC Autofarm (there's no NPC to collect atm)
+ Tickets Autofarm (updated for event)
+ SafeZone udpate (you can now disable them even before executing UI)
]]
Full_AutoFarm = true
NPC_AutoFarm = true
if SafeZone == nil then
SafeZone = true
print("safezone nil, toggled true")
end

TP_Cooldown = 0.05
LOGS = false

UI.AddTab("Evade v1.2", function(tab)
    local sec = tab:Section("Autofarm Config", "Left")
    sec:Toggle("full_autofarm", "Tickets AutoFarm", Full_AutoFarm, function(state)
        Full_AutoFarm = state
    end)
        sec:Toggle("npc_toggle", "NPC AutoFarm", NPC_AutoFarm, function(state)
        NPC_AutoFarm= state
    end)
    sec:Toggle("safezone_toggle", "Safe Zone", SafeZone, function(state)
        SafeZone = state
    end)
    sec:SliderInt("tp_cooldown_slider", "TP Cooldown (ms)", 1, 100, 5, function(val)
        TP_Cooldown = val / 100
    end)
    sec:Toggle("logs_toggle", "Position Logs", LOGS, function(state)
        LOGS = state
    end)
end)

local Collect = 0.3 
local ScanCooldown = 0.5
local SafeZoneCD = 0.1 
local TotalTicketsFound = 0

local SafePositions = {
    --Vector3.new(407, 13120, -194),
    Vector3.new(-230, 280, -200),
    Vector3.new(0, 280, 0),
    Vector3.new(230, 280, 200)
    
}

local player = game.Players.LocalPlayer
local esperando = false
local recolectando = false
local lastPosChange = 0
local currentSafePos = SafePositions[1]

print("--- Full AutoFarm LOADED ---")

task.spawn(function()
    while true do
        if not Full_AutoFarm then task.wait(0.5) continue end

        local character = player.Character
        local hrp = character and character:FindFirstChild("HumanoidRootPart")
        --game.Workspace.Effects.Tickets
        --local gameFolder = workspace:FindFirstChild("Game")
        --local effects = gameFolder and gameFolder:FindFirstChild("Effects")
        local effects = workspace:FindFirstChild("Effects")
        local ticketsFolder = effects and effects:FindFirstChild("Tickets")
        local playersFolder = gameFolder and gameFolder:FindFirstChild("Players")

        if hrp then
            local currentTickets = {}
            local NPC = NPC_AutoFarm and playersFolder and playersFolder:FindFirstChild("Glorp Cat")
            local NPCHRP = NPC and NPC:FindFirstChild("HumanoidRootPart")
--game.Workspace.Players.Glorp Cat.HumanoidRootPart
            if not NPCHRP and ticketsFolder then
                local allChildren = ticketsFolder:GetChildren()
                for i = 1, #allChildren do
                    local t = allChildren[i]
                    local mover = t:FindFirstChild("Mover")
                    if mover and mover:IsA("BasePart") then
                        table.insert(currentTickets, mover)
                    end
                end
            end

            if NPCHRP then
                recolectando = true
                esperando = false
                hrp.Position = NPCHRP.Position + Vector3.new(0, 2, 0)
                hrp.Velocity = Vector3.new(0, 0, 0)
            elseif #currentTickets > 0 then
                recolectando = true
                esperando = false
                for _, target in ipairs(currentTickets) do
                    local startTime = tick()
                    while tick() - startTime < Collect do
                        if target and target.Parent and hrp then
                            hrp.Velocity = Vector3.new(0, 0, 0)
                            hrp.Position = target.Position + Vector3.new(0, 1.5, 0)
                            TotalTicketsFound = TotalTicketsFound + 1
                            print("--Found Ticket. [Tickets found so far.. "..TotalTicketsFound.."]")
                            notify("Found Ticket.","Tickets found so far.. "..TotalTicketsFound,2)
                            task.wait(1)
                        else
                            break
                        end
                        task.wait()
                    end
                end
            else
                if SafeZone then
                    if not esperando then
                        esperando = true
                        recolectando = false
                        currentSafePos = SafePositions[math.random(1, #SafePositions)]
                        print("--- No tickets, returning to Fixed Safe Zone...")
                        if LOGS == true then
                            print("Position: "..tostring(currentSafePos))
                        end
                        lastPosChange = tick()
                    end
                    if tick() - lastPosChange >= 3 then
                        currentSafePos = SafePositions[math.random(1, #SafePositions)]
                        if LOGS == true then
                            print("Position: "..tostring(currentSafePos))
                        end
                        lastPosChange = tick()
                    end
                    hrp.Position = currentSafePos
                    hrp.Velocity = Vector3.new(0, 0, 0)
                else
                    esperando = false
                    recolectando = false
                end
            end
        end
        
        local waitTime = SafeZoneCD
        if recolectando then waitTime = ScanCooldown end

        if NPC_AutoFarm and TP_Cooldown then 
             local isTracking = NPC_AutoFarm and player.Character and player.Character:FindFirstChild("HumanoidRootPart")
             if isTracking then waitTime = TP_Cooldown end
        end
        task.wait(waitTime)
    end
end)
```
