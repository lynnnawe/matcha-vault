---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/types-of-scripts"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/types-of-scripts (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Types of Scripts

Roblox has three main script types, each used differently. As an external scripter you need to understand what each script type is and where it runs - it determines what you can access while making a script.

## Overview

  | Script Type  | Run Type  | Can You Access It?
  | `Script`  | Server  | No, it is server-sided.
  | `LocalScript`  | Client  | Yes, readable via the explorer.
  | `ModuleScript`  | Loaded by others  | Yes, readable via the explorer

Note

Though they are readable in the explorer they do need to be decompiled which might make reading the functionality of it a bit more challenging.

## Script (Server-Side)

A **Script** runs entirely on the server. As a client-sided scripter, you will have no access to these scripts and they cannot be decompiled. No direct interaction.

## LocalScript  (Client-Side)

A **LocalScript** runs on the client which is reachable using the Matcha Explorer tab. Due to it running locally you are able to read and learn from their internal structure of the game.

Tip

Finding/Reading LocalScripts or ModuleScripts in Matcha:

- Open the Matcha overlay (Default Insert).
- Press the Explorer tab at the top.
- Navigate through Workspace, LocalPlayer (Inside Players Service), or other services to find a LocalScript.
- Right click a LocalScript and press "Decompile".

## ModuleScript (Shared Logic)

A ModuleScript is a library of sorts which is reusable and can be loaded in Roblox using `require()`.

Note

When using Matcha, you cannot use `require()` as within the Matcha API require is used to load additional Lua scripts. It is not the same function as seen in the Roblox API.

ModuleScripts are shared logic and due to that the ModuleScript is still sent to your machine which means you can decompile and read the functionality of the script through explorer.

## Summary

- **Server Scripts** are out of reach from you as a scripter. They do not interact locally.
- **LocalScripts** run client-sided and can be reached via the explorer within Matcha.
- **ModuleScripts** can be read and decompiled through explorer within Matcha but **CANNOT** be called with `require()` inside of Matcha LuaVM.
