# Agent Skills

Reusable AI agent skills, repository playbooks, and engineering workflows.

## Available Skills

| Skill | Entry Point | Purpose |
| :--- | :--- | :--- |
| `oss-pr-contributor` | [skills/oss-pr-contributor/SKILL.md](skills/oss-pr-contributor/SKILL.md) | End-to-end workflow for vetting unclaimed OSS issues, enforcing repository lint/type/PR standards, running fresh-context diff reviews, and tracking post-merge lessons. |
| `run-pr` | [skills/run-pr/SKILL.md](skills/run-pr/SKILL.md) | On-demand `/run-pr` shortcut that reviews previous PR outcomes, upgrades repo playbooks and lessons recursively, and executes the next high-signal OSS PR or proactive issue across the 8-repo AI roster. |
| `deep-learn` | [skills/deep-learn/SKILL.md](skills/deep-learn/SKILL.md) | Teaches programming and technical concepts one mechanic at a time through a 5-stage mastery loop (predict-before-run, bug-hunting, Feynman explanations, interleaving, spaced recall). |
| `tiered-agents` | [skills/tiered-agents/SKILL.md](skills/tiered-agents/SKILL.md) | Default workflow for non-trivial requests: a strong-model instructor plans, small-model executors do the work, and a strong-model auditor verifies. |
| `spawn-agents` | [skills/spawn-agents/SKILL.md](skills/spawn-agents/SKILL.md) | Spawns sub-agents from any provider (Claude, Antigravity, Codex, Copilot) inside Herdr so they nest under the parent agent in the sidebar. |
| `handoff` | [skills/handoff/SKILL.md](skills/handoff/SKILL.md) | Hands a lead coding session to a new lead on another provider when plan limits run low, keeping the full transcript context and live sub-agents. |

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
ln -sfn ~/agent-skills/skills/oss-pr-contributor ~/.gemini/config/skills/oss-pr-contributor
ln -sfn ~/agent-skills/skills/oss-pr-contributor ~/.claude/skills/oss-pr-contributor
```

Replace `oss-pr-contributor` with any other skill name from the table above.

### Windows (PowerShell)

```powershell
git clone https://github.com/hirthickraj2015/agent-skills.git "$HOME\agent-skills"
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force "$HOME\agent-skills\skills\oss-pr-contributor" "$HOME\.gemini\config\skills\oss-pr-contributor"
```

## Progressive Updates

After each merged or reviewed PR, update:
- `skills/oss-pr-contributor/references/repo-playbooks.md` with new repository check commands and review quirks.
- `skills/oss-pr-contributor/references/lessons-log.md` with any newly discovered pitfalls or process refinements.
