---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section3-roblox-api (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# Section 3: Roblox API

**Goal:** Learn how to navigate and loop over the game hierarchy to read object properties using Roblox API.

In the previous section you learned about how Lua works and what all it can be used for in scripting. In this next section you will be shown how to use that knowledge in tandem with Roblox's API to interact with the game hierarchy finding objects, reading properties, and understanding how the game space is structured.

## What You'll Learn

By the end of this section you should have a good grasp on the following:

- Explain what the Roblox API is and how you access it through your own Lua scripts
- Navigate the game hierarchy confidently to find objects and other instances
- Understand what Instances are and how they work
- Find objects by name, class, and other attributes
- Read and print property values from any object

## Pages in This Section

  | Page  | What You'll Learn
  | What is the API?  | How the API exposes the game world and Workspace to your scripts
  | The Game Hierarchy  | game, Workspace, Players, and other key services
  | Instances  | What an Instance is, properties, and methods
  | Finding Objects  | `FindFirstChild()`, `WaitForChild()`, and `FindFirstChildOfClass()`
  | Reading Properties  | Accessing and printing or returning values
  | End Script  | Putting it all together - "The Hierarchy Walker" project!

## The End Goal

By the end of this section you will understand the concepts above and combine them to create a script that walks the game's hierarchy, locates a specific object, and prints a formated string of it's properties and children to the Matcha console.

Utilize the explorer in Matcha alongside this section

Using the built-in explorer is a huge helper during this section. Not only when you're learning but just when you have time to look around and see what all services the game hierarchy contains.
