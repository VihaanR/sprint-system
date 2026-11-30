# Weekly setup research: 2026-11-30

Window: 2026-11-23 to 2026-11-30. Checked against the last report (2026-11-18, removed in `29fa9e4`) and `docs/EVOLUTION_LOG.md` so items aren't repeated.

**Blocked sources:** the session's network policy blocked hn.algolia.com, trendshift.io and simonwillison.net (proxy 403 / DNS refused), so this week has no HN, Trendshift or Simon Willison signal. To include them next run, allow those hosts in the environment's network settings.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| **Remove agy from write chains:** in `sprint.config.json` set `"router.agyModels": []`. `large`/`light` then go straight to `freellmapi/auto` (see `bin/ab-route.js:47-55`). Keep `autoRoute: false`. Overlaps the `route` skill/agent-bridge chain: this is a removal inside it. | The 11-26 cycle logged agy at 0/6 successes (Hydrogen 0/4, Flash 0/2), plus 4 chain exhaustions, 2 quota trips and a startup stall. `AGY_STARTUP_MS` has a hard 180 s floor (`ab-route.js:66`), so even lowering `agyStartupStallMs` can't get under 3 min per dead tier. The EVOLUTION_LOG delta only reacts *after* a failed chain. This removes the stall before it starts. | [EVOLUTION_LOG 2026-11-26](https://github.com/vihaanr/sprint-system/blob/main/docs/EVOLUTION_LOG.md), [ab-route.js](https://github.com/vihaanr/sprint-system/blob/main/bin/ab-route.js) | 12-18 min per sprint (the measured cost of the real sprint's chain). At least 3-6 min per large/light dispatch. | Loses agy's larger context for big slices. The freellmapi quota can still trip (seen 2x), so the builder implements directly more often, using more Sonnet subscription. Easy to revert. |
| **Disable firebase MCP by default:** toggle it off in `/mcp` (saved per project as `disabledMcpServers` in `~/.claude.json`). Re-enable only when the idea needs Firebase. Overlaps nothing: deploys already use the vercel CLI. | It often times out. Stdio servers get no retry on first connect, and a request that needs a still-connecting server waits for it. | [MCP docs](https://code.claude.com/docs/en/mcp) | ~0.5-2 min per session start/resume, plus fewer tool definitions in context (UNVERIFIED, not measured) | A Firebase idea needs a manual re-enable, about 10 s. |

No third change cleared the bar.

## Watching

- Stitch skills: Google's skill library for the Stitch MCP server, which they already run. +2.4k stars this week. Read the source before adopting. https://github.com/google-labs-code/stitch-skills
- Claude Code 2.1.332 serves skills from MCP servers (beta) as `server:skill`. With about 156 skills, check the `/` menu and context size after updating. https://code.claude.com/docs/en/changelog
- `plannotator`: plan/annotate/review workspace for agents. Overlaps superpowers + devil-advocate, so no action. https://github.com/backnotprop/plannotator
- `chrome-devtools-mcp`: overlaps the playwright MCP. Only worth a look if Phase 5 needs Lighthouse/perf traces. https://github.com/ChromeDevTools/chrome-devtools-mcp
- `kajisho5/ffmpeg-skill`: 3k stars in a week from an unfamiliar account. Treat as UNVERIFIED and possible bait. It overlaps hyperframes/brag anyway. https://github.com/kajisho5/ffmpeg-skill

## Claude Code changelog impact

- **2.1.332 (Nov 25):** new `PreSkillShellCommand` hook event, which can refuse a skill's inline shell commands as it loads. Older CLIs show a dialog if settings name it, so update the CLI before using it. The `computer-use` skill name is now reserved on Macs. Not relevant on Windows.
- **2.1.331 (Nov 23):** **Windows:** an `HKLM` managed-settings registry policy now outranks `managed-settings.json`, and a broken value can stop start-up. `PermissionDenied` hook `retry: true` now means "retry only if you asked for that call". Check whether `sprint-gate.js` relies on the old meaning. Managed `extraKnownMarketplaces` auto-update on or after Nov 30 unless `"autoUpdate": false`.
- **2.1.330 (Nov 20):** skills with a `model` setting (other than `context: fork`) no longer switch subagents/compaction to that model. None of the repo's `skills/*/SKILL.md` set `model:`. `/loop` and scheduled tasks now run up to 30 days. More `rm` commands at root/home ask for approval.
- No Anthropic engineering post this week affects this setup. The only one is "Migrating our Messages API to Rust", Nov 25.

## Sources

- https://code.claude.com/docs/en/changelog (2.1.330-2.1.332)
- https://code.claude.com/docs/en/mcp
- https://www.anthropic.com/engineering
- https://github.com/trending?since=weekly
- Repo: `docs/EVOLUTION_LOG.md`, `bin/ab-route.js`, `sprint.config.json`
- Blocked: hn.algolia.com, trendshift.io, simonwillison.net
