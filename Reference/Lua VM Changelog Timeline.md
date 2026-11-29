---
tags: [matcha, reference, changelog]
---

# Lua VM Changelog Timeline

Lua-relevant lines pulled from the official Matcha changelog (mirrored in full at [[huoadf - Changelogs]]), newest first. Use it to tell whether a function exists on a given build: older docs and scripts often predate these additions.

Dates are MM/DD/YY.

## 11/17/26 15:48:00
- Waypoint list: search bar, mouse-wheel scrolling, and sorting by name or date
- Fixed `Instance:IsA(string: class) : boolean`
- Added `PVInstance:PivotTo(CFrame: cframe) : nil`
- Added `PVInstance:GetPivot() : CFrame?`
- Added `queue_on_teleport(string: source) : nil` / `queueonteleport(string: source) : nil`
- Added `get_aimbot_target() : instance?`
- Added `get_triggerbot_target() : instance?`
- Added `get_silent_aim_target() : instance?`
- Added `ishybridenabled() : boolean`

## 11/11/26 20:22:00
- Fixed Decompiler

## 10/23/26 18:02:00
- Fixed Raycast

## 10/21/26 21:29:00
- Added `firetouchinterest(origin_part, target_part, state)`, state: `0 = Touch` `1 = Untouch`
- Added `fireclickdetector(clickDetector, distance, event)`, event: `MouseClick` `RightMouseClick` `MouseHoverEnter` `MouseHoverLeave`
  - Default `distance = 0.0` and `event = "MouseClick"`
- Added `fireproximityprompt(prompt)`
- Fixed `RemoteFunction` in Remote Spy

## 10/03/26 18:13:00
- Decompiler is fixed (no restart/update is needed to use the fixed ver)

## 09/22/26 17:03:00
- Some features might be bugged and required to run loader update to get the latest update

## 09/22/26 04:31:00
- Fixed `RemoteFunction` in Remote Spy

## 09/18/26 13:05:00
- Fixed Decompiler

## 09/13/26 23:03:00
- Incoming more Hybrid features into Pro soon:

## 09/11/26 19:10:00
- Fixed Unsafe Lua Prompt & Hybrid Prompt

## 08/06/26 10:25:38
- Fixed Decompiler

## 08/06/26 00:20:26
- Comparing instance no longer needs .Address

## 07/28/26 23:20:41
- Redesigned Lua VM design

## 07/20/26 07:18:54
- Added FireServer & InvokeFunction (Hybrid)

## 07/16/26 23:29:22
- Added workspace:Raycast
- Native Ray, UDim and UDim2
- Added getrbxversion
- Added gethwid
- Added Camera.CFrame
- Added Drawing.Fonts.ProximaSoftBold

## 07/01/26 20:15:09
- Added Memory Aim (Works with smoothness)
- Added Player.UserId

## 07/01/26 17:23:50
- Added Memory Aim (Works with smoothness)
- Added Player.UserId

## 06/25/26 20:05:40
- Fixed Desync for Client Sided

## 06/19/26 13:33:07
- Fixed GetAttributes, SetAttributes, GetAttribute
---

## 06/15/26 12:03:41
- Fixed Raycast (This will improve visible check) (Later on of the update i will add full support)
- Optimized Lua UI Binding

## 06/10/26 04:23:16
- Fixed Decompiler (On-Testing)
- Improved the speed of getgc/setgc
- Added tables into getgc/setgc
- Fixed RunService/getgc/setgc in run_secure

## 06/07/26 07:58:52
- Added getgc/setgc (partially) but yes it will work

## 04/30/26 01:12:42
- Fixed serversided desync

## 04/08/26 11:37:53
- Added back serversided desync (Pro version)

## 04/02/26 21:26:29
- Added Unsafe Lua Prompt
- Vector3 (implemented full support)
- CFrame (implemented full support)
- Drawing.Image
- RunService (RenderStepped, Heartbeat, Stepped)
- game:HttpPost()
- Headers support for HttpGet / HttpPost
- GetPingValue()
- run_secure security increased

## 04/02/26 13:27:37
- Added Unsafe Lua Prompt

## 04/02/26 10:53:03
- Vector3 (implemented full support)
- CFrame (implemented full support)
- Drawing.Image
- RunService (RenderStepped, Heartbeat, Stepped)
- game:HttpPost()
- Headers support for HttpGet / HttpPost
- GetPingValue()
- run_secure security increased

## 03/18/26 18:18:43
- Support UI integration with lua
- Updated to the latest version

## 03/12/26 18:32:26
- Topbar, Executor (LuaU), Script Viewer, Hotkeys, Script Hub, and Watermark have all been redesigned

## 02/19/26 22:30:03
- Raycast cache stays when you tab out
- Thread refresh no longer leaks memory

## 02/13/26 22:24:44
- LuaU performance is now x10 (ui has no delay), (auto parry has no delay), (read/write memory no delay) (tested)
- LuaU drawing is now render behind matcha's ui
- LuaU restart should be stablized
- Added tick() to LuaU
- LuaU memory allocation is now bigger
- Added Interrupt callback on LuaU

## 02/01/26 18:07:24
- Removed Serversided desync from Beta temporary

## 01/30/26 11:32:51
- Major optimization on Matcha (CPU & Memory)
- Fixed Memory Leak
- Fixed Lua VM (task library, more)

## 01/29/26 20:52:21
- Mr. David Bazooka broke Desync again
- Fixed most memory leak

## 01/22/26 14:07:37
- Fixed remove walk animation on desync

## 01/01/26 12:51:14
- Added Lua VM FPS slider inside option

## 12/22/25 19:52:04
- Fixed events for lua-vm
- More lua vm update just check inside https://matcha-latte.gitbook.io/matcha (UserInputService, Players, more global functions)

## 12/03/25 21:18:11
+ Exclusive ::pro:: - Added another desync method to exclusive version

## 11/17/25 22:48:23
+ Exclusive ::pro:: - Fixed Desync for Steal a Brainrot (Video will be inside exclusive anc)
