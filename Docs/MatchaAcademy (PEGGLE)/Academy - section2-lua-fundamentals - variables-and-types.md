---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/variables-and-types"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/variables-and-types (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Variables & Types

A variable is a named container that holds a value. You will constantly be using variables as they're a good method to keep your code clean and consistent. They are how you can easily store and work with the data you need.

## Declaring a Variable

In Lua, variables are declared with the `local` keyword, you might remember this from the first script:

```lua
local name = "Big H4cker"
local money = 9999
```

The `local` keyword keeps the variable scoped where it was defined. You'll learn more about scope in the dedicated section Scope.

## The Basic Types

Lua has a small set of core types:

  | Type  | Example  | Description
  | `string`  | `"Hello, World!"`  | Text wrapped in quotations
  | `number`  | `42`, `3.14`  | Integers and decimals
  | `boolean`  | `true`, `false`  | True or false values
  | `nil`  | `nil`  | Absence of a value

## Strings

Strings are a text value wrapped in either double or single quotes:

```lua
local player_name = "RobloxPlayer5553"
local message = 'Hello, World!'
```

Remember Your Operators! `..`

You can always join your strings with other variables using `..`!

```lua
local player_name = "RobloxPlayer5553"
local greeting = "Hello, " .. player_name
print(greeting)
```

Output from Matcha's Debug Console

- [20:26:49] : Hello, RobloxPlayer5553

## Numbers

Lua does not have specifics like other languages when it comes to integers, doubles, floats, and so on. They take in a default `number` type.

```lua
local health = 100
local walk_speed = 16.5
local damage = 20
```

## Booleans

Booleans hold either a `true` or `false` value. They are **VERY** useful in conditionals:

```lua
local is_alive = true
local menu_open = false
```

## Nil

`nil` means the lack of a value within a variable. Unassigned variables at creation are by default `nil`:

```lua
local target
print(target)
```

Nil in Operations

Using a nil value in an operation will **ALWAYS** cause errors in your script. Add safety checks to ensure the value isn't nil. Example below.

```lua
local ball

if not ball then return end

print(ball.Name)
```

Output from Matcha's Debug Console With Safety

There will be no return if the ball is not found as it will return.

Output from Matcha's Debug Console Without Safety

- [20:32:39] : Matcha:5: attempt to index nil with 'Name'

## Checking a Type

You can check types using the `type()` function.

```lua
local player_name = "RobloxPlayer5553"
local money = 9999

print(type(player_name))
print(type(money))
```

Output from Matcha's Debug Console

- [20:35:53] : string
- [20:35:53] : number

## Summary

- Declare variables with `local`
- The four basic types are `string`, `number`, `boolean`/`bool`, and `nil`
- Use `..` to join strings
- Use `type()` to check the type of a value or variable

Always use local

Get into the habit of declaring variables with `local`. Global variables have their place, but can cause bugs to become harder to track down when debugging as well as the draw back of being slower to access.
