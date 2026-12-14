# Poke Claw addon — install

OpenClaw reads its config from `~/.openclaw/openclaw.json`, not from a repo, so
this folder ships the maxed-out config and the Poke workspace as copy-ready files.

1. **Model auth (one-time, no API key needed).** Run `openclaw onboard` and sign
   in with your Google account (Google AI Ultra plan sign-in), or paste a free
   API key from [Google AI Studio](https://aistudio.google.com/apikey) if you
   prefer. Both work; the config below targets `google/gemini-3.8-flash`.

2. **Config.** If you have no config yet:

   ```bash
   mkdir -p ~/.openclaw && cp poke/openclaw.json ~/.openclaw/openclaw.json
   ```

   If you already have one, merge the settings from `poke/openclaw.json` into
   your matching objects. Do not replace the file and do not remove unrelated
   settings (channels, gateway, and the like). `openclaw config file` shows the
   active path if it differs from the default.

3. **Workspace.** Point your agent's workspace at this repo's `poke/workspace`
   (or copy its files into your existing workspace):

   ```bash
   openclaw config set agents.defaults.workspace /full/path/to/this-repo/poke/workspace
   ```

   Copying instead? Copy `AGENTS.md`, `SOUL.md`, and `skills/` into your
   workspace directory (`openclaw config get agents.defaults.workspace` shows it).

4. **Verify.**

   ```bash
   openclaw models status      # primary: google/gemini-3.8-flash
   openclaw config validate
   openclaw doctor
   ```

## What the config turns on

Every key is a real OpenClaw key; nothing here is invented:

- **Gemini 3.8 Flash everywhere** — primary, utility, vision (imageModel), and
  PDF slots, with `modelPolicy.allow: ["google/*"]` so no chat command or
  session override can pick another provider.
- **Smarter** — `thinkingDefault: "high"`, unlimited run time
  (`timeoutSeconds: 0`), subagents on `prefer` with a 16-wide, depth-5 fan-out,
  higher image quality/dimension caps for what the model sees.
- **Faster** — prompt cache keep-warm on, cache-TTL context pruning of old tool
  results (`1h`), compaction that keeps 40,000 tokens of recent history verbatim
  and syncs session memory with `await` freshness, earlier memory flushes.
- **Deeper memory** — `memory.search.rememberAcrossConversations: true`.

## Honest notes

- "10007 times more powerful" is not a literal measurement. This addon turns on
  real tuning knobs; the model, its context window and Google's own quotas
  still govern what one run can do.
- The fork adds no usage limits and no keys. Google's Gemini quotas (free
  AI Studio tier or your Google AI plan) govern actual volume; the fork cannot
  change Google's servers.
