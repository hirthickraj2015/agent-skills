---
name: handoff
description: Hand off a lead coding session (Claude Code, Antigravity, Codex, or others) to a new lead on another provider when plan limits run low, or hand back after a quota reset, with full transcript context and live sub-agents preserved.
---

# Lead handoff across providers

When a lead agent's subscription quota runs low in Herdr, continue seamlessly in a **new visible lead tab** on another provider pool — spending **~0 tokens** on the exhausted pool because the new lead reads the old transcript directly.

## Policy & thresholds (ask first)

Pool headroom is `r = min(5h, weekly)` from `~/.agents/bin/agent-limits --json`.

| Remaining `r` | Action (once per 5-hour reset window) |
|---|---|
| **`r ≤ 0.15` (≤ 15%)** | **Warn:** tell the user how much is left and when it resets (`Handoff is ready when you need it.`). |
| **`r ≤ 0.08` (≤ 8%)** | **Offer:** suggest handing off (`Type  handoff  to continue in a new lead on <best template> (<pool>) with full context.`). |
| **User types `handoff` or `/handoff`** | **Execute handoff:** launch the new lead tab with `context.json` and block the prompt from reaching the old model. |

Never auto-handoff without the user asking. In Claude Code, `~/.agents/hooks/handoff-check` (`Stop` + `UserPromptSubmit`) handles session tracking, once-per-window warnings/offers (`~/.agents/.state/handoff-offer.json`), and zero-token `handoff` / `/handoff` interception automatically. In Antigravity or other CLIs without prompt hooks, check `~/.agents/bin/agent-limits` when quota feels tight, offer at ≤ 8%, and run `~/.agents/bin/handoff` via shell when the user confirms.

## Why the old lead stays open

**Do not close or exit the old lead's tab or pane.**
- Any live sub-agents spawned with `hc run` belong to the old lead's terminal hierarchy; closing or killing the old lead terminates its running children.
- Leaving the old lead open and idle keeps its sub-agents alive while they re-point to the new lead, and lets the user return to the tab after the quota window resets.

## Running `handoff`

```sh
~/.agents/bin/handoff [--transcript PATH] [--cwd DIR] [--from TERMINAL] [--to TEMPLATE] [--dry-run] [--json]
```

- `--from TERMINAL`: defaults to `$HC_TERMINAL_ID`.
- `--transcript PATH`: defaults to `~/.agents/.state/lead-sessions/<HC_TERMINAL_ID>.json` (written by `handoff-check`), else the newest `~/.claude/projects/*/*.jsonl` matching `--cwd`. Pass `--transcript` explicitly when handing off from Antigravity or Codex.
- `--cwd DIR`: defaults to the transcript's working directory, else `$PWD`.
- `--to TEMPLATE`: target Herdr template (`agy-claude-opus`, `agy-neon`, `claude-opus`, etc.). When omitted, `handoff` queries `~/.agents/bin/pick-agent instructor --json` and picks the highest-scoring non-excluded template on a **different** pool than the old lead (fallback order: `agy-claude-opus`, `agy-neon`, `claude-opus`).
- `--dry-run`: resolves inputs, picks target, writes `~/agent-runs/handoffs/<YYYYmmdd-HHMMSS>/context.json`, and prints the argv it would launch without opening a tab.
- `--json`: prints `{to, terminal, tab, dir}`.

## Where transcripts live

| Provider / CLI | Transcript path |
|---|---|
| **Claude Code** | `~/.claude/projects/<cwd-slug>/<session>.jsonl` (also tracked in `~/.agents/.state/lead-sessions/<HC_TERMINAL_ID or session_id>.json`) |
| **Antigravity CLI (`agy`)** | `~/.gemini/antigravity-cli/brain/<conversation-id>/.system_generated/logs/transcript.jsonl` |
| **Codex CLI** | `~/.codex/sessions/<YYYY>/<MM>/<DD>/*.jsonl` |

## What the new lead MUST do (bootstrap checklist)

When you start as a handed-off lead, execute these four steps immediately before doing executor work (delegate non-trivial work per `~/.agents/AGENTS.md` and `tiered-agents`):

1. **Read context & recent transcript.** Read `<dir>/context.json` first (git status, `hc ls` agent tree, limits snapshot, last 15 user prompts), then read `<transcript>` (JSONL — focus on the latest goals and the last ~40 turns; skip large tool outputs).
2. **Write `<dir>/HANDOFF.md`.** Capture:
   - Goal
   - Key decisions and user preferences
   - Done so far
   - In progress
   - Files touched
   - Live agents
   - Exact next steps
3. **Re-point live sub-agents.** For every live child terminal `<t>` of the old lead `<from>` listed in `context.json`, run:
   ```sh
   hc send <t> "Lead changed: report to $HC_TERMINAL_ID from now on."
   ```
4. **Greet concisely & continue.** Greet the user in **at most 5 lines** summarizing what you took over and the immediate next step, then continue coordinating using role templates (`instructor`, `executor`, `executor-mid`, `auditor`).

## Handing back after the quota reset

Once Claude's 5-hour / weekly window refills (check `~/.agents/bin/agent-limits` or `~/.agents/bin/pick-agent --table`), hand back from the temporary lead to Claude Opus:

```sh
# From an Antigravity lead (pass your conversation's transcript.jsonl explicitly):
~/.agents/bin/handoff --to claude-opus \
  --transcript ~/.gemini/antigravity-cli/brain/<conversation-id>/.system_generated/logs/transcript.jsonl \
  --cwd "$PWD"

# Or when lead-sessions/<HC_TERMINAL_ID>.json is already populated:
~/.agents/bin/handoff --to claude-opus
```

The new `claude-opus` tab runs the same 4-step bootstrap (reading the temporary lead's transcript, writing a fresh `HANDOFF.md`, and re-pointing any active sub-agents).
