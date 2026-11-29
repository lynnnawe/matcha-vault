---
title: "DOMAIN.lua"
repo: "Raizel122103/Domain"
author: "Raizel122103"
source: "https://github.com/Raizel122103/Domain/blob/HEAD/DOMAIN.lua"
path: "DOMAIN.lua"
game: "Blox Fruits"
category: "Blox Fruits"
license: "none (all rights reserved by default)"
lines: 851
features: [esp, tracers, autofarm, teleport, keybinds, mouse-input, noclip, speed, notify]
tags: [matcha, script, esp, tracers, autofarm, teleport, keybinds, mouse-input, noclip, speed, notify]
---

# DOMAIN.lua

- **Repo:** [[Raizel122103 - Domain]] ([GitHub](https://github.com/Raizel122103/Domain/blob/HEAD/DOMAIN.lua))
- **Game:** [[Blox Fruits]]
- **Features:** [[esp]], [[tracers]], [[autofarm]], [[teleport]], [[keybinds]], [[mouse-input]], [[noclip]], [[speed]], [[notify]]
- **License:** none (all rights reserved by default)
- **Size:** 851 lines

## Source

```lua
--[[
  ██████╗  ██████╗ ███╗   ███╗  █████╗  ██╗ ███╗   ██╗
  ██╔══██╗██╔═══██╗████╗ ████║ ██╔══██╗ ██║ ████╗  ██║
  ██║  ██║██║   ██║██╔████╔██║ ███████║ ██║ ██╔██╗ ██║
  ██║  ██║██║   ██║██║╚██╔╝██║ ██╔══██║ ██║ ██║╚██╗██║
  ██████╔╝╚██████╔╝██║ ╚═╝ ██║ ██║  ██║ ██║ ██║ ╚████║
  ╚═════╝  ╚═════╝ ╚═╝     ╚═╝ ╚═╝  ╚═╝ ╚═╝ ╚═╝  ╚═══╝
  by Lxchu & Raizel  |  Matcha External  |  [L] toggle
--]]

-- ═══════════════════════════════════════════════
--  SERVICES
-- ═══════════════════════════════════════════════
local Players     = game:GetService("Players")
local RunService  = game:GetService("RunService")
local Workspace   = game:GetService("Workspace")
local LP          = Players.LocalPlayer
local Mouse       = LP:GetMouse()

-- ═══════════════════════════════════════════════
--  PALETTE  — dark + blood crimson
-- ═══════════════════════════════════════════════
local C = {
    -- base
    Bg0         = Color3.fromRGB(  9,  9, 11),   -- deepest black
    Bg1         = Color3.fromRGB( 13, 13, 16),   -- body
    Bg2         = Color3.fromRGB( 17, 17, 21),   -- panel
    Bg3         = Color3.fromRGB( 22, 22, 28),   -- element bg
    Bg4         = Color3.fromRGB( 30, 30, 38),   -- hover / toggle off
    -- borders
    Bdr         = Color3.fromRGB( 35, 35, 45),
    BdrBright   = Color3.fromRGB( 55, 55, 70),
    -- crimson spectrum
    Cr5         = Color3.fromRGB( 60,  0, 12),   -- deepest
    Cr4         = Color3.fromRGB( 95,  3, 18),
    Cr3         = Color3.fromRGB(150,  8, 30),
    Cr2         = Color3.fromRGB(210, 18, 55),   -- main crimson
    Cr1         = Color3.fromRGB(240, 45, 80),   -- bright
    Cr0         = Color3.fromRGB(255, 80,108),   -- glow
    -- text
    Tw          = Color3.fromRGB(245,245,252),   -- white
    T1          = Color3.fromRGB(200,200,215),
    T2          = Color3.fromRGB(130,130,148),
    T3          = Color3.fromRGB( 72, 72, 88),
    -- status
    Green       = Color3.fromRGB( 50,210, 90),
    Black0      = Color3.fromRGB(  0,  0,  0),
}

-- ═══════════════════════════════════════════════
--  estado
-- ═══════════════════════════════════════════════
local State = {
    Open            = true,
    Tab             = "Farm",
    AutoFarm        = false,
    AutoBoss        = false,
    AutoChest       = false,
    AutoQuest       = false,
    SelSea          = "First Sea",
    SelIsland       = "",
    AutoAttack      = false,
    AutoSkills      = false,
    InstantAtk      = false,
    NoClip          = false,
    InfStamina      = false,
    WalkSpeed       = 16,
    JumpPower       = 50,
    PlayerESP       = false,
    ESPBox          = false,
    ESPName         = false,
    ESPDist         = false,
    FruitESP        = false,
    NPCTrack        = false,
    FruitRadar      = false,
    RadarRange      = 1500,
}

-- ═══════════════════════════════════════════════
--  Datos para la teletransportacion
-- ═══════════════════════════════════════════════
local TP = {
    ["First Sea"] = {
        ["Marine Starter"]  = Vector3.new( 975.8,127.3,1887.2),
        ["Middle Town"]     = Vector3.new( 920.1,129.5, 498.2),
        ["Pirate Village"]  = Vector3.new(-1368.5,130.5,-1316.8),
        ["Jungle"]          = Vector3.new(-1589.5,130.5, 375.5),
        ["Pirate Castle"]   = Vector3.new(-2496.5,7.5,-625.5),
        ["Marine Fortress"] = Vector3.new(-2.5,130.5,-3069.5),
        ["Skylands"]        = Vector3.new(-2069.5,2481.5,-2534.5),
        ["Colosseum"]       = Vector3.new(-1369.5,9.5,-3049.5),
        ["Magma Village"]   = Vector3.new(948.5,14.5,-3396.5),
        ["Underwater City"] = Vector3.new(61466.5,-3495.5,-2345.5),
    },
    ["Second Sea"] = {
        ["Kingdom of Rose"] = Vector3.new(-224.5,79.5,-2793.5),
        ["Cafe"]            = Vector3.new(-625.5,79.5,-3162.5),
        ["Dark Arena"]      = Vector3.new(-9748.5,105.5,-8048.5),
        ["Graveyard"]       = Vector3.new(-3225.5,61.5,-3524.5),
        ["Snow Mountain"]   = Vector3.new(785.5,365.5,-5600.5),
        ["Hot and Cold"]    = Vector3.new(-7000.5,105.5,-4900.5),
        ["Cursed Ship"]     = Vector3.new(-9000.5,55.5,-9500.5),
        ["Ice Castle"]      = Vector3.new(1239.5,380.5,-5560.5),
        ["Forgotten Isle"]  = Vector3.new(-7480.5,55.5,-7350.5),
        ["Green Zone"]      = Vector3.new(-1420.5,129.5,-4800.5),
    },
    ["Third Sea"] = {
        ["Port Town"]       = Vector3.new(-2376.5,79.5,5567.5),
        ["Floating Turtle"] = Vector3.new(-12325.5,110.5,7850.5),
        ["Haunted Castle"]  = Vector3.new(-11450.5,505.5,7750.5),
        ["Peanut Island"]   = Vector3.new(-16800.5,130.5,-3600.5),
        ["Ice Cream Isle"]  = Vector3.new(-17200.5,130.5,-2900.5),
        ["Candy Land"]      = Vector3.new(-17500.5,130.5,-3100.5),
        ["Castle on Sea"]   = Vector3.new(-2260.5,130.5,4980.5),
        ["Dragon Talon"]    = Vector3.new(-15200.5,105.5,6300.5),
        ["Mirage Island"]   = Vector3.new(-11800.5,135.5,-3800.5),
        ["Sea of Treats"]   = Vector3.new(-17000.5,25.5,-3250.5),
    },
}

-- ═══════════════════════════════════════════════
--  DRAWING HELPERS
-- ═══════════════════════════════════════════════
local function Sq(x,y,w,h,col,fill,alpha,z)
    local o=Drawing.new("Square")
    o.Position=Vector2.new(x,y); o.Size=Vector2.new(w,h)
    o.Color=col; o.Filled=fill~=false; o.Transparency=alpha or 1
    o.ZIndex=z or 2; o.Visible=true; return o
end
local function Tx(s,x,y,col,sz,z,ol,font)
    local o=Drawing.new("Text")
    o.Text=s or ""; o.Position=Vector2.new(x,y)
    o.Color=col; o.Size=sz or 13; o.ZIndex=z or 5
    o.Outline=ol or false; o.Center=false; o.Visible=true
    if font then o.Font=font end; return o
end
local function Ln(x1,y1,x2,y2,col,th,z)
    local o=Drawing.new("Line")
    o.From=Vector2.new(x1,y1); o.To=Vector2.new(x2,y2)
    o.Color=col; o.Thickness=th or 1; o.ZIndex=z or 3
    o.Visible=true; return o
end
local function Ci(x,y,r,col,fill,th,z)
    local o=Drawing.new("Circle")
    o.Position=Vector2.new(x,y); o.Radius=r or 4; o.Color=col
    o.Filled=fill or false; o.NumSides=32; o.Thickness=th or 1
    o.ZIndex=z or 4; o.Visible=true; return o
end
local function Tri(ax,ay,bx,by,cx2,cy2,col,fill,th,z)
    local o=Drawing.new("Triangle")
    o.PointA=Vector2.new(ax,ay); o.PointB=Vector2.new(bx,by)
    o.PointC=Vector2.new(cx2,cy2); o.Color=col
    o.Filled=fill or false; o.Thickness=th or 1
    o.ZIndex=z or 4; o.Visible=true; return o
end

-- ═══════════════════════════════════════════════
--  Resgistro y clicks
-- ═══════════════════════════════════════════════
local Pool = {}
local Clicks = {}

local function R(o) table.insert(Pool,o); return o end
local function wipe()
    for _,o in ipairs(Pool) do pcall(function()o:Remove()end) end
    Pool={}
end
local function clrClk() Clicks={} end
local function addClk(x,y,w,h,fn)
    table.insert(Clicks,{x=x,y=y,w=w,h=h,fn=fn})
end
local function hit(px,py,rx,ry,rw,rh)
    return px>=rx and px<=rx+rw and py>=ry and py<=ry+rh
end

-- ═══════════════════════════════════════════════
--  LAYOUT
-- ═══════════════════════════════════════════════
local G = {X=150,Y=95,W=548,H=486,TW=120}
--  TH  = top bar height
--  SBH = status bar height
local TH,SBH = 40,20
local PAD = 12

local function CX() return G.X+G.TW end
local function CY() return G.Y+TH   end
local function CW() return G.W-G.TW end
local function iPX() return CX()+PAD end   -- inner pad X
local function iPY() return CY()+PAD end   -- inner pad Y
local function iCW() return CW()-PAD*2 end -- inner content width

-- ═══════════════════════════════════════════════
--  FRAME
-- ═══════════════════════════════════════════════
local function drawFrame()
    local x,y,w,h=G.X,G.Y,G.W,G.H

    -- ── deep shadow ──────────────────────────
    R(Sq(x+10,y+10,w,h,C.Black0,true,0.55,0))
    R(Sq(x+5, y+5, w,h,C.Black0,true,0.30,0))

    -- ── main body ────────────────────────────
    R(Sq(x,y,w,h,C.Bg1,true,1,1))

    -- ── outer glow border (crimson) ──────────
    R(Sq(x-1,y-1,w+2,h+2,C.Cr3,false,1,1))

    -- ── top bar ──────────────────────────────
    R(Sq(x,y,w,TH,C.Bg0,true,1,2))

    -- ── top bar bottom line (bright) ─────────
    R(Ln(x,y+TH,x+w,y+TH,C.Cr2,1,4))

    -- ── left edge THICK accent ───────────────
    R(Sq(x,y,4,h,C.Cr2,true,1,3))
    -- glow overlay on accent
    R(Sq(x,y,2,h,C.Cr1,true,0.5,4))

    -- ── diagonal slash decoration (top-left) ─
    R(Ln(x+4,y,x+28,y+TH,C.Cr3,1,3))
    R(Ln(x+4,y,x+18,y+TH,C.Cr4,1,3))

    -- ── Titulo DOMAIN ─────────────────────────
    R(Tx("DOMAIN",x+32,y+11,C.Tw,17,5,false,Drawing.Fonts.SystemBold))
    -- small tag
    R(Tx("EXTERNAL",x+108,y+15,C.Cr1,9,5,false,Drawing.Fonts.SystemBold))

    -- ── creditos ──────────────────────────────
    R(Tx("Lxchu & Raizel",x+w-106,y+14,C.T3,10,5,false,Drawing.Fonts.System))

    -- ── [L] hint ─────────────────────────────
    R(Sq(x+w-148,y+10,22,20,C.Bg3,true,1,4))
    R(Sq(x+w-148,y+10,22,20,C.Bdr,false,1,4))
    R(Tx("L",x+w-140,y+14,C.T2,11,5,false,Drawing.Fonts.SystemBold))
    R(Tx("toggle",x+w-124,y+14,C.T3,10,5,false,Drawing.Fonts.System))

    -- ── cerrar [×] ────────────────────────────
    R(Sq(x+w-30,y+9,22,22,C.Cr5,true,1,4))
    R(Sq(x+w-30,y+9,22,22,C.Cr3,false,1,4))
    -- × lines
    R(Ln(x+w-25,y+13,x+w-13,y+26,C.Cr1,1,6))
    R(Ln(x+w-25,y+26,x+w-13,y+13,C.Cr1,1,6))
    addClk(x+w-30,y+9,22,22,function()
        State.Open=false; wipe(); clrClk()
        notify("DOMAIN hidden  —  press L to reopen","DOMAIN",3)
    end)

    -- ── sidebar bg ───────────────────────────
    R(Sq(x+4,y+TH,G.TW-4,h-TH,C.Bg0,true,1,2))
    -- sidebar right border
    R(Ln(x+G.TW,y+TH,x+G.TW,y+h,C.Bdr,1,3))

    -- ── contenido del panel ────────────────────────
    R(Sq(CX(),CY(),CW(),h-TH,C.Bg2,true,1,2))

    -- ── barra de estado ───────────────────────────
    R(Sq(x,y+h-SBH,w,SBH,C.Bg0,true,1,3))
    R(Ln(x,y+h-SBH,x+w,y+h-SBH,C.Bdr,1,3))
    -- pulsing dot
    R(Ci(x+G.TW/2,y+h-SBH/2,3,C.Green,true,1,5))
    R(Tx("ACTIVE",x+G.TW/2+7,y+h-SBH+4,C.Green,9,5,false,Drawing.Fonts.SystemBold))
    R(Tx("Matcha External  /  Blox Fruits  /  [L] hide",
        CX()+PAD,y+h-SBH+4,C.T3,9,4,false,Drawing.Fonts.System))
end

-- ═══════════════════════════════════════════════
--  TABS
-- ═══════════════════════════════════════════════
local TABS = {"Farm","Teleport","Combat","Misc","ESP","Radar"}

local function drawTabs()
    local sx   = G.X+6
    local sy   = G.Y+TH+6
    local tw   = G.TW-10
    local th   = 36
    local gap  = 3

    for i,name in ipairs(TABS) do
        local ty  = sy+(i-1)*(th+gap)
        local on  = State.Tab==name

        -- bg
        R(Sq(sx,ty,tw,th, on and C.Cr5 or C.Bg3, true,1,3))
        -- border
        R(Sq(sx,ty,tw,th, on and C.Cr2 or C.Bdr, false,1,4))

        if on then
            -- left accent full height
            R(Sq(sx,ty,3,th,C.Cr1,true,1,5))
            -- top highlight strip
            R(Sq(sx,ty,tw,2,C.Cr1,true,0.6,5))
            -- diagonal corner accent
            R(Ln(sx+tw-12,ty,sx+tw,ty+12,C.Cr3,1,5))
        end

        -- label
        R(Tx(name, sx+9, ty+th/2-6,
            on and C.Tw or C.T2,
            12, 5, false,
            on and Drawing.Fonts.SystemBold or Drawing.Fonts.System))

        local n=name
        addClk(sx,ty,tw,th,function() State.Tab=n; redraw() end)
    end
end

-- ═══════════════════════════════════════════════
--  contenido de los bloques
-- ═══════════════════════════════════════════════

-- seccion de la cabeza para estilo aresivo
local function sec(label,oy)
    local lx = iPX()
    local ly = iPY()+oy
    local rw = iCW()
    -- left accent triangle
    R(Tri(lx,ly+4, lx,ly+13, lx+5,ly+8.5, C.Cr2,true,1,5))
    -- label
    R(Tx(label, lx+9, ly+3, C.Cr0, 11, 5, false, Drawing.Fonts.SystemBold))
    -- line
    R(Ln(lx+9, ly+16, lx+rw, ly+16, C.Cr5, 1, 4))
    R(Ln(lx+9, ly+16, lx+60, ly+16, C.Cr2, 1, 5))
end

-- Pill toggle  col=1|2, row=1,2..., oy=base Y offset
local TBW  -- computed below
local TBH  = 32

local function tog(label, key, col, row, oy)
    oy = oy or 0
    TBW = (iCW()-6)/2
    local bx  = iPX()+(col-1)*(TBW+6)
    local by  = iPY()+oy+(row-1)*(TBH+5)
    local on  = State[key]

    -- outer border (crimson when on, subtle when off)
    R(Sq(bx,by,TBW,TBH, on and C.Cr3 or C.Bdr, false, 1, 4))
    -- bg
    R(Sq(bx+1,by+1,TBW-2,TBH-2, on and C.Cr5 or C.Bg3, true, 1, 3))

    if on then
        -- top glow line
        R(Ln(bx+1,by+1,bx+TBW-1,by+1, C.Cr2, 1, 5))
    end

    -- pill track (right side)
    local px2  = bx+TBW-44
    local py2  = by+TBH/2-7
    R(Sq(px2,py2,30,14, on and C.Cr3 or C.Bg4, true, 1, 5))
    R(Sq(px2,py2,30,14, on and C.Cr1 or C.Bdr, false, 1, 5))
    -- knob
    local kx = on and (px2+17) or (px2+2)
    R(Ci(kx+6, py2+7, 5, on and C.Cr0 or C.T3, true, 1, 6))

    -- label text
    R(Tx(label, bx+8, by+TBH/2-6,
        on and C.T1 or C.T2,
        12, 5, false,
        on and Drawing.Fonts.SystemBold or Drawing.Fonts.System))

    addClk(bx,by,TBW,TBH,function()
        State[key]=not State[key]
        notify((State[key] and "[ON]  " or "[OFF] ")..label,"DOMAIN",1)
        redraw()
    end)
end

-- ═══════════════════════════════════════════════
--  TAB: FARM
-- ═══════════════════════════════════════════════
local function tabFarm()
    sec("AUTO FARM",0)
    tog("Auto Farm",   "AutoFarm",  1,1,22)
    tog("Auto Boss",   "AutoBoss",  2,1,22)
    tog("Auto Chest",  "AutoChest", 1,2,22)
    tog("Auto Quest",  "AutoQuest", 2,2,22)
    sec("EXTRAS",134)
    tog("NPC Tracking","NPCTrack",  1,1,156)
end

-- ═══════════════════════════════════════════════
--  TAB: TELEPORT
-- ═══════════════════════════════════════════════
local function tabTeleport()
    local x0=iPX(); local y0=iPY(); local w=iCW()

    -- ── Sea row ──────────────────────────────
    sec("SEA",0)
    local seas={"First Sea","Second Sea","Third Sea"}
    local sbw=(w-8)/3
    for i,sea in ipairs(seas) do
        local bx=x0+(i-1)*(sbw+4)
        local by=y0+22
        local sel=(State.SelSea==sea)
        R(Sq(bx,by,sbw,26, sel and C.Cr5 or C.Bg3, true,1,3))
        R(Sq(bx,by,sbw,26, sel and C.Cr2 or C.Bdr, false,1,4))
        if sel then
            R(Sq(bx,by,sbw,2,C.Cr1,true,1,5))
            R(Sq(bx,by,3,26,C.Cr2,true,1,5))
        end
        R(Tx(sea:gsub(" Sea",""),bx+7,by+7,
            sel and C.Tw or C.T2, 11, 5, false,
            sel and Drawing.Fonts.SystemBold or Drawing.Fonts.System))
        local s=sea
        addClk(bx,by,sbw,26,function()
            State.SelSea=s; State.SelIsland=""; redraw()
        end)
    end

    -- ── Islands grid ─────────────────────────
    sec("ISLANDS",56)
    local isles=TP[State.SelSea] or {}
    local list={}; for k in pairs(isles) do table.insert(list,k) end
    table.sort(list)

    local ibw=(w-4)/2; local ibh=24
    local gy=y0+78
    for idx,isl in ipairs(list) do
        local col=(idx-1)%2; local row=math.floor((idx-1)/2)
        local bx=x0+col*(ibw+4)
        local by=gy+row*(ibh+4)
        local sel=(State.SelIsland==isl)
        R(Sq(bx,by,ibw,ibh, sel and C.Cr5 or C.Bg3, true,1,3))
        R(Sq(bx,by,ibw,ibh, sel and C.Cr2 or C.Bdr, false,1,4))
        if sel then R(Sq(bx,by,3,ibh,C.Cr1,true,1,5)) end
        R(Tx(isl,bx+7,by+6,
            sel and C.Tw or C.T2, 11, 5, false,
            sel and Drawing.Fonts.SystemBold or Drawing.Fonts.System))
        local v=isl
        addClk(bx,by,ibw,ibh,function() State.SelIsland=v; redraw() end)
    end

    -- ── Teleport button (pinned bottom) ──────
    local tpY=G.Y+G.H-SBH-38
    local active=State.SelIsland~=""
    local dest=active and ("  >>  "..State.SelIsland) or "  select an island first..."
    R(Sq(x0,tpY,w,30, active and C.Cr4 or C.Bg3, true,1,4))
    R(Sq(x0,tpY,w,30, active and C.Cr1 or C.Bdr, false,1,5))
    if active then
        R(Sq(x0,tpY,w,2,C.Cr0,true,1,6))
        R(Sq(x0,tpY,3,30,C.Cr1,true,1,6))
    end
    R(Tx("TELEPORT"..dest, x0+8,tpY+9,
        active and C.Tw or C.T3, 12, 5, false,
        active and Drawing.Fonts.SystemBold or Drawing.Fonts.System))
    addClk(x0,tpY,w,30,function()
        if not active then notify("Select an island!","DOMAIN",2); return end
        local pos=TP[State.SelSea][State.SelIsland]
        if pos then
            local ch=LP.Character; local hrp=ch and ch:FindFirstChild("HumanoidRootPart")
            if hrp then
                hrp.CFrame=CFrame.new(pos+Vector3.new(0,5,0))
                notify(">> "..State.SelIsland,"DOMAIN",2)
            end
        end
    end)
end

-- ═══════════════════════════════════════════════
--  TAB: COMBAT
-- ═══════════════════════════════════════════════
local function tabCombat()
    sec("COMBAT",0)
    tog("Auto Attack",    "AutoAttack", 1,1,22)
    tog("Auto Skills",    "AutoSkills", 2,1,22)
    tog("Instant Attack", "InstantAtk", 1,2,22)
    sec("MOVEMENT",134)
    tog("No Clip",        "NoClip",     1,1,156)
end

-- ═══════════════════════════════════════════════
--  TAB: MISC
-- ═══════════════════════════════════════════════
local function tabMisc()
    sec("PLAYER",0)
    tog("Inf. Stamina","InfStamina",1,1,22)
    sec("SPEED",90)

    local x0=iPX(); local y0=iPY()+112
    local hw=(iCW()-6)/2

    local function statBtn(bx,by,bw,topLabel,val,vals,stKey,applyFn)
        R(Sq(bx,by,bw,40,C.Bg3,true,1,3))
        R(Sq(bx,by,bw,40,C.Bdr,false,1,4))
        R(Sq(bx,by,bw,2,C.Cr3,true,1,5))
        R(Tx(topLabel, bx+8,by+5, C.T2, 10,5,false,Drawing.Fonts.System))
        R(Tx(tostring(val), bx+8,by+18, C.Tw, 14,5,false,Drawing.Fonts.SystemBold))
        -- arrow hint
        R(Tx("[click]", bx+bw-44,by+22, C.T3,9,5,false,Drawing.Fonts.System))
        addClk(bx,by,bw,40,function()
            for i,v in ipairs(vals) do
                if State[stKey]==v then State[stKey]=vals[i%#vals+1]; break end
            end
            if applyFn then applyFn() end
            redraw()
        end)
    end

    statBtn(x0,y0,hw,"WALKSPEED",State.WalkSpeed,
        {16,32,50,100},"WalkSpeed",function()
            local ch=LP.Character; local hum=ch and ch:FindFirstChildOfClass("Humanoid")
            if hum then hum.WalkSpeed=State.WalkSpeed end
        end)

    statBtn(x0+hw+6,y0,hw,"JUMPPOWER",State.JumpPower,
        {50,100,150,200},"JumpPower",function()
            local ch=LP.Character; local hum=ch and ch:FindFirstChildOfClass("Humanoid")
            if hum then hum.JumpPower=State.JumpPower end
        end)
end

-- ═══════════════════════════════════════════════
--  TAB: ESP
-- ═══════════════════════════════════════════════
local function tabESP()
    sec("PLAYERS",0)
    tog("Player ESP",   "PlayerESP",1,1,22)
    tog("ESP Boxes",    "ESPBox",   2,1,22)
    tog("ESP Names",    "ESPName",  1,2,22)
    tog("ESP Distance", "ESPDist",  2,2,22)
    sec("WORLD",134)
    tog("Fruit ESP",    "FruitESP", 1,1,156)
    tog("NPC Tracking", "NPCTrack", 2,1,156)
end

-- ═══════════════════════════════════════════════
--  TAB: RADAR
-- ═══════════════════════════════════════════════
local function tabRadar()
    local x0=iPX(); local y0=iPY(); local w=iCW()

    -- Master toggle (big)
    local on=State.FruitRadar
    R(Sq(x0,y0,w,36, on and C.Cr5 or C.Bg3, true,1,3))
    R(Sq(x0,y0,w,36, on and C.Cr2 or C.Bdr, false,1,4))
    if on then
        R(Sq(x0,y0,w,2,C.Cr0,true,1,5))
        R(Sq(x0,y0,3,36,C.Cr1,true,1,5))
    end
    -- pill
    local px3=x0+w-46; local py3=y0+11
    R(Sq(px3,py3,30,14, on and C.Cr2 or C.Bg4, true,1,5))
    R(Sq(px3,py3,30,14, on and C.Cr1 or C.Bdr, false,1,5))
    R(Ci(on and px3+21 or px3+8, py3+7, 5, on and C.Cr0 or C.T3, true,1,6))
    R(Tx("FRUIT RADAR",x0+10,y0+10,
        on and C.Tw or C.T2, 13,5,false,
        on and Drawing.Fonts.SystemBold or Drawing.Fonts.System))
    addClk(x0,y0,w,36,function()
        State.FruitRadar=not State.FruitRadar
        notify(State.FruitRadar and "Fruit Radar ON" or "Fruit Radar OFF","DOMAIN",1.5)
        redraw()
    end)

    -- Range selector
    sec("SCAN RANGE",44)
    local ranges={500,1000,1500,2500}
    local rbw=(w-12)/4
    for i,r in ipairs(ranges) do
        local bx=x0+(i-1)*(rbw+4)
        local by=y0+66
        local sel=(State.RadarRange==r)
        R(Sq(bx,by,rbw,26, sel and C.Cr5 or C.Bg3, true,1,3))
        R(Sq(bx,by,rbw,26, sel and C.Cr2 or C.Bdr, false,1,4))
        if sel then R(Sq(bx,by,rbw,2,C.Cr0,true,1,5)) end
        R(Tx(tostring(r),bx+4,by+7,
            sel and C.Tw or C.T2, 11,5,false,
            sel and Drawing.Fonts.SystemBold or Drawing.Fonts.System))
        local rv=r
        addClk(bx,by,rbw,26,function() State.RadarRange=rv; redraw() end)
    end

    -- Fruit list
    sec("NEARBY FRUITS",100)
    if State.FruitRadar then
        local ch=LP.Character; local hrp=ch and ch:FindFirstChild("HumanoidRootPart")
        if hrp then
            local found=0
            local maxR=math.floor((G.H-TH-SBH-140)/20)
            for _,obj in pairs(Workspace:GetDescendants()) do
                if found>=maxR then break end
                local nm=obj.Name or ""
                if nm:find("Fruit") or nm:find("Devil") then
                    local pos
                    if obj:IsA("Model") and obj.PrimaryPart then pos=obj.PrimaryPart.Position
                    elseif obj:IsA("BasePart") then pos=obj.Position end
                    if pos then
                        local d=math.floor((hrp.Position-pos).Magnitude)
                        if d<=State.RadarRange then
                            found=found+1
                            local fy=y0+122+(found-1)*20
                            if found%2==0 then R(Sq(x0,fy-2,w,18,C.Bg3,true,1,3)) end
                            R(Ci(x0+7,fy+7,3,C.Cr1,true,1,5))
                            R(Tx(nm,x0+16,fy,C.T1,11,5,false,Drawing.Fonts.System))
                            R(Tx(d.."m",x0+w-36,fy,C.T2,11,5,false,Drawing.Fonts.Monospace))
                        end
                    end
                end
            end
            if found==0 then
                R(Tx("no fruits detected within range",x0,y0+128,C.T3,11,4,false,Drawing.Fonts.System))
            end
        end
    else
        R(Tx("enable radar to scan for fruits",x0,y0+128,C.T3,11,4,false,Drawing.Fonts.System))
    end
end

-- ═══════════════════════════════════════════════
--  REDRAW
-- ═══════════════════════════════════════════════
function redraw()
    wipe(); clrClk()
    if not State.Open then return end
    drawFrame(); drawTabs()
    local t=State.Tab
    if     t=="Farm"     then tabFarm()
    elseif t=="Teleport" then tabTeleport()
    elseif t=="Combat"   then tabCombat()
    elseif t=="Misc"     then tabMisc()
    elseif t=="ESP"      then tabESP()
    elseif t=="Radar"    then tabRadar()
    end
end

-- ═══════════════════════════════════════════════
--  ESP POOLS  (updated per frame)
-- ═══════════════════════════════════════════════
local ESPP={};local FRTP={}

local function clrPool(p)
    for _,o in pairs(p) do pcall(function()o:Remove()end) end
end

local function doPlayerESP()
    clrPool(ESPP); ESPP={}
    local myC=LP.Character; local myH=myC and myC:FindFirstChild("HumanoidRootPart")
    for _,plr in ipairs(Players:GetPlayers()) do
        if plr~=LP then
            local ch=plr.Character; local hrp=ch and ch:FindFirstChild("HumanoidRootPart")
            if hrp then
                local sp,vis=WorldToScreen(hrp.Position)
                if vis then
                    if State.ESPName then
                        local t=Drawing.new("Text"); t.Text=plr.Name
                        t.Position=Vector2.new(sp.X,sp.Y-36); t.Color=C.Cr0
                        t.Size=13; t.Outline=true; t.ZIndex=10; t.Visible=true
                        t.Font=Drawing.Fonts.SystemBold; table.insert(ESPP,t)
                    end
                    if State.ESPDist and myH then
                        local d=math.floor((myH.Position-hrp.Position).Magnitude)
                        local t=Drawing.new("Text"); t.Text=d.."m"
                        t.Position=Vector2.new(sp.X,sp.Y-20); t.Color=C.T2
                        t.Size=11; t.Outline=true; t.ZIndex=10; t.Visible=true
                        t.Font=Drawing.Fonts.Monospace; table.insert(ESPP,t)
                    end
                    if State.ESPBox then
                        local b=Drawing.new("Square")
                        b.Position=Vector2.new(sp.X-22,sp.Y-44); b.Size=Vector2.new(44,68)
                        b.Color=C.Cr2; b.Filled=false; b.Transparency=1
                        b.ZIndex=9; b.Visible=true; table.insert(ESPP,b)
                    end
                end
            end
        end
    end
end

local function doFruitESP()
    clrPool(FRTP); FRTP={}
    if not State.FruitESP then return end
    local myC=LP.Character; local myH=myC and myC:FindFirstChild("HumanoidRootPart")
    if not myH then return end
    local n=0
    for _,obj in pairs(Workspace:GetDescendants()) do
        if n>=20 then break end
        local nm=obj.Name or ""
        if nm:find("Fruit") or nm:find("Devil") then
            local pos
            if obj:IsA("Model") and obj.PrimaryPart then pos=obj.PrimaryPart.Position
            elseif obj:IsA("BasePart") then pos=obj.Position end
            if pos then
                local d=(myH.Position-pos).Magnitude
                if d<=3000 then
                    local sp,vis=WorldToScreen(pos)
                    if vis then
                        n=n+1
                        local t=Drawing.new("Text")
                        t.Text=nm.."  "..math.floor(d).."m"
                        t.Position=Vector2.new(sp.X,sp.Y)
                        t.Color=C.Cr0; t.Size=12; t.Outline=true
                        t.ZIndex=10; t.Visible=true; t.Font=Drawing.Fonts.System
                        table.insert(FRTP,t)
                    end
                end
            end
        end
    end
end

-- ═══════════════════════════════════════════════
--  FEATURES LOOP
-- ═══════════════════════════════════════════════
local lastAtk=0
local function runFeatures()
    if State.NoClip then
        local ch=LP.Character
        if ch then for _,p in pairs(ch:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide=false end
        end end
    end
    if State.InfStamina then
        local ch=LP.Character
        if ch then for _,v in pairs(ch:GetDescendants()) do
            if v:IsA("NumberValue") and (v.Name=="Stamina" or v.Name=="Energy") then
                v.Value=100
            end
        end end
    end
    if State.AutoAttack then
        local now=tick()
        if now-lastAtk>0.15 then lastAtk=now; mouse1click() end
    end
end

-- ═══════════════════════════════════════════════
--  INPUT  — 100% polling, no UserInputService
--
--  Por qué:  game:GetService("UserInputService")
--            devuelve nil en Matcha — InputBegan
--            nunca dispara.
--
--  Tecla L   : iskeypressed(0x4C)  — VK_L
--  Click     : ismouse1pressed()   — rising edge
--  Drag      : topbar, solo cuando
--              el mouse SE MUEVE con M1 held
--              y YA pasó el primer frame del click
-- ═══════════════════════════════════════════════

local VK_L   = 0x4C   -- Windows VK code para L

-- estado previo de cada input (para detectar rising/falling edge)
local prevL  = false
local prevM1 = false

-- drag
local dragging = false
local dox, doy = 0, 0
-- guardamos la pos del mouse cuando empezó el click
-- para distinguir "click estático" de "drag"
local clickMX, clickMY = 0, 0
local DRAG_THRESHOLD = 4   -- pixeles que tiene que moverse para ser drag

local function pollInput()
    local mx = Mouse.X
    local my = Mouse.Y

    -- ── [L] toggle — rising edge ─────────────
    local lNow = iskeypressed(VK_L)
    if lNow and not prevL then
        State.Open = not State.Open
        if State.Open then
            redraw()
            notify("DOMAIN  /  visible","DOMAIN",1.2)
        else
            wipe(); clrClk()
            clrPool(ESPP); ESPP={}
            clrPool(FRTP); FRTP={}
        end
    end
    prevL = lNow

    if not State.Open then
        prevM1 = ismouse1pressed()
        return
    end

    local m1 = ismouse1pressed()

    -- ── RISING EDGE — mouse just pressed ─────
    if m1 and not prevM1 then
        dragging  = false
        clickMX   = mx
        clickMY   = my

        -- solo actuar si el cursor está dentro del GUI
        if hit(mx, my, G.X, G.Y, G.W, G.H) then

            -- ¿topbar? → candidato a drag (lo confirmamos al moverse)
            if hit(mx, my, G.X, G.Y, G.W-34, TH) then
                dragging = true
                dox = mx - G.X
                doy = my - G.Y
            end

            -- disparar primer clickable que coincida
            for _, cl in ipairs(Clicks) do
                if cl.fn and hit(mx, my, cl.x, cl.y, cl.w, cl.h) then
                    cl.fn()
                    break
                end
            end
        end
    end

    -- ── FALLING EDGE — mouse released ────────
    if not m1 then
        dragging = false
    end

    -- ── DRAG — solo si M1 held Y ya se movió ─
    if dragging and m1 then
        local moved = math.abs(mx - clickMX) > DRAG_THRESHOLD
                   or math.abs(my - clickMY) > DRAG_THRESHOLD
        if moved then
            local nx = mx - dox
            local ny = my - doy
            if nx ~= G.X or ny ~= G.Y then
                G.X = nx
                G.Y = ny
                redraw()
            end
        end
    end

    prevM1 = m1
end

-- ═══════════════════════════════════════════════
--  MAIN LOOP
-- ═══════════════════════════════════════════════
RunService.RenderStepped:Connect(function()
    pollInput()
    runFeatures()
    if State.Open then
        if State.PlayerESP or State.ESPBox or State.ESPName or State.ESPDist then
            doPlayerESP()
        else
            clrPool(ESPP); ESPP={}
        end
        doFruitESP()
    else
        clrPool(ESPP); ESPP={}
        clrPool(FRTP); FRTP={}
    end
end)

-- ═══════════════════════════════════════════════
--  INIT
-- ═══════════════════════════════════════════════
redraw()
notify("DOMAIN  /  Lxchu & Raizel  /  [L] toggle","DOMAIN",4)
```
