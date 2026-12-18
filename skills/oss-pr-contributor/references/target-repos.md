# High-Value AI Engineering Target Repositories

Curated 8-repository roster for the Daily AI Engineering OSS Loop, balanced across core AI pillars, contribution gates (6 Direct-PR and 2 Issue-First), and verified true external-fork (`head.repo.fork == True`) review turnaround speeds.

---

## 1. The 8-Repo AI Engineering Roster

| # | Repository | AI Pillar | Contribution Gate | True External Fork % & Median | Current Status |
|---|---|---|---|---|---|
| 1 | `BerriAI/litellm` | LLM Gateway & Routing | Direct-PR (CLA) | Merged via channel surfacing (~3d) | Merged PR #58123; Approved PR #59476 (`mubashir-berriai`, CI/merge queued) |
| 2 | `docling-project/docling` | Document AI & RAG Prep | Direct-PR (DCO `-s`) | 77% external forks, ~7.0d | Open PR #5909 (28/28 CI green) |
| 3 | `pipecat-ai/pipecat` | Voice & Multimodal AI Agents | Direct-PR (changelog fragment) | 30% external forks, ~4.5d | Open PR #7453 (`ad9f9ab`, CodeRabbit clean) |
| 4 | `livekit/agents` | Realtime AI Agents | Direct-PR (CLA; log issue first, 41% faster merge) | 37% external forks, 2.92d issue-linked vs 4.98d standalone | Open PR #9306 (`Fixes #9305`; CLA pending) |
| 5 | `deepset-ai/haystack` | RAG & AI Pipelines | Direct-PR (CLA + release note; max 1 open PR until first merge) | 26% external forks, ~2.9d | Open PR #14318 (fixes #14317) |
| 6 | `UKGovernmentBEIS/inspect_ai` | AI Safety & Evaluation (UK AISI) | Issue-First (`qualified.yml` + `accepted` issues only; no agent code-audit filings) | 81% external forks, ~3.9d | Watch for newly `accepted` issues |
| 7 | `confident-ai/deepeval` | LLM Evaluation Framework | Direct-PR (standalone p50=0.31d) | 92% external forks, 0.31d standalone | Open PR #4189 (`8c1754b`) |
| 8 | `lancedb/lancedb` | AI Vector DB (Rust + Python) | Direct-PR / short issue first (p50=0.027d) | 90% external forks (26/29), ~40m median | Open PR #6234 (`Fixes #6233`, `555a76f`) |

*(Backup Issue-First repo: `huggingface/smolagents` — bot auto-closes first-time contributor PRs without a maintainer-assigned issue; monitor for assigned slots. Dropped from daily rotation on 2026-12-15 after true-fork audit: `langchain-ai/langgraph` 0/18 external forks and `agno-agi/agno` 0/14 external forks; `langgraph#10193` stays tracked passively below.)*

---

## 2. Rotation & Cadence Rules

1. **Target Pace (~1 Merge/Day):** Maintain steady, high-signal throughput across the portfolio rather than bursting low-context patches into one repository.
2. **Check Pending Proactive Issues First:** At the start of every session, check the **Pending Proactive Issues Tracker** below before hunting for new bugs. Any filed issue that has been assigned or labeled `ready` takes top priority for immediate implementation and PR submission.
3. **Rotate Across Pillars and Repos:** Cycle through the 8 repositories so no single maintainer team gets spammed and contributions span gateways, document ingestion, voice/realtime agents, RAG pipelines, and agent orchestration.
4. **Respect Per-Repo Open-PR Caps:** Never exceed repository concurrency rules. In particular, `deepset-ai/haystack` enforces a strict maximum of 1 open PR for first-time contributors until their first PR is approved and merged, and `docling-project/docling` or other active repos should generally hold at 1 open PR unless maintainers invite follow-up work.
5. **Pair Direct-PR and Issue-First Work:** While Direct-PR submissions are waiting on review or CI approval, file crisp proactive bug reports on Issue-First repositories (`UKGovernmentBEIS/inspect_ai` and `huggingface/smolagents`) so cleared issues enter the pipeline continuously.

---

## 3. Pending Proactive Issues Tracker

Check this table first in Phase 1 Step 0 (`gh issue view <num> --repo <owner>/<repo>`). Once the required gate is met, move straight to branch verification and PR submission.

| Repo | Issue # | Filed Date | Gate Needed (`assigned` / `ready`) | Status | Notes |
|---|---|---|---|---|---|
| `langchain-ai/langgraph` | #10193 | 2026-12-15 | `assigned` | Open (awaiting triage) | `StreamMessagesHandler._find_and_emit_messages` drops new messages inside `Overwrite`; fix ready in `libs/langgraph/langgraph/pregel/_messages.py` via `_get_overwrite` |

---

## 4. Active & Merged PRs Tracker

Update this table after every branch preparation, PR submission, CI milestone, review turn, or merge.

| Repo | PR / Branch | Gate / Legal | Status | Notes |
|---|---|---|---|---|
| `BerriAI/litellm` | PR #58123 | CLA signed | Merged | `fix(mcp): reject missing OAuth state cookie before decrypting handle` |
| `BerriAI/litellm` | PR #59476 | CLA signed | Approved by `mubashir-berriai` (CI/merge queued) | `fix(proxy): extract snake_case function_declarations for generateContent tool allowlist` (`Fixes #59558`; fixed `:streamGenerateContent` in `10a6131`; Veria AI + Bugbot + Aria clean) |
| `docling-project/docling` | PR #5909 | DCO `-s` verified | Open (28/28 CI green; bumped 2026-12-18) | `fix(ods): keep cell comments out of cell text and emit them in NOTES`; holding under Post-CI-Approval Freeze Rule |
| `pipecat-ai/pipecat` | PR #7453 | `changelog/7453.fixed.md` added | Open (`ad9f9ab`) | `flows: reject duplicate function names in FlowManager._set_node` (256 flows tests green; addressed CodeRabbit pre-actions ordering finding) |
| `deepset-ai/haystack` | PR #14318 | CLA signed + Reno note | Open (2 positive community reviews; `davidsbatista` assigned on `#14317`) | `fix: remove dangling carriage return in DocumentCleaner remove_empty_lines for CRLF text` (`fixes #14317`; replied to reviewers 2026-12-18) |
| `livekit/agents` | PR #9306 | CLA signed | Open (12/12 CI green, Devin clean, `9c93d85`) | `fix(openai): let per-call extra_kwargs override LLM options in chat()` (`Fixes #9305`; fixed `store=False` HTTP chaining in `9c93d85`) |
| `confident-ai/deepeval` | PR #4189 | None (Apache-2.0) | Open (`8c1754b`) | `fix(metrics): let TranscriptionAccuracyMetric be copied so evaluate() can run it` (72/72 target + 304/304 eval tests green, `black==25.12.0` clean) |
| `lancedb/lancedb` | PR #6234 | None (Apache-2.0) | Open (`555a76f`, `Fixes #6233`) | `fix(python): cache embedding models per instance so alternating models are not reloaded` (37/37 tests + doctest green, `ruff==0.9.9` clean) |
