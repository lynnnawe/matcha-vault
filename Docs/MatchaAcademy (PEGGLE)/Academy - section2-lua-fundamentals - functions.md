---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/functions"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/functions (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Functions

A function is a reusable block of code that can run when called. A built-in example would be like roblox `require()` to call a ModuleScript. Instead of writing the same logic over and over you can define a function and call it by name. It allows your code to be clean, less repetitive, and readable.

## Defining a Function / Calling a Function

```lua
local function say_hi()
    print("hi")
end

say_hi()
```

Calling

After function creation you still need to call it using the function name and parentheses like so: `say_hi()`.

Output from Matcha's Debug Console

- [21:40:41] : hi

## Parameters

Parameters let you pass values or variables into a function:

```lua
local function say_hi_to_someone(person)
    print("hi, " .. person)
end

say_hi_to_someone("John")
```

Output from Matcha's Debug Console

- [21:43:05] : hi, John

You can have multiple parameters for a function as well:

```lua
local function print_status(person, health)
    print("Name: " .. person .. " | Health: " .. health)
end

print_status("John", 50)
```

Output from Matcha's Debug Console

- [21:44:24] : Name: John | Health: 50

## Return values

Functions are able to directly return values as well instead of just printing them out:

```lua
local function add_two(num_1, num_2)
    return num_1 + num_2
end

local result = add_two(5, 10)
print(result)
```

Output from Matcha's Debug Console

- [21:46:05] : 15

You can return multiple values as a result as well:

```lua
local function min_max(num_1, num_2)
    return math.min(num_1, num_2), math.max(num_1, num_2)
end

local low_result, high_result = min_max(30, 75)
print("Low: " .. low_result .. " | High: " .. high_result)
```

Output from Matcha's Debug Console

- [21:47:53] : Low: 30 | High: 75

## Early Return

You can return early from a function or stop execution midway through using a return:

Why?

This can be used as a safety check in a lot of places. If a player doesn't have a valid HumanoidRootPart you can return as you won't be able to get a valid position from them. It can also be used for a dead check like the next example.

```lua
local function print_health(health)
    if health <= 0 then
        print("Player is dead")
        return
    end
    print("Health: " .. health)
end

print_health(0)
print_health(100)
```

Output from Matcha's Debug Console

- [21:51:10] : Player is dead
- [21:51:10] : Health: 100

## Functions as Values

Functions are considered values in Lua and can be stored within variables or tables:

```lua
local say_hello = function()
    print("Hello")
end

say_hello()
```

Output from Matcha's Debug Console

- [21:52:15] : Hello

What is the use for this?

This pattern can be found when working with callbacks or events.

## Summary

- Define functions with `local function name() end`
- Parameters are values that you can pass into a function, `return` can be used to send values from inside of a function back out into a local variable
- Functions can return multiple values
- Functions are considered values in Lua and can be stored in varaibles

Keep functions small and functional

Functions should each have their own individual tasks that they're used for such as a distance check or alive check. If a function you're making is getting too big, opt to break it into smaller parts each having their own functionality. Smaller functions can be easier to read and more reusable.
