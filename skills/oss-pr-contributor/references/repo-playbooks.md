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
- **Surfacing Channels & Bump Window (`p50=0.24d` issue-linked vs `0.71d` standalone; 88% of merged external PRs link an issue):**
  - Always link a crisp reproduction issue (`Fixes #<id>`) in `## Relevant issues`; issue-linked external PRs represent 88% of external merges and merge ~3x faster at the median.
  - Because LiteLLM has 5,000+ open PRs, external PRs rarely get noticed without surfacing once checks/Veria are green.
  - Official Discord: `https://discord.gg/wuPM9dRgDw` (post in **`#oss-contributions`** — channel topic: *"Channel to discuss open source issues, features, and contributing."*; pattern: concise 2-line PR URL + summary + CI/CLA status; maintainers/bots react `:eyes:`/`:ty:` and open a dedicated `PR #<num>` thread) | Official Slack: `https://join.slack.com/t/litellmossslack/shared_invite/zt-3o7nkuyfr-p_kbNJj8taRfXGgQI1~YyA`
  - **Proactive push trigger:** Once `license/cla` and `Veria AI` are green (day 1+), share one concise link in LiteLLM Discord/Slack PR-review channel.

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
- **Surfacing Channels & Bump Window (`p50=7.2d`, `p75=48.5d`):**
  - Official Slack: **LF AI Foundation Slack** (`https://join.slack.com/t/lfaifoundation/shared_invite/zt-24yjiz9v7-IxkHxos4TBYf8WN_9E2R~g`, channel **`#docling-technical-discuss`** — note: the link on `docling.ai/community/#slack` is a dead CommunityInviter redirect; only two Docling channels exist: `#docling-technical-discuss` for PR reviews/dev and `#docling-announce`; pattern: short plain-prose PR link asking maintainers to review, no bot/template rules) | GitHub Discussions: `https://github.com/docling-project/docling/discussions`
  - **Proactive push trigger:** At **day 5–7** with 100% green CI and no human review, post one polite GitHub review bump and share a 2-line note in LF AI Slack `#docling-technical-discuss` so it does not drift into the 48-day tail.

---

## `pipecat-ai/pipecat`
*Verified from `CONTRIBUTING.md`, `AGENTS.md`, CI workflows, and branch `fix/flows-duplicate-function-names`.*

- **External Merge Health:** Fast review velocity (~0.9d typical turnaround); **Direct-PR** workflow with no issue-assignment gate for well-scoped bug fixes.
- **Legal Gate:** No separate CLA bot gate blocking initial PR creation; standard repo license terms apply.
- **Commit & PR Title Rules:** Clear, descriptive imperative summary; add a Towncrier-style changelog fragment `changelog/<PR>.fixed.md` (validated by `scripts/check-changelog-fragments.py`) once the PR number is assigned.
- **Local Governance Files:**
  - `CONTRIBUTING.md`
  - `AGENTS.md`
  - `.github/PULL_REQUEST_TEMPLATE.md`
  - `scripts/check-changelog-fragments.py`
- **Code & Typing Rules:**
  - Google-style docstrings across modules, classes, and public methods.
  - Explicit `encoding="utf-8"` on file opens (`PLW1514` enforced by Ruff).
  - Use Pipecat's managed async task helper `self.create_task()` rather than raw `asyncio.create_task()` inside frame processors and services.
  - Strict `pyright` static type checking on modified packages.
- **Required Local Verification Commands:**
  - `ruff format --check <changed-files>`
  - `ruff check <changed-files>`
  - `pyright <changed-files>`
  - `pytest -n 0 <targeted-test-file> -v`
  - `python scripts/check-changelog-fragments.py`
- **CI / Bot & Review Quirks:**
  - Because the changelog fragment filename requires the GitHub PR number (`changelog/<PR>.fixed.md`), open the PR, add `<PR>.fixed.md` in an immediate follow-up commit before maintainer review starts, and confirm `scripts/check-changelog-fragments.py` passes.
  - `coderabbitai` runs automatically on PRs and posts Merge Risk, Severity, and Security Architecture Review findings. Auto incremental reviews are disabled on Pipecat, so after pushing a follow-up fix comment `@coderabbitai review` if you want a fresh re-review (only before maintainer CI approval).
- **Surfacing Channels & Bump Window (`p50=1.5d–4.5d`, `p75=21.8d`):**
  - Official Discord: `https://discord.gg/pipecat`
  - **Proactive push trigger:** At **day 3–4** with green CodeRabbit + changelog fragment and no maintainer review, post a polite GitHub bump and share a 2-line link in Pipecat's Discord.

---

