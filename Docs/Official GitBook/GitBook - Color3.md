---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# Color3

The [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) data type describes a color using red, green, and blue components in the range of 0 to 1. Unlike the [BrickColor](https://create.roblox.com/docs/reference/engine/datatypes/BrickColor) data type which describes named colors, [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) is used for precise coloring of objects on screen through properties like [BasePart.Color](https://create.roblox.com/docs/reference/engine/classes/BasePart#Color).

### Constructors <a href="#properties" id="properties"></a>

#### new <a href="#size" id="size"></a>

```lua
Color3.new(red: number, green: number, blue: number)
```

Returns a [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) with the given red, green, and blue values.

#### fromRGB <a href="#size" id="size"></a>

```lua
Color3.fromRGB(red: number, green: number, blue: number)
```

Returns a [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) from given components within the range of 0 to 255.

#### fromHSV <a href="#size" id="size"></a>

```lua
Color3.fromHSV(hue: number, saturation: number, value: number)
```

Returns a [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) from the given hue, saturation, and value components.

#### fromHex <a href="#size" id="size"></a>

```lua
Color3.fromHex(hex: string)
```

Returns a [Color3](https://create.roblox.com/docs/reference/engine/datatypes/Color3) from a given hex value.

### Properties <a href="#properties" id="properties"></a>

#### R <a href="#size" id="size"></a>

```lua
Color3.R: number
```

#### G <a href="#size" id="size"></a>

```lua
Color3.G: number
```

#### B <a href="#size" id="size"></a>

```lua
Color3.B: number
```
