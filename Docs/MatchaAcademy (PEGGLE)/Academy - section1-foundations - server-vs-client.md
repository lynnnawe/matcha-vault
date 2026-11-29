---
tags: [matcha, docs, tutorial]
source: "https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/server-vs-client"
origin: "PEGGLE/MatchaAcademy (MkDocs site)"
fetched: 2026-11-29
---

> Source: https://github.com/PEGGLE/MatchaAcademy/tree/HEAD/section1-foundations/server-vs-client (PEGGLE/MatchaAcademy (MkDocs site), fetched 2026-11-29)

# How Scripts Execute: Server vs. Client

Understanding the server/client split is extremenly crucial in creating and implementing a mental model you require as an external script developer. It determines your knowledge on what you can see, what you can change, and the way certain things behave the way they do in the Roblox Workspace.

## The Two Sides

When a Roblox game runs, two seperate environments are executing code at the same time:

The Two Sides

  |   | Server  | Your Client  | Other Clients
  | Scripts  | Server Scripts  | LocalScripts  | LocalScripts
  | You can access?  | No  | Yes  | No
  | Synced from server?  | Yes  | Yes  | Yes

You operate entirely on the **client side**. The server is out of scope.

## What You Can and Cannot Do

  | Action  | Possible?
  | Read client-sided scripts  | Yes
  | Modify local objects  | Yes
  | See server-sided scripts  | No
  | Affect other players/world objects  | No
  | Change authoraitative game state  | No

## Replication: What Gets Synced

The server syncs specific parts of the game state down to all of the clients. This is called **replication**. When you see a part move or a value change in the explorer inside of Matcha, that change originated from the server and was replicated to your client.

Changes you make on the client are **local only** - they exist only to you and not others.

Examples

- Skin changers
- Drawing visuals via the Matcha API

## Why This Matters for Scripting

When you write an external script, you are writing code that runs locally inside the **Matcha LuaVM**. This means:

- You can read and manipulate anything that the client itself can access.
- You can interact with replicated objects in Workspace to certain extents.
- You cannot interact with any **server-sided** logic or other clients.
- Any changes to game state that have server authority won't persist or happen in some cases.

## Summary

- The server is authoritative - you have no access in any capacity.
- You operate inside the **client-sided** Matcha LuaVM.
- Replicated objects are visible and mostly interactable.
- Local changes stay local - they do not affect the server or other players.

Use the explorer to understand replication

Watching the explorer while the game is running is a good way to learn what the server replicates and handles. Values changing, objects being added and removed from Workspace, and properties or attributes changing during gameplay. All of those elements would be based on server-driven scripts that handle the game logic.