## `livekit/agents`
*Verified from `CONTRIBUTING.md`, `AGENTS.md`, `REVIEW.md`, `Makefile`, `.github/workflows/{ci,tests}.yml`, and PR `#9306` (`Fixes #9305`).*

- **External Merge Health:** 37% true external forks (`head.repo.fork == True`). Empirical audit (2026-12-18) shows issue-linked external PRs merge **41% faster at median**: `p50=2.92d` (n=77) vs `4.98d` (n=51) for standalone PRs. Always file a crisp reproduction issue first and link `Fixes #<id>` in the PR.
- **Legal Gate:** **CLA** via CLA Assistant on pull request creation (one-time per account).
- **Commit & PR Title Rules:** Conventional Commits (`fix(<area>): <lowercase imperative>`); **never edit `CHANGELOG.md`, `version.py`, or plugin version floors** (release automation manages them).
- **Local Governance Files:**
  - `CONTRIBUTING.md`, `AGENTS.md`, `REVIEW.md`
  - `Makefile`, `pyproject.toml`, and plugin `pyproject.toml` files under `livekit-plugins/`
  - `scripts/check_exception_logging.py` and `scripts/check_types.py`
- **Code & Typing Rules:**
  - Ruff (line length 100, target `py310`, rules `E, W, F, I, B, C4, UP, RUF006, RUF018`; `E501` ignored).
  - `scripts/check_exception_logging.py`: never interpolate exception text into log messages or non-`ATTR_LK_ERROR` extras; pass `exc_info=e`.
  - `REVIEW.md` log rules: constant message, values in `extra`, lowercase, no trailing period, do not log above `debug` in per-frame paths.
  - Every test module must declare `pytestmark = pytest.mark.unit` (or appropriate category); no network calls; keep each unit test well under 0.2s (mark timing-driven async tests `pytest.mark.virtual_time`). Add tests to the existing test module and name them after behavior, not the issue number.
  - `pdoc3`-compatible docstrings on new or updated public APIs.
- **Required Local Verification Commands:**
  - `ruff check <changed-files>` and `ruff format --check <changed-files>`
  - `python scripts/check_exception_logging.py`
  - `pytest <targeted-test-file> --unit -q` (pass `PYTHONPATH=livekit-plugins/<plugin>` if running from a lightweight `.venv`)
- **CI / Bot & Review Quirks:**
  - Keep core and plugin tests deterministic and offline (`api_key="sk-test"` / mock streams), and always `await stream.aclose()` / `await llm.aclose()` so no tasks or sessions leak.
- **Surfacing Channels & Bump Window (`p50=2.92d` issue-linked vs `4.98d` standalone):**
  - Official Slack: `https://livekit.io/join-slack` (`#agents` channel)
  - **Proactive push trigger:** At **day 5-6** with green CI and signed CLA, share a concise link in `#agents` on LiveKit Slack.

---

## `deepset-ai/haystack`
*Verified from `CONTRIBUTING.md`, `pyproject.toml` (Hatch), and `.github/workflows`.*

- **External Merge Health:** Very fast maintainer triage (~0.1-2d turnaround); **Direct-PR** allowed on unclaimed bugs, subject to a strict **max 1 open PR** limit for first-time contributors until their first PR is approved and merged.
- **Legal Gate:** **CLA** via `https://cla-assistant.io/deepset-ai/haystack`.
- **Commit & PR Title Rules:** Conventional Commits PR title (`fix: ...`, `feat: ...`, `test: ...`); user-facing fixes require a Reno release note under `releasenotes/notes/` generated with `hatch run release-note`.
- **Local Governance Files:**
  - `CONTRIBUTING.md`
  - `.github/PULL_REQUEST_TEMPLATE.md`
  - `pyproject.toml` (Hatch environments for unit tests, typing, formatting, and release notes)
- **Code & Typing Rules:**
  - Strict static typing validated through `hatch run test:types`.
  - Formatting and lint rules enforced via `hatch run fmt`.
  - Unit tests must run completely offline without external network or model downloads.
- **Required Local Verification Commands:**
  - `hatch run fmt`
  - `hatch run test:types`
  - `hatch run test:unit <targeted-test-file>`
  - `hatch run release-note` (when user-visible behavior changes)
- **CI / Bot & Review Quirks:**
  - Always read `.github/REJECTED_PULL_REQUESTS.md` and link a reproduction issue (`fixes #<id>`).
  - Reno release notes (`releasenotes/notes/<slug>-<16hex>.yaml`) must use ONLY the `fixes:` section (delete unused sections) and RST double-backticks.
  - Always skip issues labeled `handled internally`.
  - Respect the 1-open-PR cap for new external contributors so maintainers do not close queued submissions.
