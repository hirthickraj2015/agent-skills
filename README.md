# Agent Skills

Reusable AI agent orchestration, multi-provider handoff, and deep-learning skills.

## Available Skills

| Skill | Entry Point | Purpose |
| :--- | :--- | :--- |
| `tiered-agents` | [skills/tiered-agents/SKILL.md](skills/tiered-agents/SKILL.md) | Default workflow for non-trivial requests: a strong-model instructor plans, small-model executors do the work, and a strong-model auditor verifies. |
| `spawn-agents` | [skills/spawn-agents/SKILL.md](skills/spawn-agents/SKILL.md) | Spawns sub-agents from any provider (Claude, Antigravity, Codex, Copilot) inside Herdr so they nest under the parent agent in the sidebar. |
| `handoff` | [skills/handoff/SKILL.md](skills/handoff/SKILL.md) | Hands a lead coding session to a new lead on another provider when plan limits run low, keeping the full transcript context and live sub-agents. |
| `deep-learn` | [skills/deep-learn/SKILL.md](skills/deep-learn/SKILL.md) | Teaches programming and technical concepts one mechanic at a time through a 5-stage mastery loop (predict-before-run, bug-hunting, Feynman explanations, interleaving, spaced recall). |

## Installation

Every skill under `skills/` is a self-contained folder with a `SKILL.md`, so you can link any of them into an agent's skills directory.

### Shared setup (recommended)

Clone the repo once, then link the skills you want into a single shared folder that your agents read from (for example `~/.agents/skills`). Each skill is one symlink:

```bash
git clone https://github.com/hirthickraj2015/agent-skills.git ~/agent-skills
mkdir -p ~/.agents/skills
for d in ~/agent-skills/skills/*/; do
  ln -sfn "${d%/}" ~/.agents/skills/"$(basename "$d")"
done
```

A sync script can keep these links up to date across agents. Symlinks are safe to remove or re-create at any time.

### macOS / Linux (Antigravity CLI and Claude Code)

```bash
git clone https://github.com/hirthickraj2015/agent-skills.git ~/agent-skills
mkdir -p ~/.gemini/config/skills ~/.claude/skills
ln -sfn ~/agent-skills/skills/tiered-agents ~/.gemini/config/skills/tiered-agents
ln -sfn ~/agent-skills/skills/tiered-agents ~/.claude/skills/tiered-agents
```

Replace `tiered-agents` with any other skill name from the table above.

### Windows (PowerShell)

```powershell
git clone https://github.com/hirthickraj2015/agent-skills.git "$HOME\agent-skills"
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\agent-skills\skills\tiered-agents" "$HOME\.gemini\config\skills\tiered-agents"
```
