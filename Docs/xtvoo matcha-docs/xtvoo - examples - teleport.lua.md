---
tags: [matcha, docs, code]
source: "https://github.com/xtvoo/matcha-docs/blob/HEAD/examples/teleport.lua"
origin: "xtvoo/matcha-docs"
fetched: 2026-11-29
---

> Source: https://github.com/xtvoo/matcha-docs/blob/HEAD/examples/teleport.lua (xtvoo/matcha-docs, fetched 2026-11-29)

# xtvoo - examples - teleport.lua

```lua
-- Teleport Example
-- NOTE: 'CFrame' global may be nil in this environment.
-- Use 'Position' property of HumanoidRootPart instead.

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local root = char:WaitForChild("HumanoidRootPart")

-- offset: Vector3 (x, y, z)
local function teleport(x, y, z)
    if root then
        local current = root.Position
        local target = Vector3.new(current.X + x, current.Y + y, current.Z + z)
        root.Position = target
        print("Teleported to: " .. tostring(target))
    end
end

-- Example: Teleport 50 studs up
teleport(0, 50, 0)
```
