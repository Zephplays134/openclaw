---
name: ship-systems
description: "Spirit-class ship systems for Roblox Tableboard Studios' Cruise Ship Simulator: alarms, safety systems, and how to build, test and audit them."
metadata: { openclaw: { emoji: "🚢" } }
---

# Spirit-class ship systems

Use this skill whenever the work touches Cruise Ship Simulator's Spirit class: alarms, safety systems, evacuation, damage control, or ship-wide state.

## What the Spirit class carries

- **Alarm system**: layered alarms (general emergency, fire, collision, abandon ship) with distinct sounds, priority order, and a silence-all control for the bridge.
- **Safety systems**: watertight doors, fire detection and suppression, bilge pumping, emergency lighting, and power bus fallback.
- **Bridge panel**: each system reports status (green/nominal, yellow/degraded, red/active alarm) to a single bridge readout.

## Build rules

- Safety logic runs on the server, never on the client. Clients only see replicated state.
- Every alarm has an owner state object: `active`, `acknowledged`, `autoClears`. No orphan alarms.
- Red alarms may interrupt; yellow alarms never stop a system from running.
- Fail loud, not silent: a broken sensor reports itself as red, never quietly green.
- Keep alarm cooldowns so one fault can't spam every channel every frame.

## Test checklist

1. Trigger each alarm once and confirm sound, panel color, and auto-clear.
2. Cut power and confirm emergency lighting and door fallbacks.
3. Fire one fault at a time, then two together, and confirm priority ordering.
4. Confirm nothing replicates to clients the server didn't decide.