- **Surfacing Channels & Bump Window (`p50=5.2d`, `p75=7.5d`, `max=8.3d`):**
  - Official Discord: `https://discord.com/invite/xYvH6drSmA` | GitHub Discussions: `https://github.com/deepset-ai/haystack/discussions`
  - **Proactive push trigger:** Haystack maintainers reliably review within 5–8 days once CLA is signed. Only bump on GitHub / Discord if untouched after **day 6–7**.

---

## `langchain-ai/langgraph`
*Verified from `CONTRIBUTING.md`, library `pyproject.toml` / `Makefile`, and CI workflows.*

- **External Merge Health:** Fast turnaround (~0.2-3d) once triaged; operate as **Issue-First** (proactive bug discovery -> file crisp offline-repro issue -> open PR upon maintainer assignment or explicit go-ahead; on existing issues, verify zero reporter self-claims in the issue body).
- **Legal Gate:** Standard repository license / DCO or CLA check if prompted by GitHub bots on PR creation.
- **Commit & PR Title Rules:** Conventional Commits (`fix(langgraph): ...` or `fix(prebuilt): ...`).
- **Local Governance Files:**
  - `CONTRIBUTING.md`
  - `AGENTS.md` / `CLAUDE.md` (where present in workspace packages such as `libs/langgraph`, `libs/prebuilt`, `libs/checkpoint`)
  - Per-package `Makefile` and `pyproject.toml` managed via `uv`
- **Code & Typing Rules:**
  - Ruff lint, format, and import sorting (`ruff check --select I`, `ruff check`, `ruff format`).
  - Static type checking with `ty check --project libs/langgraph libs/langgraph/langgraph`.
  - Touch a single package per PR, do not modify `uv.lock` or `pyproject.toml`, and use single backticks rather than Sphinx double backticks in docstrings and comments.
  - Preserve sync and async execution parity (`invoke` / `ainvoke`, `stream` / `astream`) whenever touching graph execution or checkpointers.
- **Required Local Verification Commands:**
  - `uv sync --directory libs/langgraph --frozen --group dev`
  - `libs/langgraph/.venv/bin/ruff format libs/langgraph --diff`
  - `libs/langgraph/.venv/bin/ruff check libs/langgraph`
  - `libs/langgraph/.venv/bin/ruff check --select I libs/langgraph`
  - `libs/langgraph/.venv/bin/ty check --project libs/langgraph libs/langgraph/langgraph`
  - `NO_DOCKER=true TEST="<targeted-test-file> -k <test_name>" make test` (from `libs/langgraph`, or run `libs/langgraph/.venv/bin/pytest ...` directly)
- **CI / Bot & Review Quirks:**
  - Reporters in `langgraph` frequently note inside the opening issue description that they already have a branch or plan to submit a PR; always read the full issue body before claiming.

---

## `agno-agi/agno`
*Verified from `CONTRIBUTING.md`, `.github/PULL_REQUEST_TEMPLATE.md`, and `./scripts/`.*

- **External Merge Health:** Fast turnaround (~0.5-3d) on approved issues; strictly **Issue-First** because automation **auto-closes external PRs unless the linked issue carries the `ready` label**.
- **Legal Gate:** Repository contribution terms; PR automation enforces issue linkage and the `ready` label gate.
- **Commit & PR Title Rules:** Bracketed category prefix on PR titles, such as `[fix] <concise summary>`.
- **PR Template Path & Rules:**
  - `.github/PULL_REQUEST_TEMPLATE.md`: **Keep all PR template sections intact** (do not delete headings; fill every section concisely with plain prose and exact test output).
- **Local Governance Files:**
  - `CONTRIBUTING.md`
  - `.github/PULL_REQUEST_TEMPLATE.md`
  - `./scripts/format.sh` and `./scripts/validate.sh`
- **Required Local Verification Commands:**
  - `./scripts/format.sh`
  - `./scripts/validate.sh`
  - `pytest <targeted-test-file> -v`
- **CI / Bot & Review Quirks:**
  - Never open a speculative PR without a linked issue labeled `ready`. File a minimal offline-repro bug report first, log it in `target-repos.md`, and open the PR immediately once maintainers apply `ready`.

---

## `huggingface/smolagents`
*Verified from `CONTRIBUTING.md`, `pyproject.toml`, and `.github/workflows`.*

- **External Merge Health:** Responsive maintainer reviews (~1-4d turnaround); **Issue-First / assignment gate** (file a concise standard-library offline reproduction issue first, request assignment, and open the PR once assigned or invited).
- **Legal Gate:** Standard Apache-2.0 contribution terms (no separate external CLA portal).
- **Commit & PR Title Rules:** Clear imperative summary referencing the linked issue (`Fixes #<id>` in the PR description).
- **Local Governance Files:**
  - `CONTRIBUTING.md`
  - `pyproject.toml`
  - `.github/workflows/`
