---
title: "register.lua"
repo: "PEGGLE/utility-register"
author: "PEGGLE"
source: "https://github.com/PEGGLE/utility-register/blob/HEAD/register.lua"
path: "register.lua"
game: ""
category: "Tools & Utilities"
license: "none (all rights reserved by default)"
lines: 53
features: []
tags: [matcha, script]
---

# register.lua

- **Repo:** [[PEGGLE - utility-register]] ([GitHub](https://github.com/PEGGLE/utility-register/blob/HEAD/register.lua))
- **Game:** universal / not game-specific
- **Features:** -
- **License:** none (all rights reserved by default)
- **Size:** 53 lines

## Source

```lua
local RunService = game:GetService("RunService")

_G.utility = {
    _update_queue = {},
    _paint_queue = {},
    _slow_queue = {},

    _connected = false,

    register = function(event_name: string, fn: (...any) -> ())
        if event_name == "onUpdate" then
            table.insert(utility._update_queue, fn)
        elseif event_name == "onSlowUpdate" then
            table.insert(utility._slow_queue, fn)
        elseif event_name == "onPaint" then
            table.insert(utility._paint_queue, fn)
        else
            warn("Unknown event_name: " .. event_name)
            return
        end

        if not utility._connected then
            utility._connected = true

            local last_update = 0
            local last_slow = 0

            RunService.RenderStepped:Connect(function(dt)
                last_update = last_update + dt
                last_slow = last_slow + dt

                if last_update >= 0.2 then
                    last_update = 0
                    for _, callback in ipairs(utility._update_queue) do
                        callback(dt)
                    end
                end

                if last_slow >= 1 then
                    last_slow = 0
                    for _, callback in ipairs(utility._slow_queue) do
                        callback(dt)
                    end
                end

                for _, callback in ipairs(utility._paint_queue) do
                    callback(dt)
                end
            end)
        end
    end,
}
```
