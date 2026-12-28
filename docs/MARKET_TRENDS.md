# Weekly setup research: 2026-12-28

Window: 2026-12-21 to 2026-12-28. The previous `docs/MARKET_TRENDS.md` was deleted in 29fa9e4, so there was no prior report to dedupe against. `docs/EVOLUTION_LOG.md` already covers the agy quota and chain-exhaustion deltas, so they are not repeated here.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| Choose a model pin on purpose. Recommended: set `sprint.config.json` `orchestrator.model` to `claude-opus-5-6` (keep `effort: "high"`) and update the "Opus 5.5" text in `skills/sprint-orchestrator/SKILL.md:13` and `README.md:88`. Alternative: keep 5.5 and run `/model claude-opus-5-5` before "start a sprint". | 2.1.354 moves subscription model picks from Opus 5.5 to 5.6, and 5.6 starts at **medium** effort. A saved 5.5 effort level does not carry over. The start hook (`sprint-gate.js:374-546`) requires exactly `claude-opus-5-5` at high, so the first "start a sprint" now blocks with `wrong-model`. 5.6 costs the same. Overlaps the existing orchestrator pin: this edits it and adds nothing new. | https://code.claude.com/docs/en/changelog (2.1.354), https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6 | 1-3 min per sprint start (one blocked prompt plus a restart). Avoids a silent medium-effort run of core science code. Benchmark gain is UNVERIFIED (third-party only). | 5.6 is untested on these skills. Structured outputs no longer guarantee a schema match. The hook test fixture (`sprint-gate.test.js:12`) carries its own config, so the tests keep passing either way. |
| Update Claude Code on the Windows laptop to at least 2.1.358 (`claude update`), then run `claude --version`. | This week's fixes hit the router's weak spots directly: Windows "EMFILE: too many open files" in auto mode in repos with hundreds of worktrees; healthy worktrees refused when git answers slowly on a busy Windows machine; a background subagent with its own worktree editing the **main checkout** (this is the `isolation-breach` trap); Bash commands over about 30k chars refused on Windows (long fixture writes); auto mode now checks `cd out && rm -rf *` in Git Bash instead of asking. No overlap: it is a version bump. | https://code.claude.com/docs/en/changelog (2.1.354, 2.1.358) | Saves an estimated 2-10 min of worktree and permission stalls per sprint (UNVERIFIED estimate). | 2.1.354+ may still be ahead of the stable channel (UNVERIFIED, third-party). If it breaks something, pin back with `claude install <version>`. |

Only two changes cleared the bar. Nothing found this week justified a third.

## Watching

- kalil0321/reverse-api-engineer: turns websites into typed API clients for Claude Code. Overlaps the `api-anything` MCP, so don't add it. https://github.com/kalil0321/reverse-api-engineer
- Jakubantalik/transitions.dev: a UI motion skill library. Overlaps impeccable and design-taste-frontend. https://github.com/Jakubantalik/transitions.dev
- Leonxlnx/cinetic: a coding agent that directs launch films. Overlaps brag and hyperframes. https://github.com/Leonxlnx/cinetic
- sickn33/agentic-awesome-skills: 4,000+ skills. Avoid it: the setup already has about 156, and this would add trigger noise. https://github.com/sickn33/agentic-awesome-skills
- Holiday usage boost (21 Dec to 3 Jan, reportedly counted at half against limits). UNVERIFIED: it appears only on third-party sites, not on Anthropic's page. https://aicatchup.com/news/claude-opus-5-6

## Claude Code changelog impact

- **2.1.354 (Dec 21):** Opus 5.6 and Sonnet 5.6 are now the defaults, and effort resets to medium (see change 1). Two related lines say `ANTHROPIC_DEFAULT_OPUS_MODEL` keeps 5.5 on providers and that the default Opus now requires data retention (ZDR orgs only), so neither applies here.
- **2.1.354:** a startup warning plus a `/status` line appear when `MEMORY.md` passes 200 lines or 25KB. Check this against the claude-memory plugin.
- **2.1.354:** `mcp_tool` hooks now retry and may run twice, and `SubagentStop` structured-output blocking was reverted. This repo uses neither (grep found no matches).
- **2.1.354:** a new setting, `sandbox.filesystem.ask`. `/goal` now takes up to 8,000 chars and stops sooner once the goal is met.
- **2.1.354 (Sonnet 5.6, breaking):** if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`, Sonnet 5.6 errors. This affects the `builder` agent if it is set anywhere outside this repo; it is not set inside the repo.
- **Jan 5, 2027:** the experimental advisor feature turns off on Anthropic's API and apps (claude.com changelog).
- **2.1.355-2.1.357:** bug fixes only. **2.1.358:** the Git Bash `rm` fix in auto mode (Windows).

## Sources

- https://code.claude.com/docs/en/changelog (fetched; 2.1.354-2.1.358 read)
- https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6 (fetched)
- https://github.com/trending?since=weekly (fetched)
- Not reachable from this cloud session (blocked by the network policy, DNS failed): hn.algolia.com, trendshift.io, simonwillison.net. **HN, Trendshift and Simon Willison were not covered this week.** Add those hosts to the environment's allowed domains.
- anthropic.com/engineering: a search showed no new engineering post dated this week (UNVERIFIED; the index looked stale).
