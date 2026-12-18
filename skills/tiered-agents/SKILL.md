---
name: tiered-agents
description: Default way to handle ANY non-trivial request (more than a quick answer or a one-line edit). A strong-model INSTRUCTOR plans, cheap/small-model EXECUTORS do the work, and a strong-model AUDITOR verifies, so usage limits last longer without losing quality. Applies to every coding agent (Claude Code, Antigravity, Codex, Copilot, Grok).
---

# Tiered agents: strong brains, cheap hands

**Rule:** expensive models think and judge; cheap models type. The lead session (you)
coordinates and does NOT do executor work itself: no writing feature code, no long
investigations, no bulk edits. Delegate them.

## Roles
| Role | Job | Tier |
|---|---|---|
| **Lead** (this session) | Understand the request, start the roles, route work, relay results to the user | whatever the user runs; keep its own turns short |
| **Instructor** | Write `PLAN.md`: goal, design decisions, task list with exact files, acceptance criteria, and a tier for each task | **Strong** |
| **Executors** | Do one task each, test it, report | **Lowest tier that can do the task** |
| **Auditor** | Read-only review against `PLAN.md`; write `AUDIT.md` with a verdict and fixes (owner + acceptance criteria) | **Strong**, ideally a *different provider* than the executors |

## Spawn by ROLE, never by model: routing happens on every spawn
Use only the four role templates. Each one checks live plan limits at the moment it starts
(`route-launch` → `pick-agent`) and launches whichever provider/model has the best pace for that
tier. This works mid-task, for sub-agents of sub-agents, and from any provider:
```sh
hc run --bg --name plan     instructor   "<task>"   # strong tier
hc run --bg --name build-1  executor     "<task>"   # small tier: scripts, edits, tests
hc run --bg --name build-2  executor-mid "<task>"   # mid tier: UI, multi-file work
hc run --bg --name review   auditor      "<task>"   # strong tier
```
- For an auditor on a different provider from the executors, pick it explicitly:
  `hc run --bg --name review "$(~/.agents/bin/pick-agent auditor --avoid-pool <pool>)" "<task>"`.
- Pass `hc run`/`hc send` prompts in single quotes or a quoted heredoc; never put backticks inside double quotes (bash executes them as command substitution).
- See the decision: `~/.agents/bin/pick-agent --table`. Past decisions: `~/.agents/.state/routing.log`.
- The maths (pick-agent): for each 5-hour and weekly window, pace = remaining ÷ fraction of the
  window still to go. A pool under budget, or about to reset with quota unused, scores high; a pool
  burning fast scores low. The tightest window counts. A pool is excluded when it can't cover the
  role's cost floor (strong 10%, mid 5%, small 2%), and the lead's own subscription keeps a 25% reserve.
- In Claude Code and Antigravity, a `PreToolUse` guard hook denies hard-coded `hc run <model-template>`
  spawns into a pool that is too low, denies Antigravity's internal sub-agent/swarm/workflow tools
  (`invoke_subagent`, `define_subagent`, `swarm`, `run_workflow`) inside Herdr, and denies Claude
  Code's native `Agent` tool when the Claude pool is too low.
Pools: `claude` (Claude subscription), `antigravity-gemini` and `antigravity-claude` (Antigravity's
Gemini and Claude & GPT quotas, which are separate), plus `codex` / `copilot` once installed. Before
each new phase, re-run the router: limits move while agents work. Tell the user which provider
each role went to, and why, in one line.

## Model tiers (what the router chooses between)
| Tier | Herdr template (`hc templates`) | Claude Code native subagent | Use for |
|---|---|---|---|
| Strong | `claude-opus`, `agy-claude-opus`, `agy-neon` | `model: "opus"` | instructor, auditor, gnarly debugging, architecture |
| Mid | `claude-sonnet`, `agy-claude-sonnet`, `agy-carbon`, `agy` | `model: "sonnet"` | UI code, multi-file changes, tricky logic |
| Small | `claude-haiku`, `agy-hydrogen` | `model: "haiku"` | scripts, parsing, file edits, tests, lookups, formatting |

