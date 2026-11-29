---
tags: [matcha, pattern, filesystem]
---

# Config Save & Load

Related: [[File system]] · [[config-save]] (60 scripts) · [[json]]

Matcha's file functions work inside the **Matcha workspace folder**. Paths are relative and case-insensitive, and `/` and `\` both work. Only these extensions are allowed: `.txt .lua .luau .json .cfg .dat .ini`.

```lua
local HttpService = game:GetService("HttpService")
local DIR, FILE = "MyScript", "MyScript/config.json"

local defaults = { espEnabled = true, toggleKey = 0x2D, color = { 255, 80, 80 } }

local function load()
    local cfg = {}
    for k, v in pairs(defaults) do cfg[k] = v end
    if isfile(FILE) then
        local ok, data = pcall(function() return HttpService:JSONDecode(readfile(FILE)) end)
        if ok and type(data) == "table" then
            for k, v in pairs(data) do cfg[k] = v end
        end
    end
    return cfg
end

local function save(cfg)
    if not isfolder(DIR) then makefolder(DIR) end
    writefile(FILE, HttpService:JSONEncode(cfg))
end
```

Notes:

- **Store colours as `{r, g, b}`** and rebuild them with `Color3.fromRGB`. `Color3` values don't JSON-encode.
- **Merge with defaults** as shown, so adding a setting doesn't break old config files.
- **Save on change, not every frame.** Debounce with a "dirty" flag in the periodic loop.
- **Use `.dat` for binary data.** The functions are binary-safe, but `base64encode` stops at a `\0` byte.
- `require` **can't** load a file you just wrote with `writefile`. They use different roots.

Ready-made managers in the vault, modelled on Linoria's SaveManager and ThemeManager:

- `SaveManager (GeorgeRoblox)`, `ThemeManager (GeorgeRoblox)`
- `SaveManager (NoctaliaLua)`, `ThemeManager (NoctaliaLua)`
- `SwangySaveManager (YoungSlaves)`, `SwangyThemeManager (YoungSlaves)`
