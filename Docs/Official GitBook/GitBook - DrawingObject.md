---
tags: [matcha, docs, gitbook]
source: "https://matcha-latte.gitbook.io/matcha"
origin: "official Matcha GitBook (matcha-latte)"
fetched: 2026-11-29
---

> Source: https://matcha-latte.gitbook.io/matcha (official Matcha GitBook (matcha-latte), fetched 2026-11-29)

# DrawingObject

### Methods

#### Remove

```lua
function DrawingObject:Remove(): nil
```

### Base properties

Shared set of properties across all `DrawingObject` types

#### Color

```lua
DrawingObject.Color: Color3
```

#### Transparency

```lua
DrawingObject.Transparency: number
```

#### Visible

```lua
DrawingObject.Visible: bool
```

#### Position

```lua
DrawingObject.Position: Vector2
```

#### ZIndex

```lua
DrawingObject.ZIndex: int
```

### Square properties

#### Size

```lua
DrawingObject.Size: Vector2
```

#### Filled

```lua
DrawingObject.Filled: bool
```

### Line properties

#### From

```lua
DrawingObject.From: Vector2
```

#### To

```lua
DrawingObject.To: Vector2
```

#### Thickness

```lua
DrawingObject.Thickness: int
```

### Circle properties

#### Radius

```lua
DrawingObject.Radius: float
```

#### NumSides

```lua
DrawingObject.NumSides: int
```

#### Thickness

```lua
DrawingObject.Thickness: int
```

### Text properties

#### Text

```lua
DrawingObject.Text: string
```

#### Outline

```lua
DrawingObject.Outline: bool
```

#### Center

```lua
DrawingObject.Center: bool
```

#### Font

```lua
DrawingObject.Font: Font
```

#### FontSize

```lua
DrawingObject.Size: Int
```

### Triangle properties

#### PointA

```lua
DrawingObject.PointA: Vector2
```

#### PointB

```lua
DrawingObject.PointB: Vector2
```

#### PointC

```
DrawingObject.PointC: Vector2
```
