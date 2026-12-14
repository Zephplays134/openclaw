# Fork changelog

User-facing changes Poke Claw makes on top of upstream OpenClaw. Upstream's own
history is in [CHANGELOG.md](CHANGELOG.md).

## Max-power addon — 2026-12-14 (addon 1)

The Poke Claw addon landed in `poke/`, applying the same treatment the Poke Code
forks give their repos:

- **Gemini 3.8 Flash everywhere:** primary, utility, vision and PDF model slots
  all on `google/gemini-3.8-flash`, with `modelPolicy.allow: ["google/*"]` so no
  override can leave Google.
- **Smarter:** `thinkingDefault: "high"`, unlimited run time
  (`timeoutSeconds: 0`), subagents on `delegationMode: "prefer"` with
  `maxConcurrent: 16`, `maxChildrenPerAgent: 10`, `maxSpawnDepth: 5`, and
  higher image quality/dimension caps on what the model sees.
- **Faster:** `promptCacheKeepWarm: true`, `contextPruning: { mode: "cache-ttl", ttl: "1h" }`,
  compaction with `keepRecentTokens: 40000`, `postIndexSync: "await"`, a 300 s
  checkpoint window, and memory flushes that start earlier
  (`softThresholdTokens: 6000`).
- **Deeper memory:** `memory.search.rememberAcrossConversations: true`.
- **Poke workspace shipped:** `poke/workspace/` with `AGENTS.md` (speed + smarts
  rules), `SOUL.md` (the Poke persona), and skills `ship-systems` (Spirit-class
  alarms and safety systems) and `luau` (Roblox Luau rules).
- **Copy-ready config:** `poke/openclaw.json` (JSON5) with `poke/INSTALL.md`
  walking through Google sign-in, the config copy/merge, the workspace setting,
  and verification. Every config key was checked against this repo's schema.
- **README:** fork README at the top, full upstream README kept as
  `OPENCLAW-README.md`.
- **Honest notes:** "10007 times more powerful" is not a literal measurement;
  the addon turns on real knobs. The fork adds no usage limits and no keys;
  Google's own Gemini quotas govern volume, and the fork cannot change
  Google's servers.
