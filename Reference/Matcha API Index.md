---
tags: [matcha, api, reference]
---

# Matcha API Index

Matcha is an **external** LuaVM. It doesn't inject into or hook the Roblox engine. It reads game memory and emulates a *subset* of the Roblox API on top of a Luau-based VM. A script can only read what Matcha exposes, so always check a call against these pages.

Official docs: https://doc.wabisabi.mom/matcha/ (full text at `/matcha/llms-full.txt`)

For the complete, up-to-date list (including Pro Hybrid functions and everything added through 11/17/26), see [[Matcha Capabilities]]. The pages below are the wabisabi docs. Other mirrors are in `Docs/` (see [[Doc Sources]]).

## Pages

| Page | Covers |
|---|---|
| [[Getting started]] | Overview and links |
| [[Globals]] | `loadstring`, `decompile`, `WorldToScreen`, `notify`, `identifyexecutor`, `getscripthash`, `getgamename`, `getscripts`, `getscriptbytecode`, `base64encode/decode`, `GetPingValue`, `tick`, `typeof`, `getfenv/setfenv` |
| [[Console and input]] | `print/warn/error`, `iskeypressed`, `keypress/keyrelease`, `mouse1click`…, `mousemoveabs/rel`, `mousescroll`, `isrbxactive`, `setclipboard`, `setrobloxinput` |
| [[Miscellaneous and scheduler]] | `run_secure`, `setfflag/getfflag`, `require`, `wait`, `spawn`, `task.*` |
| [[Memory]] | `getbase`, `memory_read`, `memory_write` and the memory types |
| [[Garbage collector]] | `getgc`, `setgc`, `applygc` |
| [[File system]] | `writefile`, `readfile`, `appendfile`, `makefolder`, `isfile`, `isfolder`, `listfiles`, `delfile`, `delfolder` |
| [[HTTP]] | `httpget`, `httppost` |
| [[Lua base library]] | Standard Luau globals and how they behave |
| [[Classes]] | The Instance classes and members that are exposed |
| [[Datatypes]] | `Vector3`, `Vector2`, `CFrame`, `Color3` |
| [[Drawing]] | `Drawing.new` types and their properties |

## Cheat sheet

```lua
-- world -> screen
local pos, onScreen = WorldToScreen(part.Position)      -- Vector2, bool

-- drawing
local t = Drawing.new("Text")   -- Square | Line | Circle | Text | Triangle | Image
t.Text, t.Position, t.Color, t.Visible = "hi", Vector2.new(100, 100), Color3.new(1,1,1), true
t:Remove()

-- input (Windows virtual-key codes, NOT Enum.KeyCode values)
if iskeypressed(0x45) then end          -- E
if ismouse1pressed() then end
mousemoverel(dx, dy); mouse1click()
if isrbxactive() then keypress(0x57); wait(0.05); keyrelease(0x57) end

-- loops
game:GetService("RunService").RenderStepped:Connect(function(dt) end)
task.spawn(function() while true do task.wait(0.1) end end)

-- files (workspace-relative; .txt .lua .luau .json .cfg .dat .ini)
writefile("myscript/config.json", game:GetService("HttpService"):JSONEncode(cfg))

-- http (synchronous, never raises; "" on connection failure)
local body = httpget("https://example.com")

-- memory (needs "unsafe LuaU execution" enabled)
local base = getbase(); local v = memory_read("float", base + 0x1234)

-- gc
for _, e in ipairs(getgc("Damage")) do print(e.key, e.value, e.type) end
```

See [[Gotchas & Verified Limits]] for what is missing.
