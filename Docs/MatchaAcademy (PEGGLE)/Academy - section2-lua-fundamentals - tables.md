---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/tables"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/tables (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Tables

Tables are the only data structures in the Lua language, but they're very flexible. They can be used for arrays, dictionaries, or even both, if needed.

## Array-Style Tables

`Array-Style` simply means you're using the table as an ordered list of values indicated by their index starting at 1 in Lua:

```lua
local players = {"Player1", "Player2", "Player3"}

print(players[1])
print(players[2])
print(players[3])
```

Output from Matcha's Debug Console

- [21:59:24] : Player1
- [21:59:24] : Player2
- [21:59:24] : Player3

Lua indexes from 1!

This is extremely important if you're versed in programming in most other languages, instead of the index starting at `0` it begins at `1` in Lua.

## Dictionary-Style Tables

`Dictionary-Style` indicates that the table will use key-value pairs in your table. Very useful for caching player or object positions, properties, and attributes:

```lua
local player = {
    name = "Player1",
    health = 100,
    is_alive = true
}

print(player.name)
print(player.health)
print(player.is_alive)
```

Output from Matcha's Debug Console

- [22:03:07] : Player1
- [22:03:07] : 100
- [22:03:07] : true

You can also use bracket notation for getting the name or other values:

```lua
    print(player["name"]) --  Player1
```

## Adding and Updating Values

```lua
local player = {}

player.name = "Player1"
player.health = 100

-- Change player health below
player.health = 75
print(player.health)
```

Output from Matcha's Debug Console

- [22:05:31] : 75

## Removing Values

The best way to remove a key is to set it to `nil`:

```lua
player.is_alive = nil
print(player.is_alive) -- returns nil
```

## Iterating Over Tables

This is the **IMPORTANT** part when using tables to make scripts. Be sure to use ipairs when iterating over `Array-Style` tables:

```lua
local names = {"Player1", "Player2", "Player3"}

for index, name in ipairs (names) do
    print(index, name)
end
```

Output from Matcha's Debug Console

- [22:08:17] : 1 Player1
- [22:08:17] : 2 Player2
- [22:08:17] : 3 Player3

Just as before, but you need to use `pairs` when looping over `Dictionary-Style` tables:

```lua
local player = {name = "Player1", health = 100}

for key, value in pairs (player) do
    print(key, value)
end
```

In the output below you will understand why you need to loop using pairs with key-value:

Output from Matcha's Debug Console

- [22:10:39] : name Player1
- [22:10:39] : health 100

## Table Length

To get the length of a table or "count" you can use `#` at the start of the table.

```lua
local players = {"Player1", "Player2", "Player3"}
print(#players)
```

Output from Matcha's Debug Console

- [22:12:22] : 3

# is reliable on arrays!!!

`#` will sometimes return unexpected results on `dictionary-style` tables. Try only using it on `array-style` tables when possible.

## Nested Tables

Tables can contain other tables, as seen below:

```lua
local players = {
    {name = "Player1", health = 100},
    {name = "Player2", health = 50}
}

for _, player in ipairs (players) do
    print(player.name .. " | HP: " .. player.health)
end
```

Output from Matcha's Debug Console

- [22:15:36] : Player1 | HP: 100
- [22:15:36] : Player2 | HP: 50

## Summary

- Tables can be arrays, dictionaries, or both
- Array tables are indexed starting at `1`
- Use `ipairs` for arrays, and `pairs` for dictionaries
- Use `#` to get the length of an array table
- Tables can be nested inside of other tables

Tables and Functions

When you pass a table as a parameter for a function, you're passing the reference to the original table itself. Any changes made to the table within the function will affect the original table, not a copy.
