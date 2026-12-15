# Repository Playbooks

Verified coding standards, CI gates, legal gates, and maintainer quirks for repositories contributed to (plus a template for profiling new repositories before coding).

---

## Profile Template (Copy for Any New Repo)

```markdown
## `<owner>/<repo>`
- **External Merge Health:** <% external PRs merged, typical turnaround in days>
- **Legal Gate:** <DCO (`git commit -s`) / CLA URL / None>
- **Commit & PR Title Rules:** <Conventional Commits / Mergify regex / custom>
- **PR Template Path & Rules:** <template path, sections to keep/drop, prose constraints>
- **Local Governance Files:** <CONTRIBUTING.md, AGENTS.md paths, linter configs>
- **Code & Typing Rules:** <specific ruff/mypy/pyright/eslint/rust rules>
- **Required Local Verification Commands:**
  - `<commands>`
- **CI / Bot & Review Quirks:** <workflow approvals, coverage bots, review channels>
```

---

## `BerriAI/litellm`
*Verified from merged PR `#58123` (`fix(mcp): reject missing OAuth state cookie before decrypting handle`).*

- **External Merge Health:** Merges clean external bug fixes (`#58123` merged in ~3 days after Ready for review); high volume queue (5k+ open PRs), so passing PRs may need polite surfacing in their official PR-review channel.
- **Legal Gate:** **CLA** via `https://cla-assistant.io/BerriAI/litellm`.
  - *Quirk:* CLA Assistant's shared GitHub service account (`user ID 11571300`) occasionally hits GitHub's hourly 5,000 req/hr API limit (`API rate limit exceeded for user ID 11571300`). This is not your account; wait until the top of the next hour and reload the CLA link.
- **Commit & PR Title Rules:** Conventional Commits (`fix(scope): ...`).
- **PR Template & Prose Rules (`.github/PULL_REQUEST_TEMPLATE/general.md` + `AGENTS.md`):**
  - External contributors **omit** `## Validation Suite`.
  - Drop empty template sections.
  - Plain prose only: NO emojis, NO em-dashes, NO arrows, use Oxford commas, ZERO AI attribution.
  - Include `Fixes #<issue>` under `## Relevant issues` and exact `pytest` / `light_check.py` output under `## Screenshots / Proof of Fix`.
- **Local Governance Files Read:**
  - `.github/CONTRIBUTING.md`
  - `AGENTS.md`
  - Subdirectory `AGENTS.md` files (e.g., `litellm/proxy/mcp_server/AGENTS.md`, `tests/unit/AGENTS.md`)
- **Code & Typing Rules (`AGENTS.md` + custom checks):**
  - `LIT010`: Annotate every local variable with `: Final`.
  - `LIT011`: Never rebind function parameters.
  - `LIT001`: Never use mutable `list` or `dict` in type annotations (use `Sequence`, `Mapping`, or `tuple`).
  - `LIT009`: Zero `# type: ignore`.
  - `TC004`: Move type-only imports behind `TYPE_CHECKING` with quoted forward references when needed.
  - 120-character line limit; no hardcoded secret-shaped literals; log safe prefixes only (`state[:8]`).
- **Required Local Verification Commands:**
  - `ruff format --check <changed-files>`
  - `ruff check <changed-files>`
  - `ruff check --config .github/linters/ruff-strict.toml <changed-files>`
  - `python litellm/scripts/check_type_discipline.py <changed-files>`
  - `python litellm/scripts/check_test_quality.py <changed-test-files>`
  - `basedpyright <changed-files>`
  - `uv run python litellm/scripts/light_check.py --base upstream/main`
  - `uv sync --inexact --frozen && uv run pytest <targeted-test-file> -v`
  - *Windows Quirk:* Compiling `litellm`'s Rust bridge (`_rust`) requires MSVC `link.exe`. On Windows without MSVC, run all static checks locally, push as a **Draft PR**, and execute `pytest` on macOS or Linux CI before marking Ready for review.
- **CI / Bot & Review Quirks:**
  - Automated checks include `DCO`/`license/cla`, `Cost map guard`, `zizmor`, `Veria AI - PR Review`, `cursor[bot]` (Bugbot), and `greptile-apps[bot]`.
  - Maintain `0` open findings across Bugbot/Greptile/Veria before asking a maintainer (`kenneth-berri`, etc.) to approve and merge.

---

## `docling-project/docling`
*Verified from PR `#5909` (`fix(ods): keep cell comments out of cell text and emit them in NOTES`).*

- **External Merge Health:** Very external-friendly (~64% of recently merged PRs from community contributors); typical external bug-fix turnaround is **1-7 days**.
- **Legal Gate:** **DCO 1.1** (`git commit -s` mandatory on every commit so `Signed-off-by: Hirthick Raj <95635270+hirthickraj2015@users.noreply.github.com>` is present). Enforced by `DCO` and `DCO Advisor Bot`.
- **Commit & PR Title Rules:** Mergify Merge Protections strictly enforces Conventional Commits format on the PR title.
- **Code & Governance Files:**
  - `CONTRIBUTING.md`
  - `prek` (`uv run prek run --all-files`) enforcing **Ruff** (lint + format) and **ty** (static type checker)
  - `Makefile` (`make validate`)
- **Required Local Verification Commands:**
  - `uv sync`
  - `uv run prek run --all-files` (or `make validate`)
  - `uv run pytest <targeted-test-file> -v`
- **CI / Bot & Review Quirks:**
  - `Run PR Fast Checks / lint-and-type`, `DCO`, `Mergify`, and `AI PR Triage` run automatically; `Run CI` (`ci-status`) and `Run Docs CI` (`docs-status`) wait for maintainer approval.
  - `AI PR Triage` applies `ai:ci-safe` and leaves an advisory first review (caught `O(n)` lookup -> fixed to `O(1)` in `ef3df69`). Fix algorithmic/correctness notes quickly, and resolve threads clearly.
  - **Double-Review Trigger:** Modifying reference ground-truth test files (`DOCLING_GEN_TEST_DATA=1 uv run pytest`) requires a **double maintainer review**. Avoid touching ground-truth fixtures when scoped unit tests suffice.
  - **Codecov Quirk:** `codecov[bot]` posts a comment showing a red cross whenever patch coverage is under 100% (e.g., `87.32%`), even though Docling's required `codecov/patch` status check (`target 80.00%`) actually **passed**. Once `Run CI` is approved and green, **do not push extra commits** for cosmetic coverage points or commit trailers (pushing resets CI approval).
