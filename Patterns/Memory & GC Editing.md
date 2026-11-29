---
tags: [matcha, pattern, memory]
---

# Memory & GC Editing

Related: [[Memory]] · [[Garbage collector]] · [[memory]] (26 scripts) · [[gc-editing]] (8 scripts)

> For the detailed write-up (pointer chains, CFrame layout, flags, bytecode patching, keeping offsets current), see [[Memory Reading & Writing]]. For the official GC walkthrough, see [[huoadf - GC modding guide]].

The documented Instance API is read-mostly: you can't set `WalkSpeed` or fire remotes. Scripts that change game state either **write process memory** or **edit Lua values in the game's GC heap**.

## Memory (`getbase`, `memory_read`, `memory_write`)

Requires **"unsafe LuaU execution"** to be enabled in Matcha.

```lua
local base = getbase()                          -- RobloxPlayerBeta.exe base address
local v = memory_read("float", someAddr)        -- int | float | double | byte | string | uintptr_t
memory_write("float", someAddr, 50)
```

- `Instance.Address` gives an instance's address. Scripts add hard-coded **offsets** to it, for example Humanoid + offset → WalkSpeed.
- **Offsets change with every Roblox update.** Every memory script in the vault is pinned to the client version it was written for. Look for the offsets table near the top of `MemoryExtended (GHDevsCheats)`, the `Bedwars (rconsoIe2)` script and the AOTR tests.
- Reading unmapped memory returns `0`, not an error. A `string` read stops at the first non-printable byte.

## GC (`getgc`, `setgc`, `applygc`)

```lua
local hits = getgc({ "FireRate", "Recoil" })    -- { {key, value, type, addr}, ... }
for _, h in ipairs(hits) do print(h.key, h.value, h.type) end

local changed = setgc({ Recoil = 0 })           -- rescans the heap: never call in a loop
applygc(hits, "Recoil", 0)                      -- reuse the cached scan instead
```

- Only **same-type** replacements are applied, so a number stays a number.
- Use these for weapon or config tables held in game scripts, such as fire rate, recoil or damage multipliers. Scripts in the vault that use them: `Bedwars (rconsoIe2)`, `main (ultravibecoderxtfo)` (Rivals), `FSSHaxx (zuxity)`, `DW (VantaHacker)`, `tsc_tab (kx5qz)`.

## FFlags

`setfflag`/`getfflag` exist but are documented as incomplete. `getfflag` returns 0. `notdqz/Matcha-FFlag-Loader` shows the loader pattern.
