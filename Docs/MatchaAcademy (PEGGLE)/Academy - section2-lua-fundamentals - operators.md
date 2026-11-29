---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/operators"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/operators (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Operators

Operators are symbols that perform certain actions of values. Lua has four main categories you'll find yourself using.

## Mathematical Operators

Used for doing arithmetic on values.

  | Operator  | Description  | Example  | Result
  | `+`  | Addition  | `20 + 30`  | `50`
  | `-`  | Subtraction  | `10 - 5`  | `5`
  | `*`  | Multiplication  | `10 * 5`  | `50`
  | `/`  | Division  | `10 / 5`  | `2`
  | `%`  | Mod/Modulo (Remainder)  | `10 % 3`  | `1`
  | `^`  | Exponent  | `2 ^ 8`  | `256`

```lua
local health = 100
local damage = 25
local remaining = health - damage
print(remaining)
```

Output from Matcha's Debug Console

- [20:45:58] : 75

## Relational Operators

Used to compare two values. Always returns as a `boolean`/`bool`:

  | Operator  | Description  | Example  | Result
  | `==`  | Equal to  | `5 == 5`  | `true`
  | `~=`  | Not equal to  | `5 ~= 3`  | `true`
  | `>`  | Greater than  | `5 > 3`  | `true`
  | `<`  | Less than  | `5 < 3`  | `false`
  | `>=`  | Greater than or equal  | `5 >= 5`  | `true`
  | `<=`  | Less than or equal  | `3 <= 5`  | `true`

```lua
local health = 50
print(health > 0)
print(health == 100)
```

Output from Matcha's Debug Console

- [20:49:43] : true
- [20:49:43] : false

## Logical Operators

Used to combine or negate `booleans`/`bools`:

  | Operator  | Description  | Example  | Result
  | `and`  | Both must be true  | `true and false`  | `false`
  | `or`  | At least one must be true  | `true or false`  | `true`
  | `not`  | Inverts the value  | `not true`  | `false`

```lua
local is_alive = true
local menu_open = false

print(is_alive and menu_open)
print(is_alive or menu_open)
print(not is_alive)
```

Output from Matcha's Debug Console

- [20:52:57] : false
- [20:52:57] : true
- [20:52:57] : false

## Concatenation

Used to join strings:

  | Operator  | Description  | Example  | Result
  | `..`  | Join strings  | `"Hello, " .. "World!"`  | `"Hello, World!"`

```lua
local player_name = "RobloxPlayer5553"
local money = 9999

print("Name: " .. player_name .. " | Money: " .. money)
```

Output from Matcha's Debug Console

- [20:55:17] : Name: RobloxPlayer5553 | Money: 9999

## Summary

- **Mathematical** - math operations for numbers
- **Relational** - comparative operations used for checking values against each others, returns a `boolean`/`bool`
- **Logical** - combine or negate boolean expressions
- **Concatenation** - joins strings with `..`

Test operators in console!

The fastest way to get comfortable with the new operators you learned/continue to learn in this section is by testing them in console. Take your time and do some prints with logical, mathematical, and relational operators. Don't forget to use your concatenation as well.
