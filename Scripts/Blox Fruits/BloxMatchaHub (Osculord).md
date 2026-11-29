---
title: "BloxMatchaHub.lua"
repo: "Osculord/BloxMatchaHub"
author: "Osculord"
source: "https://github.com/Osculord/BloxMatchaHub/blob/HEAD/BloxMatchaHub.lua"
path: "BloxMatchaHub.lua"
game: "Blox Fruits"
category: "Blox Fruits"
license: "none (all rights reserved by default)"
lines: 2428
features: [autofarm, teleport, ui-library, keybinds, mouse-input, config-save, json, fly, camera]
tags: [matcha, script, autofarm, teleport, ui-library, keybinds, mouse-input, config-save, json, fly, camera]
---

# BloxMatchaHub.lua

- **Repo:** [[Osculord - BloxMatchaHub]] ([GitHub](https://github.com/Osculord/BloxMatchaHub/blob/HEAD/BloxMatchaHub.lua))
- **Game:** [[Blox Fruits]]
- **Features:** [[autofarm]], [[teleport]], [[ui-library]], [[keybinds]], [[mouse-input]], [[config-save]], [[json]], [[fly]], [[camera]]
- **License:** none (all rights reserved by default)
- **Size:** 2428 lines

## Source

```lua
--[[
    BloxMatchaHub — Blox Fruits script for Matcha (native Matcha UI edition)
    ----------------------------------------------------------------------
    Вся логика из HauntedV2.lua, UI переписан под нативный Matcha UI.
    Fruit/Chest ESP — нативные RegisterModel из Test.lua.
--]]

if _G.BloxMatchaHubActive then
    warn("[BloxMatchaHub] Already running")
    return
end
_G.BloxMatchaHubActive = true

Players = game:GetService("Players")
LocalPlayer = Players.LocalPlayer
if not LocalPlayer then
    repeat task.wait(0.1); LocalPlayer = Players.LocalPlayer until LocalPlayer
end

local running = true

-- ─── Автовыбор команды: если команда не выбрана — кликаем иконку Пиратов (как квесты) ───
task.spawn(function()
    local attempts = 0
    while running and attempts < 60 do
        local okTeam, team = pcall(function() return LocalPlayer.Team end)
        if okTeam and team then
            print("[BloxMatchaHub] Team: " .. tostring(team.Name))
            return
        end
        attempts = attempts + 1

        -- основной способ: клик по иконке Pirates в ChooseTeam (как клики в квестах)
        local clicked = false
        pcall(function()
            local pg = LocalPlayer:FindFirstChild("PlayerGui")
            local main = pg and (pg:FindFirstChild("Main (minimal)") or pg:FindFirstChild("Main"))
            local chooser = main and main:FindFirstChild("ChooseTeam")
            if not chooser then return end
            local pirates = chooser:FindFirstChild("Container")
                and chooser.Container:FindFirstChild("Pirates")
            if not pirates then return end
            -- кнопка/иконка: TextButton внутри Frame, либо сам фрейм
            local btn = pirates:FindFirstChild("Frame")
            btn = (btn and (btn:FindFirstChild("TextButton") or btn)) or pirates
            if not btn or not btn:IsA("GuiObject") then return end
            if btn.Visible == false then return end
            local pos, size = btn.AbsolutePosition, btn.AbsoluteSize
            if pos.X <= 0 and pos.Y <= 0 and size.X <= 0 then return end
            local cx, cy = pos.X + size.X/2, pos.Y + size.Y/2
            mousemoveabs(cx, cy)
            task.wait(0.05)
            mouse1press()
            task.wait(0.05)
            mouse1release()
            clicked = true
            -- подтверждение выбора: кнопка Play (если есть)
            local playBtn = main:FindFirstChild("HomescreenPlayButton")
            if playBtn then
                task.wait(0.7)
                local ppos, psize = playBtn.AbsolutePosition, playBtn.AbsoluteSize
                mousemoveabs(ppos.X + psize.X/2, ppos.Y + psize.Y/2)
                task.wait(0.05)
                mouse1press()
                task.wait(0.05)
                mouse1release()
            end
        end)

        -- если GUI-клик не удался — fallback на ремоут CommF_ SetTeam
        if not clicked then
            pcall(function()
                local remotes = game:GetService("ReplicatedStorage"):FindFirstChild("Remotes")
                local commF = remotes and remotes:FindFirstChild("CommF_")
                if commF then commF:InvokeServer("SetTeam", "Pirates") end
            end)
        end

        -- ждём появления команды
        for _ = 1, 10 do
            task.wait(0.5)
            local okT2, t2 = pcall(function() return LocalPlayer.Team end)
            if okT2 and t2 then
                print("[BloxMatchaHub] Team: " .. tostring(t2.Name))
                return
            end
        end
    end
    print("[BloxMatchaHub] Team select: not resolved after 60 attempts")
end)

-- ================= UI HELPERS (как в Test.lua) =================
local function uiGet(key, default)
    if UI and UI.GetValue then
        local v = UI.GetValue(key)
        if v ~= nil then return v end
    end
    return default
end

local function uiSet(key, val)
    if UI and UI.SetValue then
        UI.SetValue(key, val)
    end
end

local function sendNotify(title, text, time)
    if typeof(notify) == "function" then
        pcall(notify, title, text, time or 5)
    else
        print(string.format("[%s] %s", title, text))
    end
end

-- ================= CACHES (из Test.lua) =================
local fruitCache = {}       -- [addr] = { handle, part, name }
local chestCache = {}       -- [addr] = { handle, part }
local notifiedFruits = {}   -- [addr] = true
local enemyCache = {}       -- [addr] = { handle }
local npcCache = {}         -- [addr] = { handle }
local notifiedLSD = {}      -- [addr] = true

-- ================= SETTINGS PERSISTENCE =================
local SETTINGS_FILE = "bloxmatchahub_settings.json"
local HttpService = game:GetService("HttpService")

local TOGGLE_SAVE_KEYS = {
    "fruit_esp","chest_esp","enemies_esp","npcs_esp",
    "auto_farm_chest","auto_farm_fruits","auto_npc_farm","auto_farm_nearest","auto_farm_level",
    "teleport_ember","teleport_kitsune","teleport_dealer","pvp_aura","npc_aura",
    "auto_fish","boat_fly","custom_pull","custom_offset",
    "weapon_melee","weapon_sword","weapon_fruit","auto_raid",
}
local SLIDER_SAVE_KEYS = {
    "npc_island_idx","offset_x","offset_y","offset_z",
    "farm_speed","chest_speed","fruit_speed","npc_tween_speed",
    "boat_fly_speed","danger_level_idx","pvp_aura_range","npc_aura_range",
    "custom_pull_x","custom_pull_y","custom_pull_z",
}

local function loadSavedSettings()
    if not isfile(SETTINGS_FILE) then return nil end
    local ok, data = pcall(function()
        return HttpService:JSONDecode(readfile(SETTINGS_FILE))
    end)
    if ok and type(data) == "table" then return data end
    return nil
end

local function saveSettings(toggles, sliders)
    pcall(function()
        writefile(SETTINGS_FILE, HttpService:JSONEncode({ toggles = toggles, sliders = sliders }))
    end)
end

local savedSettings = loadSavedSettings()

-- ─── Single state table ───────────────────────────────────────
S = {
    -- toggles
    autoFarming     = false,
    autoFruits      = false,
    fruitPriorityActive = false,
    autoNpcFarm     = false,
    autoFarmNearest = false,
    autoFarmLevel   = false,
    autoFish        = false,
    teleportEmber   = false,
    teleportKitsune = false,
    teleportLSD     = false,
    autoRaid        = false,
    customPull      = false,
    boatFlyEnabled  = false,
    boatTweening    = false,
    weaponSlot      = 1,
    -- settings
    customPullX    = 0,
    customPullY    = -10,
    customPullZ    = 0,
    boatFlySpeed   = 5,
    FARM_SPEED     = 250,
    CHEST_SPEED    = 310,
    FRUIT_SPEED    = 210,
    NPC_TWEEN_SPEED = 250,
    customOffset   = false,
    customOffsetX  = 0,
    customOffsetY  = 23,
    customOffsetZ  = 0,
    dangerLevelIdx = 1,
    -- data/state
    chestIndex     = 1,
    selectedIsland = 1,
    currentBoat    = nil,
    boatTween      = nil,
    raidTweenActive   = false,
    raidLastIslandNum = 0,
    lastRaidIslandCount = 0,
}

function farmPriorityBlocked()
    return S.fruitPriorityActive == true
end

-- ─── AFL state table ──────────────────────────────────────────
AFL = {
    tweenSpeed       = 250,
    selectedNpc      = nil,
    currentSea       = 1,
    lastLevel        = 0,
    npcToFarm        = "Sea1First",
    autofarmByLevel  = true,
    autoV3           = false,
    autoV4           = true,
    enableGetQuest   = true,
    usePortalTeleport = true,
    activeTweens     = {},
    lastTween        = os.clock(),
    tween            = nil,
    questData        = nil,
    pos = {
        sea1First              = Vector3.new(-2711.6,24.55,2105.27),
        sea1FirstWait          = Vector3.new(-2834.22,41.8,2152.38),
        jungle                 = Vector3.new(-1602.35,36.91,150.99),
        jungleWait1            = Vector3.new(-1448.19,50.91,64.35),
        jungleWait2            = Vector3.new(-1192.02,7.83,-448.82),
        pirateVillage          = Vector3.new(-1140.03,4.81,3828.47),
        pirateVillageWait1     = Vector3.new(-1233.49,115.64,3985.23),
        pirateVillageWait2     = Vector3.new(-1142.35,84.96,4297.03),
        desert                 = Vector3.new(896.93,6.5,4388.77),
        desertWait1            = Vector3.new(1054.99,52.5,4490.5),
        desertWait2            = Vector3.new(1528.99,14.51,4395.69),
        winter                 = Vector3.new(1382.2,87.34,-1294.29),
        winterWait1            = Vector3.new(1332.85,104.47,-1313.92),
        winterWait2            = Vector3.new(1200.95,144.64,-1550.89),
        marineFortress         = Vector3.new(-5036.22,28.71,4325.45),
        marineFortressWait1    = Vector3.new(-4819.73,20.71,4359.87),
        marineFortressWait2    = Vector3.new(-4950.39,71.41,4166.69),
        sky1                   = Vector3.new(-4841.94,717.73,-2623.45),
        sky1Wait1              = Vector3.new(-4959.59,365.07,-2911.46),
        sky1Wait2              = Vector3.new(-5223.22,449.34,-2397.63),
        prison                 = Vector3.new(5305.62,1.72,474.79),
        prisonWait1            = Vector3.new(5200.82,88.71,481.99),
        prisonWait2            = Vector3.new(5426.98,88.71,988.44),
        colosseum              = Vector3.new(-1576.94,7.45,-2984.09),
        colosseumWait1         = Vector3.new(-1940.03,49.12,-2894.37),
        colosseumWait2         = Vector3.new(-1300.48,7.51,-3243.32),
        magma                  = Vector3.new(-5316.38,11.38,8510.77),
        magmaWait1             = Vector3.new(-5401.39,23.07,8506.53),
        magmaWait2             = Vector3.new(-5775.68,118.91,8802.16),
        underwater             = Vector3.new(61123.74,18.53,1567.43),
        underwaterWait1        = Vector3.new(60952.76,48.74,1532.15),
        underwaterWait2        = Vector3.new(61905.32,108.55,1556.68),
        sky3                   = Vector3.new(-4725.1,845.34,-1956.55),
        sky3Wait               = Vector3.new(-4634.47,866.97,-1938.53),
        sky4                   = Vector3.new(-7861.91,5545.56,-376.38),
        sky4Wait               = Vector3.new(-7688.82,5600.79,-441.55),
        sky5                   = Vector3.new(-7899.52,5636.03,-1409.42),
        sky5Wait1              = Vector3.new(-7638.64,5637.14,-1421.99),
        sky5Wait2              = Vector3.new(-7838.8,5680.52,-1793.07),
        fountain               = Vector3.new(5254.86,38.56,4049.82),
        fountainWait1          = Vector3.new(5633.07,103.08,4059.29),
        fountainWait2          = Vector3.new(5685.56,66.35,4825),
        roseKingdom            = Vector3.new(-424.07,73.14,1835.97),
        roseKingdomWait1       = Vector3.new(-713.92,39.31,2375.86),
        roseKingdomWait2       = Vector3.new(351.33,39.31,2327.74),
        roseKingdomWait3       = Vector3.new(-959.84,80.5,1691.61),
        roseKingdomWait4       = Vector3.new(-1096.17,80.65,1155.03),
        factory                = Vector3.new(634.46,73.29,919.02),
        factoryWait1           = Vector3.new(828.24,140.36,1182.37),
        factoryWait2           = Vector3.new(628.62,73.18,-5.86),
        factoryWait3           = Vector3.new(-45.62,149.66,-301.97),
        greenZone              = Vector3.new(-2442.94,73.24,-3219.45),
        greenZoneWait1         = Vector3.new(-2947.85,111.16,-2979.32),
        greenZoneWait2         = Vector3.new(-1846.47,90.45,-3207.15),
        graveyard              = Vector3.new(-5493.04,48.7,-794.38),
        graveyardWait1         = Vector3.new(-5722.79,126.26,-752.72),
        graveyardWait2         = Vector3.new(-6038.78,6.63,-1297.6),
        snow                   = Vector3.new(605.73,401.65,-5371.18),
        snowWait1              = Vector3.new(536.02,433.39,-5482.01),
        snowWait2              = Vector3.new(1269.49,454.57,-5143.11),
        coldSide               = Vector3.new(-6229.27,82.05,-4851.89),
        coldSideWait1          = Vector3.new(-5867.03,88.63,-4385.88),
        coldSideWait2          = Vector3.new(-6310.69,35.63,-5882.5),
        hotSide                = Vector3.new(-5400.93,29.39,-5376.38),
        hotSideWait1           = Vector3.new(-5700.74,135.59,-5696.33),
        hotSideWait2           = Vector3.new(-5227.32,79.8,-4910.44),
        hauntedShip1           = Vector3.new(1037.82,125.28,32909.95),
        hauntedShip1Wait1      = Vector3.new(1257.26,125.67,33093.13),
        hauntedShip1Wait2      = Vector3.new(612.15,125.28,33049.17),
        hauntedShip1Wait3      = Vector3.new(943.62,40.67,32827.61),
        hauntedShip2           = Vector3.new(971.4,125.28,33248.01),
        winterCastle           = Vector3.new(5670.71,28.4,-6479.92),
        winterCastleWait1      = Vector3.new(5924.53,70.64,-6202.01),
        winterCastleWait2      = Vector3.new(5431.28,75.24,-6812.18),
        wano                   = Vector3.new(-3053.98,239.87,-10147.38),
        wanoWait1              = Vector3.new(-3044.49,29.76,-9787.32),
        wanoWait2              = Vector3.new(-3435.25,275.76,-10480.77),
        hydra1                 = Vector3.new(6737.77,127.56,-715.37),
        hydra1Wait             = Vector3.new(6744.37,115.45,-792.37),
        hydra2                 = Vector3.new(6651.94,546.71,260.22),
        hydra2Wait             = Vector3.new(6753.75,565.17,263.09),
        hydra3                 = Vector3.new(5211.85,1004.13,757.35),
        hydra3Wait             = Vector3.new(4563.77,1002.4,824.84),
        port                   = Vector3.new(-449.36,108.63,5946.07),
        portWait1a             = Vector3.new(-128.02,57.04,5759.62),
        portWait1b             = Vector3.new(-646.17,57.04,5583.4),
        portWait2a             = Vector3.new(-778.57,143.02,6048.03),
        portWait2b             = Vector3.new(-232.7,152.3,6283.1),
        greatTree              = Vector3.new(2479.55,74.3,-6786.71),
        greatTreeWait1         = Vector3.new(2613.79,131.61,-7825.64),
        greatTreeWait2         = Vector3.new(3550.92,155.81,-7354.19),
        hauntedCastle1         = Vector3.new(-9484.23,142.17,5563.99),
        hauntedCastle2         = Vector3.new(-9513.78,172.17,6077.79),
        hauntedCastleWait1     = Vector3.new(-8891,223.03,6137.75),
        hauntedCastleWait2     = Vector3.new(-10079.95,237.5,5913.72),
        hauntedCastleWait3     = Vector3.new(-9502.4,172.17,6049.03),
        hauntedCastleWait4     = Vector3.new(-9545.33,60.32,6341.16),
        iceCream               = Vector3.new(-821.24,65.88,-10963.49),
        iceCreamWait           = Vector3.new(-875.19,184.15,-11124.79),
        cakeLand1              = Vector3.new(-2021.32,37.86,-12029.23),
        cakeLand1Wait1         = Vector3.new(-2299.21,112.6,-12210.75),
        cakeLand1Wait2         = Vector3.new(-1649.28,195.72,-12314.08),
        cakeLand2              = Vector3.new(-1927.75,37.86,-12842.92),
        cakeLand2Wait1         = Vector3.new(-1738.96,143.87,-12935.42),
        cakeLand2Wait2         = Vector3.new(-2248.69,53.57,-12849.23),
        chocolate1             = Vector3.new(237.92,24.8,-12201.14),
        chocolate1Wait1        = Vector3.new(80.22,73.51,-12310.81),
        chocolate1Wait2        = Vector3.new(684.82,45.34,-12421.76),
        chocolate2             = Vector3.new(147.05,24.86,-12778.49),
        chocolate2Wait1        = Vector3.new(48.8,75.13,-12763.81),
        northPole              = Vector3.new(-1159.84,61,-14495.45),
        northPoleWait1         = Vector3.new(-1357.6,83.3,-14704.45),
        northPoleWait2         = Vector3.new(-822.36,80.32,-14390.73),
        peanut                 = Vector3.new(-2104.58,38.17,-10191.75),
        peanutWait             = Vector3.new(-2049.21,165.51,-10335.04),
        tiki1                  = Vector3.new(-16543.93,55.75,-173.82),
        tiki1Wait              = Vector3.new(-16228.02,145.37,-231.54),
        tiki2                  = Vector3.new(-16538.69,55.75,1051.88),
        tiki2Wait              = Vector3.new(-16498.12,131.81,1051.74),
        tiki3                  = Vector3.new(-16665.98,105.31,1576.49),
        tiki3Wait1             = Vector3.new(-16537.67,158.94,1311.88),
        tiki3Wait2             = Vector3.new(-16847.48,122.17,1727.21),
        mansion                = Vector3.new(-13231.25,332.44,-7626.68),
        mansionWait1           = Vector3.new(-13448.1,416.3,-7780.96),
        mansionWait2           = Vector3.new(-13878.98,569.46,-7089.08),
        turtleCenter           = Vector3.new(-12683.65,390.92,-9900.57),
        turtleCenterWait1      = Vector3.new(-12055.72,428.33,-10385.56),
        turtleCenterWait2      = Vector3.new(-13294.97,520.51,-9900.41),
        turtleEntrance         = Vector3.new(-10583.8,331.83,-8757.94),
        turtleEntranceWait     = Vector3.new(-10568.57,477.29,-8832.32),
    },
}

if game.PlaceId == 2753915549 then
    AFL.currentSea = 1; AFL.npcToFarm = "Sea1First"
elseif game.PlaceId == 4442272183 then
    AFL.currentSea = 2; AFL.npcToFarm = "RoseKingdom1"
elseif game.PlaceId == 7449423635 then
    AFL.currentSea = 3; AFL.npcToFarm = "Port1"
end

function afl_pick(a, b) return (math.random(1,2)==1) and a or b end

AFL.islandPositions = {
    Sea1First=AFL.pos.sea1First,
    Jungle1=AFL.pos.jungle, Jungle2=AFL.pos.jungle,
    PirateVillage1=AFL.pos.pirateVillage, PirateVillage2=AFL.pos.pirateVillage,
    DesertIsland1=AFL.pos.desert, DesertIsland2=AFL.pos.desert,
    WinterIsland1=AFL.pos.winter, WinterIsland2=AFL.pos.winter,
    MarineFortress=AFL.pos.marineFortress,
    SkyIsland1=AFL.pos.sky1, SkyIsland2=AFL.pos.sky1,
    PrisonIsland1=AFL.pos.prison, PrisonIsland2=AFL.pos.prison,
    ColosseumIsland1=AFL.pos.colosseum,
    MagmaIsland1=AFL.pos.magma, MagmaIsland2=AFL.pos.magma,
    UnderWaterIsland1=AFL.pos.underwater, UnderWaterIsland2=AFL.pos.underwater,
    SkyIsland3=AFL.pos.sky3, SkyIsland4=AFL.pos.sky4,
    SkyIsland5=AFL.pos.sky5, SkyIsland6=AFL.pos.sky5,
    FountainIsland1=AFL.pos.fountain, FountainIsland2=AFL.pos.fountain,
    RoseKingdom1=AFL.pos.roseKingdom, RoseKingdom2=AFL.pos.roseKingdom,
    Factory1=AFL.pos.factory, Factory2=AFL.pos.factory,
    GreenZone1=AFL.pos.greenZone, GreenZone2=AFL.pos.greenZone,
    Graveyard1=AFL.pos.graveyard, Graveyard2=AFL.pos.graveyard,
    Snow1=AFL.pos.snow, Snow2=AFL.pos.snow,
    ColdSide1=AFL.pos.coldSide, ColdSide2=AFL.pos.coldSide,
    HotSide1=AFL.pos.hotSide, HotSide2=AFL.pos.hotSide,
    HauntedShip1=AFL.pos.hauntedShip1, HauntedShip2=AFL.pos.hauntedShip1,
    WinterCastle1=AFL.pos.winterCastle, WinterCastle2=AFL.pos.winterCastle,
    Wano1=AFL.pos.wano, Wano2=AFL.pos.wano,
    Hydra1=AFL.pos.hydra1, Hydra2=AFL.pos.hydra2, Hydra3=AFL.pos.hydra3, Hydra4=AFL.pos.hydra3,
    Port1=AFL.pos.port, Port2=AFL.pos.port,
    GreatTree1=AFL.pos.greatTree, GreatTree2=AFL.pos.greatTree,
    HauntedCastle1=AFL.pos.hauntedCastle1, HauntedCastle2=AFL.pos.hauntedCastle1,
    HauntedCastle3=AFL.pos.hauntedCastle2, HauntedCastle4=AFL.pos.hauntedCastle2,
    IceCream1=AFL.pos.iceCream, IceCream2=AFL.pos.iceCream,
    CakeLand1=AFL.pos.cakeLand1, CakeLand2=AFL.pos.cakeLand1,
    CakeLand3=AFL.pos.cakeLand2, CakeLand4=AFL.pos.cakeLand2,
    Chocolate1=AFL.pos.chocolate1, Chocolate2=AFL.pos.chocolate1,
    Chocolate3=AFL.pos.chocolate2, Chocolate4=AFL.pos.chocolate2,
    NorthPole1=AFL.pos.northPole, NorthPole2=AFL.pos.northPole,
    Peanut1=AFL.pos.peanut, Peanut2=AFL.pos.peanut,
    Tiki1Quest1=AFL.pos.tiki1, Tiki1Quest2=AFL.pos.tiki1,
    Tiki2Quest1=AFL.pos.tiki2, Tiki2Quest2=AFL.pos.tiki2,
    Tiki3Quest1=AFL.pos.tiki3, Tiki3Quest2=AFL.pos.tiki3,
    Mansion1=AFL.pos.mansion, Mansion2=AFL.pos.mansion,
    TurtleCenter1=AFL.pos.turtleCenter, TurtleCenter2=AFL.pos.turtleCenter,
    TurtleEntrance1=AFL.pos.turtleEntrance, TurtleEntrance2=AFL.pos.turtleEntrance,
}

AFL.waitPositions = {
    Sea1First=AFL.pos.sea1FirstWait,
    Jungle1=AFL.pos.jungleWait1, Jungle2=AFL.pos.jungleWait2,
    PirateVillage1=AFL.pos.pirateVillageWait1, PirateVillage2=AFL.pos.pirateVillageWait2,
    DesertIsland1=AFL.pos.desertWait1, DesertIsland2=AFL.pos.desertWait2,
    WinterIsland1=AFL.pos.winterWait1, WinterIsland2=AFL.pos.winterWait2,
    MarineFortress=afl_pick(AFL.pos.marineFortressWait1, AFL.pos.marineFortressWait2),
    SkyIsland1=AFL.pos.sky1Wait1, SkyIsland2=AFL.pos.sky1Wait2,
    PrisonIsland1=AFL.pos.prisonWait1, PrisonIsland2=AFL.pos.prisonWait2,
    ColosseumIsland1=AFL.pos.colosseumWait1, ColosseumIsland2=AFL.pos.colosseumWait2,
    MagmaIsland1=AFL.pos.magmaWait1, MagmaIsland2=AFL.pos.magmaWait2,
    UnderWaterIsland1=AFL.pos.underwaterWait1, UnderWaterIsland2=AFL.pos.underwaterWait2,
    SkyIsland3=AFL.pos.sky3Wait, SkyIsland4=AFL.pos.sky4Wait,
    SkyIsland5=AFL.pos.sky5Wait1, SkyIsland6=AFL.pos.sky5Wait2,
    FountainIsland1=AFL.pos.fountainWait1, FountainIsland2=AFL.pos.fountainWait2,
    RoseKingdom1=afl_pick(AFL.pos.roseKingdomWait1, AFL.pos.roseKingdomWait2),
    RoseKingdom2=afl_pick(AFL.pos.roseKingdomWait3, AFL.pos.roseKingdomWait4),
    Factory1=AFL.pos.factoryWait1, Factory2=afl_pick(AFL.pos.factoryWait2, AFL.pos.factoryWait3),
    GreenZone1=AFL.pos.greenZoneWait1, GreenZone2=AFL.pos.greenZoneWait2,
    Graveyard1=AFL.pos.graveyardWait1, Graveyard2=AFL.pos.graveyardWait2,
    Snow1=AFL.pos.snowWait1, Snow2=AFL.pos.snowWait2,
    ColdSide1=AFL.pos.coldSideWait1, ColdSide2=AFL.pos.coldSideWait2,
    HotSide1=AFL.pos.hotSideWait1, HotSide2=AFL.pos.hotSideWait2,
    HauntedShip1=afl_pick(AFL.pos.hauntedShip1Wait1, AFL.pos.hauntedShip1Wait2),
    HauntedShip2=AFL.pos.hauntedShip1Wait3,
    WinterCastle1=AFL.pos.winterCastleWait1, WinterCastle2=AFL.pos.winterCastleWait2,
    Wano1=AFL.pos.wanoWait1, Wano2=AFL.pos.wanoWait2,
    Hydra1=AFL.pos.hydra1Wait, Hydra2=AFL.pos.hydra2Wait,
    Hydra3=AFL.pos.hydra3Wait, Hydra4=AFL.pos.hydra3Wait,
    Port1=afl_pick(AFL.pos.portWait1a, AFL.pos.portWait1b),
    Port2=afl_pick(AFL.pos.portWait2a, AFL.pos.portWait2b),
    GreatTree1=AFL.pos.greatTreeWait1, GreatTree2=AFL.pos.greatTreeWait2,
    HauntedCastle1=AFL.pos.hauntedCastleWait1, HauntedCastle2=AFL.pos.hauntedCastleWait2,
    HauntedCastle3=AFL.pos.hauntedCastleWait3, HauntedCastle4=AFL.pos.hauntedCastleWait4,
    IceCream1=AFL.pos.iceCreamWait, IceCream2=AFL.pos.iceCreamWait,
    CakeLand1=AFL.pos.cakeLand1Wait1, CakeLand2=AFL.pos.cakeLand1Wait2,
    CakeLand3=AFL.pos.cakeLand2Wait1, CakeLand4=AFL.pos.cakeLand2Wait2,
    Chocolate1=AFL.pos.chocolate1Wait1, Chocolate2=AFL.pos.chocolate1Wait2,
    Chocolate3=AFL.pos.chocolate2Wait1, Chocolate4=AFL.pos.chocolate2Wait1,
    NorthPole1=AFL.pos.northPoleWait1, NorthPole2=AFL.pos.northPoleWait2,
    Peanut1=AFL.pos.peanutWait, Peanut2=AFL.pos.peanutWait,
    Tiki1Quest1=AFL.pos.tiki1Wait, Tiki1Quest2=AFL.pos.tiki1Wait,
    Tiki2Quest1=AFL.pos.tiki2Wait, Tiki2Quest2=AFL.pos.tiki2Wait,
    Tiki3Quest1=AFL.pos.tiki3Wait1, Tiki3Quest2=AFL.pos.tiki3Wait2,
    Mansion1=AFL.pos.mansionWait1, Mansion2=AFL.pos.mansionWait2,
    TurtleCenter1=AFL.pos.turtleCenterWait1, TurtleCenter2=AFL.pos.turtleCenterWait2,
    TurtleEntrance1=AFL.pos.turtleEntranceWait, TurtleEntrance2=AFL.pos.turtleEntranceWait,
}

AFL.levelFarmTable = {
    [1]={{1,10,"Sea1First"},{10,15,"Jungle1"},{15,30,"Jungle2"},{30,40,"PirateVillage1"},{40,60,"PirateVillage2"},{60,75,"DesertIsland1"},{75,90,"DesertIsland2"},{90,105,"WinterIsland1"},{105,120,"WinterIsland2"},{120,150,"MarineFortress"},{150,175,"SkyIsland1"},{175,190,"SkyIsland2"},{190,210,"PrisonIsland1"},{210,250,"PrisonIsland2"},{250,300,"ColosseumIsland1"},{300,325,"MagmaIsland1"},{325,375,"MagmaIsland2"},{375,400,"UnderWaterIsland1"},{400,450,"UnderWaterIsland2"},{450,475,"SkyIsland3"},{475,525,"SkyIsland4"},{525,550,"SkyIsland5"},{550,600,"SkyIsland6"},{600,625,"FountainIsland1"},{625,700,"FountainIsland2"}},
    [2]={{700,725,"RoseKingdom1"},{725,775,"RoseKingdom2"},{775,800,"Factory1"},{800,875,"Factory2"},{875,900,"GreenZone1"},{900,950,"GreenZone2"},{950,975,"Graveyard1"},{975,1000,"Graveyard2"},{1000,1050,"Snow1"},{1050,1100,"Snow2"},{1100,1125,"ColdSide1"},{1125,1175,"ColdSide2"},{1175,1200,"HotSide1"},{1200,1250,"HotSide2"},{1250,1300,"HauntedShip1"},{1300,1350,"HauntedShip2"},{1350,1375,"WinterCastle1"},{1375,1425,"WinterCastle2"},{1425,1450,"Wano1"},{1450,1500,"Wano2"}},
    [3]={{1500,1525,"Port1"},{1525,1575,"Port2"},{1575,1600,"Hydra1"},{1600,1625,"Hydra2"},{1625,1650,"Hydra3"},{1650,1700,"Hydra4"},{1700,1725,"GreatTree1"},{1725,1775,"GreatTree2"},{1775,1800,"TurtleEntrance1"},{1800,1825,"TurtleEntrance2"},{1825,1850,"Mansion1"},{1850,1900,"Mansion2"},{1900,1925,"TurtleCenter1"},{1925,1975,"TurtleCenter2"},{1975,2000,"HauntedCastle1"},{2000,2025,"HauntedCastle2"},{2025,2050,"HauntedCastle3"},{2050,2075,"HauntedCastle4"},{2075,2100,"Peanut1"},{2100,2125,"Peanut2"},{2125,2150,"IceCream1"},{2150,2200,"IceCream2"},{2200,2225,"CakeLand1"},{2225,2250,"CakeLand2"},{2250,2275,"CakeLand3"},{2275,2300,"CakeLand4"},{2300,2325,"Chocolate1"},{2325,2350,"Chocolate2"},{2350,2375,"Chocolate3"},{2375,2400,"Chocolate4"},{2400,2425,"NorthPole1"},{2425,2450,"NorthPole2"},{2450,2475,"Tiki1Quest1"},{2475,2500,"Tiki1Quest2"},{2500,2525,"Tiki2Quest1"},{2525,2550,"Tiki2Quest2"},{2550,2575,"Tiki3Quest1"},{2575,2800,"Tiki3Quest2"}}
}

-- ─── Island / danger data ─────────────────────────────────────
dangerLevels = {
    {name="Level 1", pos=Vector3.new(-22154,37,2735)},
    {name="Level 2", pos=Vector3.new(-26413,37,3671)},
    {name="Level 3", pos=Vector3.new(-30027,37,3921)},
    {name="Level 4", pos=Vector3.new(-33348,37,3704)},
    {name="Level 5", pos=Vector3.new(-38169,37,5121)},
    {name="Level 6", pos=Vector3.new(-43568,37,7018)},
}
dangerLevelNames = {}
for _, d in pairs(dangerLevels) do table.insert(dangerLevelNames, d.name) end

islandList = {
    {name="Tiki2",          pos=Vector3.new(-16577.81,107.2,1226.22)},
    {name="Tiki1",          pos=Vector3.new(-16546.72,55.87,-228.59)},
    {name="Port",           pos=Vector3.new(-706.75,85.98,5775.46)},
    {name="Hydra1",         pos=Vector3.new(6737.77,127.56,-715.37)},
    {name="Hydra2",         pos=Vector3.new(6651.94,546.71,260.22)},
    {name="Hydra3",         pos=Vector3.new(4563.77,1002.40,824.84)},
    {name="GreatTree1",     pos=Vector3.new(2976.45,74.41,-7919.18)},
    {name="GreatTree2",     pos=Vector3.new(3727.85,124.12,-7153.10)},
    {name="HauntedCastle",  pos=Vector3.new(-9558.96,172.28,6139.46)},
    {name="IceCream",       pos=Vector3.new(-836.01,65.99,-10973.16)},
    {name="CakeLand",       pos=Vector3.new(-2115.22,70.16,-12366.38)},
    {name="Chocolate",      pos=Vector3.new(314.05,24.97,-12480.51)},
    {name="Peanut",         pos=Vector3.new(-2093.83,38.28,-10204.63)},
    {name="Mansion",        pos=Vector3.new(-13330.71,450.81,-7441.45)},
    {name="TurtleCenter2",  pos=Vector3.new(-13274.77,391.72,-9791.60)},
    {name="TurtleCenter1",  pos=Vector3.new(-12019.83,331.91,-10562.06)},
    {name="TurtleEntrance", pos=Vector3.new(-10607.67,331.94,-8782.75)},
}
islandNames = {}
for _, isle in pairs(islandList) do table.insert(islandNames, isle.name) end

-- shared pvp aura state
_pvpAuraEnabled = false
_pvpAuraMaxDist = 100

-- ================= NPC AURA STATE =================
aura = {
    enabled       = false,
    maxDist       = 100,
    minDist       = 1,
    sessionId     = "32501259",
    targetCount   = 0,
    firstName     = "None",
    regAtk        = nil,
    regHit        = nil,
}

function aura_ensureRemotes()
    if aura.regAtk and aura.regHit then return true end
    local net = game:GetService("ReplicatedStorage"):FindFirstChild("Modules")
    if net then net = net:FindFirstChild("Net") end
    if not net then return false end
    aura.regAtk = net:FindFirstChild("RE/RegisterAttack")
    aura.regHit = net:FindFirstChild("RE/RegisterHit")
    return aura.regAtk ~= nil and aura.regHit ~= nil
end

function aura_getTargetPart(enemy)
    if not enemy or not enemy.Parent then return nil end
    local p = enemy:FindFirstChild("LeftLowerLeg")
    if p and p:IsA("BasePart") then return p end
    p = enemy:FindFirstChild("Head")
    if p and p:IsA("BasePart") then return p end
    p = enemy:FindFirstChild("HumanoidRootPart")
    if p and p:IsA("BasePart") then return p end
    for _, c in ipairs(enemy:GetChildren()) do
        if c:IsA("BasePart") then return c end
    end
    return nil
end

function aura_getEnemies()
    local char = LocalPlayer.Character
    if not char then return {} end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return {} end
    local myPos = hrp.Position
    local folder = workspace:FindFirstChild("Enemies")
    if not folder then return {} end
    local results = {}
    for _, enemy in ipairs(folder:GetChildren()) do
        if enemy and enemy.Parent then
            local hum = enemy:FindFirstChild("Humanoid")
            if hum and hum.Health and hum.Health > 0 then
                local part = aura_getTargetPart(enemy)
                if part and part.Parent then
                    local ok, pos = pcall(function() return part.Position end)
                    if ok and pos then
                        local d = (pos - myPos).Magnitude
                        if d <= aura.maxDist and d >= aura.minDist then
                            table.insert(results, {enemy=enemy, part=part, dist=d})
                        end
                    end
                end
            end
        end
    end
    return results
end

function aura_attack(list)
    if #list == 0 then return end
    local hitTable = {}
    local primary = nil
    for _, entry in ipairs(list) do
        if entry.enemy and entry.enemy.Parent and entry.part and entry.part.Parent then
            table.insert(hitTable, {entry.enemy, entry.part})
            if not primary then primary = entry.part end
        end
    end
    if #hitTable == 0 then return end
    pcall(function() aura.regAtk:FireServer(0.5) end)
    task.wait()
    pcall(function() aura.regHit:FireServer(primary, hitTable, nil, aura.sessionId) end)
end

-- ================= PVP AURA STATE =================
local pvpSessionId = "325bb15e"
local pvpMinDist   = 1
local pvpRegAtk, pvpRegHit = nil, nil

local function pvp_ensureRemotes()
    if pvpRegAtk and pvpRegHit then return true end
    local net = game:GetService("ReplicatedStorage"):FindFirstChild("Modules")
    if net then net = net:FindFirstChild("Net") end
    if not net then return false end
    pvpRegAtk = net:FindFirstChild("RE/RegisterAttack")
    pvpRegHit = net:FindFirstChild("RE/RegisterHit")
    return pvpRegAtk ~= nil and pvpRegHit ~= nil
end

local function pvp_getTarget()
    local char = LocalPlayer.Character
    if not char then return nil, nil end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil, nil end
    local myPos = hrp.Position
    local closest, closestDist = nil, _pvpAuraMaxDist + 1
    for _, player in pairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        local c = player.Character
        if c then
            local root = c:FindFirstChild("HumanoidRootPart")
            if root then
                local d = (root.Position - myPos).Magnitude
                if d < closestDist and d >= pvpMinDist then
                    closestDist = d; closest = player
                end
            end
        end
    end
    if not closest then return nil, nil end
    local tc = closest.Character
    if not tc then return nil, nil end
    local part = tc:FindFirstChild("Head")
    if not part or part:IsDescendantOf(LocalPlayer.Character) then return nil, nil end
    return closest, part
end

local function pvp_attack(part)
    if not part then return end
    pcall(function() pvpRegAtk:FireServer(0.5) end)
    task.wait()
    pcall(function() pvpRegHit:FireServer(part, {}, nil, pvpSessionId) end)
end

-- ================= AUTO FISH STATE =================
local PlayerGui = LocalPlayer:FindFirstChild("PlayerGui")

local FishConfig = {
    Keybind        = 0x77,  -- F8
    CastTarget     = 0.95,
    WaitBeforeReel = 0.2,
    DeadZone       = 0.5,
}

local FishState = {
    Running        = false,
    IsHolding      = false,
    CastComplete   = false,
    FishDetected   = false,
    WaitingForUI   = false,
    ReelingStarted = false,
    WaitStart      = 0,
    Clicks         = 0,
    FishCaught     = 0,
    _KeyCooldown   = false,
}

local function fish_hold()
    if not FishState.IsHolding then FishState.IsHolding=true; mouse1press(); FishState.Clicks=FishState.Clicks+1 end
end
local function fish_release()
    if FishState.IsHolding then FishState.IsHolding=false; mouse1release() end
end
local function fish_click()
    mouse1click(); FishState.Clicks=FishState.Clicks+1
end

local function fish_getCastFrame()
    local char=LocalPlayer.Character; if not char then return nil end
    local part=char:FindFirstChild("Fishing_Cast Meter"); if not part then return nil end
    local meter=part:FindFirstChild("CastMeter"); if not meter then return nil end
    local bar=meter:FindFirstChild("Bar"); if not bar then return nil end
    return bar:FindFirstChild("Frame")
end

local function fish_getCastFill()
    local frame=fish_getCastFrame(); if not frame then return 0 end
    local ok1,size=pcall(function() return frame.AbsoluteSize.Y end)
    local ok2,max=pcall(function() return frame.Parent.AbsoluteSize.Y end)
    if ok1 and ok2 and size and max and max>0 then return size/max end
    return 0
end

local function fish_getReelUI()
    if not PlayerGui then return nil end
    local ui=PlayerGui:FindFirstChild("Fishing_Reeling"); if not ui then return nil end
    local mini=ui:FindFirstChild("Minigame"); if not mini then return nil end
    local con=mini:FindFirstChild("Container"); if not con then return nil end
    return {Fish=con:FindFirstChild("Fish"), Zone=con:FindFirstChild("ReelZone")}
end

local function fish_isReelOpen()
    return PlayerGui and PlayerGui:FindFirstChild("Fishing_Reeling") ~= nil
end

local function fish_getCenter(obj)
    if not obj then return 0 end
    local ok1,x=pcall(function() return obj.AbsolutePosition.X end)
    local ok2,w=pcall(function() return obj.AbsoluteSize.X end)
    if ok1 and ok2 and x and w then return x+w/2 end
    return 0
end

local function fish_getFishSound()
    local char=LocalPlayer.Character; if not char then return nil end
    local rod=char:FindFirstChild("Fishing Rod"); if not rod then return nil end
    local part=rod:FindFirstChild("Fishing Rod"); if not part then return nil end
    local metal=part:FindFirstChild("Metal"); if not metal then return nil end
    return metal:FindFirstChild("FishOnLine")
end

local function fish_isZoneLeft(ui)
    if not ui then return false end
    local fish=fish_getCenter(ui.Fish); local zone=fish_getCenter(ui.Zone)
    if fish==0 or zone==0 then return false end
    return zone < fish - FishConfig.DeadZone
end

local function fish_mainLoop()
    FishState.WaitStart=0
    local ending=false; local endTimer=0; local wasOpen=false
    while FishState.Running and running do
        task.wait(0.05)
        if farmPriorityBlocked() then
            fish_release()
            FishState.CastComplete=false
            FishState.FishDetected=false
            FishState.WaitingForUI=false
            FishState.ReelingStarted=false
            FishState.WaitStart=0
            continue
        end
        if not FishState.CastComplete then
            local frame=fish_getCastFrame()
            if frame then
                fish_hold()
                if fish_getCastFill()>=FishConfig.CastTarget then
                    fish_release()
                    FishState.CastComplete=true; FishState.FishDetected=false
                    FishState.WaitingForUI=false; FishState.ReelingStarted=false
                    FishState.WaitStart=0; ending=false; wasOpen=false
                end
            else
                if not FishState.IsHolding then fish_click(); task.wait(0.1) end
            end
            continue
        end
        if FishState.CastComplete and not FishState.FishDetected then
            if fish_getFishSound() then
                FishState.FishDetected=true
                fish_click(); task.wait(0.3); fish_click(); task.wait(0.3); fish_click()
            end
            continue
        end
        if FishState.FishDetected then
            local open=fish_isReelOpen()
            if open then
                wasOpen=true
                local ui=fish_getReelUI()
                if ui then
                    if not FishState.WaitingForUI then
                        FishState.WaitingForUI=true; FishState.ReelingStarted=false
                        FishState.WaitStart=os.clock(); ending=false
                    end
                    if not FishState.ReelingStarted then
                        if os.clock()-FishState.WaitStart>=FishConfig.WaitBeforeReel then
                            FishState.ReelingStarted=true; fish_click(); task.wait(0.2); fish_click()
                        end
                        continue
                    end
                    if FishState.ReelingStarted then
                        if fish_isZoneLeft(ui) then fish_hold() else fish_release() end
                    end
                end
            else
                if wasOpen and not ending then
                    ending=true; endTimer=os.clock()
                    FishState.FishCaught=FishState.FishCaught+1
                    fish_release()
                end
                if ending then
                    local el=os.clock()-endTimer
                    if el>=0 and el<0.05 then fish_click()
                    elseif el>=0.2 and el<0.25 then fish_click()
                    elseif el>=0.4 and el<0.45 then fish_click()
                    elseif el>=0.5 then
                        FishState.CastComplete=false; FishState.FishDetected=false
                        FishState.WaitingForUI=false; FishState.ReelingStarted=false
                        FishState.WaitStart=0; ending=false; wasOpen=false
                    end
                end
                FishState.WaitStart=os.clock()
            end
        end
    end
end

local function fish_start()
    FishState.Running=true; FishState.CastComplete=false; FishState.FishDetected=false
    FishState.WaitingForUI=false; FishState.ReelingStarted=false
    FishState.WaitStart=0; FishState.Clicks=0; FishState.FishCaught=0
    task.spawn(fish_mainLoop)
end

local function fish_stop()
    FishState.Running=false; fish_release()
end

-- ================= APPLY (сеттеры тогглов) =================
local APPLY = {}

APPLY.auto_farm_chest = function(v)
    S.autoFarming=v; if v then S.chestIndex=1 end
end

APPLY.auto_farm_fruits = function(v)
    S.autoFruits=v
    if not v then S.fruitPriorityActive=false end
end

APPLY.auto_npc_farm = function(v)
    S.autoNpcFarm=v
end

APPLY.auto_farm_nearest = function(v)
    S.autoFarmNearest=v
end

APPLY.auto_farm_level = function(v)
    S.autoFarmLevel=v
    if v then pcall(function() AFL.lastLevel=LocalPlayer.Data.Level.Value end) end
end

APPLY.teleport_ember = function(v)
    S.teleportEmber=v
end

APPLY.teleport_kitsune = function(v)
    S.teleportKitsune=v
end

APPLY.teleport_lsd = function(v)
    S.teleportLSD=v
end

APPLY.pvp_aura = function(v)
    _pvpAuraEnabled = v
end

APPLY.npc_aura = function(v)
    aura.enabled = v
    aura_ensureRemotes()
end

APPLY.auto_fish = function(v)
    S.autoFish=v
    if v then fish_start() else fish_stop() end
end

APPLY.boat_fly = function(v)
    S.boatFlyEnabled=v
    if not v then S.boatTweening=false end
end

APPLY.custom_pull = function(v)
    S.customPull=v
end

APPLY.custom_offset = function(v)
    S.customOffset=v
end

APPLY.weapon_melee = function(v)
    if v then
        S.weaponSlot=1
        uiSet("weapon_sword", false)
        uiSet("weapon_fruit", false)
    end
end

APPLY.weapon_sword = function(v)
    if v then
        S.weaponSlot=3
        uiSet("weapon_melee", false)
        uiSet("weapon_fruit", false)
    end
end

APPLY.weapon_fruit = function(v)
    if v then
        S.weaponSlot=2
        uiSet("weapon_melee", false)
        uiSet("weapon_sword", false)
    end
end

APPLY.auto_raid = function(v)
    S.autoRaid=v
end

-- ================= MATCHA NATIVE UI =================
pcall(function()
    if UI and UI.RemoveTab then
        UI.RemoveTab("BloxMatchaHub")
    end
end)

local okUI, errUI = pcall(function()
    if UI and UI.AddTab then
        UI.AddTab("Haunted V2", function(tab)
            -- ─── Левая колонка ───
            local secEsp = tab:Section("ESP", "Left")
            secEsp:Toggle("fruit_esp", "Fruit ESP", true)
            secEsp:Toggle("chest_esp", "Chest ESP", false)
            secEsp:Spacing()
            secEsp:Toggle("enemies_esp", "Enemies ESP", false)
            secEsp:Toggle("npcs_esp", "NPCs ESP", false)

            local secFarm = tab:Section("Farming", "Left")
            secFarm:Toggle("auto_farm_fruits", "Auto Farm Fruits", false, APPLY.auto_farm_fruits)
            secFarm:Toggle("auto_farm_chest", "Auto Farm Chest", false, APPLY.auto_farm_chest)
            secFarm:Spacing()
            secFarm:Toggle("auto_fish", "Auto Fish", false, APPLY.auto_fish)
            secFarm:Toggle("auto_raid", "Auto Raid", false, APPLY.auto_raid)

            local secNpc = tab:Section("NPC Farm", "Left")
            secNpc:Toggle("auto_farm_level", "Auto Farm Lvl", false, APPLY.auto_farm_level)
            secNpc:Toggle("auto_farm_nearest", "Auto Farm Nearest", false, APPLY.auto_farm_nearest)
            secNpc:Spacing()
            secNpc:Toggle("auto_npc_farm", "Auto NPC Farm", false, APPLY.auto_npc_farm)
            secNpc:SliderInt("npc_island_idx", "NPC Island # (1-"..#islandList..")", 1, #islandList, 1, function(v)
                S.selectedIsland = v
            end)

            local secCombat = tab:Section("Combat", "Left")
            secCombat:Toggle("pvp_aura", "PvP Aura", false, APPLY.pvp_aura)
            secCombat:SliderInt("pvp_aura_range", "PvP Range", 10, 300, 100, function(v)
                _pvpAuraMaxDist = v
            end)
            secCombat:Spacing()
            secCombat:Toggle("npc_aura", "NPC Aura", false, APPLY.npc_aura)
            secCombat:SliderInt("npc_aura_range", "Aura Range", 10, 300, 100, function(v)
                aura.maxDist = v
            end)
            secCombat:Spacing()
            secCombat:Toggle("custom_pull", "Custom Pull", false, APPLY.custom_pull)
            secCombat:SliderInt("custom_pull_x", "Pull Left / Right", 0, 200, 100, function(v) S.customPullX=v-100 end)
            secCombat:SliderInt("custom_pull_y", "Pull Up / Down", 0, 200, 90, function(v) S.customPullY=v-100 end)
            secCombat:SliderInt("custom_pull_z", "Pull Near / Far", 0, 200, 100, function(v) S.customPullZ=v-100 end)

            -- ─── Правая колонка ───
            local secWeap = tab:Section("Weapon & Offset", "Right")
            secWeap:Toggle("weapon_melee", "Melee", true, APPLY.weapon_melee)
            secWeap:Toggle("weapon_sword", "Sword", false, APPLY.weapon_sword)
            secWeap:Toggle("weapon_fruit", "Fruit", false, APPLY.weapon_fruit)
            secWeap:Spacing()
            secWeap:Toggle("custom_offset", "Custom NPC Offset", false, APPLY.custom_offset)
            secWeap:SliderInt("offset_x", "Left / Right", 0, 200, 100, function(v) S.customOffsetX=v-100 end)
            secWeap:SliderInt("offset_y", "Up / Down", 0, 200, 123, function(v) S.customOffsetY=v-100 end)
            secWeap:SliderInt("offset_z", "Near / Far", 0, 200, 100, function(v) S.customOffsetZ=v-100 end)

            local secSpeed = tab:Section("Speeds", "Right")
            secSpeed:SliderInt("farm_speed", "Farm Speed", 50, 1000, 250, function(v) S.FARM_SPEED=v end)
            secSpeed:SliderInt("chest_speed", "Chest Speed", 50, 1000, 310, function(v) S.CHEST_SPEED=v end)
            secSpeed:SliderInt("fruit_speed", "Fruit Speed", 50, 1000, 210, function(v) S.FRUIT_SPEED=v end)
            secSpeed:SliderInt("npc_tween_speed", "NPC Tween Speed", 50, 1000, 250, function(v) S.NPC_TWEEN_SPEED=v end)

            local secTp = tab:Section("Teleports", "Right")
            secTp:Toggle("teleport_ember", "Auto TP Ember", false, APPLY.teleport_ember)
            secTp:Toggle("teleport_kitsune", "Goto Kitsune Island", false, APPLY.teleport_kitsune)
            secTp:Toggle("teleport_dealer", "TP Legendary Sword Dealer", false, APPLY.teleport_lsd)

            local secSea = tab:Section("Sea", "Right")
            secSea:Toggle("boat_fly", "Boat Fly", false, APPLY.boat_fly)
            secSea:SliderInt("boat_fly_speed", "Fly Speed", 1, 20, 5, function(v) S.boatFlySpeed=v end)
            secSea:SliderInt("danger_level_idx", "Danger Level # (1-"..#dangerLevels..")", 1, #dangerLevels, 1, function(v)
                S.dangerLevelIdx = v
            end)
            secSea:Button("Fly To Danger Level", function()
                local d = dangerLevels[S.dangerLevelIdx or 1]
                if d then
                    S.boatTweening=false; task.wait(0.05)
                    task.spawn(function() boatTweenTo(d.pos) end)
                end
            end)
            secSea:Button("Stop Boat", function()
                S.boatTweening=false
            end)

            local secCtrl = tab:Section("Control", "Right")
            secCtrl:Button("Kill Script", function()
                if _G.HauntedV2Stop then _G.HauntedV2Stop() end
            end)
        end)
    end
end)
if not okUI then print("[Haunted V2] UI ERROR: " .. tostring(errUI)) end

-- ─── Boat Fly ──────────────────────────────────────────────────
function getBoat()
    local char=LocalPlayer.Character
    local hrp=char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil end
    local boatsFolder=game.Workspace:FindFirstChild("Boats")
    if not boatsFolder then return nil end
    for _, b in pairs(boatsFolder:GetChildren()) do
        if b:IsA("Model") then
            local seat=b:FindFirstChildOfClass("VehicleSeat")
            if seat then
                local dx=seat.Position.X-hrp.Position.X
                local dy=seat.Position.Y-hrp.Position.Y
                local dz=seat.Position.Z-hrp.Position.Z
                if math.sqrt(dx*dx+dy*dy+dz*dz)<20 then return b end
            end
        end
    end
    return nil
end

function getBoatCameraVectors()
    local char=LocalPlayer.Character
    local hrp=char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return Vector3.new(0,0,-1), Vector3.new(1,0,0) end
    local cp=game.Workspace.CurrentCamera.Position
    local hp=hrp.Position
    local fx=hp.X-cp.X; local fz=hp.Z-cp.Z
    local fl=math.sqrt(fx*fx+fz*fz)
    if fl>0.001 then fx=fx/fl; fz=fz/fl else fx=0; fz=-1 end
    return Vector3.new(fx,0,fz), Vector3.new(-fz,0,fx)
end

function boatTweenTo(targetPos)
    S.currentBoat = getBoat()
    if not S.currentBoat then return end
    local primary=S.currentBoat.PrimaryPart
    if not primary then return end
    S.boatTweening=true
    primary.Position=Vector3.new(primary.Position.X, primary.Position.Y+50, primary.Position.Z)
    wait(0.1)
    local fixedY=primary.Position.Y
    local startX=primary.Position.X; local startZ=primary.Position.Z
    local dx=targetPos.X-startX; local dz=targetPos.Z-startZ
    local dist=math.sqrt(dx*dx+dz*dz)
    local duration=dist/(S.boatFlySpeed*100)
    local t0=os.clock()
    while S.boatTweening and running do
        local alpha=math.min((os.clock()-t0)/duration,1)
        primary.Position=Vector3.new(startX+dx*alpha, fixedY, startZ+dz*alpha)
        primary.Velocity=Vector3.new(0,0,0)
        primary.AssemblyLinearVelocity=Vector3.new(0,0,0)
        if alpha>=1 then break end
        wait(0.01)
    end
    S.boatTweening=false; S.currentBoat=nil; S.boatTween=nil
end

task.spawn(function()
    while running do
        task.wait()
        if not S.boatFlyEnabled or S.boatTweening then continue end
        pcall(function()
            local okB1, boat = pcall(getBoat)
            if not okB1 or not boat then return end
            local primary = boat.PrimaryPart
            if not primary then return end
        local fwd, right=getBoatCameraVectors()
        local mx, my, mz=0,0,0
        if iskeypressed(0x57,0) then mx=mx+fwd.X*S.boatFlySpeed;   mz=mz+fwd.Z*S.boatFlySpeed   end
        if iskeypressed(0x53,0) then mx=mx-fwd.X*S.boatFlySpeed;   mz=mz-fwd.Z*S.boatFlySpeed   end
        if iskeypressed(0x44,0) then mx=mx+right.X*S.boatFlySpeed; mz=mz+right.Z*S.boatFlySpeed end
        if iskeypressed(0x41,0) then mx=mx-right.X*S.boatFlySpeed; mz=mz-right.Z*S.boatFlySpeed end
        if iskeypressed(0x58,0) then my=my+S.boatFlySpeed end
        if iskeypressed(0x10,0) then my=my-S.boatFlySpeed end
        primary.Velocity=Vector3.new(0,0,0)
        primary.AssemblyLinearVelocity=Vector3.new(0,0,0)
        primary.Position=Vector3.new(primary.Position.X+mx, primary.Position.Y+my, primary.Position.Z+mz)
        end)
    end
end)

-- ─── Core helpers ─────────────────────────────────────────────
function tweenTo(hrp, targetPos, speed, checkFn)
    local startPos=hrp.Position
    local dx=targetPos.X-startPos.X; local dy=targetPos.Y-startPos.Y; local dz=targetPos.Z-startPos.Z
    local distance=math.sqrt(dx*dx+dy*dy+dz*dz)
    if distance<0.1 then return end
    local duration=distance/speed; local startTime=os.clock()
    while true do
        if not checkFn() then return end
        local alpha=math.min((os.clock()-startTime)/duration,1)
        hrp.Position=Vector3.new(startPos.X+dx*alpha, startPos.Y+dy*alpha, startPos.Z+dz*alpha)
        hrp.Velocity=Vector3.new(0,0,0); hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
        if alpha>=1 then break end
        task.wait()
    end
end

function isAlive(model)
    if not model or not model.Parent then return false end
    local hum=model:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health<=0 then return false end
    return true
end

function farmAttack(hrp, checkFn, enemyName, useTween, maxDistance)
    local attackRange=maxDistance or 500
    local okF, folder = pcall(function() return game.Workspace:FindFirstChild("Enemies") end)
    if not okF or not folder then return end
    local nearest, bestDist=nil, math.huge
    for _, model in pairs(folder:GetChildren()) do
        if model:IsA("Model") and isAlive(model) then
            if not enemyName or model.Name==enemyName then
                local root=model:FindFirstChild("HumanoidRootPart") or model:FindFirstChildOfClass("BasePart")
                if root then
                    local dx=root.Position.X-hrp.Position.X
                    local dy=root.Position.Y-hrp.Position.Y
                    local dz=root.Position.Z-hrp.Position.Z
                    local d=math.sqrt(dx*dx+dy*dy+dz*dz)
                    if d<bestDist and d<=attackRange then bestDist=d; nearest=model end
                end
            end
        end
    end
    if not nearest then return end
    task.spawn(function()
        while checkFn() and isAlive(nearest) do
            local eh=nearest:FindFirstChild("HumanoidRootPart")
            local hd=nearest:FindFirstChild("Head")
            if eh then eh.CanCollide=false end
            if hd then hd.CanCollide=false end
            task.wait()
        end
    end)
    task.spawn(function()
        while checkFn() and isAlive(nearest) do
            local head=nearest:FindFirstChild("Head")
            if head then head.Size=Vector3.new(50,50,50) end
            task.wait()
        end
    end)
    local lastClick=0
    local function hasSanguineArt()
        local bp=LocalPlayer:FindFirstChild("Backpack")
        if bp then for _,i in pairs(bp:GetChildren()) do if i.Name=="Sanguine Art" then return true end end end
        local char=LocalPlayer.Character
        if char then for _,i in pairs(char:GetChildren()) do if i.Name=="Sanguine Art" then return true end end end
        return false
    end
    while checkFn() and isAlive(nearest) do
        local tr=nearest:FindFirstChild("HumanoidRootPart") or nearest:FindFirstChildOfClass("BasePart")
        if tr then
            local xOffset=hasSanguineArt() and 15 or 0
            local ox = S.customOffset and S.customOffsetX or xOffset
            local oy = S.customOffset and S.customOffsetY or 23
            local oz = S.customOffset and S.customOffsetZ or 0
            local targetPos=Vector3.new(tr.Position.X+ox, tr.Position.Y+oy, tr.Position.Z+oz)
            if useTween then
                tweenTo(hrp,targetPos,S.FARM_SPEED,function() return checkFn() and isAlive(nearest) end)
            else
                hrp.Position=targetPos
                hrp.Velocity=Vector3.new(0,0,0); hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
            end
        end
        -- NPC Aura если включена — атака аурой (как в Auto Farm Lvl), иначе стандартная ЛКМ
        if not aura.enabled then
            local now=os.clock()
            if now-lastClick>=0.06 then mouse1click(); lastClick=now end
        end
        task.wait()
    end
end

-- ─── Farming loops ────────────────────────────────────────────
-- автосохранение чекбоксов и слайдеров при изменении
task.spawn(function()
    while running do
        local okA, errA = pcall(function()
            local curToggles, curSliders, dirty = {}, {}, false
            for _, key in ipairs(TOGGLE_SAVE_KEYS) do
                local v = uiGet(key, false) and true or false
                if not savedSettings or not savedSettings.toggles or savedSettings.toggles[key] ~= v then dirty = true end
                curToggles[key] = v
            end
            for _, key in ipairs(SLIDER_SAVE_KEYS) do
                local v = uiGet(key, 0)
                if not savedSettings or not savedSettings.sliders or savedSettings.sliders[key] ~= v then dirty = true end
                curSliders[key] = v
            end
            if dirty then
                savedSettings = { toggles = curToggles, sliders = curSliders }
                saveSettings(curToggles, curSliders)
            end
        end)
        if not okA then print("[Haunted V2] autosave error: " .. tostring(errA)) end
        _G.HAUNTED_SAVE_TICKS = (_G.HAUNTED_SAVE_TICKS or 0) + 1
        task.wait(0.5)
    end
end)

task.spawn(function()
    local lastChestCount=0
    while running do
        if S.autoFarming and not farmPriorityBlocked() then
            pcall(function()
            local ChestModels=game.Workspace:FindFirstChild("ChestModels")
            if ChestModels then
                local children=ChestModels:GetChildren()
                local count=#children
                if count~=lastChestCount then S.chestIndex=1; lastChestCount=count end
                if count>0 then
                    if S.chestIndex>count then S.chestIndex=1 end
                    local model=children[S.chestIndex]
                    if model then
                        local tp=model:FindFirstChild("RootPart")
                        if tp then
                            local char=LocalPlayer.Character
                            local hrp=char and char:FindFirstChild("HumanoidRootPart")
                            if hrp then tweenTo(hrp, Vector3.new(tp.Position.X,tp.Position.Y+3,tp.Position.Z), S.CHEST_SPEED, function() return S.autoFarming and not farmPriorityBlocked() end) end
                            S.chestIndex=S.chestIndex+1
                        else S.chestIndex=S.chestIndex+1 end
                    end
                end
            else lastChestCount=0 end
            end)
            task.wait(0.5)
        else task.wait(0.1) end
    end
end)

function getCurrentlyHeldTool()
    local char=LocalPlayer.Character
    if not char then return nil end
    for _,child in pairs(char:GetChildren()) do
        local okClass, className=pcall(function() return child.ClassName end)
        if okClass and className=="Tool" then
            return child
        end
    end
    return nil
end

function pressWeaponSlot(slot)
    local selectedKey=(slot==3) and 0x33 or 0x31
    pcall(function()
        setrobloxinput(true)
        keyrelease(selectedKey)
        task.wait(0.02)
        keypress(selectedKey)
        task.wait(0.1)
        keyrelease(selectedKey)
    end)

    if getCurrentlyHeldTool() then return true end

    local char=LocalPlayer and LocalPlayer.Character or nil
    local backpack=LocalPlayer and LocalPlayer:FindFirstChild("Backpack") or nil
    local hum=char and char:FindFirstChildOfClass("Humanoid") or nil
    if not char or not backpack then return false end

    local tools={}
    local okChildren, children=pcall(function() return backpack:GetChildren() end)
    if okChildren and children then
        for _,candidate in pairs(children) do
            local okTool, className=pcall(function() return candidate.ClassName end)
            if okTool and className=="Tool" then table.insert(tools,candidate) end
        end
    end

    local tool=tools[slot]
    if not tool then return false end

    local equipped=false
    if hum then
        local okEquip=pcall(function() hum:EquipTool(tool) end)
        if okEquip then
            local okParent, parent=pcall(function() return tool.Parent end)
            equipped=okParent and parent==char
        end
    end
    if not equipped then
        pcall(function() tool.Parent=char end)
        local okParent, parent=pcall(function() return tool.Parent end)
        equipped=okParent and parent==char
    end
    return equipped
end

task.spawn(function()
    while running do
        if S.autoFruits then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                pcall(function()
                local bestPart, bestDist=nil, math.huge
                for _, obj in pairs(game.Workspace:GetChildren()) do
                    local ff=obj:FindFirstChild("Fruit")
                    if ff then
                        local fp=ff:FindFirstChild("Fruit")
                        if fp and fp:IsA("BasePart") then
                            local okFp, fpPos=pcall(function() return fp.Position end)
                            local okHrp, hrpPos=pcall(function() return hrp.Position end)
                            if okFp and okHrp and fpPos and hrpPos then
                                local fx,fy,fz=fpPos.X,fpPos.Y,fpPos.Z
                                local hx,hy,hz=hrpPos.X,hrpPos.Y,hrpPos.Z
                                if fx and fy and fz and hx and hy and hz then
                                    local dx=fx-hx; local dy=fy-hy; local dz=fz-hz
                                    local dist=math.sqrt(dx*dx+dy*dy+dz*dz)
                                    if dist<bestDist then bestDist=dist; bestPart=fp end
                                end
                            end
                        end
                    end
                end
                if bestPart then
                    S.fruitPriorityActive=true

                    local okTarget, fruitPos=pcall(function() return bestPart.Position end)
                    local arrived=false
                    if okTarget and fruitPos and fruitPos.X and fruitPos.Y and fruitPos.Z then
                        tweenTo(hrp, Vector3.new(fruitPos.X,fruitPos.Y+3,fruitPos.Z), S.FRUIT_SPEED, function()
                            return S.autoFruits and bestPart and bestPart.Parent
                        end)
                        arrived=true
                    end

                    if arrived and S.autoFruits then
                        task.wait(1)
                        pressWeaponSlot(S.weaponSlot)
                    end

                    local fruitWaitStart=os.clock()
                    while S.autoFruits and bestPart and bestPart.Parent and os.clock()-fruitWaitStart<3 do
                        task.wait(0.05)
                    end

                    S.fruitPriorityActive=false
                else
                    S.fruitPriorityActive=false
                end
                end)
            end
            task.wait(0.1)
        else
            task.wait(0.1)
        end
    end
end)

task.spawn(function()
    while running do
        local farming=S.autoNpcFarm or S.autoFarmLevel
        if farming and not getCurrentlyHeldTool() then
            local selectedSlot=S.weaponSlot
            task.spawn(function() pressWeaponSlot(selectedSlot) end)
        end
        task.wait(0.25)
    end
end)

-- ─── Auto Farm Nearest (только враги из Enemies; атака как в Auto Farm Lvl) ───
task.spawn(function()
    while running do
        if S.autoFarmNearest and not farmPriorityBlocked() then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                farmAttack(hrp, function() return S.autoFarmNearest and not farmPriorityBlocked() end, nil, true, 1000)
                task.wait(0.1)
            else
                task.wait(0.2)
            end
        else
            task.wait(0.1)
        end
    end
end)

task.spawn(function()
    while running do
        if S.autoNpcFarm and not farmPriorityBlocked() then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                local island=islandList[S.selectedIsland]
                if not island then task.wait(0.5) continue end
                pcall(function()
                local ip=island.pos
                tweenTo(hrp, Vector3.new(ip.X,ip.Y,ip.Z), S.NPC_TWEEN_SPEED, function() return S.autoNpcFarm and not farmPriorityBlocked() end)
                task.wait(0.5)
                local char2=LocalPlayer.Character
                if char2 then for _,part in pairs(char2:GetChildren()) do if part:IsA("BasePart") then part.CanCollide=false end end end
                while S.autoNpcFarm and not farmPriorityBlocked() do
                    local hrp2=LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                    if not hrp2 then task.wait(0.1); break end
                    farmAttack(hrp2, function()
                        return S.autoNpcFarm and not farmPriorityBlocked()
                    end, nil, true, 1000)
                    task.wait(0.1)
                end
                end)
            end
            task.wait(0.1)
        else task.wait(0.1) end
    end
end)

-- ─── Auto Farm Level ──────────────────────────────────────────
function afl_loadQuestData()
    AFL.questData={}
    if AFL.currentSea==1 then
        AFL.questData.Sea1First={enemy="Trainee",questButton=1,ammountToKill=5}
        AFL.questData.Jungle1={enemy="Monkey",questButton=1,ammountToKill=6}
        AFL.questData.Jungle2={enemy="Gorilla",questButton=2,ammountToKill=8}
        AFL.questData.PirateVillage1={enemy="Pirate",questButton=1,ammountToKill=8}
        AFL.questData.PirateVillage2={enemy="Brute",questButton=2,ammountToKill=8}
        AFL.questData.DesertIsland1={enemy="Desert Bandit",questButton=1,ammountToKill=8}
        AFL.questData.DesertIsland2={enemy="Desert Officer",questButton=2,ammountToKill=6}
        AFL.questData.WinterIsland1={enemy="Snow Bandit",questButton=1,ammountToKill=7}
        AFL.questData.WinterIsland2={enemy="Snowman",questButton=2,ammountToKill=8}
        AFL.questData.MarineFortress={enemy="Chief Petty Officer",questButton=1,ammountToKill=8}
        AFL.questData.SkyIsland1={enemy="Sky Bandit",questButton=1,ammountToKill=7}
        AFL.questData.SkyIsland2={enemy="Dark Master",questButton=2,ammountToKill=8}
        AFL.questData.PrisonIsland1={enemy="Prisoner",questButton=1,ammountToKill=8}
        AFL.questData.PrisonIsland2={enemy="Dangerous Prisoner",questButton=2,ammountToKill=8}
        AFL.questData.ColosseumIsland1={enemy="Toga Warrior",questButton=1,ammountToKill=7}
        AFL.questData.MagmaIsland1={enemy="Military Soldier",questButton=1,ammountToKill=7}
        AFL.questData.MagmaIsland2={enemy="Military Spy",questButton=2,ammountToKill=8}
        AFL.questData.UnderWaterIsland1={enemy="Fishman Warrior",questButton=1,ammountToKill=8}
        AFL.questData.UnderWaterIsland2={enemy="Fishman Commando",questButton=2,ammountToKill=7}
        AFL.questData.SkyIsland3={enemy="God's Guard",questButton=1,ammountToKill=7}
        AFL.questData.SkyIsland4={enemy="Shanda",questButton=2,ammountToKill=9}
        AFL.questData.SkyIsland5={enemy="Royal Squad",questButton=1,ammountToKill=8}
        AFL.questData.SkyIsland6={enemy="Royal Soldier",questButton=2,ammountToKill=8}
        AFL.questData.FountainIsland1={enemy="Galley Pirate",questButton=1,ammountToKill=8}
        AFL.questData.FountainIsland2={enemy="Galley Captain",questButton=2,ammountToKill=9}
    elseif AFL.currentSea==2 then
        AFL.questData.RoseKingdom1={enemy="Raider",questButton=1,ammountToKill=8}
        AFL.questData.RoseKingdom2={enemy="Mercenary",questButton=2,ammountToKill=8}
        AFL.questData.Factory1={enemy="Swan Pirate",questButton=1,ammountToKill=8}
        AFL.questData.Factory2={enemy="Factory Staff",questButton=2,ammountToKill=8}
        AFL.questData.GreenZone1={enemy="Marine Lieutenant",questButton=1,ammountToKill=8}
        AFL.questData.GreenZone2={enemy="Marine Captain",questButton=2,ammountToKill=9}
        AFL.questData.Graveyard1={enemy="Zombie",questButton=1,ammountToKill=8}
        AFL.questData.Graveyard2={enemy="Vampire",questButton=2,ammountToKill=8}
        AFL.questData.Snow1={enemy="Snow Trooper",questButton=1,ammountToKill=8}
        AFL.questData.Snow2={enemy="Winter Warrior",questButton=2,ammountToKill=9}
        AFL.questData.ColdSide1={enemy="Lab Subordinate",questButton=1,ammountToKill=8}
        AFL.questData.ColdSide2={enemy="Horned Warrior",questButton=2,ammountToKill=9}
        AFL.questData.HotSide1={enemy="Magma Ninja",questButton=1,ammountToKill=8}
        AFL.questData.HotSide2={enemy="Lava Pirate",questButton=2,ammountToKill=8}
        AFL.questData.HauntedShip1={enemy="Ship Deckhand",questButton=1,ammountToKill=8}
        AFL.questData.HauntedShip2={enemy="Ship Engineer",questButton=2,ammountToKill=8}
        AFL.questData.WinterCastle1={enemy="Arctic Warrior",questButton=1,ammountToKill=8}
        AFL.questData.WinterCastle2={enemy="Snow Lurker",questButton=2,ammountToKill=8}
        AFL.questData.Wano1={enemy="Sea Soldier",questButton=1,ammountToKill=8}
        AFL.questData.Wano2={enemy="Water Fighter",questButton=2,ammountToKill=8}
    elseif AFL.currentSea==3 then
        AFL.questData.Port1={enemy="Pirate Millionaire",questButton=1,ammountToKill=8}
        AFL.questData.Port2={enemy="Pirate Billionaire",questButton=2,ammountToKill=8}
        AFL.questData.Hydra1={enemy="Dragon Crew Warrior",questButton=1,ammountToKill=8}
        AFL.questData.Hydra2={enemy="Dragon Crew Archer",questButton=2,ammountToKill=8}
        AFL.questData.Hydra3={enemy="Hydra Enforcer",questButton=1,ammountToKill=8}
        AFL.questData.Hydra4={enemy="Venemous Assailant",questButton=2,ammountToKill=8}
        AFL.questData.GreatTree1={enemy="Marine Commodore",questButton=1,ammountToKill=8}
        AFL.questData.GreatTree2={enemy="Marine Admiral",questButton=2,ammountToKill=8}
        AFL.questData.TurtleEntrance1={enemy="Fishman Raider",questButton=1,ammountToKill=8}
        AFL.questData.TurtleEntrance2={enemy="Fishman Captain",questButton=2,ammountToKill=8}
        AFL.questData.Mansion1={enemy="Forest Pirate",questButton=1,ammountToKill=8}
        AFL.questData.Mansion2={enemy="Mythological Pirate",questButton=2,ammountToKill=8}
        AFL.questData.TurtleCenter1={enemy="Jungle Pirate",questButton=1,ammountToKill=8}
        AFL.questData.TurtleCenter2={enemy="Musketeer Pirate",questButton=2,ammountToKill=8}
        AFL.questData.HauntedCastle1={enemy="Reborn Skeleton",questButton=1,ammountToKill=8}
        AFL.questData.HauntedCastle2={enemy="Living Zombie",questButton=2,ammountToKill=8}
        AFL.questData.HauntedCastle3={enemy="Demonic Soul",questButton=1,ammountToKill=8}
        AFL.questData.HauntedCastle4={enemy="Posessed Mummy",questButton=2,ammountToKill=8}
        AFL.questData.Peanut1={enemy="Peanut Scout",questButton=1,ammountToKill=8}
        AFL.questData.Peanut2={enemy="Peanut President",questButton=2,ammountToKill=8}
        AFL.questData.IceCream1={enemy="Ice Cream Chef",questButton=1,ammountToKill=8}
        AFL.questData.IceCream2={enemy="Ice Cream Commander",questButton=2,ammountToKill=8}
        AFL.questData.CakeLand1={enemy="Cookie Crafter",questButton=1,ammountToKill=8}
        AFL.questData.CakeLand2={enemy="Cake Guard",questButton=2,ammountToKill=8}
        AFL.questData.CakeLand3={enemy="Baking Staff",questButton=1,ammountToKill=8}
        AFL.questData.CakeLand4={enemy="Head Baker",questButton=2,ammountToKill=8}
        AFL.questData.Chocolate1={enemy="Cocoa Warrior",questButton=1,ammountToKill=8}
        AFL.questData.Chocolate2={enemy="Chocolate Bar Battler",questButton=2,ammountToKill=8}
        AFL.questData.Chocolate3={enemy="Sweet Thief",questButton=1,ammountToKill=8}
        AFL.questData.Chocolate4={enemy="Candy Rebel",questButton=2,ammountToKill=8}
        AFL.questData.NorthPole1={enemy="Candy Pirate",questButton=1,ammountToKill=8}
        AFL.questData.NorthPole2={enemy="Snow Demon",questButton=2,ammountToKill=8}
        AFL.questData.Tiki1Quest1={enemy="Isle Outlaw",questButton=1,ammountToKill=8}
        AFL.questData.Tiki1Quest2={enemy="Isle Boy",questButton=2,ammountToKill=8}
        AFL.questData.Tiki2Quest1={enemy="Sun-kissed Warrior",questButton=1,ammountToKill=8}
        AFL.questData.Tiki2Quest2={enemy="Isle Champion",questButton=2,ammountToKill=8}
        AFL.questData.Tiki3Quest1={enemy="Serpent Hunter",questButton=1,ammountToKill=8}
        AFL.questData.Tiki3Quest2={enemy="Skull Slayer",questButton=2,ammountToKill=8}
    end
end
afl_loadQuestData()

function afl_jitterClick(x, y)
    for i=1,5 do
        local ox=math.random(-3,3); local oy=math.random(-3,3)
        mousemoveabs(x+ox, y+oy); wait(0.03)
    end
end

function afl_getCharacter()
    local char=LocalPlayer.Character
    local hrp=char and char:FindFirstChild("HumanoidRootPart")
    if char and hrp then return char,hrp end
end

function afl_setCanCollide(on)
    local char=afl_getCharacter()
    if not char then return end
    for _,c in pairs(char:GetChildren()) do
        if c:IsA("BasePart") then c.CanCollide=not on end
    end
end

function afl_teleportTo(position)
    local char,hrp=afl_getCharacter()
    if not char then return end
    afl_setCanCollide(false)
    local cur=hrp.Position
    local dx=position.X-cur.X; local dy=position.Y-cur.Y; local dz=position.Z-cur.Z
    local dist=math.sqrt(dx*dx+dy*dy+dz*dz)
    local dur=dist/AFL.tweenSpeed
    local startTime=os.clock()
    while true do
        if not char.Parent or farmPriorityBlocked() then break end
        local alpha=math.min((os.clock()-startTime)/dur, 1)
        hrp.Position=Vector3.new(cur.X+dx*alpha, cur.Y+dy*alpha, cur.Z+dz*alpha)
        if alpha>=1 then break end
        wait(0.01)
    end
    if char.Parent then
        hrp.Velocity=Vector3.new(0,0,0)
        hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
    end
    afl_setCanCollide(true)
end

function afl_getLevels()
    if not AFL.autofarmByLevel then return end
    local ok,level=pcall(function() return LocalPlayer.Data.Level.Value end)
    if not ok or not level then return end
    local seaTable=AFL.levelFarmTable[AFL.currentSea]
    if not seaTable then return end
    for _,data in ipairs(seaTable) do
        if level>=data[1] and level<data[2] and AFL.questData[data[3]] then
            AFL.npcToFarm=data[3]; return
        end
    end
    for i=#seaTable,1,-1 do
        if AFL.questData[seaTable[i][3]] then AFL.npcToFarm=seaTable[i][3]; return end
    end
end

function afl_setQuest()
    if not AFL.enableGetQuest then return end
    local quest=AFL.questData and AFL.questData[AFL.npcToFarm]
    if not quest then return end
    wait(0.5); mouse1press(); mouse1release(); wait(1.1)
    local ok,dialogue=pcall(function() return LocalPlayer.PlayerGui.Main.Dialogue end)
    if not ok or not dialogue then return end
    local function getBtnCenter(name)
        local btn=dialogue:FindFirstChild(name)
        if not btn then return nil end
        local p=btn.AbsolutePosition; local s=btn.AbsoluteSize
        return Vector2.new(p.X+s.X/2, p.Y+s.Y/1.25)
    end
    local opt1=getBtnCenter("Option1"); local opt2=getBtnCenter("Option2")
    if quest.questButton==1 and opt1 then
        afl_jitterClick(opt1.X,opt1.Y); mouse1press(); mouse1release()
    elseif opt2 then
        afl_jitterClick(opt2.X,opt2.Y); mouse1press(); mouse1release()
    end
    wait(0.5)
    if opt1 then afl_jitterClick(opt1.X,opt1.Y); mouse1press(); mouse1release() end

    -- Клик через 800мс после принятия квеста, чтобы убрать надпись "Задание принято"
    wait(0.8)
    mouse1press()
    mouse1release()
end

function afl_getNextNpc()
    local quest=AFL.questData[AFL.npcToFarm]; if not quest then return end
    local _,root=afl_getCharacter(); if not root then return end
    local cur=root.Position; local best,bestD=nil,math.huge
    local ok,enemies=pcall(function() return workspace.Enemies:GetChildren() end)
    if not ok then return end
    for _,enemy in pairs(enemies) do
        if enemy and enemy.Parent then
            local hrp=enemy:FindFirstChild("HumanoidRootPart")
            local hum=enemy:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health>0 and string.find(enemy.Name,quest.enemy,1,true) then
                local dx=hrp.Position.X-cur.X; local dy=hrp.Position.Y-cur.Y; local dz=hrp.Position.Z-cur.Z
                local d=dx*dx+dy*dy+dz*dz
                if d<bestD then bestD=d; best=enemy end
            end
        end
    end
    return best
end

function afl_farmNpcs()
    local kills=0
    afl_getLevels()
    if not AFL.npcToFarm then wait(1); return end
    local function pressNevermind()
        local ok,dialogue=pcall(function() return LocalPlayer.PlayerGui.Main.Dialogue end)
        if not ok or not dialogue then return end
        local btn=dialogue:FindFirstChild("Option3"); if not btn then return end
        local p=btn.AbsolutePosition; local s=btn.AbsoluteSize
        local v=Vector2.new(p.X+s.X/2, p.Y+s.Y/1.25)
        afl_jitterClick(v.X,v.Y); mouse1press(); mouse1release()
    end
    if farmPriorityBlocked() then return end
    if AFL.islandPositions[AFL.npcToFarm] and AFL.waitPositions[AFL.npcToFarm] then
        if farmPriorityBlocked() then return end
        afl_teleportTo(AFL.islandPositions[AFL.npcToFarm])
        wait(0.5); afl_setQuest(); wait(0.5)
        afl_teleportTo(AFL.waitPositions[AFL.npcToFarm]); wait(0.5)
    end
    while S.autoFarmLevel and running do
        if farmPriorityBlocked() then wait(0.1); continue end
        local ok,curLevel=pcall(function() return LocalPlayer.Data.Level.Value end)
        if ok and curLevel and curLevel~=AFL.lastLevel then
            AFL.lastLevel=curLevel; local old=AFL.npcToFarm; afl_getLevels()
            if old~=AFL.npcToFarm and AFL.npcToFarm and AFL.islandPositions[AFL.npcToFarm] then
                kills=0; afl_teleportTo(AFL.islandPositions[AFL.npcToFarm])
                wait(0.5); afl_setQuest(); wait(0.5)
                afl_teleportTo(AFL.waitPositions[AFL.npcToFarm]); wait(0.5)
                continue
            end
        end
        local quest=AFL.questData[AFL.npcToFarm]
        local maxKills=quest and quest.ammountToKill or 8
        if kills>=maxKills then
            kills=0
            afl_teleportTo(AFL.islandPositions[AFL.npcToFarm]); wait(0.5)
            afl_setQuest(); wait(0.5)
            afl_teleportTo(AFL.waitPositions[AFL.npcToFarm]); wait(0.5)
        end
        if AFL.selectedNpc and AFL.questData[AFL.npcToFarm] then
            if not string.find(AFL.selectedNpc.Name,AFL.questData[AFL.npcToFarm].enemy,1,true) then AFL.selectedNpc=nil end
        end
        if not AFL.selectedNpc or not AFL.selectedNpc.Parent then
            local attempts=0
            repeat AFL.selectedNpc=afl_getNextNpc(); attempts=attempts+1; wait(0.05) until AFL.selectedNpc or attempts>15
            if not AFL.selectedNpc then
                if AFL.waitPositions[AFL.npcToFarm] then afl_teleportTo(AFL.waitPositions[AFL.npcToFarm]) end
                wait(0.5); continue
            end
        end
        local hrp=AFL.selectedNpc:FindFirstChild("HumanoidRootPart")
        local hum=AFL.selectedNpc:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum or hum.Health<=0 then AFL.selectedNpc=nil; wait(0.05); continue end
        local fightStart=os.clock()
        while hum and hum.Health>0 and AFL.selectedNpc.Parent and S.autoFarmLevel and not farmPriorityBlocked() do
            if not hrp or not hrp.Parent then break end
            if os.clock()-fightStart>50 then pressNevermind(); AFL.selectedNpc=nil; break end
            if AFL.selectedNpc.Head then
                AFL.selectedNpc.Head.Size=Vector3.new(75,75,75); AFL.selectedNpc.Head.CanCollide=false
            end
            local ok2,ppos=pcall(function() return hrp.Position end)
            if ok2 and ppos and ppos.X then
                afl_teleportTo(Vector3.new(ppos.X,ppos.Y+45,ppos.Z))
            end
            -- NPC Aura если включена, иначе стандартная атака через ЛКМ
            if not aura.enabled then
                mouse1press(); mouse1release()
            end
            hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
            if AFL.autoV4 then keypress(0x59); keyrelease(0x59) end
            if AFL.autoV3 then keypress(0x54); keyrelease(0x54) end
            wait(0.05)
            hrp=AFL.selectedNpc:FindFirstChild("HumanoidRootPart")
            hum=AFL.selectedNpc:FindFirstChildOfClass("Humanoid")
        end
        if hum and hum.Health<=0 then kills=kills+1; AFL.selectedNpc=nil end
    end
end

task.spawn(function()
    while running do
        if S.autoFarmLevel and not farmPriorityBlocked() then pcall(afl_farmNpcs) end
        wait(0.5)
    end
end)

-- ================= FRUIT DETECTION (из Test.lua) =================
local function getFruitPart(model)
    return model:FindFirstChild("Handle")
        or model:FindFirstChild("Fruit")
        or model:FindFirstChild("RootPart")
        or model:FindFirstChildOfClass("MeshPart")
        or model:FindFirstChildOfClass("Part")
        or (model:IsA("BasePart") and model)
end

local function getFruitName(model)
    local rawName = model.Name
    if rawName == "Fruit " or rawName == "Fruit" then
        local inner = model:FindFirstChild("Fruit")
        if inner and inner.Name ~= "Fruit" and inner.Name ~= "" then
            return inner.Name
        end
        return "Devil Fruit"
    end
    return rawName
end

local function isFruitObject(child)
    local nameLower = child.Name:lower()
    return nameLower:find("fruit") or (child.ClassName == "Tool" and child:FindFirstChild("Handle"))
end

-- ================= CHEST DETECTION (из Test.lua) =================
local function getChestParts()
    local chests = {}
    local cm = workspace:FindFirstChild("ChestModels")
    if not cm then return chests end
    for _, chest in ipairs(cm:GetChildren()) do
        if chest.ClassName == "Model" then
            local part = chest:FindFirstChild("RootPart") or chest:FindFirstChild("PushBox")
            if part then
                chests[#chests + 1] = part
            end
        end
    end
    return chests
end

-- ================= ESP (нативный RegisterModel, из Test.lua) =================
local function createFruitESP(model, part, name)
    local ok, handle = pcall(function()
        return RegisterModel({
            entry = model,
            ShouldDraw = function() return uiGet("fruit_esp", true) end,
            GetHead = function(m) return getFruitPart(m) or part end,
            GetRoot = function(m) return getFruitPart(m) or part end,
            GetDisplayName = function() return name end,
            GetHealth = function() return 100 end,
            GetMaxHealth = function() return 100 end
        })
    end)
    return ok and handle or nil
end

local function createChestESP(model, part)
    local ok, handle = pcall(function()
        return RegisterModel({
            entry = model,
            ShouldDraw = function() return uiGet("chest_esp", false) end,
            GetHead = function() return part end,
            GetRoot = function() return part end,
            GetDisplayName = function() return "Chest" end,
            GetHealth = function() return 100 end,
            GetMaxHealth = function() return 100 end
        })
    end)
    return ok and handle or nil
end

local function createEnemyESP(model, part)
    local ok, handle = pcall(function()
        return RegisterModel({
            entry = model,
            ShouldDraw = function() return uiGet("enemies_esp", false) end,
            GetHead = function(m) return m:FindFirstChild("Head") or part end,
            GetRoot = function(m) return m:FindFirstChild("HumanoidRootPart") or part end,
            GetDisplayName = function(m) return m.Name end,
            GetHealth = function(m)
                local h = m:FindFirstChildOfClass("Humanoid")
                return h and h.Health or 100
            end,
            GetMaxHealth = function(m)
                local h = m:FindFirstChildOfClass("Humanoid")
                return h and h.MaxHealth or 100
            end
        })
    end)
    return ok and handle or nil
end

local function createNpcESP(model, part)
    local ok, handle = pcall(function()
        return RegisterModel({
            entry = model,
            ShouldDraw = function() return uiGet("npcs_esp", false) end,
            GetHead = function(m) return m:FindFirstChild("Head") or part end,
            GetRoot = function(m) return m:FindFirstChild("HumanoidRootPart") or part end,
            GetDisplayName = function(m) return m.Name end,
            GetHealth = function(m)
                local h = m:FindFirstChildOfClass("Humanoid")
                return h and h.Health or 100
            end,
            GetMaxHealth = function(m)
                local h = m:FindFirstChildOfClass("Humanoid")
                return h and h.MaxHealth or 100
            end
        })
    end)
    return ok and handle or nil
end

-- ================= COLLECTOR (0.5s, из Test.lua) =================
task.spawn(function()
    while running do
        pcall(function()
            -- ---- Fruits ----
            local seenFruits = {}
            for _, child in ipairs(workspace:GetChildren()) do
                if isFruitObject(child) and (child:IsA("Model") or child:IsA("Tool") or child:IsA("BasePart")) then
                    local addr = child.Address
                    if addr then
                        seenFruits[addr] = true
                        local entry = fruitCache[addr]

                        if uiGet("fruit_esp", true) then
                            if not entry then
                                local part = getFruitPart(child)
                                if part then
                                    local name = getFruitName(child)
                                    local handle = createFruitESP(child, part, name)
                                    if handle then
                                        fruitCache[addr] = { handle = handle, part = part, name = name }
                                    end
                                end
                            end
                        else
                            if entry then
                                pcall(function() entry.handle:Remove() end)
                                fruitCache[addr] = nil
                            end
                        end

                        if not notifiedFruits[addr] then
                            notifiedFruits[addr] = true
                            sendNotify("Haunted V2", "Найден фрукт: " .. getFruitName(child), 3)
                        end
                    end
                end
            end

            for addr, info in pairs(fruitCache) do
                if not seenFruits[addr] then
                    pcall(function() info.handle:Remove() end)
                    fruitCache[addr] = nil
                end
            end

            -- ---- Chests ----
            local chestFolder = workspace:FindFirstChild("ChestModels")
            if chestFolder then
                local seenChests = {}
                for _, obj in ipairs(chestFolder:GetChildren()) do
                    if obj.ClassName == "Model" then
                        local addr = obj.Address
                        if addr then
                            seenChests[addr] = true
                            local entry = chestCache[addr]
                            if uiGet("chest_esp", false) then
                                if not entry then
                                    local part = obj:FindFirstChild("RootPart") or obj:FindFirstChild("PushBox")
                                    if part then
                                        local handle = createChestESP(obj, part)
                                        if handle then
                                            chestCache[addr] = { handle = handle, part = part }
                                        end
                                    end
                                end
                            else
                                if entry then
                                    pcall(function() entry.handle:Remove() end)
                                    chestCache[addr] = nil
                                end
                            end
                        end
                    end
                end
                for addr, info in pairs(chestCache) do
                    if not seenChests[addr] then
                        pcall(function() info.handle:Remove() end)
                        chestCache[addr] = nil
                    end
                end
            else
                for addr, info in pairs(chestCache) do
                    pcall(function() info.handle:Remove() end)
                    chestCache[addr] = nil
                end
            end

            -- ---- Enemies ----
            local enemiesFolder = workspace:FindFirstChild("Enemies")
            if enemiesFolder then
                local seenEnemies = {}
                for _, obj in ipairs(enemiesFolder:GetChildren()) do
                    if obj.ClassName == "Model" then
                        local addr = obj.Address
                        if addr then
                            seenEnemies[addr] = true
                            local entry = enemyCache[addr]
                            if uiGet("enemies_esp", false) then
                                if not entry then
                                    local part = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head")
                                    if part then
                                        local handle = createEnemyESP(obj, part)
                                        if handle then
                                            enemyCache[addr] = { handle = handle }
                                        end
                                    end
                                end
                            else
                                if entry then
                                    pcall(function() entry.handle:Remove() end)
                                    enemyCache[addr] = nil
                                end
                            end
                        end
                    end
                end
                for addr, info in pairs(enemyCache) do
                    if not seenEnemies[addr] then
                        pcall(function() info.handle:Remove() end)
                        enemyCache[addr] = nil
                    end
                end
            else
                for addr, info in pairs(enemyCache) do
                    pcall(function() info.handle:Remove() end)
                    enemyCache[addr] = nil
                end
            end

            -- ---- NPCs ----
            local npcsFolder = workspace:FindFirstChild("NPCs")
            if npcsFolder then
                local seenNpcs = {}
                for _, obj in ipairs(npcsFolder:GetChildren()) do
                    if obj.ClassName == "Model" then
                        local addr = obj.Address
                        if addr then
                            seenNpcs[addr] = true
                            local entry = npcCache[addr]
                            if uiGet("npcs_esp", false) then
                                if not entry then
                                    local part = obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head")
                                    if part then
                                        local handle = createNpcESP(obj, part)
                                        if handle then
                                            npcCache[addr] = { handle = handle }
                                        end
                                    end
                                end
                            else
                                if entry then
                                    pcall(function() entry.handle:Remove() end)
                                    npcCache[addr] = nil
                                end
                            end
                        end
                    end
                end
                for addr, info in pairs(npcCache) do
                    if not seenNpcs[addr] then
                        pcall(function() info.handle:Remove() end)
                        npcCache[addr] = nil
                    end
                end
            else
                for addr, info in pairs(npcCache) do
                    pcall(function() info.handle:Remove() end)
                    npcCache[addr] = nil
                end
            end

            -- ---- Legendary Sword Dealer ----
            local function checkLSD(obj)
                if obj and obj.Name and obj.Name:lower():find("legendary sword dealer", 1, true) then
                    local addr = obj.Address
                    if addr and not notifiedLSD[addr] then
                        notifiedLSD[addr] = true
                        sendNotify("Haunted V2", "Legendary Sword Dealer найден!", 5)
                    end
                end
            end
            for _, obj in ipairs(workspace:GetChildren()) do
                checkLSD(obj)
            end
            if npcsFolder then
                for _, obj in ipairs(npcsFolder:GetChildren()) do
                    checkLSD(obj)
                end
            end
        end)
        task.wait(0.5)
    end
end)

-- ─── Combat loops ─────────────────────────────────────────────
task.spawn(function()
    while running do
        pcall(function()
            local folder=game.Workspace:FindFirstChild("Enemies")
            if folder then
                for _, model in pairs(folder:GetChildren()) do
                    if model:IsA("Model") then
                        local eh=model:FindFirstChild("HumanoidRootPart")
                        local hd=model:FindFirstChild("Head")
                        if eh then eh.CanCollide=false end
                        if hd then hd.CanCollide=false end
                    end
                end
            end
        end)
        task.wait(0.5)
    end
end)

-- Custom Pull (единственный оставшийся пулл)
task.spawn(function()
    while running do
        pcall(function()
            if S.customPull then
                local char=LocalPlayer.Character
                local myHrp=char and char:FindFirstChild("HumanoidRootPart")
                if myHrp then
                    local pullPoint=Vector3.new(myHrp.Position.X+S.customPullX, myHrp.Position.Y+S.customPullY, myHrp.Position.Z+S.customPullZ)
                    local folder=game.Workspace:FindFirstChild("Enemies")
                    if folder then
                        for _, model in pairs(folder:GetChildren()) do
                            if model:IsA("Model") then
                                task.spawn(function()
                                    local hrp=model:FindFirstChild("HumanoidRootPart")
                                    if hrp then hrp.CanCollide=false; hrp.Position=pullPoint end
                                end)
                            end
                        end
                    end
                end
            end
        end)
        task.wait(0.001)
    end
end)

-- ─── Teleport loops ───────────────────────────────────────────
-- Ember: TP-скан + удержание скорости в одном потоке
task.spawn(function()
    local lastScan=0
    while running do
        task.wait()
        if S.teleportEmber then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                hrp.Velocity=Vector3.new(0,1,0); hrp.AssemblyLinearVelocity=Vector3.new(0,1,0)
                if os.clock()-lastScan>=0.5 then
                    lastScan=os.clock()
                    local okE = pcall(function()
                    for _, obj in pairs(game.Workspace:GetChildren()) do
                        if obj.Name=="EmberTemplate" and obj:IsA("Model") then
                            local part=obj:FindFirstChild("Part")
                            if part and part:IsA("BasePart") then
                                hrp.Position=Vector3.new(part.Position.X, part.Position.Y+3, part.Position.Z)
                                hrp.Velocity=Vector3.new(0,0,0); hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
                                task.wait(0.5)
                            end
                        end
                    end
                    end)
                end
            end
        end
    end
end)

-- Kitsune: глайд-Tween + удержание скорости в одном потоке
task.spawn(function()
    local lastTp=0
    while running do
        task.wait()
        if S.teleportKitsune then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then
                hrp.Velocity=Vector3.new(0,0,0); hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
                if os.clock()-lastTp>=2 then
                    lastTp=os.clock()
                    local okK, map = pcall(function() return game.Workspace:FindFirstChild("Map") end)
                    if not okK then map = nil end
                    if map then
                        local kitsune=map:FindFirstChild("KitsuneIsland")
                        if kitsune then
                            local lampPost=kitsune:FindFirstChild("LampPost")
                            if lampPost then
                                local part=lampPost:FindFirstChild("Part")
                                if part and part:IsA("BasePart") then
                                    local startPos=hrp.Position
                                    local endPos=Vector3.new(part.Position.X, part.Position.Y+3, part.Position.Z)
                                    local duration=2; local startTime=os.clock()
                                    while S.teleportKitsune and os.clock()-startTime<duration do
                                        local progress=(os.clock()-startTime)/duration
                                        hrp.Position=Vector3.new(
                                            startPos.X+(endPos.X-startPos.X)*progress,
                                            startPos.Y+(endPos.Y-startPos.Y)*progress,
                                            startPos.Z+(endPos.Z-startPos.Z)*progress
                                        )
                                        task.wait(0.05)
                                    end
                                    if S.teleportKitsune then
                                        hrp.Position=endPos
                                        hrp.Velocity=Vector3.new(0,0,0); hrp.AssemblyLinearVelocity=Vector3.new(0,0,0)
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end
end)

-- ─── TP к Legendary Sword Dealer (как к сундуку, авто-выкл по прибытии) ───
task.spawn(function()
    while running do
        task.wait(0.3)
        pcall(function()
            if not S.teleportLSD then return end
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if not hrp then return end
            -- поиск дилера в workspace и папке NPCs
            local target=nil
            local function scanDealer(container)
                for _, obj in ipairs(container:GetChildren()) do
                    if obj.Name and obj.Name:lower():find("legendary sword dealer", 1, true) then
                        local part = obj:FindFirstChild("HumanoidRootPart")
                            or obj:FindFirstChild("Head")
                            or obj:FindFirstChildOfClass("BasePart")
                        if part then target = part; return true end
                    end
                end
                return false
            end
            local found = false
            pcall(function() found = scanDealer(workspace) end)
            if not found then
                local npcsFolder = workspace:FindFirstChild("NPCs")
                if npcsFolder then pcall(function() found = scanDealer(npcsFolder) end) end
            end
            if found and target then
                local pos = target.Position
                local dest = Vector3.new(pos.X, pos.Y + 3, pos.Z)
                tweenTo(hrp, dest, S.CHEST_SPEED, function() return S.teleportLSD and not farmPriorityBlocked() end)
                -- прибыли: авто-выключение чекбокса
                if (hrp.Position - dest).Magnitude < 15 then
                    S.teleportLSD = false
                    uiSet("teleport_dealer", false)
                    sendNotify("Haunted V2", "Прибыл к Legendary Sword Dealer", 3)
                    print("[Haunted V2] TP LSD: arrived, toggle auto-off")
                end
            end
        end)
    end
end)

-- ─── Auto Raid ────────────────────────────────────────────────
task.spawn(function()
    while running do
        task.wait(0.5)
        if not S.autoRaid then
            S.raidTweenActive=false
        else
            local okM, map = pcall(function() return game.Workspace:FindFirstChild("Map") end)
            if not okM then map = nil end
            local raidMap=map and map:FindFirstChild("RaidMap")
            if raidMap then
                local highestIsland=0
                for _, child in pairs(raidMap:GetChildren()) do
                    local num=tonumber(string.sub(child.Name,11))
                    if string.sub(child.Name,1,10)=="RaidIsland" and num and num>highestIsland then highestIsland=num end
                end
                if highestIsland>S.raidLastIslandNum then
                    S.raidLastIslandNum=highestIsland; S.raidTweenActive=true
                    task.spawn(function()
                        local island
                        for _=1,20 do island=raidMap:FindFirstChild("RaidIsland"..highestIsland); if island then break end; task.wait(0.2) end
                        if not island then S.raidTweenActive=false; return end
                        local cpos=nil
                        for _=1,10 do
                            local candidates={}
                            local pp=island.PrimaryPart
                            if pp then table.insert(candidates,pp) end
                            for _,p in pairs(island:GetDescendants()) do if p:IsA("BasePart") then table.insert(candidates,p) end end
                            for _,p in pairs(candidates) do
                                local ok,pos=pcall(function() return p.Position end)
                                if ok and pos and pos.X then cpos=pos; break end
                            end
                            if cpos then break end
                            task.wait(0.3)
                        end
                        if not cpos then S.raidTweenActive=false; return end
                        local myHrp
                        for _=1,30 do
                            local c=LocalPlayer.Character; myHrp=c and c:FindFirstChild("HumanoidRootPart")
                            if myHrp then break end; task.wait(0.2)
                        end
                        if not myHrp then S.raidTweenActive=false; return end
                        local tx=cpos.X; local ty=cpos.Y+100; local tz=cpos.Z
                        local startX=myHrp.Position.X; local startY=myHrp.Position.Y; local startZ=myHrp.Position.Z
                        local dx=tx-startX; local dy=ty-startY; local dz=tz-startZ
                        local dist=math.sqrt(dx*dx+dy*dy+dz*dz)
                        local duration=dist/200; local t0=os.clock(); local velTick=os.clock()
                        while S.autoRaid and S.raidTweenActive do
                            local c2=LocalPlayer.Character
                            local hrp2=c2 and c2:FindFirstChild("HumanoidRootPart")
                            if not hrp2 then task.wait(0.1); continue end
                            local alpha=math.min((os.clock()-t0)/duration,1)
                            hrp2.Position=Vector3.new(startX+dx*alpha, startY+dy*alpha, startZ+dz*alpha)
                            if os.clock()-velTick>=0.5 then
                                hrp2.Velocity=Vector3.new(0,0,0); hrp2.AssemblyLinearVelocity=Vector3.new(0,0,0)
                                velTick=os.clock()
                            end
                            if alpha>=1 then break end
                            task.wait(0.01)
                        end
                        S.raidTweenActive=false
                    end)
                end
            end
        end
    end
end)

task.spawn(function()
    while running do
        if S.autoRaid and not S.raidTweenActive then
            local char=LocalPlayer.Character
            local hrp=char and char:FindFirstChild("HumanoidRootPart")
            if hrp then farmAttack(hrp, function() return S.autoRaid and not S.raidTweenActive end, nil) end
            task.wait(0.1)
        else task.wait(0.1) end
    end
end)

-- ─── NPC Aura loop ────────────────────────────────────────────
task.spawn(function()
    while running do
        if aura.enabled then
            if aura_ensureRemotes() then
                local okN, enemies = pcall(aura_getEnemies)
                if not okN then enemies = {} end
                aura.targetCount = #enemies
                if aura.targetCount > 0 then
                    table.sort(enemies, function(a,b) return a.dist < b.dist end)
                    aura.firstName = enemies[1].enemy.Name or "Unknown"
                else
                    aura.firstName = "None"
                end
                aura_attack(enemies)
            end
            task.wait(0.05)
        else
            task.wait(0.1)
        end
    end
end)

-- ─── PvP Aura loop ────────────────────────────────────────────
task.spawn(function()
    while running do
        if _pvpAuraEnabled then
            if pvp_ensureRemotes() then
                local okP, player, part = pcall(pvp_getTarget)
                if okP then pvp_attack(part) end
            end
            task.wait(0.05)
        else
            task.wait(0.1)
        end
    end
end)

-- ─── Auto Fish: F8 hotkey + UI toggle sync (совмещённый цикл) ───
local TOGGLE_KEYS = {
    "auto_farm_chest","auto_farm_fruits","auto_npc_farm","auto_farm_nearest","auto_farm_level",
    "teleport_ember","teleport_kitsune","teleport_dealer","pvp_aura","npc_aura",
    "auto_fish","boat_fly","custom_pull","custom_offset",
    "weapon_melee","weapon_sword","weapon_fruit","auto_raid",
}
local prevToggle = {}
task.spawn(function()
    local acc = 0
    while running do
        task.wait(0.05)
        -- F8 hotkey
        if iskeypressed(FishConfig.Keybind) then
            if not FishState._KeyCooldown then
                FishState._KeyCooldown=true
                if FishState.Running then
                    APPLY.auto_fish(false)
                else
                    APPLY.auto_fish(true)
                end
                prevToggle["auto_fish"] = FishState.Running and true or false
                task.wait(0.3); FishState._KeyCooldown=false
            end
        end
        -- toggle sync каждые ~0.5с
        acc = acc + 0.05
        if acc >= 0.5 then
            acc = 0
            local okT, errT = pcall(function()
                for _, key in ipairs(TOGGLE_KEYS) do
                    local v = uiGet(key, false) and true or false
                    if v ~= prevToggle[key] then
                        prevToggle[key] = v
                        local fn = APPLY[key]
                        if fn then pcall(fn, v) end
                    end
                end
            end)
            if not okT then print("[Haunted V2] toggle sync error: " .. tostring(errT)) end
            _G.HAUNTED_SYNC_TICKS = (_G.HAUNTED_SYNC_TICKS or 0) + 1
        end
    end
end)

-- применяем сохранённые настройки (чекбоксы и слайдеры)
if savedSettings then
    pcall(function()
        if savedSettings.toggles then
            for k, v in pairs(savedSettings.toggles) do uiSet(k, v) end
        end
        if savedSettings.sliders then
            for k, v in pairs(savedSettings.sliders) do
                -- валидация: все слайдеры в диапазоне 0..1000, отсекаем устаревшие значения
                if type(v) == "number" and v >= 0 and v <= 1000 then uiSet(k, v) end
            end
        end
    end)
end

-- слайдеры: просто читаем актуальные значения
task.spawn(function()
    while running do
        local okS, errS = pcall(function()
            S.selectedIsland   = uiGet("npc_island_idx", S.selectedIsland)
            S.customOffsetX    = uiGet("offset_x", S.customOffsetX + 100) - 100
            S.customOffsetY    = uiGet("offset_y", S.customOffsetY + 100) - 100
            S.customOffsetZ    = uiGet("offset_z", S.customOffsetZ + 100) - 100
            S.FARM_SPEED       = uiGet("farm_speed", S.FARM_SPEED)
            S.CHEST_SPEED      = uiGet("chest_speed", S.CHEST_SPEED)
            S.FRUIT_SPEED      = uiGet("fruit_speed", S.FRUIT_SPEED)
            S.NPC_TWEEN_SPEED  = uiGet("npc_tween_speed", S.NPC_TWEEN_SPEED)
            S.boatFlySpeed     = uiGet("boat_fly_speed", S.boatFlySpeed)
            S.dangerLevelIdx   = uiGet("danger_level_idx", S.dangerLevelIdx)
            _pvpAuraMaxDist    = uiGet("pvp_aura_range", _pvpAuraMaxDist)
            aura.maxDist       = uiGet("npc_aura_range", aura.maxDist)
            S.customPullX      = uiGet("custom_pull_x", S.customPullX + 100) - 100
            S.customPullY      = uiGet("custom_pull_y", S.customPullY + 100) - 100
            S.customPullZ      = uiGet("custom_pull_z", S.customPullZ + 100) - 100
        end)
        if not okS then print("[Haunted V2] slider sync error: " .. tostring(errS)) end
        _G.HAUNTED_SLIDER_TICKS = (_G.HAUNTED_SLIDER_TICKS or 0) + 1
        task.wait(0.5)
    end
end)

-- поток-жертва: последний запущенный поток в Matcha может не получить слот планировщика
task.spawn(function()
    while running do
        task.wait(1)
    end
end)

-- ─── Stop handler ─────────────────────────────────────────────
_G.HauntedV2Stop = function()
    if not running then return end
    running = false
    _G.HauntedV2Active = false

    S.autoFarming=false; S.autoFruits=false; S.fruitPriorityActive=false
    S.autoNpcFarm=false; S.autoFarmNearest=false; S.autoFarmLevel=false; S.autoFish=false
    S.teleportEmber=false; S.teleportKitsune=false; S.teleportLSD=false; S.autoRaid=false
    S.customPull=false; S.boatFlyEnabled=false; S.boatTweening=false
    S.customOffset=false
    aura.enabled=false
    _pvpAuraEnabled=false

    FishState.Running=false
    fish_release()

    -- чистим нативные ESP-хендлы
    for addr, v in pairs(fruitCache) do
        pcall(function() v.handle:Remove() end)
        fruitCache[addr] = nil
    end
    for addr, v in pairs(chestCache) do
        pcall(function() v.handle:Remove() end)
        chestCache[addr] = nil
    end
    for addr, v in pairs(enemyCache) do
        pcall(function() v.handle:Remove() end)
        enemyCache[addr] = nil
    end
    for addr, v in pairs(npcCache) do
        pcall(function() v.handle:Remove() end)
        npcCache[addr] = nil
    end

    pcall(function()
        if UI and UI.RemoveTab then
            UI.RemoveTab("Haunted V2")
        end
    end)

    print("[Haunted V2] Stopped")
end

print("[Haunted V2] Loaded | Place: " .. tostring(game.PlaceId))
```
