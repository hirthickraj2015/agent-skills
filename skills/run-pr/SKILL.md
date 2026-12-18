---
name: run-pr
description: >-
  On-demand shortcut (/run-pr) that runs Hirthick Raj's full recursive OSS contribution
  loop: reviews what happened on previous PRs and pending issues, updates repo playbooks
  and lessons in agent-skills so every run gets smarter, then finds, fixes, audits, and
  opens the next high-signal PR (or proactive bug report) across the 8-repo AI engineering
  roster.
user-invocable: true
argument-hint: "[optional owner/repo or issue URL]"
---

# /run-pr: On-Demand Recursive OSS PR Loop

Run this full 5-step recursive loop whenever the user invokes `/run-pr` (optionally with a target `owner/repo` or issue URL). Always follow every invariant and workflow rule in `oss-pr-contributor` (`../oss-pr-contributor/SKILL.md`) and delegate implementation/auditing using `tiered-agents`.

---

## Step 1: Retrospective and Recursive Skill Self-Upgrade (Review Previous PRs First)

Before touching any new code, inspect what happened since the last run so the skill compounds on every PR:

1. Read:
   - `../oss-pr-contributor/references/target-repos.md`
   - `../oss-pr-contributor/references/repo-playbooks.md`
   - `../oss-pr-contributor/references/lessons-log.md`
2. For every open or recently active PR in `target-repos.md` (`Active & Merged PRs Tracker`), query live GitHub state:
   ```bash
   gh pr view <num> -R <owner>/<repo> --json state,mergedAt,reviews,comments,statusCheckRollup
   ```
3. Analyze every outcome (merges, CI failures, automated bot findings from Bugbot/Greptile/CodeRabbit/AI PR Triage/Codecov, maintainer review feedback, or closed PRs):
   - Update PR status in `target-repos.md`.
   - Record any newly discovered repo lint rules, CI quirks, changelog rules, or review preferences in `repo-playbooks.md`.
   - Append concrete lessons to `lessons-log.md` (and promote recurring rules into `../oss-pr-contributor/SKILL.md` when warranted).
   - If a PR merged, generate its 2-line CV bullet and 30-second interview pitch using `../oss-pr-contributor/references/pr-checklist-and-templates.md`.
4. If an open PR has actionable maintainer or bot review feedback (and is NOT frozen under the Post-CI-Approval Freeze Rule), resolve and reply to that feedback before starting a new PR.
5. **Proactive PR Follow-Up & Surfacing Gate:** Compare each open PR's age against its repository's verified `p50` external-fork merge window in `repo-playbooks.md`. If an open PR is at or past its repo's `p50` bump window with green checks and zero maintainer review:
   - Post at most one polite GitHub review bump via `gh pr comment` (only if no bump has been posted yet; record the bump date in `target-repos.md`).
   - For **Slack-based repos** (`BerriAI/litellm`, `livekit/agents`): if Composio `slack` is linked (`composio link slack`), inspect recent messages in the repo's PR-review channel to match its exact format, then post a concise link (or preview with `--dry-run` first).
   - For **Discord-based repos** (`docling-project/docling`, `pipecat-ai/pipecat`, `deepset-ai/haystack`, `BerriAI/litellm`): Discord's OAuth2 user API (Composio `discord`) only supports listing guilds/identity and cannot read or send messages in external server channels. Output the exact Discord invite/channel link from `repo-playbooks.md` plus a copy-ready 2-line message matching that server's norms so the user can paste it in 10 seconds.
6. Commit and push any retrospective updates to `/Users/hirthickraj/Projects/agent-skills` so the next step starts with upgraded memory.

---

## Step 2: Check Pending Proactive Issues

Inspect every row in `target-repos.md` (`Pending Proactive Issues Tracker`) via `gh issue view <num> -R <owner>/<repo> --json state,assignees,labels,comments`:
- If any previously filed proactive issue is now **assigned** to `hirthickraj2015` or labeled **`ready`**, prioritize implementing, auditing, and opening its PR immediately (skip Step 3).

