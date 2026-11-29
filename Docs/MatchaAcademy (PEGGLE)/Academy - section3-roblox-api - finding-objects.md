---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/finding-objects"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api/finding-objects (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Finding Objects

Finding objects is much easier using specific methods to find what you need. You can always use the dot notation if you know that and object is always in existence, but what if it's not? Well, you're in luck! Roblox API (Specifically what Matcha API has implemented so far) has got your back, there are several good methods to assist you in finding objects in workspace without causing any errors.

## FindFirstChild

This one is important, you will use this a lot. It returns the object, if found, if not it will return a nil which is great for conditionals:

```lua
local part = workspace:FindFirstChild("Door")

if part then
    print("Found: " .. part.Name)
else
    print("Not Found!")
end
```

Output from Matcha's Debug Console

- [00:27:54] : Not Found!

Note that this is the return without "Door" found in workspace. Notice there is no error even if the door isn't found.

Instead of dot notation this is much safer knowing that door might not always exist in `workspace`.

## FindFirstChild w/ Recursive Search

A lot of script developers don't know or use this, but you can actually pass a second parameter into `:FindFirstChild(name, recursive_search?)` and make it search descendants:

```lua
local part = workspace:FindFirstChild("Door", true)

if part then
    print(part.Name)
end
```

## FindFirstChildOfClass

This is very useful, it can find an Instance by `className` instead of name. This can help with games that obfuscate or hide names:

```lua
local part = workspace:FindFirstChildOfClass("Part")

if part then
    print(part.Name)
end
```

## FindFirstChildWhichIsA

This is similar to the previous method but it also matches the `subclasses`:

```lua
local part = workspace:FindFirstChildWhichIsA("BasePart") -- This includes all MeshParts, Parts, etc...

if part then
    print(part.Name)
end
```

## WaitForChild

This is similar to `:FindFirstChild()`, but instead of checking once it will wait until it appears or the method times out if you pass a second parameter:

```lua
local part = workspace:WaitForChild("Door", 5) -- Timeout of 5 seconds

if part then
    print("Found: " .. part.Name)
else
    print("Not Found!")
end
```

Timeout

If this method times out without finding the child it was looking for it will return a `nil` value.

## GetChildren and GetDescendants

Either of these methods work for walking the hierarchy, do note that `:GetDescendants()` is much more costly if you're looping it:

```lua
for _, child in ipairs (workspace:GetChildren()) do
    print(child.Name, child.ClassName)
end

for _, descendant in ipairs (workspace:GetDescendants()) do
    if descendant:IsA("BasePart") then
        print(descendant:GetFullName())
    end
end
```

The script above will loop all children and print name and `className`. It will then move on to looping all descendants and printing their full paths.

## Summary

  | Method  | Searches  | Return nil if not found?
  | `FindFirstChild(name)`  | Direct children  | Yes
  | `FindFirstChild(name, true)`  | All descendants  | Yes
  | `FindFirstChildOfClass(class)`  | Direct children by class  | Yes
  | `FindFirstChildWhichIsA(class)`  | Direct children by class or subclass  | Yes
  | `WaitForChild(name, timeout)`  | Direct children, waits  | Yes

Usage

Always use `:FindFirstChild()` over dot notation, it's a safety guard if the object isn't found.
