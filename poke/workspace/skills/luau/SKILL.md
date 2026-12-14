---
name: luau
description: "Roblox Luau coding rules for Tableboard Studios work: typing, performance, server/client boundaries, and DataStores."
metadata: { openclaw: { emoji: "🎮" } }
---

# Luau for Roblox

Use this skill for any Roblox or Luau code in Tableboard Studios projects.

## Style

- Start files that can fail with `--!strict` and type everything public.
- Prefer `task.wait`/`task.spawn` over the deprecated `wait`/`spawn`.
- One module per concern; require by module path, never by `Instance` chain.

## Performance

- Never index the DataModel in a hot loop; cache references once.
- Batch remote events: one RemoteEvent with a table beats ten remotes per frame.
- Use `Enum` values, not strings, where the API offers them.
- Debounce anything a player can spam (buttons, touch, remotes).

## Server and client

- Game state and money live on the server. The client is display and input only.
- Validate every remote argument on the server: type, range, and ownership.
- Assume the client is hostile; no trust boundary ever crosses the other way.

## DataStores

- Wrap every DataStore call in `pcall` and retry with backoff.
- Save on `BindToClose` and on player leave, not only on change.
- Keep schema versioned: new fields get defaults on read for old saves.
