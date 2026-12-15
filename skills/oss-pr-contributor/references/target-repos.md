# High-Value AI Engineering Target Repositories

Curated 8-repository roster for the Daily AI Engineering OSS Loop, balanced across core AI pillars, contribution gates (5 Direct-PR and 3 Issue-First), and review turnaround speeds (fast sub-day merges mixed with 1-7 day review cycles).

---

## 1. The 8-Repo AI Engineering Roster

| # | Repository | AI Pillar | Contribution Gate | Typical Turnaround | Current Status |
|---|---|---|---|---|---|
| 1 | `BerriAI/litellm` | LLM Gateway & Routing | Direct-PR (CLA) | ~1-3d | Merged PR #58123 |
| 2 | `docling-project/docling` | Document AI & RAG Prep | Direct-PR (DCO `-s`) | 1-7d | Open PR #5909 (28/28 CI green) |
| 3 | `pipecat-ai/pipecat` | Voice & Multimodal AI Agents | Direct-PR (changelog fragment) | ~0.9d | Open PR #7453 (2/2 checks green) |
| 4 | `livekit/agents` | Realtime AI Agents | Direct-PR (CLA) | ~3.5d | Queued |
| 5 | `deepset-ai/haystack` | RAG & AI Pipelines | Direct-PR (CLA + release note; max 1 open PR until first merge) | ~0.1-2d | Queued |
| 6 | `langchain-ai/langgraph` | Agent State-Graph Orchestration | Issue-First (proactive discovery -> file issue -> PR on assignment) | ~0.2-3d | Issue #10193 filed (awaiting assignment) |
| 7 | `agno-agi/agno` | Multi-Agent Framework | Issue-First (proactive discovery -> file issue -> PR once labeled `ready`) | ~0.5-3d | Queued |
| 8 | `huggingface/smolagents` | Hugging Face Code Agents | Issue-First (proactive discovery -> file issue -> PR on assignment) | ~1-4d | Queued |

---

## 2. Rotation & Cadence Rules

1. **Target Pace (~1 Merge/Day):** Maintain steady, high-signal throughput across the portfolio rather than bursting low-context patches into one repository.
2. **Check Pending Proactive Issues First:** At the start of every session, check the **Pending Proactive Issues Tracker** below before hunting for new bugs. Any filed issue that has been assigned or labeled `ready` takes top priority for immediate implementation and PR submission.
3. **Rotate Across Pillars and Repos:** Cycle through the 8 repositories so no single maintainer team gets spammed and contributions span gateways, document ingestion, voice/realtime agents, RAG pipelines, and agent orchestration.
4. **Respect Per-Repo Open-PR Caps:** Never exceed repository concurrency rules. In particular, `deepset-ai/haystack` enforces a strict maximum of 1 open PR for first-time contributors until their first PR is approved and merged, and `docling-project/docling` or other active repos should generally hold at 1 open PR unless maintainers invite follow-up work.
5. **Pair Direct-PR and Issue-First Work:** While Direct-PR submissions are waiting on review or CI approval, file crisp proactive bug reports on Issue-First repositories (`langchain-ai/langgraph`, `agno-agi/agno`, and `huggingface/smolagents`) so cleared issues enter the pipeline continuously.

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
| `docling-project/docling` | PR #5909 | DCO `-s` verified | Open (28/28 CI green) | `fix(ods): keep cell comments out of cell text and emit them in NOTES`; holding under Post-CI-Approval Freeze Rule |
| `pipecat-ai/pipecat` | PR #7453 | `changelog/7453.fixed.md` added | Open (2/2 checks green) | `flows: reject duplicate function names in FlowManager._set_node` (CodeRabbit Minimal Merge Risk, Medium Severity) |
