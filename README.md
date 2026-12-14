# Poke Claw 🦞

Poke Claw is **Roblox Tableboard Studios' fork of [OpenClaw](https://github.com/openclaw/openclaw)**, the AI that really does things, maxed out by the **Poke Claw addon** in [`poke/`](poke/).

The full upstream README (install, onboarding, gateway, channels, everything) lives at [OPENCLAW-README.md](OPENCLAW-README.md). This page is about the fork.

## The fork, in one block

- **Version:** Poke Claw addon 1, OpenClaw `2026.12.10` upstream
- **Model:** Google Gemini 3.8 Flash everywhere (chat, utility, vision, PDF), locked to Google models
- **Free:** no subscriptions and no usage limits added by the fork; Google's own Gemini quotas still apply
- **Keyless:** sign in with your Google account (Google AI Ultra plan sign-in) on first run; a free Gemini API key from Google AI Studio also works
- **License:** MIT, same as upstream

## What the addon does

Everything lives in [`poke/`](poke/). OpenClaw reads its config from `~/.openclaw/openclaw.json`, so the addon ships copy-ready files plus a short install:

- [`poke/openclaw.json`](poke/openclaw.json) — the maxed-out config. **Smarter:** high thinking effort, unlimited run time, subagents on `prefer` with a 16-wide depth-5 fan-out, high-quality image handling. **Faster:** prompt cache keep-warm, cache-TTL pruning of stale tool output, compaction that keeps 40,000 tokens of recent history verbatim and syncs session memory with `await` freshness. **Deeper memory:** recall across recognized private conversations. Every key was checked against this repo's config schema; none are invented.
- [`poke/workspace/`](poke/workspace/) — the Poke workspace: `AGENTS.md` (speed and smarts rules for Tableboard Studios work), `SOUL.md` (the Poke persona), and two skills: `ship-systems` (Spirit-class alarms and safety systems for Cruise Ship Simulator) and `luau` (Roblox Luau rules: typing, performance, server/client boundaries, DataStores).
- [`poke/INSTALL.md`](poke/INSTALL.md) — four steps: Google sign-in, copy or merge the config, point the workspace here, verify with `openclaw models status`.

## Install

```bash
git clone https://github.com/Zephplays134/openclaw
cd openclaw
openclaw onboard            # sign in with your Google account
# then follow poke/INSTALL.md (copy the config, point the workspace here)
```

## Quick start

```bash
openclaw gateway            # start your Gateway
openclaw tui                # chat in the terminal
```

## Information

- Poke Claw and Poke Code are made by [Roblox Tableboard Studios](https://github.com/Zephplays134).
- Upstream OpenClaw: [openclaw/openclaw](https://github.com/openclaw/openclaw), MIT licensed.
- Fork changes are listed in [FORK-CHANGELOG.md](FORK-CHANGELOG.md).
- "10007 times more powerful" is the spec's spirit, not a measurement: the addon turns on real tuning knobs, and the model and Google's quotas still govern what one run can do.
