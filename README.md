# Agent Skills

Reusable AI agent skills, repository playbooks, and engineering workflows.

## Available Skills

| Skill | Entry Point | Purpose |
| :--- | :--- | :--- |
| `oss-pr-contributor` | [skills/oss-pr-contributor/SKILL.md](skills/oss-pr-contributor/SKILL.md) | End-to-end workflow for vetting unclaimed OSS issues, enforcing repository lint/type/PR standards, running fresh-context diff reviews, and tracking post-merge lessons. |

## Installation

### macOS / Linux (Antigravity CLI and Claude Code)

```bash
git clone https://github.com/hirthickraj2015/agent-skills.git ~/agent-skills
mkdir -p ~/.gemini/config/skills ~/.claude/skills
ln -sfn ~/agent-skills/skills/oss-pr-contributor ~/.gemini/config/skills/oss-pr-contributor
ln -sfn ~/agent-skills/skills/oss-pr-contributor ~/.claude/skills/oss-pr-contributor
```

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
