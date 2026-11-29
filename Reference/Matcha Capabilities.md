---
tags: [matcha, reference, capabilities]
---

# Matcha Capabilities

Everything Matcha's Lua VM is documented as able to do, gathered from **all** the doc sources in [[Doc Sources]] and the official changelog ([[Lua VM Changelog Timeline]]).

**Tier key:** **B** means every buyer has it. **Pro** is the Pro tier, where "Hybrid mode" lives. **Unsafe** means you must allow "unsafe LuaU execution" in Matcha first. **Added** is the changelog date, where there is one (MM/DD/YY).

> [!info] What kind of tool Matcha is
> Matcha is an external LuaVM. It reads and writes the Roblox process's memory from outside and rebuilds a subset of the Roblox API on top of that. It doesn't hook engine functions. Because of this:
> - **Reading** game state works well (instances, properties, positions, GUI text, attributes, GC values).
> - **Changing** state goes through **memory writes**, **GC edits** or **OS-level input**.
> - Server-side actions (remotes, touches, prompts, clicks) only exist in **Pro Hybrid mode**.

## 1. Script loading & introspection

| Function | Tier | Notes |
|---|---|---|
| `loadstring(src, name?)` / `load` | B | Always returns a function, even on a syntax error. Top-level `return` values are **dropped**, so pass results out through `_G`. |
| `require(path)` | B | `.lua`/`.luau` files from a module root that's separate from the `writefile` workspace |
| `run_secure(b64)` / `create_run_secure(src)` | B | Protected payloads, used for obfuscated script distribution. `create_run_secure` appears only in the xtvoo docs. |
| `decompile(script)` | B | Returns LocalScript/ModuleScript source. The changelog shows many decompiler fixes. |
| `getscripts()` | B | Every loaded script instance |
| `getscriptbytecode(script)` | B | Raw bytecode string |
| `getscripthash(script)` | B | FNV-1a 64-bit hash of the bytecode |
| `getfenv` / `setfenv` | B | |
| `queue_on_teleport(src)` / `queueonteleport` | B | Runs source after a teleport. Added 11/17/26. |
| `identifyexecutor()` | B | Returns `"Matcha"` and the version |
| `getgamename()` (`getgetname` in older docs) | B | Place name |
| `getrbxversion()` | B | Roblox client version string. Added 07/16/26. |
| `gethwid()` | B | Added 07/16/26. Older docs say it doesn't exist. |
| `ishybridenabled()` | B | Whether Pro Hybrid mode is on. Added 11/17/26. |

## 2. Reading the game (Instance API)

Supported classes: **Instance, DataModel, Workspace, BasePart, MeshPart, Model, PVInstance, Camera, Humanoid, Players, Player, Mouse, UserInputService, RunService, HttpService, ValueBase, GuiObject, TextLabel**, plus **Lighting** (`ClockTime`, `Ambient`, `ExposureCompensation`, … per huoadf).

| Member | Notes |
|---|---|
| `Name`, `ClassName`, `Parent`, `Address` | `Address` is the instance's memory address, which you need for [[Memory Reading & Writing]] |
| `FindFirstChild`, `FindFirstChildOfClass`, `FindFirstChildWhichIsA`, `WaitForChild`, `GetChildren`, `GetDescendants`, `IsA` (fixed 11/17/26), `IsDescendantOf`, `GetFullName` | |
| `GetAttribute(s)` / `SetAttribute` | Fixed 06/19/26 and 08/06/26 |
| `inst == inst2` | Works since 08/06/26, so you no longer need to compare `.Address` |
| `BasePart.Position/Size/Color/Transparency/Velocity/AssemblyLinearVelocity/CanCollide` | Many scripts also use `.CFrame` |
| `PVInstance:GetPivot()` / `:PivotTo(cf)` | Added 11/17/26 |
| `Camera.CFrame` (added 07/16/26), `ViewportSize`, `FieldOfView`, `Position`, `lookAt(at, target)` | |
| `Humanoid.Health/MaxHealth` | The only documented Humanoid members |
| `Players.LocalPlayer/GetPlayers()/PlayerAdded/PlayerRemoving` | Players events have been called unreliable. Polling is safer. |
| `Player.Character/Team/UserId` (UserId added 07/01/26) `/GetMouse()` | |
| `Mouse.X/Y` | |
| `GuiObject.AbsolutePosition/AbsoluteSize`, `TextLabel.Text` | Reads in-game GUI, for example to click buttons |
| `MeshPart.MeshId/TextureId`, `ValueBase.Value` | |
| `DataModel.PlaceId/GameId/JobId/GetService/IsLoaded` | |
| `workspace:Raycast(origin, dir, params?)` | Added 07/16/26, fixed 10/23/26 |
| `RunService.RenderStepped/Heartbeat/Stepped` | Callbacks get **only** `deltaTime` |
| `UserInputService.InputBegan/InputEnded` | |

## 3. Datatypes

`Vector3`, `Vector2`, `CFrame` (with full method support since 04/02/26: `Lerp`, `Inverse`, `ToObjectSpace`-style point and vector helpers, `ToEulerAnglesXYZ`, `ToOrientation`, `fromOrientation`, `GetComponents`, `LookVector/RightVector/UpVector`), `Color3` (`new`, `fromRGB`, `fromHSV`, `fromHex`), and `Ray`, `UDim`, `UDim2` (native since 07/16/26). Plus `Enum.KeyCode`. See [[Datatypes]] and [[huoadf - Datatypes]].

