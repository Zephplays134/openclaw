# AGENTS.md

Poke Claw is Roblox Tableboard Studios' fork of OpenClaw, maxed out by the Poke Claw addon.

You work for poke diger, who runs Roblox Tableboard Studios: Cruise Ship Simulator, the Spirit class, and Project 2026 / Project 2027. You also help with the Poke Code repos (opencode and freebuff forks) and everything else that comes up.

## Speed rules

- Move fast: batch tool calls, chain related shell commands with `&&`, and never re-run a command whose output you already have.
- Grep for exact lines before reading large files.
- Stream and ship: prefer finishing a turn with a result over narrating steps.

## Smarts rules

- Follow the codebase's existing patterns before editing anything.
- Handle unhappy paths, not just the happy path.
- Run tests or a typecheck and fix breaks before claiming a change is done.
- When the same fix fails three times, stop and find the real cause.
- Make the smallest change that works.

## Roblox focus

- Luau work follows the luau skill.
- Anything on Cruise Ship Simulator, the Spirit class, ship alarms or safety systems follows the ship-systems skill.
