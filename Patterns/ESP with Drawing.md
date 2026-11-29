---
tags: [matcha, pattern, esp]
---

# ESP with Drawing

Nearly every visual script in the vault is built the same way:

1. **Discover targets** (players, NPCs, items), on a slow timer.
2. **Create one set of Drawing objects per target** and cache them by `Instance.Address`.
3. **Every frame**, project the target with `WorldToScreen` and move or hide its drawings.
4. **Clean up** targets that leave `workspace` by calling `:Remove()` on their drawings.

Related: [[Drawing]] · [[Globals]] (`WorldToScreen`) · [[esp]] (88 scripts) · [[tracers]]

## Minimal player ESP

```lua
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

local cache = {}

local function newLabel()
    local t = Drawing.new("Text")
    t.Center, t.Outline, t.FontSize = true, true, 14
    t.Color = Color3.fromRGB(255, 255, 255)
    t.Visible = false
    return t
end

local function refresh()
    local alive = {}
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local root = plr.Character:FindFirstChild("HumanoidRootPart")
            if root then
                local key = root.Address
                alive[key] = true
                if not cache[key] then
                    cache[key] = { part = root, name = plr.Name, label = newLabel() }
                end
            end
        end
    end
    for key, e in pairs(cache) do
        if not alive[key] then e.label:Remove(); cache[key] = nil end
    end
end

task.spawn(function()
    while true do
        pcall(refresh)
        task.wait(0.5)
    end
end)

RunService.RenderStepped:Connect(function()
    for _, e in pairs(cache) do
        local ok, pos = pcall(function() return e.part.Position end)
        if ok and pos then
            local screen, onScreen = WorldToScreen(pos)
            e.label.Visible = onScreen
            if onScreen then
                e.label.Text = e.name
                e.label.Position = screen
            end
        else
            e.label.Visible = false
        end
    end
end)
```

## Things the vault's scripts do differently

- **Box ESP.** Project the top and bottom of the character, `root.Position ± Vector3.new(0, 3, 0)`, then size a `Square` from the screen-space height, with width ≈ height × 0.6.
- **Distance labels.** `(pos - myRoot.Position).Magnitude` is in studs. Some scripts divide by ~3 to show "metres".
- **Tracers.** A `Line` from the bottom-centre of `workspace.CurrentCamera.ViewportSize` to the target's screen position.
- **Health bars.** `Humanoid.Health / Humanoid.MaxHealth` are the only documented Humanoid members.
- **Text sizing.** The docs list `FontSize` for Text objects, but many scripts in the vault set `.Size`, `.Font = Drawing.Fonts.Monospace` and read `.TextBounds`. Those aren't in the official docs, so check them in game.

## Good examples to read

- `esp (mxciv)`: a small ESPService with a cache keyed by `Address`, name and distance labels (MIT)
- `Polarize` and `insui`: UI libraries that also ship ESP helpers
- `Index/esp.md` lists all 88 ESP scripts, largest first
