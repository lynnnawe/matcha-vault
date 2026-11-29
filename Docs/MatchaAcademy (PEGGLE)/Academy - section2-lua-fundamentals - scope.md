---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/scope"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section2-lua-fundamentals/scope (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Scope

Scope determines where variables are able to be accessed from within the script. Lua supports two types for scope being `local` and `global`. Understanding scope early in your journey to making scripts will save you from a lot of confusing bugs and lag.

## Local Scope

A local variable is only accessible from within the block it was declared in:

```lua
local function print_health()
    local health = 100
    print(health)
end

print_health() -- prints 100
print(health) -- prints nil, health was declared inside of the print_health() function
```

Local variables are the following:

- Faster to access within the LuaVM
- Safer, cannot accidentally be modified elsewhere
- Cleaned when the code block is finished

## Global Scope

A variable that when created doesn't use the `local` call is automatically a `global` variable:

```lua
health = 100

local function print_health()
    print(health)
end

print_health() -- prints 100 in console
print(health) -- prints 100 in console
```

## Why Local is *Better

```lua
health = 100 -- this can be changed anywhere in the script accidentally

local health = 100 -- this can only be changed within the block it was declared in
```

Global variables can be accessed from anywhere in the code as well as they persist for the lifetime of the script running. In a large scale script with hundreds of lines of code this can cause the variable to be very challenging to track.

## Block of Scope

Scope applies differently to any block, not just functions as shown above. It can be placed in an `if` block, `for` block, or even `while` block:

```lua
if true then
    local message = "test"
    print(message)
end

print(message) -- This will nil due to message being in the scope of the if block above
```

## Shadowing

Rarely, if needed you can shadow a variable thats within a block of it's own using scope:

```lua
local health = 100

if true then
    local health = 50
    print(health)
end

print(health)
```

Output from Matcha's Debug Console

- [22:30:13] : 50
- [22:30:13] : 100

Try not to shadow variables

When possible try to avoid shadowing as it's bad practice and causes the code to become unreadable or at least more of a challenge. Keep variable names unique for what they're needed for.

## Summary

- **Local** - scoped to the block it was declared from originally, faster and safer
- **Global** - accessible from everwhere, pesistent throughout the scripts runtime
- Any and all blocks of code create their own scope: `if`, `while`, `for`, functions, etc...
- Always attempt to use `local` variables unless you have a specific reason to not do so

Good rule

If you have to think if a variable should be `global` then it should almost certainly be a `local`.
