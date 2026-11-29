---
tags: [matcha, reference, gotchas]
---

# Gotchas & Verified Limits

Matcha **emulates** part of the Roblox API from outside the process, so a lot of normal Roblox and executor code doesn't work. For the full list of what does work, see [[Matcha Capabilities]]. For conflicts between sources, see [[Doc Sources]].

The "used in vault" column counts how many of the 225 scripts mention a call. Many vault scripts were ported from other executors or written by AI, so a high count doesn't mean a call works.

## Behaves differently from Roblox or Lua

| Thing | In Matcha | Source |
|---|---|---|
| `error(msg)` | **Prints and continues.** It doesn't raise. Use `assert(false, msg)` for a catchable error. | all docs |
| `task.defer(f)` / `task.delay(t, f)` | **No-ops**: the callback never runs. Use `task.spawn(function() wait(t) f() end)`. Used in vault: 11 | wabisabi, huoadf |
| `task.spawn(f, ...)` | Doesn't forward extra args, so use a closure | sinnerk |
| `wait` / `task.wait` | Return nothing | sinnerk |
| `tick()` | Monotonic clock, not a Unix time | docs |
| `loadstring(src)` | Always returns a function. A syntax error prints when you *call* it. **Top-level `return` values are dropped**, so hand results back through `_G`. | huoadf FAQ, insui |
| `base64encode(s)` | Stops at the first `\0` | docs |
| `httpget/httppost` | Synchronous and never raise. You get `""` on connection failure. | docs |
| `game:HttpGet` | Sources disagree. Prefer `httpget`. | [[Doc Sources]] |
| `require(path)` | A module root separate from the `writefile` workspace | sinnerk |
| `keypress(code)` | **Windows VK codes.** `Enum.KeyCode.E.Value` (101) is not VK_E (0x45). | docs |
| Injected input | Goes to the focused window, so check `isrbxactive()` | sinnerk |
| `RunService.*` callbacks | Get **only** `deltaTime` (`Stepped` too) | huoadf limitations |
| `Players.PlayerAdded` | Reported unreliable, so poll `GetPlayers()` | sinnerk |
| `setgc` | Rescans the heap on each call. Use `getgc` once, then `applygc`. | GC guide |
| `getfflag` | Incomplete, returns 0 | docs |
| Instance equality | `a == b` works since 08/06/26. Older scripts compare `.Address`. | changelog |

## Not available (or Pro-only)

| Call | Status | Alternative | Used in vault |
|---|---|---|---|
| `Instance.new` | Not available | Draw with `Drawing`, or reuse existing instances | 21 |
| `FireServer` / `InvokeServer` | **Pro Hybrid only** (07/20/26) | Injected input, or memory/bytecode tricks (see [[Memory Reading & Writing]]) | 21 |
| `firetouchinterest`, `fireclickdetector`, `fireproximityprompt` | **Pro Hybrid only** (10/21/26) | Walk or click with injected input | – |
| `Humanoid.WalkSpeed/JumpPower/MoveTo` | Not exposed (only Health/MaxHealth) | Memory writes | 8 |
| `Camera:WorldToViewportPoint` | Not available | `WorldToScreen(v3)` | 5 |
| `Player.CharacterAdded` | Not documented | Poll `player.Character` | 16 |
| `Instance:Destroy` | Not available | Hide or reuse | – |
| `setthreadidentity`, `request`, WebSocket, hookfunction-style APIs | Not available (external VM) | – | – |

## Added later: older docs and scripts may say these are missing

`workspace:Raycast`, `Ray`, `UDim`, `UDim2`, `Camera.CFrame`, `gethwid`, `getrbxversion` (all 07/16/26). `Player.UserId` (07/01/26). `PVInstance:PivotTo/GetPivot`, `queue_on_teleport`, `get_aimbot_target`/`get_triggerbot_target`/`get_silent_aim_target`, `ishybridenabled` (11/17/26). See [[Lua VM Changelog Timeline]].

## Luau-language traps (from sinnerk's tested notes)

- `string.gsub` returns two values. Wrap it, `(s:gsub(a, b))`, when it isn't alone on the right-hand side.
- `#t` on a table with holes is undefined. Keep an explicit count.
- Sort comparators must be strict (`>`, not `>=`).
- Use `%`, not `math.fmod`, to wrap angles.
- Pass `true` as the 4th argument to `string.find` for literal text.
- One chunk can have at most **200 locals**. Big single-file scripts hit this as a "syntax error".
- `s = s .. x` in a loop is O(n²), so use `table.concat`.
- `pairs` order isn't stable.

## Performance

- `workspace:GetDescendants()` is far too slow to call per frame. Cache it and refresh on a timer.
- Reposition drawings every frame, but rescan targets only every 0.25–1 s.
- Call `:Remove()` on Drawing objects you no longer need.
- Memory reads are cheap, but there are a lot of them. A 12-float CFrame read is 12 calls, so read only what you need.
