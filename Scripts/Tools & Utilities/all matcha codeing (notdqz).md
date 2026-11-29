---
title: "all matcha codeing .txt"
repo: "notdqz/Matcha-FFlag-Loader"
author: "notdqz"
source: "https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/all%20matcha%20codeing%20.txt"
path: "all matcha codeing .txt"
game: ""
category: "Tools & Utilities"
license: "none (all rights reserved by default)"
lines: 702
features: [esp, aimbot, keybinds, mouse-input, json, memory, http, decompile, notify, fflags, camera]
tags: [matcha, script, esp, aimbot, keybinds, mouse-input, json, memory, http, decompile, notify, fflags, camera]
---

# all matcha codeing .txt

- **Repo:** [[notdqz - Matcha-FFlag-Loader]] ([GitHub](https://github.com/notdqz/Matcha-FFlag-Loader/blob/HEAD/all%20matcha%20codeing%20.txt))
- **Game:** universal / not game-specific
- **Features:** [[esp]], [[aimbot]], [[keybinds]], [[mouse-input]], [[json]], [[memory]], [[http]], [[decompile]], [[notify]], [[fflags]], [[camera]]
- **License:** none (all rights reserved by default)
- **Size:** 702 lines

## Source

```lua
wait that was only one block ill send a lot Matcha

loadstring / load

Copy

function loadstring(chunk: string, chunkname: string)

Loads chunk as a Lua function and returns it if compilation is successful. Otherwise, if an error has occurred during compilation, nil followed by the error message will be returned.

decompile

Copy

function decompile(script: Instance): string

Decompiles Script and returns the decompiled script. If the decompilation fails, then notify an error message.

WorldToScreen

Copy

function WorldToScreen(position: Vector3): (Vector2, boolean)

notify

Copy

function notify(message: string, title: string, duration: number)

Sends a Matcha notification with a message, title, and duration in seconds

identifyexecutor

Copy

function identifyexecutor(): string

Returns "Matcha" and version

getscripthash

Copy

function getscripthash(script: Instance): string

Returns FNV-1a 64-bit hash of bytecode

getgetname

Copy

function getgetname(): string

Returns the game name

getscripts

Copy

function getscripts(): { Scripts }

Returns all script instances

getscriptbytecode

Copy

function getscriptbytecode(script: Instance): string

Returns the raw bytecode of a script

base64encode

Copy

function base64encode(data: string): string

Encodes a string to Base64 format

base64decode

Copy

function base64decode(data: string): string

Decodes a Base64 string back to normal string print / printl

Copy

function print(message: string)

warn

Copy

function warn(message: string)

error

Copy

function error(message: string)setrobloxinput

Copy
function setrobloxinput(state: boolean): nil
This function toggles sending inputs to the game.

isrbxactive

Copy
function isrbxactive(): bool
This function will return if your current window is Roblox.

setclipboard

Copy
function setclipboard(value: string): nil
keyrelease

Copy
function keyrelease(keycode: int): nil
keypress

Copy
function keypress(keycode: int): nil
iskeypressed

Copy
function iskeypressed(keycode: int): bool
ismouse1pressed

Copy
function ismouse1pressed(): bool
ismouse2pressed

Copy
function ismouse2pressed(): bool
mouse1press

Copy
function mouse1press(): nil
mouse1release

Copy
function mouse1release(): nil
mouse1click

Copy
function mouse1click(): nil
mouse2press

Copy
function mouse2press(): nil
mouse2release

Copy
function mouse2release(): nil
mouse2click

Copy
function mouse2click(): nil
mousemoveabs

Copy
function mousemoveabs(x: int, y: int): nil
mousemoverel

Copy
function mousemoverel(x: int, y: int): nil
mousescroll

Copy
function mousescroll(amount: int): nilrun_secure

Copy
function run_secure(text: string)
Run protected code.

Code protection is not available to the public!

Set Fast Flag

Copy
function setfflag(FFlag: string, value: string)
Sets FFlag with Value. 

This function is not complete!

Get Fast Flag

Copy
function getfflag(FFlag: string)
Sets FFlag with Value. 

This function is not complete!

require
Require only accepts files ending with .lua and .luau


Copy
function require(path: string): table
wait

Copy
function wait(time: number)
spawn

Copy
function spawn(target: function): nil
task.spawn

Copy
function task.spawn(target: function): nil
task.wait

Copy
function task.wait(time: number)Memory Types
Memory Types
Returns
int

int

float

number

double

number

byte

int

string

string

uintptr_t

int

getbase

Copy
function getbase(): int
Return RobloxPlayerBeta.exe base address.

memory_write
Ensure both memory address and address value are the correct type before writing to it. Improper usage may cause unexpected and dangerous behavior


Copy
memory_write(memoryType: string, address: int, value: Any): nil
memory_read

Copy
memory_read(memoryType: string, address: int): AnyProperties
Size

Copy
BasePart.Size: Vector3
Position

Copy
BasePart.Position: Vector3
Transparency

Copy
BasePart.Transparency: number
Color

Copy
BasePart.Color: Color3
Velocity

Copy
BasePart.Velocity: Vector3
AssemblyLinearVelocity

Copy
BasePart.AssemblyLinearVelocity: Vector3
CanCollide

Copy
BasePart.CanCollide: boolConstructors
lookAt

Copy
Camera.lookAt(at: Vector3, lookAt: Vector3)
Properties
ViewportSize

Copy
Camera.ViewportSize: Vector2
FieldOfView

Copy
Camera.FieldOfView: number
Position

Copy
Camera.Position: Vector3Properties
PlaceId

Copy
Instance.PlaceId: number
GameId

Copy
Instance.GameId: number
JobId

Copy
Instance.JobId: string
Methods
HttpGet

Copy
function DataModel:HttpGet(url: string, content: string): any
GetService

Copy
function DataModel:GetService(name: string): InstanceHttpGet

Copy
function DataModel:HttpGet(url: string, content: string): any
JSONEncode

Copy
function HttpService:JSONEncode(tbl: table): string
JSONDecode

Copy
function HttpService:JSONDecode(str: string): table
GenerateGUID

Copy
function HttpService:GenerateGUID(): stringProperties
MaxHealth

Copy
Humanoid.MaxHealth: number
Health

Copy
Humanoid.Health: numberProperties
PrimaryPart

Copy
Model.PrimaryPart: BasePart
Properties
CurrentCamera

Copy
Workspace.CurrentCamera: Camera
Properties
Name

Copy
Instance.Name: string
ClassName

Copy
Instance.ClassName: string
Parent

Copy
Instance.Parent: Instance
Address

Copy
Instance.Address: number
Hexadecimal number representing the Instance’s memory address.

Methods
FindFirstChildOfClass

Copy
function Instance:FindFirstChildOfClass(name: string): Instance
FindFirstChild

Copy
function Instance:FindFirstChild(name: string): Instance
IsA

Copy
function Instance:IsA(name: string): boolean
GetFullName

Copy
function Instance:GetFullName(): string
GetChildren

Copy
function Instance:GetChildren(): { Instance }
GetAttribute

Copy
function Instance:GetAttribute(name: string): any
GetAttributes

Copy
function Instance:GetAttributes(): { string }
SetAttribute

Copy
function Instance:SetAttribute(name: string, value: any): nil
GetDescendants

Copy
function Instance:GetDescendants(): { Instance }
IsDescendantOf

Copy
function Instance:IsDescendantOf(parent: Instance): boolean
FindFirstChildWhichIsA

Copy
function Instance:FindFirstChildWhichIsA(class: string): Instance
WaitForChild

Copy
function Instance:WaitForChild(name: string): InstanceProperties
Mouse

Copy
Mouse.X: number
Mouse

Copy
Mouse.Y: numberProperties
LocalPlayer

Copy
Players.LocalPlayer: Player
GetPlayers

Copy
function Players:GetPlayers(): Table
PlayerAdded

Copy
Players.PlayerAdded:Connect(function(player))
PlayerRemoving

Copy
Players.PlayerRemoving:Connect(function(player))Properties
Character

Copy
Player.Character: Model
Team

Copy
Player.Team: Team
Methods
GetMouse

Copy
function Player:GetMouse(): Mouse
GetPlayers

Copy
function Players:GetPlayers(): tableProperties
Value

Copy
ValueBase.Value: anyProperties
AbsoluteSize

Copy
GuiObject.AbsoluteSize: Vector2
AbsolutePosition

Copy
GuiObject.AbsolutePosition: Vector2Properties

Copy
TextLabel.Text: stringProperties
TextureId

Copy
MeshPart.TextureId: string
MeshId

Copy
MeshPart.MeshId: stringUserInputService

Copy
local UserInputService = game:GetService("UserInputService")
InputBegan

Copy
 UserInputService.InputBegan:Connect(function(input: InputObject, gameProcessed: boolean))
InputEnded

Copy
UserInputService.InputEnded:Connect(function(input: InputObject, gameProcessed: boolean))The Vector3 data type represents a vector in 3D space, typically used as a point in 3D space or the dimensions of a rectangular prism.

Constructors
new

Copy
Vector3.new(x : number, y : number, z : number)
Returns a new Vector3 from the given x, y, and z components.

Properties
X

Copy
Vector3.X: number
Y

Copy
Vector3.Y: number
Z

Copy
Vector3.Z: numberThe Vector2 data type represents a 2D value with direction and magnitude. Some applications include GUI elements and 2D mouse positions.

Constructors
new

Copy
Vector2.new(x : number, y : number)
Returns a Vector2 from the given x and y components.

Properties
X

Copy
Vector2.X: number
Y

Copy
Vector2.Y: numberThe Color3 data type describes a color using red, green, and blue components in the range of 0 to 1. Unlike the BrickColor data type which describes named colors, Color3 is used for precise coloring of objects on screen through properties like BasePart.Color.

Constructors
new

Copy
Color3.new(red: number, green: number, blue: number)
Returns a Color3 with the given red, green, and blue values.

fromRGB

Copy
Color3.fromRGB(red: number, green: number, blue: number)
Returns a Color3 from given components within the range of 0 to 255.

fromHSV

Copy
Color3.fromHSV(hue: number, saturation: number, value: number)
Returns a Color3 from the given hue, saturation, and value components.

fromHex

Copy
Color3.fromHex(hex: string)
Returns a Color3 from a given hex value.

Properties
R

Copy
Color3.R: number
G

Copy
Color3.G: number
B

Copy
Color3.B: numberConstructors
new

Copy
Drawing.new(drawingType: string): DrawingObject
drawingType must be one of the following types:

Square

Line

Circle

Text

Triangle

Methods
Remove

Copy
function DrawingObject:Remove(): nil
Base properties
Shared set of properties across all DrawingObject types

Color

Copy
DrawingObject.Color: Color3
Transparency

Copy
DrawingObject.Transparency: number
Visible

Copy
DrawingObject.Visible: bool
Position

Copy
DrawingObject.Position: Vector2
ZIndex

Copy
DrawingObject.ZIndex: int
Square properties
Size

Copy
DrawingObject.Size: Vector2
Filled

Copy
DrawingObject.Filled: bool
Line properties
From

Copy
DrawingObject.From: Vector2
To

Copy
DrawingObject.To: Vector2
Thickness

Copy
DrawingObject.Thickness: int
Circle properties
Radius

Copy
DrawingObject.Radius: float
NumSides

Copy
DrawingObject.NumSides: int
Thickness

Copy
DrawingObject.Thickness: int
Text properties
Text

Copy
DrawingObject.Text: string
Outline

Copy
DrawingObject.Outline: bool
Center

Copy
DrawingObject.Center: bool
Font

Copy
DrawingObject.Font: Font
FontSize

Copy
DrawingObject.Size: Int
Triangle properties
PointA

Copy
DrawingObject.PointA: Vector2
PointB

Copy
DrawingObject.PointB: Vector2
PointC

Copy
DrawingObject.PointC: Vector2Fonts

Copy
Drawing.Fonts.UI | ProggyClean
Drawing.Fonts.System | San Francisco
Drawing.Fonts.SystemBold | SF Bold
Drawing.Fonts.Minecraft | Minecraft
Drawing.Fonts.Monospace | JetBrains
Drawing.Fonts.Pixel | Pixel
Drawing.Fonts.Fortnite | Fortnite
```
