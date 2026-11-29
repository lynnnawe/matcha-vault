---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/hello-world"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/hello-world (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Your First Script: Hello, World!

After reading over the previous documentation and explanations, it's time to write your own code for the first time. This will be the very basics to give an understanding to people that have never made a single script of their own. This will be the classic program all first time developers create in all languages. In Matcha's LuaVM it will appear in either your debug console in the LuaVM editor or the standalone window you can pop out.

## The Script

```lua
print("Hello, World!")
```

That's all. It's simple, right?

## Diving a little deeper: What Just Happened?

  | Part  | What is it?
  | `print`  | Print is a built-in Lua function that is used to ouput text into console
  | `( )`  | The parentheses wrap the functions input, what you're feeding in is called a parameter
  | `"Hello, World!"`  | A **string**, this is your input into the function or the parameter

## Printing Other Things: Try It Out!

`print()` can output almost anything, you can print things such as numbers, math, and variables as well.

```lua
print(45)
print(55 + 9)

local name = "Big H4cker"
local money = 9999

print(name)
print(money)

print("Name: " .. name .. " | Money: " .. money)
```

Output from Matcha's Debug Console

- [19:51:15] : Big H4cker
- [19:51:15] : 9999
- [19:51:15] : Name: Big H4cker | Money: 9999

The `..` operator

`..` is a string concatenation operator in Lua. It is used to append values or variables with a string to print them.

## Summary

- `print()` outputs text, numbers, and other variables in the Matcha LuaVM Console.
- `..` is used to join strings with other variables or strings.
- Errors inside of the Matcha LuaVM show exact lines where they occured to assist in debugging.

**You've Completed Section 1!** You now understand the very basics of Lua scripting, the three types of scripts, the server/client mental model, and how to write your own basic code.

**Continue to Section 2: Lua Fundamentals**

print() Usage Is Important

Though it might seem useless `print()` is one of if not the most important tools in your tool kit when making scripts. It is the best debugging tool you have when testing values. When something isn't printing you can throw prints into your script to see what value isn't returning correctly.
