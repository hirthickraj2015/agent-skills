---
name: oss-pr-contributor
description: >-
  End-to-end open-source contribution workflow tailored to Hirthick Raj's personal
  GitHub identity, coding standards, PR etiquette, verification gates, and progressive
  post-PR learning loop. Use whenever the user asks to find an open-source repo or issue,
  fix a bug or build a feature for an external OSS project, prepare or review an OSS PR,
  respond to OSS CI checks or maintainers, or log post-merge OSS lessons and CV bullets.
---

# OSS PR Contributor

Repeatable, progressively optimized playbook for shipping high-signal, zero-slop open-source PRs.

## Hard Personal Invariants (Never Violate)

1. **Personal Git Identity Only:**
   - GitHub account: `hirthickraj2015` (ID `95635270`).
   - Always configure repo-local Git identity before creating commits:
     `git config user.name "Hirthick Raj"`
     `git config user.email "95635270+hirthickraj2015@users.noreply.github.com"`
   - Never commit or push under any work email or global corporate Git identity.
   - On Windows with existing corporate HTTPS credentials, push with `git -c credential.useHttpPath=true push ...`.
2. **Zero AI Watermarks and Zero Slop:**
   - Never include `Co-Authored-By:` trailers, AI attribution footers, emojis, em-dashes, or arrows in commit messages, code comments, PR titles, PR bodies, or review replies unless a repository explicitly requires them.
   - Run `git log -1 --format=fuller` before every push. If a CLI tool appended `Co-Authored-By:`, amend and remove it before pushing.
3. **Honest Verification Only:**
   - Never claim a test, linter, or build check passed unless you ran it after the final edit and observed it pass.
   - If a local OS or toolchain gap blocks execution (for example, missing MSVC `link.exe` on Windows for Rust extensions), state the exact blocker, run all static checks locally, open a **Draft PR**, and execute the unit tests on macOS or Linux CI before marking the PR **Ready for review**.

---

## 6-Phase End-to-End PR Workflow

### Phase 1: Repo and Unclaimed Issue Vetting
- Check repository merge velocity (`is:pr is:merged`): prefer active AI/infra repos where >=30% of recently merged PRs come from external contributors and typical turnaround is 1-7 days.
- Inspect the live target issue **before** writing code:
  1. Confirm 0 linked open PRs in the Development sidebar.
  2. Read every issue comment to verify nobody already claimed it.
  3. Search `is:pr is:open <issue-number>` to catch unlinked PRs.
- Post a short, factual claim comment (template in [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md)) or open a crisp reproduction issue first if fixing a newly discovered bug.

### Phase 2: Mandatory Repo Standards Ingestion
Before modifying any file:
1. Check [repo-playbooks.md](./references/repo-playbooks.md) to see if the repository already has a tested profile.
2. Read the repository's local governance files in order:
   - `CONTRIBUTING.md`
   - Root `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`, plus any subdirectory `AGENTS.md` in the target source and test directories
   - `.github/PULL_REQUEST_TEMPLATE*`
   - Relevant CI workflows (`.github/workflows/*`), `pyproject.toml`, `Makefile`, `.pre-commit-config.yaml`, and custom linter configs
3. Extract a **Repo Rules Contract** before coding:
   - Legal gate: DCO `Signed-off-by:` (`git commit -s`) vs CLA (`cla-assistant.io`)
   - Commit and PR title format (e.g., Conventional Commits regex)
   - Strict typing/lint rules (e.g., `Final`, no parameter rebinding, no `# type: ignore`, custom AST scripts)
   - High-friction triggers (e.g., ground-truth test fixture edits triggering double review)

### Phase 3: Surgical Fix and Regression Tests
- Keep scope strictly isolated to 1 root cause (ideally 1-3 production files + focused regression tests).
- Avoid editing reference snapshots or ground-truth test fixtures unless required by the bug.
- Verify:
  - Backward compatibility for existing/legacy flows
  - Safe logging (log short non-sensitive prefixes like `value[:8]`, never secrets, tokens, or raw cookies)
  - Algorithmic complexity (`O(1)` lookup maps instead of repeated `O(n)` scans inside loops)
- Add focused tests covering the happy path, error/missing-input paths, boundary cases, and backward compatibility.

### Phase 4: Verification Gate and Fresh-Context Review
1. Run every repo-required formatter, linter, strict linter, type checker, custom quality script, and unit test suite.
2. Run `git diff --check` to catch whitespace or conflict-marker issues.
3. Perform an adversarial diff review (ideally in a fresh read-only subagent) verifying:
   - Security and secret/PII log hygiene
   - Edge cases and failure modes
   - Compliance with every rule in the Repo Rules Contract
   - Commit identity, `Signed-off-by:` trailer (if DCO), and zero `Co-Authored-By:` trailers (checklist in [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md))

### Phase 5: Submission, CLA/DCO, and Post-CI-Approval Discipline
- Fill the repo's PR template verbatim: keep prose plain, use Oxford commas, drop empty sections, link `Fixes #<id>`, enable `Allow edits by maintainers`, and paste exact command outputs as proof.
- Complete DCO or CLA immediately. Note: third-party CLA services (such as `cla-assistant.io`) occasionally hit shared GitHub API rate limits; wait until the next hourly reset rather than recreating the PR.
- Respond rapidly (within hours) to automated reviewers (Bugbot, Greptile, Veria, AI PR Triage) and human feedback.
- **Post-CI-Approval Freeze Rule:** Once a maintainer approves CI workflows and required checks turn green, **do not push cosmetic commits or chase non-blocking coverage bot comments** (any push resets maintainer CI approval). Wait 4-5 business days before posting a polite review bump; for high-volume repos (5k+ open PRs), share a single concise note in the repo's official PR-review channel once checks are 100% green.

### Phase 6: Post-Merge Loot and Progressive Optimization
After every PR merges, closes, or uncovers a new trap:
1. Add or update the repository entry in [repo-playbooks.md](./references/repo-playbooks.md).
2. Append any new pitfall, bot behavior, or workflow improvement to [lessons-log.md](./references/lessons-log.md).
3. Update this `SKILL.md` whenever a rule repeatedly prevents wasted work or needs refinement.
4. Draft a CV bullet and 30-second interview pitch (Bug -> Root Cause -> Fix & Engineering Care) using [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md).

---

## Reference Files

- [repo-playbooks.md](./references/repo-playbooks.md) — Verified per-repo standards, check commands, and review quirks (`BerriAI/litellm`, `docling-project/docling`, plus new repo template)
- [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md) — Pre-push audit commands, issue claim template, PR prose template, bump message, and CV/interview pitch template
- [lessons-log.md](./references/lessons-log.md) — Running log of real PR lessons and progressive skill optimizations