- **Code & Typing Rules:**
  - Ruff formatting and lint checks (`ruff check`, `ruff format --check`).
  - Keep core agent, executor, and tool-parsing tests deterministic and offline using standard-library fixtures and mock models rather than live Hub calls.
- **Required Local Verification Commands:**
  - `ruff format --check <changed-files>`
  - `ruff check <changed-files>`
  - `pytest <targeted-test-file> -v`
- **CI / Bot & Review Quirks:**
  - Maintainers strongly prefer minimal, dependency-free reproductions demonstrating a concrete failure in code execution, sandboxing, tool serialization, or memory steps before approving a PR slot.

---

## `UKGovernmentBEIS/inspect_ai`
*Verified from `CONTRIBUTING.md`, GitHub external-fork audit (81% external forks, ~3.9d median), and live issue triage.*

- **External Merge Health:** Very high true external-fork merge rate (81% of recently merged PRs from external forks, ~3.9d median turnaround).
- **Legal Gate:** Standard MIT contribution terms (no external CLA portal).
- **Commit & PR Title Rules:** Clear descriptive summary linking `Fixes #<id>` in the PR body.
- **Code & Typing Rules:**
  - Ruff lint/format and mypy/pyright static typing per `pyproject.toml`.
  - Offline, deterministic pytest unit tests (mock HTTP or closed local ports rather than live provider keys).
- **CI / Bot & Review Quirks:**
  - `AGENTS.md` enforces a `qualified.yml` allowlist (strictly Issue-First for external contributors) and **explicitly forbids agent code audits to file bugs** (findings get auto-deferred). Only claim newly `accepted` issues (0 PRs, 0 claims) or file bugs hit in real usage.

---

## `confident-ai/deepeval`
*Verified from `CONTRIBUTING.md`, `pyproject.toml`, `.github/workflows/` (`black.yml`, `pr-title-check.yml`, `test_core.yml`), and external-fork audit (92% external forks, ~7.5d median).*

- **External Merge Health:** Heavily external-contributor-driven (92% true external forks); empirical audit (2026-12-18) shows standalone external PRs merge at **`p50=0.31d` (~7.5h, n=32)** vs `2.70d` (n=9) for issue-linked PRs. Go straight to a crisp **Direct-PR** (no extra issue needed).
- **Legal Gate:** Standard Apache-2.0 contribution terms (no CLA/DCO bot gate).
- **Commit & PR Title Rules:** Conventional Commits strictly enforced by `pr-title-check.yml` (`feat|fix|docs|refactor|chore|test|perf|ci|build`, e.g., `fix(metrics): ...`).
- **Code & Typing Rules:**
  - Formatting enforced by `black==25.12.0` (`black --check --verbose .` in `black.yml`).
  - Keep unit tests deterministic and offline under `tests/test_core/` or `tests/test_metrics/` with `DEEPEVAL_TELEMETRY_OPT_OUT=1` (and dummy `OPENAI_API_KEY=x` if a metric initializes a default model client).
- **CI / Bot & Review Quirks:**
  - Very busy PR queue (60+ open PRs at a time); run thorough `gh pr list --state all` de-duplication before investing in any bug fix.

---

## `lancedb/lancedb`
*Verified from `CONTRIBUTING.md`, `AGENTS.md`, `REVIEW.md`, `.github/workflows/{dev,python}.yml`, and PR `#6234` (`Fixes #6233`).*

- **External Merge Health:** 90% true external forks (26/29 merged PRs); very fast review velocity (`p50=0.027d` issue-linked vs `0.036d` standalone). Filing a short crisp issue first and linking `Fixes #<id>` is both polite per `CONTRIBUTING.md` and slightly faster.
- **Legal Gate:** Standard Apache-2.0 contribution terms (no CLA/DCO bot gate).
- **Commit & PR Title Rules:** Conventional Commits strictly enforced by `.github/workflows/dev.yml` for semantic-release (e.g., `fix(python): ...`); PR title + body become the squash merge commit message. Never use "local"/"remote" table wording in user-facing text (use "Embedded"/"Enterprise" per `AGENTS.md`).
- **Code & Typing Rules:**
  - CI pins `ruff==0.9.9` (`ruff format --check .` and `ruff check .` with rules `F, E, W, G, PERF`).
  - Every bug fix requires unit tests ("We do not merge code without tests"), plus doctests (`pytest --doctest-modules python/lancedb`).
  - Pure-Python fixes under `python/python/lancedb/` can be verified offline without compiling multi-GB Rust crates by overlaying the repo's `python/python/lancedb/` onto a scratch venv with the matching pre-release `lancedb` wheel's `_lancedb.abi3.so`.
