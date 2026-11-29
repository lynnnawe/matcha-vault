---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/loops"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/loops (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Loops

Loops allow you to run a block of code multiple times without rewriting it. Lua has three loop types, each having their own use case.

## numeric for

Runs a set number of times, from a start value to an end value:

```lua
for i = 1, 5 do
    print(i)
end
```

Output from Matcha's Debug Console

- [21:19:25] : 1
- [21:19:25] : 2
- [21:19:25] : 3
- [21:19:25] : 4
- [21:19:25] : 5

You can also define a step variable to change the default +1 each loop:

```lua
for i = 0, 10, 2 do
    print(i)
end
```

Output from Matcha's Debug Console

- [21:20:37] : 0
- [21:20:37] : 2
- [21:20:37] : 4
- [21:20:37] : 6
- [21:20:37] : 8
- [21:20:37] : 10

## generic for

This subset of for loops can be used to iterate over tables. It is extremely common to use this when writing things such as aimbot or ESP. Anything relating to objects or players:

```lua
local players = {"Player1", "Player2", "Player3"}

for index, name in ipairs (players) do
    print(index, name)
end
```

Output from Matcha's Debug Console

- [21:23:10] : 1 Player1
- [21:23:10] : 2 Player2
- [21:23:10] : 3 Player3

Note the output above!

The first number printed before player is the index of the that specific object within the table. The name is stored at that index in the table, so when looping using a generic for loop know that the index is the offset in the table and the value is stored in the name/object position.

## while

Runs as long as a condition is returning true:

```lua
local health = 100

while health > 0 do
    health = health - 25
    print(health)
end
```

Output from Matcha's Debug Console

- [21:26:20] : 75
- [21:26:20] : 50
- [21:26:20] : 25
- [21:26:20] : 0

Avoid infinite loops!

Always avoid making infinite loops, it can causes crashes to both Roblox and Matcha. Make sure that when you're creating a loop there is always an achievable exit condition. In the loop above the condition is health being less than 0, which means the condition to exit needs a way for the health to lower which is done by subtracting 25 every loop.

## repeat until

This is used less often than the other loops in practice but is useful in some cases. It runs the block of code within the loop a **MINIMUM** of one time before checking the condition to exit:

```lua
local count = 0

repeat
    count = count + 1
    print(count)
until count >= 3
```

Output from Matcha's Debug Console

- [21:30:07] : 1
- [21:30:07] : 2
- [21:30:07] : 3

## break

Break is used inside of loops to exit if a condition is met:

```lua
for i = 1, 10 do
    if i == 5 then
        break
    end
    print(i)
end
```

Output from Matcha's Debug Console

- [21:31:24] : 1
- [21:31:24] : 2
- [21:31:24] : 3
- [21:31:24] : 4

Notice the return!

In the output above notice it never printed `5`. This is because the break is called once `i == 5` which means it exits the loop after that is `true` due to the break condition.

## Summary

- **numeric for** - loop a set number of times
- **generic for** - iterate over a table with `ipairs` or `pairs`
- **while** - loop while a condition is true
- **repeat until** - loop until a condition is true, runs a **MINIMUM** of once before checking the condition
- **break** - used to exit loops early upon a condition being met

generic for is the most common in scripting

While making scripts as mentioned above it will be extremely common to use the generic for so familiarize yourself with using it. It can be used on players, objects, children of other objects, and table data for caching or other data.
