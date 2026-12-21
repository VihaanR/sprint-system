# Weekly setup research: 2026-12-21

Window: 2026-12-14 to 2026-12-21. Claude Code releases in the window: 2.1.347 to 2.1.353 (npm, 12-14 to 12-18). Items from the 11-30, 12-07 and 12-14 reports are not repeated.
**Coverage gap (4th week):** this session's network policy blocks hn.algolia.com, trendshift.io and simonwillison.net (proxy 403). github.com/trending returned 403, so the GitHub search API was used instead.
**Still pending:** PRs #8, #9 and #10 are open and unmerged. `sprint.config.json:14` still lists both agy models.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| Run `claude update` and confirm `claude --version` is **>= 2.1.353** on the Windows laptop. This replaces last week's 2.1.346 floor. **Do not stop on 2.1.348 to 2.1.352.** | 2.1.348 added a Windows bug: scripts fail to move files after you stop a command in a slow Git repo, which is what happens when you stop a stalled router chain in a `route-*` worktree. 2.1.353 fixes it. 2.1.352 fixes four more problems on Windows. (1) Dev servers and `tail` or `grep` kept running after a Monitor or `npm run` was stopped, so port clashes followed in Phases 3 and 4. (2) Glob and Grep found nothing for patterns like `src/*.ts` below the working directory, so a `builder` could decide files were missing. (3) A stopped subagent refused to continue. (4) Transcripts grew by gigabytes over long sessions. 2.1.353 also fixes idle compaction repeating in sessions with many tools or large instruction files (you have about 156 skills and 10 MCP servers). Overlaps nothing. | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.348, 2.1.352, 2.1.353) | UNVERIFIED: about 2-10 min per sprint (killing orphaned dev servers, re-running searches that came back empty, retrying failed moves) | Low. Update a day early, then run `node scripts/hooks/sprint-gate.test.js` once. |

No second or third change cleared the bar. GitHub had nothing new this week that beats what the setup already has.

## Watching

- `FilledDown/Hackathon-Accelerator`: a Claude Code plugin that acts as a whole hackathon team. It overlaps this entire repo. It has 1 star and was created 12-20. Worth reading for ideas only (UNVERIFIED). https://github.com/FilledDown/Hackathon-Accelerator
- Per-parameter MCP deny/ask rules (2.1.352), e.g. `mcp__github__create_pull_request(repo:...)`. These could fence the github MCP during a sprint. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Skills from MCP servers are generally available (2.1.353). This follows up the 11-30 beta note. Watch the `/` menu size. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- `current/matter`: controls Claude Code from a phone. It overlaps Remote Control and is new (UNVERIFIED). https://github.com/current/matter
- Several "OpenAI Skydive alternative" repos appeared this week (e.g. `freefall`, 36k stars in 6 days). The star counts look implausible. Ignore them as likely bait.

## Claude Code changelog impact

- **2.1.352 router telemetry:** commands older than a minute now move to the background when a subagent has a message, and `PostToolUse` then sees an *empty* success. The changelog lists this for Bedrock, Vertex, Foundry and telemetry off. Whether it also applies on a subscription is UNVERIFIED. If it does, `scripts/hooks/sprint-gate.js:114-117` silently skips the outcome of a long `ab-route.js` chain, so the evolution loop loses the stall and quota signals. `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` avoids this but turns off all background tasks.
- **2.1.353:** `disableAllHooks` and `disableSkillShellExecution` in *user* settings now override the project's `.claude/settings.json`. If either is set in `~/.claude/settings.json`, the sprint-gate hooks will not run (UNVERIFIED, file not visible here).
- **2.1.353:** `mcp_tool` hooks may now block their action when their MCP server drops. If any hook guards firebase (which often times out), add `"onFailure": "continue"`.
- **2.1.352:** Windows Grep and Glob now reuse one search process (faster). To opt out, set `USE_BUILTIN_RIPGREP=0`.
- No deprecations affecting skills or worktrees. No new Anthropic engineering post: the latest is still 2026-11-25, and the December items on the page are site-wide news.

## Sources

- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.347 to 2.1.353)
- https://code.claude.com/docs/en/changelog
- https://registry.npmjs.org/@anthropic-ai/claude-code (release dates)
- https://www.anthropic.com/engineering
- GitHub search API: repos created after 2026-12-13 ("claude code", "agent skills", topic:mcp, "hackathon claude")
- Repo: `scripts/hooks/sprint-gate.js`, `sprint.config.json`, `docs/EVOLUTION_LOG.md`, branches `research/weekly-2026-11-30`, `-12-07`, `-12-14`
- Blocked: hn.algolia.com, trendshift.io, simonwillison.net, github.com/trending
