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

Repeatable, compounding playbook for shipping high-signal, zero-slop open-source PRs across the 8-repo Daily AI Engineering OSS Loop.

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

### Phase 1: Daily Cadence & Dual-Track Issue Acquisition
- **Step 0 (Check Pending Proactive Issues First):** Inspect the Pending Proactive Issues Tracker in [target-repos.md](./references/target-repos.md) and check live status via `gh issue view`. If any previously filed issue has been assigned to `hirthickraj2015` or labeled `ready`, immediately build, verify, and open the PR before starting any new search.
- **Step 1 (Balanced Roster Rotation & True External-Fork Vetting):** Pick the next target repository from the 8-repo roster in [target-repos.md](./references/target-repos.md) to maintain a balanced cadence of roughly 1 merge per day across AI pillars without spamming any single maintainer team or violating per-repo open-PR caps (such as Haystack's 1-open-PR rule for first-time contributors). When vetting any new repository for external merge health, always measure merged PRs where `head.repo.fork == True` rather than `author_association == CONTRIBUTOR`, because internal staff with private org membership still report as `CONTRIBUTOR`.
- **Track A (Proactive Bug Discovery):**
  1. Audit core production modules for genuine correctness bugs, state-corruption paths, parser/serializer edge cases, or concurrency leaks.
  2. Reproduce the defect deterministically offline with a minimal standard-library or unit-test script.
  3. Run strict de-duplication across both issues and pull requests (`gh issue list --repo <owner>/<repo> --state all --search "<keywords>"` and `gh pr list --repo <owner>/<repo> --state all --search "<keywords>"`).
  4. Route by repository gate and merge-speed data:
     - On **Issue-First** repositories (`UKGovernmentBEIS/inspect_ai` and `huggingface/smolagents`), file a crisp senior-level bug report using Section 2b of [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md), record it in [target-repos.md](./references/target-repos.md), and wait for assignment or `accepted`/`ready` labeling.
     - On **Direct-PR** repositories where empirical data shows issue-linked PRs merge faster (e.g., `BerriAI/litellm` ~3x faster, `livekit/agents` 41% faster, `deepset-ai/haystack` required), build and verify the fix first, then file a crisp reproduction issue immediately before opening the PR with `Fixes #<id>` (never file a retroactive issue after a PR is already open and clean).
     - On remaining **Direct-PR** repositories, proceed straight to Phases 2 through 5.
- **Track B (Unclaimed Community Issues):**
  1. Verify 0 linked PRs in the Development sidebar.
  2. Search `is:pr is:open <num>` (and `gh pr list --state open --search "<num>"`) to confirm 0 unlinked open PRs reference the issue.
  3. Read every issue comment to verify 0 prior claim comments or active maintainer branches, and skip issues tagged `handled internally`.
  4. **Read the full issue body word-for-word** to confirm the original reporter did not already volunteer a fix (for example, writing "I already implemented a fix", "working on a PR", or "happy to open a PR").
  5. Where appropriate for Direct-PR or assignment-gated repos, post a concise, factual claim comment from [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md).

### Phase 2: Mandatory Repo Standards Ingestion (Senior AI Engineer Bar)
Before modifying any file:
1. Check [repo-playbooks.md](./references/repo-playbooks.md) to load the repository's verified profile, legal gates, and verification commands.
2. Read the repository's local governance files in order:
   - `CONTRIBUTING.md`
   - Root `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`, plus any subdirectory `AGENTS.md` in the target source and test directories
   - `.github/PULL_REQUEST_TEMPLATE*`
   - Relevant CI workflows (`.github/workflows/*`), `pyproject.toml`, `Makefile`, `.pre-commit-config.yaml`, changelog/releasenote scripts, and custom linter configs
3. Extract and match a complete **Repo Rules Contract** before coding:
   - Legal gate: DCO `Signed-off-by:` (`git commit -s`) vs CLA (`cla-assistant.io`)
   - Commit and PR title format (for example, Conventional Commits vs `[fix] ...` bracket format)
   - Changelog or release-note artifact requirements (such as Towncrier/fragment files in `changelog/<PR>.fixed.md`, Reno notes via `hatch run release-note`, or explicit "no changelog edits" rules)
   - Repo language idioms, docstring style (Google, `pdoc3`, etc.), task/async helpers, and strict typing/lint rules (`Final`, no parameter rebinding, zero `# type: ignore`, `pyright`, `basedpyright`, or `ty`)
   - High-friction triggers (for example, ground-truth test fixture edits triggering double maintainer review)

### Phase 3: Surgical Fix and Regression Tests
- Keep scope strictly isolated to 1 root cause (ideally 1-3 production files plus focused regression tests) written to a senior AI engineer standard that blends seamlessly into surrounding code.
- Match the repository's exact language constructs, helper primitives, error types, docstring conventions, and typing annotations.
- Avoid editing reference snapshots or ground-truth test fixtures unless required by the bug.
- Verify:
  - Backward compatibility for existing and legacy flows
  - Safe logging (log short non-sensitive prefixes like `value[:8]`, never secrets, tokens, or raw cookies)
  - Algorithmic complexity (`O(1)` lookup maps instead of repeated `O(n)` scans inside loops)
- Add focused tests covering the happy path, error or missing-input paths, boundary cases, and backward compatibility using offline, deterministic fixtures.

### Phase 4: Verification Gate and Fresh-Context Adversarial Review
1. Run every repo-required formatter, linter, import sorter, strict linter, type checker, changelog/release-note validator, custom quality script, and unit test suite.
2. Run `git diff --check` and `git status --short` to catch whitespace errors, stray artifacts, or conflict markers.
3. Run a **fresh-context adversarial diff review** (in an isolated read-only pass over `git diff`) before pushing, auditing:
   - Exact adherence to the repository's idioms, typing rules, docstring style, changelog/release-note rules, and PR template rules
   - Security, concurrency safety, and secret/PII log hygiene
   - Subtle regressions, boundary inputs, and failure modes
   - Commit identity, `Signed-off-by:` trailer (when DCO is required), and zero `Co-Authored-By:` trailers (checklist in [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md))

### Phase 5: Submission, CLA/DCO, and Post-CI-Approval Discipline
- Fill the repository's `.github/PULL_REQUEST_TEMPLATE*` accurately: keep required template sections as dictated by the repo playbook, write plain prose with Oxford commas, include zero emojis and zero em-dashes, link `Fixes #<id>` when closing an issue, enable `Allow edits by maintainers`, attach any required PR-numbered changelog fragment immediately after PR creation if needed, and paste exact verification command outputs as proof.
- Complete DCO or CLA immediately. Note: third-party CLA services (such as `cla-assistant.io`) occasionally hit shared GitHub API rate limits; wait until the next hourly reset rather than recreating the PR.
- Respond rapidly (within hours) to automated reviewers (Bugbot, Greptile, Veria, AI PR Triage) and human maintainer feedback.
- **Post-CI-Approval Freeze Rule:** Once a maintainer approves CI workflows and required checks turn green, **do not push cosmetic commits or chase non-blocking coverage bot comments** (any push resets maintainer CI approval). Wait 4-5 business days before posting a polite review bump; for high-volume repos (5k+ open PRs), share a single concise note in the repo's official PR-review channel once checks are 100% green.

### Phase 6: Compounding Memory Loop and Post-Merge Loot
After **every** filed proactive issue, opened PR, maintainer or bot review turn, CI surprise, or merge:
1. Update [target-repos.md](./references/target-repos.md) (Pending Proactive Issues Tracker, Active & Merged PRs Tracker, and roster status).
2. Add or refine the repository's verified rules, commands, and CI quirks in [repo-playbooks.md](./references/repo-playbooks.md).
3. Append any new pitfall, PR gate, bot quirk, or triage lesson to [lessons-log.md](./references/lessons-log.md), and update `SKILL.md` whenever a workflow rule deserves promotion.
4. Commit and push these memory updates to the `agent-skills` repository so every subsequent session on that target repository starts with sharper institutional context.
5. Upon merge, draft a concise CV bullet and 30-second interview pitch (Bug -> Fix -> Engineering Care) using [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md).

---

## Reference Files

- [target-repos.md](./references/target-repos.md): The 8-repo AI Engineering Roster, rotation and cadence rules, Pending Proactive Issues Tracker, and Active & Merged PRs Tracker
- [repo-playbooks.md](./references/repo-playbooks.md): Verified per-repo governance, lint/type/test commands, changelog gates, and review quirks across all 8 roster repositories
- [pr-checklist-and-templates.md](./references/pr-checklist-and-templates.md): Pre-push audit commands, issue claim template, proactive bug report template, fallback PR template, review bump, and CV/interview pitch format
- [lessons-log.md](./references/lessons-log.md): Chronological log of real OSS PR lessons, triage traps, and progressive workflow optimizations
