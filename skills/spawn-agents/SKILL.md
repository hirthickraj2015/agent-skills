---
name: spawn-agents
description: Spawn sub-agents from ANY provider (Claude, Antigravity/Gemini, Codex, Copilot) inside Herdr so they nest under you in the sidebar tree. Use whenever you want to delegate, parallelize, get a second opinion, or use a cheaper/stronger model.
---

# Spawning sub-agents in Herdr (any provider → any provider)

You are inside Herdr when `$HC_TERMINAL_ID` is set. Every agent you start with `hc run`
records you as its parent, so it shows **nested under you** in Herdr's Agents sidebar,
and its own sub-agents nest under it, to any depth.

## Spawn (always by role: it checks live plan limits on every spawn)
> **Never** use internal subagent tools (`invoke_subagent`, `define_subagent`, `swarm`, `run_workflow`) inside Herdr — they hide workers from Herdr's sidebar tree and bypass cross-provider quota routing. `spawn-guard` enforces this in both Antigravity and Claude Code.

```sh
hc run --bg --name <short-name> instructor|executor|executor-mid|auditor "<exact task + scope>"
~/.agents/bin/pick-agent --table                 # which provider each role would get right now
```
Pass `hc run`/`hc send` prompts in single quotes or a quoted heredoc; never put backticks inside double quotes (bash executes them as command substitution).

Model-named templates (below) are only for when the user asks for a specific model; `spawn-guard`
blocks them in both Claude Code and Antigravity when their pool is too low.
| Template | Use for |
|---|---|
| `claude-opus` / `agy-neon` | planning, auditing, hard reasoning (strong, expensive) |
| `claude-sonnet` / `claude` / `agy` / `agy-carbon` | everyday coding |
| `claude-haiku` / `agy-hydrogen` | small, fast, cheap tasks |
| `codex` / `copilot` | only if installed (`command -v codex copilot`) |

Templates live in `~/.agents/herdr/templates/*.md` (symlinked to `~/.config/herdr-core/templates`).

Space scope: sub-agents inherit their space's scope target (`space-scope show`). Pass `--cwd <scope_root>` to `hc run`, and report out-of-scope needs to the parent instead of working around them. See AGENTS.md "Space scope".

## Coordinate
- Put the whole task in `hc run` (the first message). Say what to do, which files, and
  "report with hc send when done or stuck".
- Wait: `hc wait --children all` (or `any`), one wait per tool call. Never sleep or poll.
- Reports arrive as `<hc from="t7 name">…</hc>`. Read the actual output (`hc read t7`) before you trust it.
- Inspect: `hc ls --table` (tree view), `hc read --lines 0 <t>`, `hc get <t>`.
- Steer: `hc send <t> "…"`, `hc interrupt <t>`. Stop: `hc kill <t>` (its children end too).

## Dialogs
- `blocked` = a dialog. Read it first: `hc read --lines 0 <t>`. A folder-trust prompt
  in a NEW folder: Claude takes `hc keys <t> down enter`, Antigravity takes `hc keys <t> enter`.
  Prefer spawning in your own (already trusted) working folder.
- Approve only commands that are clearly safe; ask the user about anything else.
- Never spawn a sub-agent unless your task allows it, and keep the tree shallow (2–3 levels).
