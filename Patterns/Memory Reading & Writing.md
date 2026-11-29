---
tags: [matcha, pattern, memory]
---

# Memory Reading & Writing

This is how Matcha scripts read and change game state **directly in Roblox's process memory**. It's the main way an external VM changes things the Instance API won't let you set, such as CFrame, velocity, collision flags, gravity, camera rotation and WalkSpeed.

Related: [[Memory]] · [[huoadf - Memory]] · [[GitBook - Memory Functions]] · [[Memory & GC Editing]] · [[memory]] (26 scripts)

> [!warning] Prerequisites
> - Enable **"unsafe LuaU execution"** in Matcha first, or the `memory_*` functions won't work.
> - A wrong write **crashes Roblox**. Test reads before you write anything.
> - **Offsets change with Roblox updates.** Roblox ships a new client version roughly every week; see [[Lua VM Changelog Timeline]], where each "Updated to the latest version" entry names one. Every offset below is only an example, taken from vault scripts written for some unknown past build.

## The API

```lua
getbase()                         --> address of RobloxPlayerBeta.exe in memory
memory_read(type, address)        --> value          types: int float double byte string uintptr_t
memory_write(type, address, v)    --> nil
inst.Address                      --> address of any Instance you can reach through the API
```

- `int` is a signed 32-bit integer, `byte` is 0–255, and `uintptr_t` is a 64-bit pointer.
- `float`/`double` reinterpret the raw bytes.
- `string` reads until the first non-printable byte.
- Reading an **unmapped address returns 0** instead of erroring, so `0` is your "null pointer / read failed" signal.

## Core technique: Instance → internal object → field

You almost never start from `getbase()`. You start from an **Instance you can find with the API** and follow pointers off its `Address`:

```
Instance.Address ──(+offset)──► pointer to internal object ──(+offset)──► field
  BasePart.Address + 0x148  →  Primitive*   + 0xC0  → CFrame (12 floats)
                                            + 0xF0  → Velocity (3 floats)
                                            + 0x1AE → flags byte (anchored/cancollide/...)
```

(Offsets are from `PEGGLE/CFrameAndFlags`. Verify them against your build.)

### Reading and writing a Vector3

```lua
local function readV3(addr)
    return Vector3.new(memory_read("float", addr), memory_read("float", addr + 4), memory_read("float", addr + 8))
end

local function writeV3(addr, v)
    memory_write("float", addr, v.X)
    memory_write("float", addr + 4, v.Y)
    memory_write("float", addr + 8, v.Z)
end
```

### CFrame layout in memory

The CFrame is 12 consecutive floats: a **3×3 rotation matrix** (`r00 … r22`, 9 floats, `0x00–0x20`) followed by the **position** (`X, Y, Z` at `0x24, 0x28, 0x2C`). To teleport a part, write the 3 position floats. To rotate it, write the 9 rotation floats. `PEGGLE/CFrameAndFlags` has `rotation_from_pitch_yaw_roll` and read/write helpers.

```lua
local OFF = { primitive = 0x148, cframe = 0xC0, velocity = 0xF0 }   -- example values only

local function primitiveOf(part)
    local p = memory_read("uintptr_t", part.Address + OFF.primitive)
    return p ~= 0 and p or nil
end

local function teleport(part, pos)
    local prim = primitiveOf(part); if not prim then return false end
    writeV3(prim + OFF.cframe + 0x24, pos)
    writeV3(prim + OFF.velocity, Vector3.new(0, 0, 0))
    return true
end
```

### Bit flags

Collision, anchoring and query flags are packed into one byte. Read it, set or clear one bit, then write it back. Lua 5.1-style code has no bit operators, so use `bit32.band`/`bit32.bor` (Matcha ships `bit32`). The vault scripts' arithmetic versions are easy to get wrong.

```lua
local FLAGS, CAN_COLLIDE = 0x1AE, 0x8
local function setFlag(prim, bit, on)
    local b = memory_read("byte", prim + FLAGS)
    b = on and bit32.bor(b, bit) or bit32.band(b, bit32.bnot(bit) % 256)
    memory_write("byte", prim + FLAGS, b)
end
```

## Offsets that show up in vault scripts

These are field names and values copied from the scripts so you know **what people target**. Don't trust the numbers on a current build.

| Script | Targets |
|---|---|
| `main (PEGGLE)` | BasePart→Primitive `0x148`, Primitive.CFrame `0xC0`, Velocity `0xF0`, flags `0x1AE` (anchored `0x2`, can_collide `0x8`, can_touch `0x10`, can_query `0x20`) |
| `DW (VantaHacker)` | Primitive `0x178`, Velocity `0xE0`, plus body/link offsets. About 250 reads and writes in total: the biggest memory script in the vault |
| `main (ultravibecoderxtfo)` (Rivals) | Workspace→World `0x400`, World.Gravity `0x22C`, Camera rotation `0xC8` |
| `MemoryExtended (GHDevsCheats)` | A float read/write wrapper library: 28 reads and 28 writes |
| `FireProximityPrompt (VantaHacker)` | The most advanced example here. It walks **Luau VM structures** in memory (TValue tags, `Proto` `0x18`, `Code` `0x28`, `CodeSize` `0xA8`, `Constants` `0x20`), finds the `"InputHoldBegin"` string constant, and **patches a game script's bytecode** so the script triggers the prompt itself. It also edits `PromptHold` `0x108` / `PromptDistance` `0x110`. It's the non-Pro alternative to `fireproximityprompt`. |
| `FFlagLoader* (notdqz)` | Writes FFlag values directly (byte, int and string writes) |
| `Vfly (Aoruen)`, `matcha spinbot`, `proximity (mxciv)` | Small float writes for velocity, rotation and prompt timing |
| AOTR scripts (malachai-build) | Pinned to `version-4ea8e85481e34f46` / `version-f0ea5da9412f4e35` in comments, so they show how to tie offsets to a build |

## Finding and maintaining offsets

1. **Pin the build.** Store the `getrbxversion()` result next to your offsets table and refuse to write when it doesn't match.
2. **Sanity-check reads before writing.** Read a field whose value you already know from the API, for example compare `part.Position` with the CFrame position floats. Only write if they agree.
3. **Probe nearby memory.** A small loop reading floats around a known struct, compared with the API value, finds a moved offset quickly.
4. **Community offset dumps** get published after each Roblox update. They aren't mirrored here because they go stale within days. Find them from the Matcha community and check them with step 2.

## Memory vs. the alternatives

| Goal | Preferred route |
|---|---|
| Change a value in a game's Lua config table (fire rate, cooldown) | **GC editing** (`getgc`/`applygc`), which survives Roblox updates. See [[huoadf - GC modding guide]]. |
| Move or rotate your own character | Memory CFrame/velocity writes, or `PivotTo` (added 11/17/26) |
| Fire a remote, prompt, touch or click | **Pro Hybrid** functions. See [[Matcha Capabilities]] §11. |
| Press a GUI button | `mousemoveabs` to `AbsolutePosition`, then `mouse1click` ([[Input & Keybinds]]) |
