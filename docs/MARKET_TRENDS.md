# Weekly setup research: 2026-12-14

Window: 2026-12-07 to 2026-12-14. Claude Code releases in the window: 2.1.339 to 2.1.346 (npm, 12-07 to 12-11). Checked against the 12-07 and 11-30 reports and `docs/EVOLUTION_LOG.md`. Firebase and agy removals are not repeated here.
**Coverage gap (3rd week):** hn.algolia.com, trendshift.io and simonwillison.net are blocked by this session's network policy. Add them to the environment's allowed domains, or this routine will keep missing them.

## Top changes (max 3)

| change | why | evidence | gain | risk |
|---|---|---|---|---|
| Run `claude update` and confirm `claude --version` >= **2.1.346** before the next sprint. This replaces last week's >= 2.1.335 floor. | 2.1.345 fixes worktree sessions and subagents refusing ordinary Bash (loops, `source`), and parallel subagents' Bash waiting "sometimes for minutes" when `git status` is slow. Both hit `route-*` worktrees and `builder` fan-out. 2.1.340 fixes Windows subagents failing after the laptop wakes from sleep. 2.1.346 fixes deleting a background session also deleting a worktree another session uses, with its uncommitted changes. Overlaps nothing. | https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.340, 2.1.345, 2.1.346) | UNVERIFIED: a few minutes per sprint in stalled subagent Bash, plus avoids losing a worktree's work. | Low to medium. The 2.1.340 Windows backslash change can alter commands (see below). Update a day early and run `node scripts/hooks/sprint-gate.test.js` once. |
| **Remove** the repo skill `skills/devils-advocate/` (and its mirror in `~/.claude/skills/devils-advocate`, since `evolve_skills.py` copies but may not delete). | It duplicates the `devil-advocate` plugin, which `phase-discover` already calls by name (line 47). Its ">= 15 questions" rule also duplicates `phase-discover`'s own interrogation step. Two near-identical names in a list of about 156 skills invite loading the wrong one, which echoes the "phase skills not loaded" pain point. | [skills/devils-advocate/SKILL.md](https://github.com/vihaanr/sprint-system/blob/main/skills/devils-advocate/SKILL.md), [phase-discover/SKILL.md](https://github.com/vihaanr/sprint-system/blob/main/skills/phase-discover/SKILL.md) | Small: one fewer skill listing every session, and no wrong-skill detours in Phase 1 (UNVERIFIED, about 1-3 min). | Low. The plugin covers the same job. Reverting is a `git revert`. |

No third change cleared the bar this week.

## Watching

- `papapitufo/atlas`: a Claude Code plugin that shows a codebase as nested boxes, with diffs. It might help a judge walkthrough, but overlaps graphify. It is 7 days old, so read it before trusting it. https://github.com/papapitufo/atlas
- `adam0307a/freemux`: offloads simple tasks from a premium IDE agent to free models. It is the same idea as your router, so it is only worth reading for its stall handling. UNVERIFIED, and the account is new. https://github.com/adam0307a/freemux
- Resumable workflows: press `p` in `/workflows` (2.1.341). It only matters if you start using Workflow for slice fan-out. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Hook input now carries `model` and `context_window.context_window_size` (2.1.341). `sprint-gate.js` could warn before auto-compact drops the phase skill. https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- Several 1-3k-star repos created this week from new accounts (Nano Banana 3 skills, `sleepytoken`, `geminidock`). Ignore them as likely star-farmed or bait.

## Claude Code changelog impact

- **2.1.340, Windows Bash backslashes now behave like Git Bash.** Check skills and instructions for commands with `\\`. **2.1.341** refuses most commands whose backslashes a `PreToolUse` hook doubled. The repo's `sprint-gate.js` and `ab-route.js` do not rewrite tool input (checked). Any user-level hook in `~/.claude/settings.json` that does should be removed (UNVERIFIED, not visible from here).
- **2.1.340, accept-edits mode asks before every `mv`.** Background and headless runs in that mode need `Bash(mv *)` in `permissions.allow`, or a `builder` stalls on a prompt.
- **2.1.340, auto mode can block Playwright MCP clicks** that its safety check flags, even if a rule allows them. Do the Phase 3 human-click walkthrough in default mode if clicks get refused.
- **2.1.339, Windows temp paths use long names.** Hooks and rules naming an 8.3 `%TEMP%` path must use the long one.
- **2.1.340, frontmatter over 64 KB stops a skill loading.** The repo's skills are far below this.
- **2.1.341, background MCP results over 50k chars go to a file.** This affects large graphify and api-anything outputs.
- No Anthropic engineering post in the window. The latest is 2026-11-25.

## Sources

- https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md (2.1.339 to 2.1.346)
- https://registry.npmjs.org/@anthropic-ai/claude-code (release dates)
- https://www.anthropic.com/engineering
- GitHub search API (repos created after 2026-12-06: claude-code, agent skills, topic:mcp). github.com/trending returned 403.
- Repo: `skills/`, `scripts/hooks/sprint-gate.js`, `bin/ab-route.js`, `README.md`
- Blocked: hn.algolia.com, trendshift.io, simonwillison.net
