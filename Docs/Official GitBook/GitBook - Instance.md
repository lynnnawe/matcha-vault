---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Instance

https\://create.roblox.com/docs/reference/engine/classes/Instance

### Properties <a href="#properties" id="properties"></a>

#### Name <a href="#name" id="name"></a>

```lua
Instance.Name: string
```

#### ClassName <a href="#classname" id="classname"></a>

```lua
Instance.ClassName: string
```

#### Parent <a href="#parent" id="parent"></a>

```lua
Instance.Parent: Instance
```

#### Address <a href="#data" id="data"></a>

```lua
Instance.Address: number
```

Hexadecimal number representing the Instance’s memory address.

### Methods <a href="#methods" id="methods"></a>

#### FindFirstChildOfClass <a href="#findfirstchildofclass" id="findfirstchildofclass"></a>

```lua
function Instance:FindFirstChildOfClass(name: string): Instance
```

#### FindFirstChild <a href="#findfirstchild" id="findfirstchild"></a>

```lua
function Instance:FindFirstChild(name: string): Instance
```

#### IsA <a href="#findfirstchild" id="findfirstchild"></a>

```lua
function Instance:IsA(name: string): boolean
```

#### GetFullName <a href="#findfirstchild" id="findfirstchild"></a>

```lua
function Instance:GetFullName(): string
```

#### GetChildren <a href="#getchildren" id="getchildren"></a>

```lua
function Instance:GetChildren(): { Instance }
```

#### GetAttribute <a href="#getattribute" id="getattribute"></a>

```lua
function Instance:GetAttribute(name: string): any
```

#### GetAttributes <a href="#getattributes" id="getattributes"></a>

```lua
function Instance:GetAttributes(): { string }
```

#### SetAttribute <a href="#setattribute" id="setattribute"></a>

```lua
function Instance:SetAttribute(name: string, value: any): nil
```

#### GetDescendants <a href="#getdescendants" id="getdescendants"></a>

```lua
function Instance:GetDescendants(): { Instance }
```

#### IsDescendantOf <a href="#getdescendants" id="getdescendants"></a>

```lua
function Instance:IsDescendantOf(parent: Instance): boolean
```

#### FindFirstChildWhichIsA <a href="#getdescendants" id="getdescendants"></a>

```lua
function Instance:FindFirstChildWhichIsA(class: string): Instance
```

#### WaitForChild <a href="#waitforchild" id="waitforchild"></a>

```lua
function Instance:WaitForChild(name: string): Instance
```
