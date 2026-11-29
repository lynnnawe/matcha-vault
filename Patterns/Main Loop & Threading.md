---
tags: [matcha, pattern, scheduler]
---

# Main Loop & Threading

Related: [[Miscellaneous and scheduler]] · [[Gotchas & Verified Limits]] · [[autofarm]]

Across the vault, `while true do` appears about 700 times, `task.spawn(function` about 325 times and `RenderStepped:Connect` about 35 times. Scripts typically use two layers:

| Layer | Runs | Use for |
|---|---|---|
| `RunService.RenderStepped:Connect(fn)` | every frame | moving drawings, aim smoothing, anything visual |
| `task.spawn(function() while … do … task.wait(n) end end)` | every *n* seconds | scanning `workspace`, state machines, autofarm steps, saving config |

## Rules that come from Matcha's scheduler

- **`task.delay` and `task.defer` never run their callback.** Use `task.spawn(function() wait(t) f() end)`.
- **`task.spawn` doesn't forward arguments.** Write `task.spawn(function() f(a, b) end)`, not `task.spawn(f, a, b)`.
- **`error()` doesn't stop a loop**, so a broken step keeps running. Wrap each step in `pcall` and log the error yourself.
- **There's no `Disconnect` on reload by default.** Store a global kill switch so you can re-run the script without doubling everything up:

```lua
if _G.MyScript and _G.MyScript.stop then pcall(_G.MyScript.stop) end
local S = { running = true, conns = {}, drawings = {} }
_G.MyScript = S

function S.stop()
    S.running = false
    for _, c in ipairs(S.conns) do pcall(function() c:Disconnect() end) end
    for _, d in ipairs(S.drawings) do pcall(function() d:Remove() end) end
end

table.insert(S.conns, game:GetService("RunService").RenderStepped:Connect(function(dt)
    -- per-frame work
end))

task.spawn(function()
    while S.running do
        local ok, err = pcall(function()
            -- periodic work
        end)
        if not ok then warn("[MyScript] " .. tostring(err)) end
        task.wait(0.25)
    end
end)
```

## Autofarm state machines

The bigger autofarms (`malachai-build/aotr-farm`, `malachai-build/matcha-animepiece`, `sinnerk/run-restaurant-matcha`, `adorablewhale/fischhub`) avoid one huge loop body. Instead they keep a `state` field and dispatch on it:

```lua
local state = "find"
while S.running do
    if state == "find" then      state = findTarget() and "approach" or "find"
    elseif state == "approach" then state = approach() and "act" or "find"
    elseif state == "act" then   act(); state = "cooldown"
    elseif state == "cooldown" then task.wait(1); state = "find" end
    task.wait(0.05)
end
```

Each step returns quickly and the loop owns the timing, so a toggle or the kill switch takes effect within one tick.