---

## Step 3: Select Next Repo and Acquire Target (Dual-Track)

1. **Repo selection:**
   - If the user passed a repo or issue URL as an argument to `/run-pr`, use it.
   - Otherwise, select the next repository from the 8-repo AI Engineering roster in `target-repos.md` to keep a balanced cadence across AI pillars (~1 merge/day target), respecting per-repo open-PR caps (such as `deepset-ai/haystack`'s 1-open-PR limit until first merge).
2. **Acquire a strictly unclaimed, zero-duplicate target:**
   - **Track A (Proactive Bug Discovery):** Audit high-value core modules in the selected repo, reproduce a real correctness bug offline, and prove zero duplicates via `gh issue list -R <repo> --state all --search "<keywords>"` and `gh pr list -R <repo> --state all --search "<keywords>"`.
     - On **Issue-First** repos (`UKGovernmentBEIS/inspect_ai`, `huggingface/smolagents`), file a senior-level bug report using the template in `pr-checklist-and-templates.md`, log it in `target-repos.md`, and optionally pair it with a Direct-PR repo in the same run.
     - On **Direct-PR** repos (`BerriAI/litellm`, `docling-project/docling`, `pipecat-ai/pipecat`, `livekit/agents`, `deepset-ai/haystack`, `confident-ai/deepeval`), proceed directly to Step 4.
   - **Track B (Unclaimed Community Issues):** Confirm 0 linked PRs, 0 open PRs (`gh pr list --state open --search "<num>"`), 0 claim comments, AND read the full issue body to verify the reporter did not already volunteer a fix ("already implemented", "happy to open a PR", etc.).

---

## Step 4: Execute Senior-Level Fix, Verification, Audit, and Submission

Follow Phases 2 through 5 of `../oss-pr-contributor/SKILL.md`:

1. **Repo Rules Ingestion:** Read `CONTRIBUTING.md`, `AGENTS.md` / `CLAUDE.md`, PR templates, and CI workflows; update `repo-playbooks.md` if anything changed.
2. **Surgical Implementation & Regression Tests:** Delegate to `executor` / `executor-mid` via `hc run`. Keep scope tight to 1 root cause, preserve backward compatibility, ensure safe logging and `O(1)` lookups, and add focused unit tests.
3. **Full Local Verification Gate:** Run every repo-required formatter, linter, type checker, custom quality script, and targeted test suite.
4. **Fresh-Context Adversarial Audit:** Spawn a read-only `auditor` via `hc run` to review `git diff`, edge cases, security/log hygiene, repo rules compliance, personal Git identity (`Hirthick Raj <95635270+hirthickraj2015@users.noreply.github.com>`), and zero AI watermarks.
5. **Clean Commit & PR Submission:**
   - Run `git log -1 --format=fuller` before pushing to confirm personal Git identity, `Signed-off-by:` (if DCO), and **zero `Co-Authored-By:` trailers**.
   - Open the PR using plain prose, Oxford commas, zero emojis, zero em-dashes, zero arrows, and exact verification command outputs.
   - Add any required post-PR artifact immediately (for example, `changelog/<PR>.fixed.md` on Pipecat or a release note on Haystack).

---

## Step 5: Compounding Memory Update and Summary

1. Update `target-repos.md` (new open PR or pending proactive issue), `repo-playbooks.md` (any newly verified commands or quirks), and `lessons-log.md` (any new pitfalls).
2. Commit and push `/Users/hirthickraj/Projects/agent-skills` (`main`) with personal Git identity and zero `Co-Authored-By:`.
3. Report to the user in four short sections:
   - **Previous PR Retrospective:** What happened on prior PRs and what was updated in your skills/playbooks.
   - **Target Selected:** Repo, pillar, and bug/issue summary.
   - **PR / Issue Submitted:** Live GitHub URL, commit hash, and exact verification results.
   - **Next Up:** Which repo/pending issue is queued next.
