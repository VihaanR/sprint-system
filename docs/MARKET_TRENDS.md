# Weekly setup research: 2026-12-28

Window: Dec 21-28. The previous report was deleted in 29fa9e4. The agy deltas are already in EVOLUTION_LOG.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| Choose a model pin on purpose. Recommended: set `sprint.config.json` `orchestrator.model` to `claude-opus-5-6` (keep `effort: "high"`) and update the "Opus 5.5" text in `skills/sprint-orchestrator/SKILL.md:13` and `README.md:88`. Or keep 5.5 and run `/model claude-opus-5-5` before each sprint. | 2.1.354 moves subscription picks to Opus 5.6, which starts at **medium** effort. The start hook (`sprint-gate.js:374`) requires exactly `claude-opus-5-5`, so "start a sprint" now blocks with `wrong-model`. Same price. This edits the existing pin and adds nothing. | https://code.claude.com/docs/en/changelog (2.1.354), https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6 | 1-3 min per start. Avoids medium-effort core science. Benchmark gain UNVERIFIED. | Untested on these skills. Structured outputs no longer guarantee a schema match. |
| Update Claude Code on the Windows laptop to at least 2.1.358 (`claude update`), then run `claude --version`. | Fixes the router's weak spots: Windows EMFILE with many worktrees; healthy worktrees refused when git is slow on Windows; a background subagent editing the **main checkout** (`isolation-breach`); Windows Bash over ~30k chars refused; Git Bash `rm` prompts in auto mode. No overlap. | https://code.claude.com/docs/en/changelog (2.1.354, 2.1.358) | 2-10 min of stalls per sprint (UNVERIFIED estimate). | May be ahead of the stable channel (UNVERIFIED). Roll back with `claude install <version>`. |

No third change cleared the bar.

## Watching

- kalil0321/reverse-api-engineer: turns sites into typed API clients. Overlaps `api-anything`. https://github.com/kalil0321/reverse-api-engineer
- Jakubantalik/transitions.dev: a UI motion skills library. Overlaps impeccable. https://github.com/Jakubantalik/transitions.dev
- Leonxlnx/cinetic: agent-directed launch films. Overlaps brag/hyperframes. https://github.com/Leonxlnx/cinetic
- sickn33/agentic-awesome-skills: 4,000+ skills. Avoid: you already have 156. https://github.com/sickn33/agentic-awesome-skills
- Holiday usage boost (Dec 21-Jan 3). UNVERIFIED: third-party only. https://aicatchup.com/news/claude-opus-5-6

## Claude Code changelog impact

- **2.1.354 (Dec 21):** the 5.6 models are default and effort resets to medium (change 1).
- **2.1.354:** a warning appears when `MEMORY.md` passes 200 lines or 25KB. Check claude-memory.
- **2.1.354:** `mcp_tool` hook retries and the `SubagentStop` revert don't affect this repo (grep found none).
- **2.1.354:** new setting `sandbox.filesystem.ask`; `/goal` now takes up to 8k chars.
- **2.1.354 (Sonnet 5.6, breaking):** Sonnet 5.6 errors if `CLAUDE_CODE_EXTRA_BODY` sets thinking `disabled`/`between_tools`. Check `builder` env; not set in this repo.
- **Jan 5, 2027:** the experimental advisor turns off.
- **2.1.355-2.1.357:** bug fixes only. **2.1.358:** the Git Bash `rm` fix.

## Sources

- https://code.claude.com/docs/en/changelog
- https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6
- https://github.com/trending?since=weekly
- **Blocked by the session's network policy, so not covered:** hn.algolia.com, trendshift.io, simonwillison.net. Add them to the allowed domains.
- anthropic.com/engineering: no new post found (UNVERIFIED).
