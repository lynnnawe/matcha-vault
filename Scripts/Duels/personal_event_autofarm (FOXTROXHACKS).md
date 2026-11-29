---
title: "personal_event_autofarm.lua"
repo: "FOXTROXHACKS/Matcha"
author: "FOXTROXHACKS"
source: "https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Duels/personal_event_autofarm.lua"
path: "Duels/personal_event_autofarm.lua"
game: "Duels"
category: "Duels"
license: "none (all rights reserved by default)"
lines: 114
features: [autofarm, teleport, ui-library, keybinds, mouse-input, notify]
tags: [matcha, script, autofarm, teleport, ui-library, keybinds, mouse-input, notify]
---

# personal_event_autofarm.lua

- **Repo:** [[FOXTROXHACKS - Matcha]] ([GitHub](https://github.com/FOXTROXHACKS/Matcha/blob/HEAD/Duels/personal_event_autofarm.lua))
- **Game:** [[Duels]]
- **Features:** [[autofarm]], [[teleport]], [[ui-library]], [[keybinds]], [[mouse-input]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 114 lines

## Source

```lua
local Duels_Autofarm = true
local Auto_TP_Pad = true
local Keybind_Use = true 
local Cooldown_Duels = 0.05

local lastSeenTime = tick()
local PadWaitTime = 3
local PadPath = workspace.PadZones.PadZone5.Pad1.Pad
local player = game:GetService("Players").LocalPlayer
local spawnablesFolder = workspace.SpawnablesClient
local lastPadTP = 0

-- UI Setup
UI.AddTab("Duels", function(tab)
    local sec = tab:Section("Duels Autofarm - V1.5", "Left")
    sec:Text("Settings")
    sec:Toggle("duels_toggle", "Enable AutoFarm", Duels_Autofarm, function(state)
        Duels_Autofarm = state
        notify("Autofarm", (state and "Enabled" or "Disabled"), 2)
    end)
    sec:Toggle("pad_toggle", "Auto TP Pad (5s)", Auto_TP_Pad, function(state)
        Auto_TP_Pad = state
        notify("Pad TP", (state and "Active" or "Inactive"), 2)
    end)
    sec:Toggle("keybind_toggle", "Enable Keybind Use (Insert)", Keybind_Use, function(state)
        Keybind_Use = state
        if not state and iskeypressed(0x2D) then
            keyrelease(0x2D)
        end
    end)
    sec:SliderInt("duels_cooldown", "Collection Delay (ms)", 1, 100, (Cooldown_Duels * 100), function(val)
        Cooldown_Duels = val / 100
    end)
end)
--functions
local function SimClick(posx, posy)
    if mousemoveabs and mouse1click then
        mousemoveabs(posx, posy)
        task.wait(0.5)
        mousemoveabs(posx + 1, posy)
        task.wait(0.5)
        mouse1click()
        print("[LOG] Click ejecutado en: " .. posx .. ", " .. posy)
    else
        warn("Las funciones de mouse no están disponibles en este entorno.")
    end
end
-- Main Loop
task.spawn(function()
    while true do
        task.wait(0.1)
        if not Duels_Autofarm then continue end
        
        local character = player.Character
        local hrp = character and character:FindFirstChild("HumanoidRootPart")
        if not hrp then continue end

        -- 1. Escaneo
        local foundItems = {}
        for _, folder in ipairs(spawnablesFolder:GetChildren()) do
            local cylinder = folder:FindFirstChild("Cylinder")
            if cylinder and cylinder:IsA("BasePart") then
                table.insert(foundItems, cylinder)
            end
        end

        local count = #foundItems
        local isToggled = Keybind_Use

        -- 2. Lógica de Activación (Presionar antes de farmear)
        if count > 0 then
            lastSeenTime = tick()
            if isToggled and not iskeypressed(0x2D) then
                keypress(0x2D)
                task.wait(0.5) -- Espera breve para que el juego registre la tecla antes de mover
            end
            
            -- 3. Proceder con el Farmeo
            for _, item in ipairs(foundItems) do
                if not Duels_Autofarm then break end
                if item.Parent then
                    pcall(function() hrp.CFrame = item.CFrame + Vector3.new(0, 3, 0) end)
                    task.wait(Cooldown_Duels)
                end
            end
            lastPadTP = tick()
        else
            -- 4. Lógica de Liberación (Solo si no hay monedas)
            if isToggled and iskeypressed(0x2D) then
                if (tick() - lastSeenTime) >= 2 then
                    keyrelease(0x2D)
                end
            end

            -- Lógica Pad
            if Auto_TP_Pad and PadPath then
                if (tick() - lastPadTP) >= PadWaitTime then
                    pcall(function() 
						SimClick(1157, 837)
                        hrp.CFrame = PadPath.CFrame + Vector3.new(0, 3, 0) 
                        print("[LOG] TP to Pad, performing UI Click...")
                        
                        -- Ejecutar el click tras el TP
                        SimClick(1652, 473)
						task.wait(1)
						SimClick(1157, 837)
                    end)
                    lastPadTP = tick()
                end
            end
        end
    end
end)
```