## 4. Drawing (overlay)

`Drawing.new("Square" | "Line" | "Circle" | "Text" | "Triangle" | "Image")` and `:Remove()`. Properties are covered on [[Drawing]] and [[huoadf - Drawing]]. Fonts are listed on [[GitBook - Fonts]], with `Drawing.Fonts.ProximaSoftBold` added 07/16/26. Drawings render **behind** Matcha's own menu (since 02/13/26). Helpers in the huoadf docs: `createDrawing`, `createBox`, `addESP`/`removeESP` (see that page).

## 5. Matcha menu integration (UI binding)

`UI.AddTab(name, fn)`, `UI.RemoveTab`, `UI.GetValue(id)` and `UI.SetValue(id, v)`. Tabs hold Sections, and Sections hold `Toggle`, `SliderInt`, `SliderFloat`, `Keybind`, `ColorPicker`, `Button`, `InputText` and so on. These widgets render **inside Matcha's own menu**, so you don't need a Drawing-based UI. The changelog says "Support UI integration with lua" was added 03/18/26. Full docs: [[huoadf - UI Binding (Menu Binding)]]. sinnerk's notes (Oct 2026) say `UI.*` doesn't exist, so test it on your build.

## 6. Input (OS level)

`iskeypressed(vk)`, `keypress`/`keyrelease`, `ismouse1pressed`/`ismouse2pressed`, `mouse1press/release/click`, `mouse2press/release/click`, `mousemoveabs(x, y)`, `mousemoverel(dx, dy)`, `mousescroll(n)`, `isrbxactive()`, `setrobloxinput(bool)`, `setclipboard(s)`. All of them use Windows VK codes. See [[Input & Keybinds]].

## 7. Memory (Unsafe)

`getbase()`, `memory_read(type, addr)`, `memory_write(type, addr, value)`, with types `int`, `float`, `double`, `byte`, `string` and `uintptr_t`. Reading unmapped memory returns 0. Full technique write-up: [[Memory Reading & Writing]].

## 8. Garbage collector

`getgc(name | {names})` returns `{key, value, type, addr}` entries. `setgc(k, v)` / `setgc({…})` scan on every call. `applygc(cache, k, v)` reuses a scan and is fast. Tables have been supported since 06/10/26. Guide: [[huoadf - GC modding guide]], and also [[Memory & GC Editing]].

## 9. Files & HTTP

- **Files:** `writefile`, `readfile`, `appendfile`, `makefolder`, `isfile`, `isfolder`, `listfiles`, `delfile`, `delfolder`. Extensions allowed: `.txt .lua .luau .json .cfg .dat .ini`.
- **HTTP:** `httpget(url, headers?)`, `httppost(url, body, contentType?, headers?)`, plus `game:HttpGet`/`HttpPost`. Headers are supported (04/02/26). The calls are synchronous and never raise.
- **Doc conflict:** the huoadf "VM limitations" page says `game:HttpGet` isn't hooked and tells you to use `httpget`. The GitBook, the MCP bridge and 67 vault scripts use `game:HttpGet`. Use `httpget` to be safe.

## 10. Scheduler & misc

`wait`, `spawn`, `task.spawn`, `task.wait`, `tick()` (monotonic), `GetPingValue()`, `notify(msg, title, secs)`, `setfflag`/`getfflag` (incomplete), `print`/`printl`/`warn`/`error`/`errorl`, and the libraries `bit32`, `buffer`, `utf8`, `vector` and `debug` (from the xtvoo docs). `task.delay` and `task.defer` are **no-ops**.

## 11. Pro: Hybrid mode (server interaction)

| Function | Added |
|---|---|
| `RemoteEvent:FireServer(...)` | 07/20/26 |
| `RemoteFunction:InvokeServer(...)` / `InvokeFunction` | 07/20/26, fixed 09/11/26 |
| Remote Spy (menu feature) | fixed 10/21/26 |
| `firetouchinterest(part, target, 0/1)` | 10/21/26 |
| `fireclickdetector(cd, distance?, event?)` | 10/21/26 |
| `fireproximityprompt(prompt)` | 10/21/26 |
| Native MCP server for AI agents (`http://127.0.0.1:8765/mcp`) | Pro feature, per FAQ |

## 12. Hooks into Matcha's built-in features

`get_aimbot_target()`, `get_triggerbot_target()` and `get_silent_aim_target()` (added 11/17/26) return the Instance that Matcha's built-in aimbot, triggerbot or silent aim is targeting. Scripts can draw it or act on it.

## Built-in (non-Lua) features worth knowing

The changelog also covers features in Matcha's own menu: ESP and visuals, aimbot/silent aim/triggerbot (with hitchance), desync (client-side and Pro server-side), memory aim, waypoints, a script hub, autoexec, a script viewer and a decompiler, hotkeys, a music overlay and themes. Scripts don't need to reimplement these. The `get_*_target` functions are the bridge between them and Lua.
