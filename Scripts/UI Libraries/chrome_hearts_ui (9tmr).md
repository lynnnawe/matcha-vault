---
title: "chrome_hearts_ui.lua"
repo: "9tmr/chrome-hearts-ui"
author: "9tmr"
source: "https://github.com/9tmr/chrome-hearts-ui/blob/HEAD/chrome_hearts_ui.lua"
path: "chrome_hearts_ui.lua"
game: ""
category: "UI Libraries"
license: "none (all rights reserved by default)"
lines: 559
features: [esp, teleport, ui-library, keybinds, mouse-input, notify, camera]
tags: [matcha, script, esp, teleport, ui-library, keybinds, mouse-input, notify, camera]
---

# chrome_hearts_ui.lua

- **Repo:** [[9tmr - chrome-hearts-ui]] ([GitHub](https://github.com/9tmr/chrome-hearts-ui/blob/HEAD/chrome_hearts_ui.lua))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[teleport]], [[ui-library]], [[keybinds]], [[mouse-input]], [[notify]], [[camera]]
- **License:** none (all rights reserved by default)
- **Size:** 559 lines

## Source

```lua
local env=getfenv()
if env.ChromeHearts and env.ChromeHearts.Destroy then env.ChromeHearts:Destroy() end
if env["ChromeHearts".."UI"] and env["ChromeHearts".."UI"].Destroy then env["ChromeHearts".."UI"]:Destroy() end
assert(Drawing and Drawing.new,"Chrome Hearts UI requires the Matcha Drawing API")
local V,RGB=Vector2.new,Color3.fromRGB
local unpackArgs=table.unpack or unpack
local themes={
 {Name="Sterling",Accent=RGB(221,228,237),Text=RGB(249,249,252),Muted=RGB(170,174,184),Base=RGB(14,15,19)},
 {Name="Onyx",Accent=RGB(143,151,166),Text=RGB(239,240,245),Muted=RGB(145,148,158),Base=RGB(7,8,11)},
 {Name="Rose",Accent=RGB(218,143,162),Text=RGB(255,241,245),Muted=RGB(195,151,163),Base=RGB(29,12,18)},
 {Name="Cathedral",Accent=RGB(181,167,232),Text=RGB(245,242,255),Muted=RGB(174,166,198),Base=RGB(17,13,27)}
}
local black,white=RGB(0,0,0),RGB(255,255,255)
local function clamp(n,a,b) return math.max(a,math.min(b,n)) end
local function mix(a,b,t) return Color3.new(a.R+(b.R-a.R)*t,a.G+(b.G-a.G)*t,a.B+(b.B-a.B)*t) end
local function short(s,n) s=tostring(s or "");return #s>n and s:sub(1,n-3).."..." or s end
local app={Version="1.0",Effects=true,ReducedMotion=false,EffectStrength=0.95,Alive=true,Tabs={},Theme="Sterling",Keybind=0xA1,Visible=true}
env.ChromeHearts=app;env["ChromeHearts".."UI"]=app
local run=game:GetService("RunService")
local workspace=game:GetService("Workspace")
local mouse=game:GetService("Players").LocalPlayer:GetMouse()
local pool,animations,notices={},{open=0},{}
local sequence,frame,connection=0,0,nil
local x,y,S,W,H=100,100,1,800,450
local a,contentA,dt,last=0,1,0,tick()
local mx,my,down,click,active=0,0,false,false,true
local previousDown,previousKey=false,false
local drag,slide,popup,capture=nil,nil,nil,nil
local tabOffset,selected=0,nil
local sidebarOpen,sidebarWidth,contentLeft=0,66,99
local sidebarLeaveTime=0
animations.sidebar=0
local targetTheme=1
local tint,ink,muted,accent=themes[1].Base,themes[1].Text,themes[1].Muted,themes[1].Accent
local avatarBytes=nil
local motionClock,visitTime=0,0
local pulsePoints={}
local function uid() sequence=sequence+1;return "r"..sequence end
local function ease(id,target,rate)
 local v=animations[id];if v==nil then v=target end
 v=app.ReducedMotion and target or v+(target-v)*(1-math.exp(-dt*(rate or 14)));animations[id]=v;return v
end
local function obj(id,kind)
 local e=pool[id]
 if not e then
  local raw=Drawing.new(kind)
  local cache={}
  local d=setmetatable({}, {
   __index=function(_,key)
    if key=="Remove" then return function() raw:Remove() end end
    return cache[key]
   end,
   __newindex=function(_,key,value)
    if cache[key]~=value then raw[key]=value;cache[key]=value end
   end
  })
  e={d=d};pool[id]=e
  if kind=="Square" then d.Filled=true elseif kind=="Text" then d.Outline=false end
 end
 e.frame=frame;return e.d
end
local function rect(id,px,py,w,h,c,alpha,r,z)
 local d=obj(id,"Square");d.Position=V(px,py);d.Size=V(math.max(0,w),math.max(0,h));d.Color=c
 d.Transparency=clamp(alpha,0,1);d.Corner=r or 0;d.ZIndex=z or 20;d.Visible=alpha>0.005 and w>0 and h>0
end
local function txt(id,value,px,py,size,c,alpha,bold,z)
 local d=obj(id,"Text");d.Text=tostring(value);d.Position=V(px,py);d.Size=math.floor(size+0.5)
 d.Font=bold and Drawing.Fonts.SystemBold or Drawing.Fonts.System
 d.Color=c;d.Transparency=clamp(alpha,0,1);d.ZIndex=z or 40;d.Visible=alpha>0.005
end
local function box(id,px,py,w,h,c,opacity,r,z) rect(id,x+px*S,y+py*S,w*S,h*S,c,a*opacity,(r or 10)*S,z) end
local function label(id,value,px,py,size,c,opacity,bold,z) txt(id,value,x+px*S,y+py*S,size*S,c,a*(opacity or 1),bold,z) end
local function line(id,x1,y1,x2,y2,c,opacity,z,thickness)
 local d=obj(id,"Line");d.From=V(x+x1*S,y+y1*S);d.To=V(x+x2*S,y+y2*S)
 d.Thickness=math.max(1,(thickness or 1.65)*S);d.Color=c;d.Transparency=a*opacity;d.ZIndex=z or 45;d.Visible=a*opacity>0.005
end
local paths={
 sword={{11,1,13,3},{13,3,8,8},{8,8,3,13},{3,13,7,17},{7,17,4,20},{7,17,10,14},{10,14,15,19},{15,19,19,15},{19,15,15,11},{15,11,18,8},{18,8,15,5},{15,5,17,3}},
 gate={{10,1,18,5},{18,5,18,16},{18,16,10,20},{10,20,2,16},{2,16,2,5},{2,5,10,1},{6,7,14,7},{6,7,6,15},{14,7,14,15},{6,15,14,15}},
 crest={{10,1,18,5},{18,5,16,16},{16,16,10,20},{10,20,4,16},{4,16,2,5},{2,5,10,1},{6,8,10,5},{10,5,14,8},{6,8,8,15},{8,15,10,12},{10,12,12,15},{12,15,14,8}},
 heart={{10,18,3,11},{3,11,3,7},{3,7,6,4},{6,4,10,4},{10,4,14,4},{14,4,17,7},{17,7,17,11},{17,11,10,18}},
 spark={{10,1,12,8},{12,8,19,10},{19,10,12,12},{12,12,10,19},{10,19,8,12},{8,12,1,10},{1,10,8,8},{8,8,10,1}},
 layers={{2,6,10,2},{10,2,18,6},{18,6,10,10},{10,10,2,6},{2,10,10,14},{10,14,18,10},{2,14,10,18},{10,18,18,14}},
 bolt={{11,1,3,11},{3,11,9,11},{9,11,8,19},{8,19,17,8},{17,8,11,8},{11,8,11,1}},
 shield={{3,3,10,1},{10,1,17,3},{17,3,16,12},{16,12,10,19},{10,19,4,12},{4,12,3,3},{7,9,9,12},{9,12,14,6}},
 palette={{3,4,17,4},{17,4,17,16},{17,16,3,16},{3,16,3,4},{7,4,7,16},{12,4,12,16}},
 power={{10,1,10,10},{5,4,2,8},{2,8,2,14},{2,14,6,18},{6,18,14,18},{14,18,18,14},{18,14,18,8},{18,8,15,4}},
 sliders={{2,5,6,5},{10,5,18,5},{6,2,6,8},{10,2,10,8},{6,2,10,2},{6,8,10,8},{2,15,11,15},{15,15,18,15},{11,12,15,12},{11,18,15,18},{11,12,11,18},{15,12,15,18}},
 home={{1,9,10,1},{10,1,19,9},{3,8,3,18},{3,18,8,18},{8,18,8,12},{8,12,12,12},{12,12,12,18},{12,18,17,18},{17,18,17,8},{13,3,13,1},{13,1,16,1},{16,1,16,6},{6,8,8,8}},
 close={{5,5,15,15},{15,5,5,15}},
 script={{6,4,2,10},{2,10,6,16},{14,4,18,10},{18,10,14,16},{12,3,8,17}},
 down={{5,7,10,12},{10,12,15,7}},up={{5,12,10,7},{10,7,15,12}},
 left={{12,5,7,10},{7,10,12,15}},right={{7,5,12,10},{12,10,7,15}},
 check={{4,10,8,14},{8,14,16,5}},key={{3,6,17,6},{17,6,17,15},{17,15,3,15},{3,15,3,6},{6,10,7,10},{10,10,11,10},{13,10,14,10},{7,13,13,13}},
 info={{10,5,10,6},{10,9,10,15},{8,15,12,15}},
}
local gear={}
for i=0,11 do
 local t=i*math.pi/6;local u=(i+1)*math.pi/6
 gear[#gear+1]={10+math.cos(t)*7,10+math.sin(t)*7,10+math.cos(u)*7,10+math.sin(u)*7}
 if i%2==0 then gear[#gear+1]={10+math.cos(t)*7,10+math.sin(t)*7,10+math.cos(t)*10,10+math.sin(t)*10} end
end
for i=0,7 do local t=i*math.pi/4;local u=(i+1)*math.pi/4;gear[#gear+1]={10+math.cos(t)*2.5,10+math.sin(t)*2.5,10+math.cos(u)*2.5,10+math.sin(u)*2.5} end
paths.gear=gear
local function icon(id,name,px,py,c,opacity,z,angle,scale)
 local strokes=type(name)=="table" and name or paths[name] or paths.script
 local cs,sn=math.cos(angle or 0),math.sin(angle or 0);scale=scale or 1
 for i,p in ipairs(strokes) do
  local ax,ay,bx,by=(p[1]-10)*scale,(p[2]-10)*scale,(p[3]-10)*scale,(p[4]-10)*scale
  line(id..i,px+10+ax*cs-ay*sn,py+10+ax*sn+ay*cs,px+10+bx*cs-by*sn,py+10+bx*sn+by*cs,c,opacity,z)
 end
end
local function bitmap(id,bytes,px,py,width,height,opacity,radius,z)
 if not bytes then return false end
 local ok=pcall(function()
  local d=obj(id,"Image")
  d.Data=bytes;d.Position=V(px,py);d.Size=V(width,height)
  d.Color=white;d.Rounding=radius;d.Transparency=clamp(opacity,0,1)
  d.ZIndex=z;d.Visible=opacity>.005
 end)
 if not ok and pool[id] then pcall(function() pool[id].d.Visible=false end) end
 return ok
end
function app:SetAvatarData(bytes)
 assert(type(bytes)=="string" and #bytes>0,"Expected raw avatar image bytes")
 avatarBytes=bytes;self.AvatarStatus="ready"
end
local function hit(px,py,w,h,modal)
 return active and app.Visible and a>0.9 and not (popup and popup.Closing) and (modal or (not popup and not capture)) and mx>=x+px*S and mx<=x+(px+w)*S and my>=y+py*S and my<=y+(py+h)*S
end
local function fire(fn,...)
 if type(fn)~="function" then return end
 local args={...}
 task.spawn(function()
  local ok,err=pcall(function() fn(unpackArgs(args)) end)
  if not ok and app.Alive then app:Notify({Title="Script error",Content=tostring(err),Type="error",Duration=6}) end
 end)
end
function app:Notify(options,message)
 if not self.Alive then return end
 if type(options)~="table" then options={Title=options,Content=message} end
 local n={id=uid(),title=short(options.Title or "Chrome Hearts",32),message=short(options.Content or "",48),
  kind=options.Type or "info",duration=clamp(tonumber(options.Duration) or 4,1,20),time=tick()}
 notices[#notices+1]=n
 if #notices>4 then local old=table.remove(notices,1);animations[old.id.."y"]=nil end
 return n.id
end
function app:SetTheme(name)
 for i,t in ipairs(themes) do if string.lower(t.Name)==string.lower(tostring(name)) then targetTheme=i;self.Theme=t.Name;return true end end
 return false
end
local function keyName(k)
 local names={[0xA0]="Left Shift",[0xA1]="Right Shift",[0xA2]="Left Ctrl",[0xA3]="Right Ctrl",[0xA4]="Left Alt",[0xA5]="Right Alt",[0x2D]="Insert",[0x24]="Home",[0x23]="End",[0x20]="Space",[0x09]="Tab",[0x0D]="Enter",[0x2E]="Delete"}
 if names[k] then return names[k] end
 if k>=0x70 and k<=0x87 then return "F"..(k-0x6F) end
 if k>=0x30 and k<=0x5A then return string.char(k) end
 return string.format("Key 0x%02X",k)
end
function app:SetKeybind(vk)
 assert(type(vk)=="number" and vk>=8 and vk<=254 and vk==math.floor(vk) and vk~=27,"Use a VK key code (8..254), except Escape")
 self.Keybind=vk;previousKey=iskeypressed(vk)
end
function app:Destroy()
 if not self.Alive then return end
 self.Alive=false
 if connection then connection:Disconnect() end
 for _,e in pairs(pool) do pcall(function() e.d:Remove() end) end
 pool={};notices={}
 if env.ChromeHearts==self then env.ChromeHearts=nil end
 if env["ChromeHearts".."UI"]==self then env["ChromeHearts".."UI"]=nil end
end
local Tab={};Tab.__index=Tab
local Control={};Control.__index=Control
function Control:GetValue() return self.Value end
function Control:SetValue(value,silent)
 if self.Kind=="toggle" then value=not not value
 elseif self.Kind=="slider" then value=clamp(tonumber(value) or self.Min,self.Min,self.Max);value=self.Min+math.floor((value-self.Min)/self.Step+0.5)*self.Step;value=clamp(value,self.Min,self.Max)
 elseif self.Kind=="dropdown" then
  local found=false;for _,item in ipairs(self.Options) do if item==value then found=true;break end end
  assert(found,"Dropdown value must be one of its Options")
 end
 local changed=self.Value~=value;self.Value=value
 if changed and not silent then fire(self.Callback,value) end
 return self
end
function Tab:_add(kind,o)
 assert(app.Alive,"Chrome Hearts UI has been destroyed")
 o=o or {};local c=setmetatable({Id=uid(),Kind=kind,Title=short(o.Title or kind,52),Description=short(o.Description or "",68),Callback=o.Callback},Control)
 c.Icon=o.Icon or ({button="bolt",toggle="power",slider="sliders",dropdown="layers",keybind="key",label="spark"})[kind]
 c.ButtonText=short(o.ButtonText or "Run",9)
 c.Min=tonumber(o.Min) or 0;c.Max=tonumber(o.Max) or 100;c.Step=tonumber(o.Step) or 1
 if kind=="slider" then assert(c.Max>c.Min and c.Step>0,"Slider requires Max > Min and Step > 0") end
 c.Options=o.Options or {};if kind=="dropdown" then assert(#c.Options>0,"Dropdown requires Options") end
 c.Value=o.Default
 if kind=="toggle" then c.Value=not not o.Default elseif kind=="slider" then c:SetValue(o.Default or c.Min,true)
 elseif kind=="dropdown" then c:SetValue(o.Default or c.Options[1],true) end
 animations[c.Id.."appear"]=0
 self.Controls[#self.Controls+1]=c;return c
end
function Tab:AddButton(o) return self:_add("button",o) end
function Tab:AddToggle(o) return self:_add("toggle",o) end
function Tab:AddSlider(o) return self:_add("slider",o) end
function Tab:AddDropdown(o) return self:_add("dropdown",o) end
function Tab:AddLabel(o) if type(o)=="string" then o={Title=o} end;return self:_add("label",o) end
local function replayTab(tab)
 animations.content=0;contentA=0;visitTime=motionClock;popup=nil;slide=nil;capture=nil
 for _,c in ipairs(tab.Controls) do
  local id=c.Id
  animations[id.."appear"]=0
  animations[id.."hover"]=0;animations[id.."cardhover"]=0
  animations[id.."press"]=0;animations[id.."rotate"]=0;animations[id.."record"]=0
  if c.Kind=="toggle" then animations[id.."switch"]=0 end
  if c.Kind=="slider" then animations[id.."fill"]=0;animations[id.."number"]=c.Min end
 end
end
function Tab:Select()
 if selected~=self then selected=self;replayTab(self) end
 for i,t in ipairs(app.Tabs) do if t==self then tabOffset=clamp(tabOffset,math.max(0,i-5),i-1) end end
 return self
end
function app:AddTab(o)
 if type(o)=="string" then o={Title=o} end
 o=o or {};local tab=setmetatable({Id=uid(),Title=short(o.Title or "Tab",18),Icon=o.Icon or "script",Controls={},Page=1},Tab)
 animations[tab.Id.."appear"]=0
 self.Tabs[#self.Tabs+1]=tab;if not selected then selected=tab end;return tab
end
local home=app:AddTab({Title="Gate",Icon="gate"});app.Gate=home
local settings=app:AddTab({Title="System",Icon="gear"});app.System=settings
home:AddLabel({Title="Floor 01",Description="The town of beginnings awaits.",Icon="gate"})
local themeControl=settings:AddDropdown({Title="Metal finish",Description="Select the gothic silver palette.",Options={"Sterling","Onyx","Rose","Cathedral"},Default="Sterling",Callback=function(v) app:SetTheme(v) end})
settings:_add("keybind",{Title="Menu keybind",Description="Click to record a key. Escape cancels."})
settings:AddButton({Title="Signal test",Description="Preview an in-world status alert.",Icon="info",ButtonText="Ping",Callback=function()
 app:Notify({Title="System message",Content="Link status is stable.",Type="success",Duration=5})
end})
settings:AddButton({Title="Disconnect",Description="Close the interface safely.",ButtonText="Exit",Callback=function() app:Destroy() end})

local function glow(id,px,py,w,h,strength,z)
 if not app.Effects then return end
 for j=3,1,-1 do
  local spread=j*3
  box(id..j,px-spread,py-spread,w+spread*2,h+spread*2,accent,strength*app.EffectStrength*(4-j)*0.035,12+spread,z or 18)
 end
end
local function smallButton(id,glyph,px,py,fn,modal,z)
 local over=hit(px,py,28,28,modal)
 box(id,px,py,28,28,ink,ease(id.."h",over and 0.16 or 0.045),8,z or 35)
 local hover=ease(id.."ink",over and 1 or 0)
 icon(id.."i",glyph,px+4,py+4-hover,mix(muted,accent,hover),1,(z or 35)+1,0,1+hover*.12)
 if over and click then click=false;fn() end
end
local function beginCapture()
 capture={keys={}};popup=nil
 for k=8,254 do capture.keys[k]=iskeypressed(k) end
end
local function renderControl(c,py,index)
 local id=c.Id;local px=contentLeft;local width=761-px
 local enter=ease(id.."appear",(app.ReducedMotion or motionClock-visitTime>(index-1)*0.045) and 1 or 0,13)
 local contentA=contentA*enter
 py=py+(1-enter)*10
 local hovered=hit(px,py,width,65)
 local hover=ease(id.."cardhover",hovered and 1 or 0,14)
 local surface=mix(tint,white,0.055+hover*0.04)
 box(id.."shadow",px+2,py+4,width-4,61,black,(.25+hover*.12)*contentA,12,21)
 box(id.."border",px-hover,py-hover,width+hover*2,65+hover*2,mix(ink,accent,hover*.8),(.14+hover*.22)*contentA,12,22)
 box(id.."card",px+1,py+1,width-2,63,surface,(.62+hover*.16)*contentA,11,23)
 box(id.."chromeTop",px+13,py+3,width-26,1.4,mix(white,accent,.35),(0.16+hover*.22)*contentA,1,24)
 box(id.."chromeRail",px+2,py+12,2,41,accent,(.18+hover*.38)*contentA,1,25)
 box(id.."badge",px+13,py+17,31,31,accent,(.10+hover*.11)*contentA,9,25)
 line(id.."badgeEdge",px+16,py+43,px+26,py+47,mix(ink,accent,.8),(.24+hover*.3)*contentA,26,1)
 for j=1,3 do
  line(id.."engrave"..j,width-j*15+px,py+12,width-j*15+px+9,py+3,mix(muted,accent,.45),(0.08+hover*.14)*contentA,24,1)
 end
 icon(id.."customicon",c.Icon,px+18.5,py+22.5-hover*2,mix(muted,accent,hover),contentA,28,hover*.08,1+hover*.1)
 local right=c.Kind=="label" and 0 or 195
 label(id.."title",short(c.Title,right>0 and 28 or 52),px+57+hover*3,py+13,14,ink,contentA,true)
 label(id.."description",short(c.Description,right>0 and 38 or 66),px+57+hover*3,py+37,11,muted,contentA)
 if hovered and click and not app.ReducedMotion then
  pulsePoints[#pulsePoints+1]={x=clamp((mx-x)/S,px+10,px+width-10),y=clamp((my-y)/S,py+10,py+55),time=motionClock}
  if #pulsePoints>6 then table.remove(pulsePoints,1) end
 end
 if c.Kind=="button" then
  local over=hit(650,py+15,94,34)
  local pulse=ease(id.."press",0,9)
  box(id.."button",650+pulse*2,py+15+pulse,94-pulse*4,34-pulse*2,accent,(0.14+pulse*0.25+ease(id.."hover",over and 0.13 or 0))*contentA,9,30)
  label(id.."run",c.ButtonText,667,py+24,12,ink,contentA,true);icon(id.."arrow","right",717,py+22,accent,contentA)
  if over and click then click=false;animations[id.."press"]=1;fire(c.Callback) end
 elseif c.Kind=="toggle" then
  local v=ease(id.."switch",c.Value and 1 or 0)
  glow(id.."toggleGlow",699,py+25,38,16,v*contentA,29)
  box(id.."switch",695,py+21,46,24,mix(muted,accent,v),(0.16+v*0.5)*contentA,12,30)
  box(id.."knob",699+22*v,py+25,16,16,ink,contentA,8,31)
  if hit(680,py+12,65,42) and click then click=false;c:SetValue(not c.Value) end
 elseif c.Kind=="dropdown" then
  local over=hit(579,py+15,165,35)
  box(id.."select",579,py+15,165,35,ink,(0.055+ease(id.."hover",over and 0.065 or 0))*contentA,8,30)
  label(id.."value",short(c.Value,17),592,py+25,12,ink,contentA,true)
  local rotate=ease(id.."rotate",popup and popup.control==c and not popup.Closing and 1 or 0)
  line(id.."chevron1",724,py+30+5*rotate,729,py+35-5*rotate,accent,contentA)
  line(id.."chevron2",729,py+35-5*rotate,734,py+30+5*rotate,accent,contentA)
  if over and click then click=false;popup={control=c,x=579,y=math.min(py+53,H-186),offset=0};animations.dropdown=0 end
 elseif c.Kind=="keybind" then
  box(id.."key",579,py+15,165,35,accent,(0.07+ease(id.."record",capture and 0.16 or hit(579,py+15,165,35) and 0.06 or 0))*contentA,8,30)
  icon(id.."keyicon","key",588,py+22,accent,contentA)
  label(id.."value",capture and "Press a key..." or keyName(app.Keybind),617,py+25,12,ink,contentA,true)
  if hit(579,py+15,165,35) and click then click=false;beginCapture() end
 elseif c.Kind=="slider" then
  local sx,sw=584,156
  label(id.."value",string.format("%.2f",ease(id.."number",c.Value,18)):gsub("%.?0+$",""),680,py+8,11,accent,contentA,true)
  if hit(sx-6,py+26,sw+12,28) and click then slide=c;click=false end
  if slide==c and down and active and not popup and not capture then c:SetValue(c.Min+clamp((mx-x-sx*S)/(sw*S),0,1)*(c.Max-c.Min)) end
  local t=ease(id.."fill",(c.Value-c.Min)/(c.Max-c.Min))
  box(id.."track",sx,py+39,sw,3,ink,0.14*contentA,2,30)
  box(id.."fill",sx,py+39,sw*t,3,accent,contentA,2,31)
  glow(id.."sliderGlow",sx+sw*t-3,py+37,7,7,contentA,30)
  box(id.."thumb",sx+sw*t-5,py+35,11,11,ink,contentA,6,32)
 end
end
local function renderPopup()
 if not popup then return end
 local p=popup;local c=p.control;local reveal=ease("dropdown",p.Closing and 0 or 1,20);local py=p.y+(1-reveal)*-6
 if p.Closing and reveal<0.01 then popup=nil;return end
 local count=math.min(4,#c.Options-p.offset);local extra=#c.Options>4 and 29 or 0
 local height=count*32+12+extra
 box("dropdownshadow",p.x-4,py+3,173,height+5,black,.4*reveal,13,68)
 box("dropdownrim",p.x-1,py-1,167,height+2,accent,.25*reveal,11,69)
 box("dropdown",p.x,py,165,height,mix(tint,white,.045),reveal,10,70)
 for j=1,count do
  local value=c.Options[p.offset+j];local rowY=py+6+(j-1)*32
  local over=hit(p.x+5,rowY,155,30,true)
  local chosen=c.Value==value
  local hover=ease("optionmotion"..j,over and 1 or 0,16)
  box("optionrail"..j,p.x+6,rowY+8,2,14,accent,hover*reveal,1,72)
  box("option"..j,p.x+5,rowY,155,30,accent,ease("optionhover"..j,chosen and 0.22+hover*.08 or hover*.16)*reveal,7,71)
  label("optiontext"..j,short(value,17),p.x+12+hover*4,rowY+9,12,mix(chosen and accent or ink,accent,hover*.6),reveal,chosen,73)
  if chosen then icon("optioncheck"..j,"check",p.x+136,rowY+5,accent,reveal,73) end
  if over and click then click=false;c:SetValue(value);p.Closing=true;break end
 end
 if popup and extra>0 then
  smallButton("optionsprev","left",p.x+100,py+height-29,function() p.offset=math.max(0,p.offset-4) end,true,74)
  smallButton("optionsnext","right",p.x+130,py+height-29,function() p.offset=math.min(math.floor((#c.Options-1)/4)*4,p.offset+4) end,true,74)
 end
 if popup and click and not hit(p.x,py,165,height,true) then p.Closing=true;click=false end
end
local borderRadius=17
local borderHorizontal=W-2*borderRadius
local borderVertical=H-2*borderRadius
local borderArc=math.pi*borderRadius/2
local borderLength=2*borderHorizontal+2*borderVertical+4*borderArc
local function borderPoint(distance)
 local d=distance%borderLength;local r=borderRadius
 if d<borderHorizontal then return r+d,0 end;d=d-borderHorizontal
 if d<borderArc then local t=d/r-math.pi/2;return W-r+math.cos(t)*r,r+math.sin(t)*r end;d=d-borderArc
 if d<borderVertical then return W,r+d end;d=d-borderVertical
 if d<borderArc then local t=d/r;return W-r+math.cos(t)*r,H-r+math.sin(t)*r end;d=d-borderArc
 if d<borderHorizontal then return W-r-d,H end;d=d-borderHorizontal
 if d<borderArc then local t=d/r+math.pi/2;return r+math.cos(t)*r,H-r+math.sin(t)*r end;d=d-borderArc
 if d<borderVertical then return 0,H-r-d end;d=d-borderVertical
 local t=d/r+math.pi;return r+math.cos(t)*r,r+math.sin(t)*r
end
local function render()
 local now=tick();dt=clamp(now-last,0,0.1);last=now;frame=frame+1
 if not app.ReducedMotion then motionClock=motionClock+dt end
 active=type(isrbxactive)~="function" or isrbxactive()
 down=active and ismouse1pressed();click=down and not previousDown;previousDown=down
 mx,my=mouse.X,mouse.Y
 if not down then drag=nil;slide=nil end
 local wasCapture=capture~=nil
 if capture and active then
  for k=8,254 do
   local held=iskeypressed(k)
   if held and not capture.keys[k] and k~=16 and k~=17 and k~=18 then
    if k~=27 then app:SetKeybind(k) end
    capture=nil;break
   end
   capture.keys[k]=held
  end
 end
 local key=active and iskeypressed(app.Keybind)
 if key and not previousKey and not wasCapture then app.Visible=not app.Visible;popup=nil;capture=nil end
 previousKey=key
 local camera=workspace.CurrentCamera;local vp=camera and camera.ViewportSize or V(1280,720)
 S=math.max(0.2,math.min(1,(vp.X-24)/W,(vp.Y-24)/H))
 if frame==1 then x=(vp.X-W*S)/2;y=(vp.Y-H*S)/2 end
 if click and hit(0,0,W-65,69) then drag={mx-x,my-y};click=false end
 if drag and down then x=mx-drag[1];y=my-drag[2] end
 x=clamp(x,8,math.max(8,vp.X-W*S-8));y=clamp(y,8,math.max(8,vp.Y-H*S-8))
 a=ease("open",app.Visible and 1 or 0,13);contentA=ease("content",1,15)
 local b=1-math.exp(-dt*9);local theme=themes[targetTheme]
 tint=mix(tint,theme.Base,b);ink=mix(ink,theme.Text,b);muted=mix(muted,theme.Muted,b);accent=mix(accent,theme.Accent,b)
 themeControl.Value=app.Theme
 local restY=y;y=y+(1-a)*15*S
 local sidebarOver=hit(10,10,sidebarWidth,H-20) and not slide and not drag
 if sidebarOver then sidebarLeaveTime=now end
 local expand=sidebarOver or (sidebarOpen>.01 and now-sidebarLeaveTime<.12)
 sidebarOpen=ease("sidebar",expand and 1 or 0,expand and 14 or 12)
 sidebarWidth=66+108*sidebarOpen;contentLeft=99+108*sidebarOpen
 local sidebarText=clamp((sidebarOpen-.60)/.40,0,1)
 local navWidth=43+108*sidebarOpen
 if a>0.005 then
  for j=4,1,-1 do box("shadow"..j,-j*4,j*2,W+j*8,H+j*4,black,.035,18+j*4,4+j) end
  box("rim",-1,-1,W+2,H+2,ink,0.13,18,9)
  box("base",0,0,W,H,tint,.82,17,10)
  box("tint",0,0,W,H,mix(tint,black,.26),0.16,17,12)
  for j=1,11 do
   local gx=85+j*71
   line("chromeCut"..j,gx,0,gx-136,H,mix(muted,accent,.28),.038,13,1)
  end
  for j=1,8 do
   box("chromeGrid"..j,64,93+j*39,684,1,mix(muted,accent,.2),.026,0,13)
  end
  if app.Effects then
   local strength=app.EffectStrength
   for j=1,18 do
    local px=116+((j*103.7+motionClock*(4+j%4))%625)
    local py=90+((j*59.1-motionClock*(2+j%5))%315)
    local flicker=.06+.14*(.5+.5*math.sin(motionClock*1.6+j*2))
    box("dust"..j,px,py,j%4==0 and 2.6 or 1.2,j%4==0 and 2.6 or 1.2,accent,flicker*strength,1,14)
   end
   local head=motionClock*190
   for j=1,28 do
    local px,py=borderPoint(head-(j-1)*5)
    local qx,qy=borderPoint(head-j*5)
    local fade=(1-(j-1)/28)^2
    local id="lightTrail"..j
    line(id.."soft",px,py,qx,qy,accent,fade*.38*strength,18,7)
    line(id,px,py,qx,qy,accent,fade*1.95*strength,19,2.5)
   end
  end
  box("sidebar",10,10,sidebarWidth,H-20,mix(tint,black,.42),.76,12,15)
  box("sidebarInner",12,12,sidebarWidth-4,H-24,mix(tint,white,.025),.24,10,16)
  box("sidebarRule",10+sidebarWidth,25,1,H-50,accent,.16,0,17)
  box("brandBadge",25,25,35,35,accent,.17,10,20)
  box("brandCut",25,57,35,1,white,.22,0,21)
  glow("brandHalo",30,30,25,25,.8,18)
  if not bitmap("brandPortrait",avatarBytes,x+26*S,y+26*S,33*S,33*S,a,9*S,42) then
   icon("brandMark","heart",32.5,32.5,accent,1,42)
  end
  label("brand","CHROME HEARTS",70,30,14,ink,sidebarText,true)
  label("brandSub","GOTHIC SILVER",70,49,8,muted,sidebarText,true)

  box("headerRule",contentLeft,78,761-contentLeft,1,ink,.075,0,20)
  label("sectionSub",selected==home and "" or selected==settings and "Finish controls and display telemetry." or "Gothic-silver command console.",contentLeft+1,59,11,muted,contentA)

  for i=1,math.min(5,#app.Tabs-tabOffset) do
   local tab=app.Tabs[i+tabOffset];local enter=ease(tab.Id.."appear",1,11);local py=101+(i-1)*53+(1-enter)*9
   local over=hit(21,py,navWidth,43)
   local weight=ease(tab.Id.."selected",selected==tab and 1 or 0,15)
   local hover=ease(tab.Id.."hover",over and 1 or 0,14)
   box(tab.Id.."nav",21,py,navWidth,43,accent,(weight*.16+hover*.09)*enter,10,21)
   box(tab.Id.."rail",21,py+12,2,19,accent,weight*enter,1,24)
   icon(tab.Id.."icon",tab.Icon,33+hover*2,py+11-hover*2,mix(muted,accent,math.max(weight,hover)),enter,45,tab.Icon=="gear" and (weight*.35+hover*.4) or hover*.035,1+hover*.12)
   label(tab.Id.."name",short(tab.Title,math.max(4,math.floor((navWidth-48)/7))),64+hover*4,py+15,13,mix(muted,ink,weight),enter*sidebarText,selected==tab)
   if over and click then click=false;tab:Select() end
  end
  if #app.Tabs>5 then
   smallButton("tabsprev","up",29+16*sidebarOpen,350+24*sidebarOpen,function() tabOffset=math.max(0,tabOffset-1) end)
   smallButton("tabsnext","down",29+87*sidebarOpen,381-7*sidebarOpen,function() tabOffset=math.min(#app.Tabs-5,tabOffset+1) end)
  end
  box("keyhintBg",24,413,44+104*sidebarOpen,22,ink,.04,6,20)
  icon("keyhintIcon","key",29,414,muted,.7,42,0,.65)
  label("keyhint",string.upper(keyName(app.Keybind)),56,420,9,muted,0.9*sidebarText,true)
  label("title",selected.Title,contentLeft,29,25,ink,contentA,true)
  smallButton("close","close",752,23,function() app.Visible=false;popup=nil;capture=nil end)
  local pages=math.max(1,math.ceil(#selected.Controls/4));selected.Page=clamp(selected.Page,1,pages)
  if selected==home and #home.Controls==1 then
   local ca=contentA
   local bob=app.ReducedMotion and 0 or math.sin(motionClock*1.5)*2
   local enter=1-contentA
   box("gateShadow",contentLeft+3,108,759-contentLeft,220,black,.38*ca,17,22)
   box("gateRim",contentLeft,104,761-contentLeft,220,accent,.26*ca,16,23)
   box("gateSurface",contentLeft+2,106,757-contentLeft,216,mix(tint,white,.055),.88*ca,14,24)
   box("gateSheen",contentLeft+17,111,727-contentLeft,1.4,white,.3*ca,1,25)
   for i=1,10 do
    local scanY=118+i*18
    box("gateScan"..i,contentLeft+22,scanY,717-contentLeft,1,accent,(.035+(i%2)*.02)*ca,0,25)
   end
   for i=1,6 do
    local cutX=contentLeft+355+i*48
    line("gateEtch"..i,cutX,122,cutX-78,306,mix(muted,accent,.42),.09*ca,25,1)
   end
   box("gateCornerTL",contentLeft+14,118,27,2,accent,.55*ca,1,27)
   box("gateCornerTL2",contentLeft+14,118,2,27,accent,.55*ca,1,27)
   box("gateCornerBR",745,306,2,14,accent,.42*ca,1,27)
   box("gateCornerBR2",731,318,16,2,accent,.42*ca,1,27)
   local heartbeat=.5+.5*math.sin(motionClock*2.45)
   local orbit=motionClock*.32
   glow("welcomeHalo",contentLeft+35,174+bob,28+heartbeat*7,28+heartbeat*7,(.62+heartbeat*.3)*ca,24)
   icon("welcomeHeart","heart",contentLeft+39,178+bob+enter*10,accent,ca,43,orbit,2.5+heartbeat*.13)
   icon("welcomeCrest","crest",contentLeft+39,178+bob+enter*10,white,.36*ca,44,-orbit*.55,1.75)
   line("emblemOrbitA",contentLeft+29,198+bob,contentLeft+69,158+bob,accent,(.14+heartbeat*.12)*ca,45,1)
   line("emblemOrbitB",contentLeft+29,158+bob,contentLeft+69,198+bob,accent,(.08+heartbeat*.09)*ca,45,1)
   label("welcomeEyebrow","GOTHIC SILVER // ONLINE",contentLeft+97,137+enter*12,10,accent,ca,true)
   label("welcomeText","Sterling Oath",contentLeft+97,159+enter*12,28,ink,ca,true)
   label("welcomeCopy","Black glass, carved silver, and a promise written in steel.",contentLeft+97,205+enter*12,12,muted,ca)
   box("floorChip",contentLeft+97,246,126,28,accent,.19*ca,7,27)
   label("floorChipText","SILVER LINK // LIVE",contentLeft+109,255,9,accent,ca,true)
   box("stateChip",contentLeft+235,246,178,28,ink,.11*ca,7,27)
   label("stateChipText","ONYX CORE STABLE",contentLeft+249,255,10,muted,ca,true)
   label("gateHint","OPEN THE SILVER DECK WITH "..string.upper(keyName(app.Keybind)),contentLeft+24,292,10,muted,ca,true)

  else
  for i=1,4 do local c=selected.Controls[(selected.Page-1)*4+i];if c then renderControl(c,99+(i-1)*77,i);if not app.Alive then return end end end
  end
  if pages>1 then
   label("pagenumber",selected.Page.." / "..pages,632,421,11,muted,1)
   smallButton("prevpage","left",681,410,function() selected.Page=math.max(1,selected.Page-1);replayTab(selected) end)
   smallButton("nextpage","right",719,410,function() selected.Page=math.min(pages,selected.Page+1);replayTab(selected) end)
  end
  for i=#pulsePoints,1,-1 do
   local p=pulsePoints[i];local age=motionClock-p.time
   if age>.45 or app.ReducedMotion then table.remove(pulsePoints,i)
   elseif app.Effects then
    for k=0,3 do
     local angle=k*math.pi/2+.785;local radius=4+age*23
     line("tap"..i.."_"..k,p.x+math.cos(angle)*radius,p.y+math.sin(angle)*radius,p.x+math.cos(angle)*(radius+3),p.y+math.sin(angle)*(radius+3),accent,(1-age/.45)*.65*app.EffectStrength,48)
    end
   end
  end
  renderPopup()
  if not app.Alive then return end
 end
 y=restY
 for i=#notices,1,-1 do if now-notices[i].time>notices[i].duration+0.35 then animations[notices[i].id.."y"]=nil;table.remove(notices,i) end end
 for i,n in ipairs(notices) do
  local elapsed=now-n.time;local enter=app.ReducedMotion and 1 or clamp(elapsed/0.38,0,1);enter=1-(1-enter)^3
  local leave=clamp((elapsed-n.duration)/0.35,0,1);local opacity=enter*(1-leave*leave)
  local tx=18-(1-opacity)*340;local ty=ease(n.id.."y",18+(i-1)*80,13)
  local id="notice"..i;local c=accent
  local statusColor=n.kind=="error" and RGB(255,143,163) or n.kind=="success" and RGB(115,230,174) or accent
  rect(id.."rim",tx-1,ty-1,332,70,c,.23*opacity,13,99)
  rect(id.."base",tx,ty,330,68,tint,0.98*opacity,12,100)
  rect(id.."progress",tx+12,ty+65,306*clamp(1-elapsed/n.duration,0,1),1.5,c,.65*opacity,1,104)
  rect(id.."badge",tx+13,ty+16,33,33,c,0.17*opacity,9,101)
  txt(id.."title",n.title,tx+59,ty+14,14,ink,opacity,true,103)
  txt(id.."body",n.message,tx+59,ty+39,11,muted,opacity,false,103)
  local avatarShown=bitmap(id.."avatar",avatarBytes,tx+13,ty+16,33,33,opacity,9,102)
  if avatarShown then
   rect(id.."statusrim",tx+36,ty+40,11,11,tint,opacity,6,104)
   rect(id.."status",tx+38,ty+42,7,7,statusColor,opacity,4,105)
  end
  local strokes=paths[n.kind=="success" and "check" or n.kind=="error" and "close" or "info"]
  if not avatarShown then
  for j,p in ipairs(strokes) do
   local d=obj(id.."icon"..j,"Line");d.From=V(tx+20+p[1],ty+22+p[2]);d.To=V(tx+20+p[3],ty+22+p[4]);d.Thickness=1.6
   d.Color=c;d.Transparency=opacity;d.ZIndex=103;d.Visible=true
  end
 end
 end
 for _,e in pairs(pool) do if e.frame~=frame then e.d.Visible=false end end
end
app.AvatarStatus="disabled"
app:Notify({Title="Silver deck online",Content="The gothic-silver link is calibrated.",Duration=4})
connection=run.RenderStepped:Connect(function()
 if not app.Alive then return end
 local ok,err=pcall(render)
 if not ok then warn("Chrome Hearts UI stopped: "..tostring(err));app:Destroy() end
end)
print("Chrome Hearts UI linked. "..keyName(app.Keybind).." opens the silver deck.")
```
