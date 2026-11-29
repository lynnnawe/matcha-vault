---
title: "FFlagLoaderHARDCODED.lua"
repo: "notdqz/Matcha-FFlag-Loader"
author: "notdqz"
source: "https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/FFlagLoaderHARDCODED.lua"
path: "FFlagLoaderHARDCODED.lua"
game: ""
category: "Tools & Utilities"
license: "none (all rights reserved by default)"
lines: 124
features: [memory, http, notify, fflags]
tags: [matcha, script, memory, http, notify, fflags]
---

# FFlagLoaderHARDCODED.lua

- **Repo:** [[notdqz - Matcha-FFlag-Loader]] ([GitHub](https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/FFlagLoaderHARDCODED.lua))
- **Game:** universal / not game-specific
- **Features:** [[memory]], [[http]], [[notify]], [[fflags]]
- **License:** none (all rights reserved by default)
- **Size:** 124 lines

## Source

```lua
local UserInputService = game:GetService("UserInputService")
local Base = getbase() 
local FFlags = {}

-- 1. Initialize Persistent Storage
if _G.OriginalValues == nil then
    _G.OriginalValues = {}
end
if _G.FFlagEnabled == nil then
    _G.FFlagEnabled = false
end

local UserFFlagsJson = [[
{
  "FIntRakNetResendBufferArrayLength": "128",
  "FFlagOptimizeNetwork": "True",
  "FFlagOptimizeNetworkRouting": "True",
  "FFlagOptimizeNetworkTransport": "True",
  "FFlagOptimizeServerTickRate": "True",
  "DFIntServerPhysicsUpdateRate": "60",
  "DFIntServerTickRate": "60",
  "DFIntConnectionMTUSize": 900,
  "DFIntRakNetResendRttMultiple": "1",
  "DFIntRaknetBandwidthPingSendEveryXSeconds": "1",
  "DFIntOptimizePingThreshold": "50",
  "DFIntPlayerNetworkUpdateQueueSize": "20",
  "DFIntPlayerNetworkUpdateRate": "60",
  "DFIntNetworkPrediction": "120",
  "DFIntNetworkLatencyTolerance": "1",
  "DFIntLargePacketQueueSizeCutoffMB": "1000",
  "DFIntMaxProcessPacketsJobScaling": "10000",
  "DFIntMaxProcessPacketsStepsAccumulated": "0",
  "DFIntMaxProcessPacketsStepsPerCyclic": "5000",
  "DFIntMegaReplicatorNetworkQualityProcessorUnit": "10",
  "DFIntRakNetLoopMs": "1",
  "DFIntWaitOnRecvFromLoopEndedMS": "100",
  "DFIntWaitOnUpdateNetworkLoopEndedMS": "100",
  "DFIntRaknetBandwidthInfluxHundredthsPercentageV2": "10000",
  "DFIntCodecMaxIncomingPackets": "100",
  "DFIntCodecMaxOutgoingFrames": "10000"
}
]]

-- 2. Core Logic Functions
local function SetFFlag(Name, Type, Value)
    local Address = FFlags[Name]
    if not Address then return false end
    pcall(function()
        if Type == "bool" then
            memory_write("byte", Base + Address, (Value == true or Value == "True" or Value == 1) and 1 or 0)
        elseif Type == "int" then
            memory_write("int", Base + Address, tonumber(Value))
        elseif Type == "string" then
            memory_write("string", Base + Address, tostring(Value))
        end
    end)
    return true
end

local function GetFFlag(Name, Type)
    local Address = FFlags[Name]
    if not Address then return nil end
    local success, result = pcall(function()
        if Type == "bool" then return memory_read("byte", Base + Address) == 1
        elseif Type == "int" then return memory_read("int", Base + Address)
        elseif Type == "string" then return memory_read("string", Base + Address) end
    end)
    return success and result or nil
end

local function StripPrefix(FullName)
    local Prefixes = {"DFFlag", "FFlag", "DFInt", "FInt", "DFLog", "FLog", "DFString", "FString"}
    for _, Prefix in ipairs(Prefixes) do
        if FullName:sub(1, #Prefix) == Prefix then return FullName:sub(#Prefix + 1), Prefix end
    end
    return FullName, ""
end

-- 3. Fetch Offsets
local success, response = pcall(function() return game:HttpGet("https://offsets.ntgetwritewatch.workers.dev/FFlags.hpp") end)
if success and response then
    for Line in response:gmatch("[^\r\n]+") do
        local Name, Offset = Line:match("uintptr_t%s+([%w_]+)%s*=%s*0x([%x]+)")
        if Name and Offset then FFlags[Name] = tonumber(Offset, 16) end
    end
end

-- 4. Parse User JSON into a usable table
local UserFFlagsTable = {}
for key, value in UserFFlagsJson:gmatch('"([^"]+)"%s*:%s*([^,\n]+)') do
    UserFFlagsTable[key] = value:gsub('^%s*"?(.-)"?%s*$', '%1')
end

-- 5. TOGGLE EXECUTION
_G.FFlagEnabled = not _G.FFlagEnabled

if _G.FFlagEnabled then
    -- APPLYING CUSTOM SETTINGS
    local AppliedCount = 0
    for FullName, Val in pairs(UserFFlagsTable) do
        local Name, Prefix = StripPrefix(FullName)
        local Type = (Prefix:find("Flag") and "bool") or (Prefix:find("Int") and "int") or "string"
        
        -- Save original value only once per session
        if _G.OriginalValues[FullName] == nil then
            _G.OriginalValues[FullName] = {Type = Type, Value = GetFFlag(Name, Type), ShortName = Name}
        end
        
        if SetFFlag(Name, Type, Val) then
            AppliedCount = AppliedCount + 1
        end
    end
    notify("FFlags: ENABLED (" .. AppliedCount .. " applied)", "Matcha", 3)
else
    -- REVERTING TO ROBLOX DEFAULTS
    local RevertCount = 0
    for FullName, Data in pairs(_G.OriginalValues) do
        if SetFFlag(Data.ShortName, Data.Type, Data.Value) then
            RevertCount = RevertCount + 1
        end
    end
    notify("FFlags: DISABLED (Restored defaults)", "Matcha", 3)
end
```
