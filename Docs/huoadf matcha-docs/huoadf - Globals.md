---
tags: [matcha, docs, mirror]
source: "https://huoadf.github.io/matcha-docs/functions-globals/"
origin: "huoadf/matcha-docs community mirror"
fetched: 2026-11-29
---

> Source: https://huoadf.github.io/matcha-docs/functions-globals/ (huoadf/matcha-docs community mirror, fetched 2026-11-29)

## loadstring / load

```lua
function loadstring(chunk: string, chunkname: string?): function
function load(chunk: string, chunkname: string?): function
```

Compiles `chunk` into a callable function (`load` is equivalent for string chunks).

> [!warning]
Two Matcha-specific differences: a syntax error still returns a function (the error only prints when the function is called — never `nil` + message, so it isn't catchable), and a chunk's top-level `return` values are dropped (`loadstring("return 5")()` yields nothing — pass results out via globals).


## decompile

```lua
function decompile(script: Instance): string
```

Returns the decompiled source of `script` (a `LocalScript`, `ModuleScript`, or `Script`) as a string. If decompilation fails, an error message is printed to the console.

> [!info]
**Fixed (Nov 11 2026):** Decompiler has been fixed in the latest version.


## WorldToScreen

```lua
function WorldToScreen(position: Vector3): (Vector2, boolean)
```

Projects a 3D world `position` into 2D screen space. Returns the screen position in **pixels** (top-left origin) and a boolean that is `true` when the point is on screen; off screen or behind the camera returns `(0, 0)` and `false`.

```lua
local pos, onScreen = WorldToScreen(part.Position)
if onScreen then
    -- pos.X, pos.Y are valid pixel coordinates
end
```

## notify

```lua
function notify(message: string, title: string, duration: number)
```

Shows a Matcha notification with the given message, title, and duration (seconds). Returns nothing.

## identifyexecutor

```lua
function identifyexecutor(): (string, string)
```

Returns **two** strings — the executor name (`"Matcha"`) and its version (e.g. `"1.0.0"`).

## getscripthash

```lua
function getscripthash(script: Instance): string
```

Returns the FNV-1a 64-bit hash of `script`'s bytecode, as a decimal string (e.g. `"9950850631277792934"`).

## getgamename

```lua
function getgamename(): string
```

Returns the name of the current place (e.g. `"Baseplate"`). This is the place title, distinct from `game.Name`.

## getscripts

```lua
function getscripts(): { Instance }
```

Returns an array of every loaded script instance (`LocalScript`, `ModuleScript`, `Script`) — a large list on a real place.

## getscriptbytecode

```lua
function getscriptbytecode(script: Instance): string
```

Returns the raw compiled bytecode of `script` as a binary string.

## base64encode

```lua
function base64encode(data: string): string
```

Encodes `data` to a standard Base64 string.

> [!warning]
`data` is treated as null-terminated: encoding **stops at the first `\0` byte** (`base64encode("a\0b")` encodes only `"a"`). Base64 here is therefore not safe for arbitrary binary that may contain null bytes.


## base64decode

```lua
function base64decode(data: string): string
```

Decodes a Base64 string back to the original bytes. `base64decode("")` returns `""`.

## GetPingValue

```lua
function GetPingValue(): number
```

Returns the current ping value (latency to the server) in milliseconds.

## tick

```lua
function tick(): number
```

Returns a high-precision time in seconds, advancing in real time. It's a **monotonic clock**, not a Unix timestamp like Roblox's `tick` — use it for measuring elapsed time.

## typeof

```lua
function typeof(value: any): string
```

Like `type`, but returns the specific name for Roblox datatypes and objects (`Vector3`, `CFrame`, `Instance`, `Drawing`, …) instead of `userdata`.

## getfenv

```lua
function getfenv(target: function | number): table
```

Returns an environment table. With no argument, `0`, or `1`, it returns the global environment (`_G`). Passing a function returns that function's environment (which differs from `_G` only if it was changed with `setfenv`).

## setfenv

```lua
function setfenv(f: function, env: table): function
```

Sets the environment of function `f` to `env` and returns `f`. Global lookups inside `f` are then resolved from `env` instead of `_G`.

```lua
local sandbox = { print = print }
setfenv(f, sandbox) -- f now only sees `sandbox` as its globals
```


## getrbxversion

```lua
function getrbxversion(): string
```

Returns the current Roblox client version (e.g. `"0.635.0.6350567"`).


## gethwid

```lua
function gethwid(): string
```

Returns the unique hardware identifier (HWID) of the current machine.

## firetouchinterest ::pro::

```lua
function firetouchinterest(origin_part: BasePart, target_part: BasePart, state: number)
```

Fires a touch interest event between two `BasePart` instances.

- **`origin_part`**: The source `BasePart` transmitting the touch (e.g. `LocalPlayer.Character.HumanoidRootPart`).
- **`target_part`**: The target `BasePart` that contains the `TouchTransmitter` / `.Touched` connection.
- **`state`**: `0` for **Touch** (`Touched`), `1` for **Untouch** (`TouchEnded`).

```lua
local player = game.Players.LocalPlayer
local hrp = player.Character.HumanoidRootPart
local coin = workspace.Coin

-- Simulate touch
firetouchinterest(hrp, coin, 0)
task.wait()
-- Simulate untouch
firetouchinterest(hrp, coin, 1)
```

---

## fireclickdetector ::pro::

```lua
function fireclickdetector(clickDetector: ClickDetector, distance: number?, event: string?)
```

Fires a `ClickDetector` interaction from any distance.

- **`clickDetector`**: The target `ClickDetector` instance.
- **`distance`** *(optional)*: Distance from player in studs (defaults to `0.0`). Setting `0.0` bypasses `MaxActivationDistance`.
- **`event`** *(optional)*: The event type to trigger (defaults to `"MouseClick"`).
  - Valid events: `"MouseClick"`, `"RightMouseClick"`, `"MouseHoverEnter"`, `"MouseHoverLeave"`.

```lua
local cd = workspace.Button.ClickDetector

-- Standard left click from 0 studs distance
fireclickdetector(cd)

-- Right click
fireclickdetector(cd, 0.0, "RightMouseClick")

-- Hover enter / leave
fireclickdetector(cd, 0.0, "MouseHoverEnter")
fireclickdetector(cd, 0.0, "MouseHoverLeave")
```

---

## fireproximityprompt ::pro::

```lua
function fireproximityprompt(prompt: ProximityPrompt)
```

Instantly triggers and completes a `ProximityPrompt` interaction without requiring the player to wait for the hold duration or be within activation distance.

- **`prompt`**: The `ProximityPrompt` instance to fire.

```lua
local doorPrompt = workspace.Door.ProximityPrompt
fireproximityprompt(doorPrompt)
```

---

## queue_on_teleport / queueonteleport

```lua
function queue_on_teleport(source: string)
function queueonteleport(source: string)
```

Queues Lua script `source` to be automatically executed whenever the player teleports to a new server or place.

```lua
queue_on_teleport([[print("Hello World from queued teleport!")]])
```

---

## get_aimbot_target

```lua
function get_aimbot_target(): Instance?
```

Returns the `Instance` (typically the target player character or aim part) currently locked onto or selected by Matcha's internal Aimbot, or `nil` if no target is active.

```lua
local target = get_aimbot_target()
if target then
    print("Aimbot target:", target:GetFullName())
end
```

---

## get_triggerbot_target

```lua
function get_triggerbot_target(): Instance?
```

Returns the `Instance` currently evaluated under the crosshair/cursor by Matcha's Triggerbot, or `nil` if none.

```lua
local target = get_triggerbot_target()
if target then
    print("Triggerbot target:", target.Name)
end
```

---

## get_silent_aim_target

```lua
function get_silent_aim_target(): Instance?
```

Returns the `Instance` currently targeted by Matcha's Silent Aim system, or `nil` if no target is acquired.

```lua
local target = get_silent_aim_target()
if target then
    print("Silent aim target:", target:GetFullName())
end
```

---

## ishybridenabled

```lua
function ishybridenabled(): boolean
```

Returns `true` if Matcha is running with **Hybrid Mode** (Pro) enabled, allowing remote interaction and hybrid functions (`FireServer`, `InvokeServer`, `firetouchinterest`, etc.), or `false` otherwise.

```lua
if ishybridenabled() then
    print("Hybrid Mode active - Remote interactions ready")
else
    print("Standard external VM mode")
end
```
