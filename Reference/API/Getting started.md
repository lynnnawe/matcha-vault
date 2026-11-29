---
tags: [matcha, api, reference]
source: "https://doc.wabisabi.mom/matcha/"
---

# Getting started

> Mirrored from the official Matcha LuaVM docs: https://doc.wabisabi.mom/matcha/ (fetched 2026-11-29). Check the live page for updates.

This is the documentation for the Matcha LuaVM.

> [!info]
Matcha **is not an executor** — it does not hook any functions in the Roblox engine. Instead it emulates them externally, which makes it completely undetected, but also means it has no direct access to internal Roblox API functions.


## Browse the docs

::: cards
[**Globals** loadstring, identifyexecutor, decompile…](/matcha/functions-globals)

[**Console & input** print, keys, mouse, clipboard](/matcha/functions-console-input)

[**Scheduler & misc** wait, task, run_secure, require](/matcha/functions-misc)

[**Memory** getbase, memory_read / memory_write](/matcha/memory)

[**Garbage collector** getgc / setgc / applygc](/matcha/garbage-collector)

[**Classes** game, Players, RunService…](/matcha/classes)

[**Datatypes** Vector3, CFrame, Color3…](/matcha/datatypes)

[**Drawing** the Drawing API](/matcha/drawing)
:::

## Resources

To understand how the LuaVM works, you first need the basics of Lua(U). For that, visit <https://lua.org>.


---

See also: [[Matcha API Index]] · [[Gotchas & Verified Limits]]
