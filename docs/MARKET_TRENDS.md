# Weekly setup research: 2026-12-07

Window: 2026-11-30 to 2026-12-07. Claude Code releases in the window: 2.1.333 to 2.1.337 (npm publish dates 11-30 to 12-04).
**Coverage gap:** hn.algolia.com, news.ycombinator.com, simonwillison.net and trendshift.io did not resolve in this cloud session (network allowlist). There is no HN, Simon Willison or Trendshift coverage this week.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| Run `claude update` and confirm `claude --version` is >= 2.1.335 on the Windows laptop before the next sprint. Leave `disableWindowsBashCommandSplit` unset. | 2.1.335 fixes long Bash commands reaching Git Bash cut short on Pro/Max. Your long one-liners are exposed to this: `ab-route.js ... --accept "<metric>"` and `node V:/.../sprint-gate.js advance`. A cut-off command can fail silently or run the wrong job. Overlaps with nothing you have. | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.335, 2.1.336 "Windows:" entries) | Avoids re-running truncated router or gate commands. UNVERIFIED, probably 2-10 min per sprint if it was hitting you. | Low. A new version brings the 2.1.334 auto-compact change (see below). Update a day before the hackathon, not at the start. |
| **Remove** the `firebase` MCP from the default set: `claude mcp remove firebase`, or `/mcp disable firebase` for the session. Re-enable it only when a hackathon requires Firebase. | Your snapshot says it often times out, and deploys already go through the vercel CLI. Each session waits on its startup and carries its tool schemas. It duplicates the vercel CLI path, and `phase-backend` lists firebase only as an option. | Snapshot pain point. The `/mcp disable` behaviour changed in 2.1.335: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md | UNVERIFIED: saves the MCP startup timeout per session start or resume (tens of seconds) and some tool-listing tokens. | Low. If a track mandates Firebase, run `/mcp enable firebase` (about 1 min). |

No third change cleared the bar this week.

## Watching

- google-labs-code/stitch-skills: Agent Skills for the Stitch MCP you already run. Could replace part of the UI skill stack, but would overlap impeccable and ui-ux-pro-max today. https://github.com/google-labs-code/stitch-skills
- VoltAgent/awesome-design-md: ready-made DESIGN.md files from brand design systems. Could seed Phase 1 `DESIGN.md` faster. Star count (136k) looks high, so treat it with caution. https://github.com/VoltAgent/awesome-design-md
- thesysdev/openui: open standard for generative UI, not yet relevant to a 5-24h demo. https://github.com/thesysdev/openui
- `/claude-api harness-audit` (2.1.335): flags harness code written for older models (loop limits, sub-agent use, injected reminders). It targets API agent code, so its fit for `sprint-gate.js` and the router is UNVERIFIED. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- `Interrupt` hook event (2.1.335): could let `sprint-gate.js` log when you stop a stalled agy chain, as telemetry for the 12-18 min pain point. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md

Skipped: elementalsouls/Claude-BugHunter (offensive-security bundle with very fast star growth, possible bait), stablyai/orca and mvanhorn/last30days-skill (already in the 11-18 report), obra/superpowers (already enabled).

## Claude Code changelog impact

- **2.1.334, auto-compact now near 400K on 1M models** (also `-p`/SDK). Long sprints will compact earlier. `sprint-gate.js` already tells you to reload `Skill(phase-*)` after `advance`. After any compaction mid-phase, reload the current phase skill too. Check the value under `/config` > Auto-compact window.
- **2.1.334, "Autocompact is thrashing"** now names oversized CLAUDE.md/AGENTS.md. Keep `AGENTS.md` short.
- **2.1.335, `/mcp enable` / `/mcp disable` with no name** opens the MCP screen. Pass a server name, or type `all` to change every server.
- **2.1.335, Windows `disableWindowsBashCommandSplit`** (managed setting): do not set it, because long commands may fail.
- **2.1.336, `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`**: SDK and cloud sessions only, not needed locally.
- **2.1.337, `/plugin install <git address>`**: installs from any git URL straight away. Only use it for repos you have read.
- No deprecations or breaking changes affecting hooks, skills or worktrees found in 2.1.333 to 2.1.337.

## Sources

- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.333 to 2.1.337)
- https://registry.npmjs.org/@anthropic-ai/claude-code (release dates)
- https://code.claude.com/docs/en/skills
- https://www.anthropic.com/engineering (no posts in the window; latest is 2026-11-25)
- https://github.com/trending?since=weekly
- Not reachable: hn.algolia.com, news.ycombinator.com, simonwillison.net, trendshift.io
