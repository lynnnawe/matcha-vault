---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/reading-properties"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/reading-properties (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Reading Properties

Once your object/Instance has been located in `workspace`, reading properties is **SUPER** simple. This will walk you through the process.

## Accessing Properties

Always Use Dot Notation

When walking properties of an object that is found already, it is safe to use dot notation to access the property. Be sure that the property is a part of the class that you're walking. Don't use .Position on a class of Model.

```lua
local part = workspace:FindFirstChild("Door")

if part then
    print(part.Name)
    print(part.ClassName)
    print(part.Position) -- safe as long as you're not joining it with a string.
end
```

## tostring()

When printing properties you might run into some issues, such as printing a `Vector3` or `boolean`/`bool`. They're not strings so if you're joining them with a string they require a method to convert them:

```lua
local part = workspace:FindFirstChild("Door")

print("Position: " .. tostring(part.Position)) -- This will print the Vector3's stored value as a string.
```

## Summary

- Access properties with dot notation
- Use `tostring()` for non-string types such as `Vector3` or `booleans`/`bools`

I know there wasn't much to learn here but it's pretty straight forward.