Codex and Copilot templates (`codex`, `copilot`) work only when those CLIs are installed. Spread
load across providers: if one provider's limit is low (`~/.agents/bin/agent-limits`), route
there less.

## Workflow
1. **Lead → Instructor.** Spawn it with the user's request verbatim plus context paths. It writes
   `<workdir>/PLAN.md` and reports. Small requests can skip this: the lead writes a 10-line plan.
2. **Lead → Executors.** One executor per independent task, each in its own files. Run in parallel.
   Put the full task in the first message: files, the acceptance criteria from `PLAN.md`, "stay in
   scope", "report with hc send when done or stuck" (using `PATCH_SUMMARY` format). For ≥2 parallel
   executors or a fix loop, include `<workdir>/BOARD.md` (see below).
3. **Lead → Auditor.** When executors report, spawn the auditor (read-only, time-boxed:
   "write AUDIT.md within ~10 commands"). It reads `PLAN.md` and `BOARD.md` (if present), and checks
   the real output: runs tests, checks, screenshots.
4. **Fix loop.** Send each fix to its owner executor (same tier). Re-audit only the changed parts.
   Stop when the auditor says PASS, or after 2 rounds; then report the remaining issues honestly.
   If AUDIT.md has ≥3 findings with scriptable acceptance criteria, hand the fix loop to super-ralph (see AGENTS.md › Loops).
5. **Lead → User.** A short summary: what was built, what was verified, and what is still open.

## Shared board (`BOARD.md`)
Use `<workdir>/BOARD.md` when a task has **≥2 parallel executors** or enters a **fix loop** (skip for single-executor tasks). Keep it append-only and short (~20–30 lines max, no prose):
- `FACT` (≤100 chars): confirmed repo/runtime constraint peers can treat as ground truth.
- `FAIL` (≤100 chars): falsified hypothesis or dead end — **do not retry anything recorded as `FAIL`**.
- `PATCH_SUMMARY` (≤300 chars): `files=<paths> | idea=<what changed> | evidence=<command/result>` — one line per completed task (also send this line in `hc send`; a newer summary for the same task supersedes the old one).

Executors read `BOARD.md` before starting and append only non-obvious `FACT`/`FAIL` lines plus their final `PATCH_SUMMARY`. The auditor reads it alongside `PLAN.md` to avoid re-discovering known dead ends.

## How to spawn
- **Inside Herdr** (`$HC_TERMINAL_ID` set): `hc run --bg --name <role> <template> "<task>"`.
  Agents nest under you in the sidebar. Wait with `hc wait <t>` or `hc wait --children all`. See
  the `spawn-agents` skill. **Never** use internal subagent/swarm/workflow tools (`invoke_subagent`,
  `define_subagent`, `swarm`, `run_workflow`) inside Herdr.
- **Outside Herdr** (fallback-only): Claude Code uses the `Agent` tool with `model: "haiku" | "sonnet" | "opus"`;
  other CLIs use their native sub-agent feature with the matching tier, or run the lead in Herdr.

## Space scope
- Executors inherit the space's scope target (`space-scope show`). They stay inside it, and out-of-scope needs go to the parent, who asks the user.

## Rules that save limits
- Instructor, board and auditor outputs are files (`PLAN.md`, `BOARD.md`, `AUDIT.md`), not chat.
  Executors report in one `PATCH_SUMMARY` line (`files= | idea= | evidence=`).
- Never let a strong model do executor work "because it's quicker".
- Give executors exact file paths and acceptance criteria, so a small model doesn't explore.
- Time-box auditors.
- Close every sub-agent you spawned once it has reported and its result is saved (a file, or
  read into your context): run `hc kill <t>` right away. Do not leave finished agents idle or
  "done" in Herdr. Before your own final reply, check `hc ls` and kill any of your children that
  are still open, unless the user asked to keep one.
- Every role shares the same safety rules: read a permission prompt before approving it,
  approve only clearly safe commands once, never switch an agent into an auto-approve mode for
  convenience, and ask the user when unsure.
- Skip the whole pattern for quick answers, one-line edits and questions about the conversation.
