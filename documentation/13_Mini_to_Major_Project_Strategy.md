# 13 — Mini-to-Major Project Strategy

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Strategy only. Describes how the 12-week mini project becomes a major project without rewriting the core or over-scoping either.
> **Related:** [01_Project_Vision.md](./01_Project_Vision.md) · [02_Existing_Solutions_and_Research.md](./02_Existing_Solutions_and_Research.md) · [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md) · [12_Development_Roadmap.md](./12_Development_Roadmap.md)

---

## 1. The core strategic decision

The proposal's ambition (nine "agents", LLM planning, RAG, entity resolution, MCP connectors, production stack) is larger than one 12-week mini project can deliver well. The strategy is therefore:

> **Mini project = one complete, safe, measured vertical slice. Major project = widen the slice along research-relevant axes, never replace its foundation.**

```mermaid
flowchart LR
    subgraph Mini["Mini project (Phase 1, 12 weeks; ~148 h build within 180–240 h)"]
        M1["CSV/TSV/XLSX multi-file ingestion (raw-first Parquet)"] --> M2["Deterministic profiling + 8 core detectors"]
        M2 --> M3["Structured objective + deterministic task engine"]
        M3 --> M4["Basic schema candidates (separate decisions)"]
        M4 --> M5["Typed recommendations + risk + five ordinal labels"]
        M5 --> M6["Review-all approval centre (no auto-approval)"]
        M6 --> M7["Safe execution on working copy → pending_validation candidate"]
        M7 --> M8["Independent runtime validation → atomic active switch / rejection"]
        M8 --> M9["Reports + active-only exports + offline per-dataset evaluation"]
    end
    subgraph Major["Major project (Phases 2–4)"]
        D1["Full weighted schema matching + evaluation"]
        D2["Entity resolution + review + Splink option"]
        D3["Cross-file ops + reusable recipes"]
        D4["Optional five bounded LLM tasks + RAG with citations"]
        D5["MCP read-only connectors"]
        D6["Postgres / S3 / Redis / monitoring"]
        D7["Research studies: calibration, user effort, policy evaluation, ML utility"]
    end
    M1 -.->|"same contracts, additive"| D1
    M2 -.-> D2
    M6 -.-> D3
    M9 -.-> D4
    M9 -.-> D7
```

**Why this order works:**

1. The **hard, defensible part** of the project is not "calling an LLM" — it is making repairs **safe, explainable, reversible and measurable** (typed operations, review-all approval enforcement, independent pre-activation validation with scope/distribution guards, offline false-repair rate). That is buildable, testable and demonstrates AI/DS competence without LLM dependency.
2. Everything in Phases 2–4 attaches to interfaces Phase 1 already defines: `relationships` table (basic matcher now, full scorer later), `issues` taxonomy (8 core types of the 15-type taxonomy now, remaining 7 later), `plan_operations` + operation registry (cross-file ops, `impute_model` later), `rules` table (RAG-fed evidence), `artifacts` (reports), canonical `jobs` queue (scale-out). **No redesign is required.**
3. Research contributions in Phases 2–3 (matching/ER evaluation, calibration, approval policy analysis after labelled evaluation, recipe reuse, guarded task correctness) sit on top of a working system, so results are credible and reproducible.
4. **No raw cell values or sample rows are sent to any LLM (external or local)**: Phase 1 defines the value-free context-card contract with `Disabled`/`Mock` providers so Phase 3 can be added without changing the privacy model.
5. **Validation happens before publication**: Phase 1 ships the `pending_validation` → independent validation → atomic `active` switch (or `rejected_validation`/`failed`, prior active unchanged) contract, which later phases extend rather than replace.

---

## 2. What the mini project must include (non-negotiables)

A mini project that omits any of these is weak either technically or in safety; they are cheap relative to their value.

| # | Must-have | Why it belongs in the mini project | Phase 1 reference |
|---|---|---|---|
| 1 | Full-stack upload → report workflow | A working web application, not notebooks (proposal requirement) | P1-F01…F20 (F18 stub, F20 optional) |
| 2 | Immutable originals + raw-first Parquet versions + candidate/active lifecycle | Guarantees "no silent data loss"; only validated `active` versions exportable; enables rollback and reproducibility | B3, B4, E2 |
| 3 | Deterministic detector baseline (8 well-tested core detectors of the 15-type taxonomy; remaining 7 Phase 2) | Credible issue detection without LLM hype | C2, C3 |
| 4 | Typed, closed operation registry (11 Phase 1 single-dataset ops; `fill_missing` only constant/dictionary from confirmed rules, never identifiers/dates) | The safety core; no arbitrary code; no arbitrary user regex | D3, C3 |
| 5 | Risk + five uniform confidence labels on every recommendation | Makes the approval model meaningful and measurable | D5, C4 |
| 6 | Server-enforced **review-all** approval centre with previews and explicit execution selection | The "human-in-the-loop" claim must be enforced by backend, not UI; no auto-approval in MVP | D4, D7, F5 |
| 7 | Independent **pre-activation runtime validation** with scope/regression guards and export gating (clearly separated from offline FRR metrics) | The strongest differentiator vs ordinary cleaning tools | E1, E2 |
| 8 | Reports/exports (active versions only) incl. change log and recipe | Deliverables users can inspect and reproduce | E3, E4 |
| 9 | Basic schema candidates across files with separate relationship decisions | Proves multi-file scope starts in the mini project without claiming full cross-file integration | C4, F4 |
| 10 | Automated tests incl. negative/security, encoding/BOM/UTF-16/CP1252, Excel policy, parser isolation, Windows file handling, determinism, rollback | Evidence for claims | G1, G4, G5 |
| 11 | Evaluation harness on controlled synthetic bundle + domain bundle **per-dataset tasks**, reporting **offline false-repair rate** and per-dataset task-answer correctness | Converts the project from "we built an app" to "we evaluated a safety property" | G2, G3, G6 |

The LLM adapter **interface** (with `Disabled`/`Mock` + value-free context-card contract) is included so Phase 3 is additive; a real provider is **not** required for the mini project. Phase 1 additionally fixes a realistic effort budget: **~148 h build across tasks A 20 / B 19 / C 18 / D 28 / E 21 / F 20 / G 22 h, plus 32–92 h contingency within the 180–240 h available (12 weeks × 15–20 h/week)**.

---

## 3. What is deliberately deferred from the mini project

| Deferred item | Why defer | Where it goes | What Phase 1 builds instead (so the deferral is cheap) |
|---|---|---|---|
| Full schema matching (full weighted multi-signal scorer, distribution features, UI review breakdown) | Needs multiple realistic related files and careful evaluation; time sink if rushed | Phase 2 | Basic explainable matcher (name similarity, type compatibility, value-overlap/containment heuristic) + `relationships` table + separate decision endpoint |
| Entity resolution + cluster review UI | Highest false-merge risk and largest UI/algorithm effort; requires labelled pairs | Phase 2 | Exact duplicate rows + "possible duplicates" evidence only; taxonomy ready (`duplicate_entities`) |
| Cross-file execution (`join_lookup`, `align_and_concat`, merge) | Needs multi-dataset working copies; adds execution risk | Phase 2 | Single-dataset execution; D4 evaluation uses **per-dataset tasks** in Phase 1, integrated cross-file task-answer correctness is a Phase 2 evaluation |
| Remaining 7 issue detectors (`invalid_range`, `schema_violation`, `unit_inconsistency`, `referential_integrity`, `record_conflict`, `functional_dependency_violation`, `duplicate_entities`) | Need cross-file/unit/schema context or more tuning | Phase 2 | 8 well-tested core detectors only; no inflated detector-count claim |
| Reusable recipes (apply/version/compatibility) | Only valuable after plans are proven on more than one run | Phase 2 | Recipe **export** (JSON + Python text) from the approved plan |
| Auto-approval / selective approval policy | No labelled calibration in MVP; review-all is safer and simpler; evaluating policy requires labelled data | Phase 2/3 evaluation only after labelled calibration (never shipped in Phase 1) | Fixed review-all, server-side enforcement, explicit selected operation ids; approval policies simulated only in offline evaluation |
| Real LLM providers / LLM planner / LLM objective parsing | Not needed to prove the core; cost/privacy/uncertainty; Phase 1 uses structured form + limited templates | Phase 3 | Adapter interface + `Disabled`/`Mock` + value-free context-card skeleton (no raw values/sample rows to any LLM) |
| RAG / knowledge base | Structured `rules` cover the deterministic case; RAG must first be justified against rules-only baseline | Phase 3 | `rules` table + citations in evidence refs |
| `impute_model` (ML imputation) and `mean`/`median`/`mode` fill strategies | High risk of false repairs; needs distribution guards proven first; Phase 1 `fill_missing` only constant/dictionary from confirmed rules | Phase 3 (`impute_model`) / Phase 2 (`mean`/`median`/`mode` only after evaluation) | `fill_missing` with `constant`/`dictionary` values only, flagged with indicator column; never identifiers/keys/dates |
| LangGraph / "agents" | Workflow is linear with one pause; DB state machine is cleaner | Phase 3 decision point | DB-backed run state machine + canonical jobs queue |
| MCP connectors | External integrations are not needed for a complete local product | Phase 4 | Upload pipeline + `source_files` provenance model |
| PostgreSQL, S3, Redis, multi-worker | Single-user MVP works on SQLite + local storage + one worker | Phase 4 (or late Phase 2 for Postgres if multi-user testing starts) | Adapter interfaces (`BlobStore`, `JobQueue`, SQLAlchemy) and dual-dialect-clean SQL |
| Monitoring/scheduled runs | No production operators in the mini project | Phase 4 | Run history, events, audit log, health endpoint |
| User study / downstream ML utility | Needs a stable product first | Phase 2–4 | Harness with programmatic reviewer simulation under review-all |

**About schema matching in Phase 1:** the Phase 1 plan includes only a *basic* matcher (normalised name similarity, type compatibility, value-overlap/containment heuristic on key-like columns) plus separate human confirm/reject/edit relationship decisions. It is intentionally small and is not claimed to have the accuracy of the Phase 2 full weighted scorer, but it must exist so the multi-file story and the `relationships` contract are real by M1. The full multi-signal scorer and its evaluation are Phase 2 (RQ2).

---

## 4. What the major project adds (and why each item earns its place)

| Major addition | Phase | Research / engineering value | Evaluation evidence required | Risk if skipped or rushed |
|---|---|---|---|---|
| **Full schema matching + review UI** | 2 | Feature-based explainable matcher; RQ2; Valentine benchmark | Schema P/R/F1, candidate recall@k, calibrations | Wrong joins silently corrupt integrated data |
| **Entity resolution with blocking, comparators, clusters, optional Splink; hard-negative evaluation** | 2 | RQ3; false-merge measurement; realistic record linkage | Pairwise P/R/F1, false-merge rate, B-cubed, pair completeness | False merges are the most damaging error class |
| **Cross-file operations** (`join_lookup`, `align_and_concat`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`) | 2 | End-to-end multi-file preparation (the actual gap vs single-table tools) | Task-answer correctness on integrated D4; harmful-plan blocking for cross-file ops | System remains a per-file cleaner |
| **Reusable recipes** (schema signature, compatibility check, drift warnings, apply) | 2 | RQ6; guarded reusable programs (cf. TabClean); practical monthly-batch story | Repeat-run time/LLM cost; identical output checksum on compatible schema; incompatible-schema rejection | "One-off demo" criticism |
| **LLM planner / objective parser / semantic matching signals / narrative** | 3 | Tests whether bounded LLM adds measurable value (A7); honest AI contribution | Per-task comparison vs deterministic fallback with pre-declared margins | Paying cost/privacy for no gain |
| **RAG knowledge base with citations** | 3 | RQ4; hybrid lexical+embedding retrieval over SOPs/data dictionaries feeding **structured** rules | Unsupported-repair rate and repair precision vs rules-only (A1); citation verification rate | Over-engineering if structured rules suffice |
| **MCP read-only connectors + controlled export** | 4 | Real-world data access without unsafe write-back | Connector scope tests, audit, sampling limits | Isolated toy feel; but only after core is solid |
| **Calibration studies** (confidence labels ↔ empirical correctness) | 2–3 | Turns heuristic "confidence labels" into calibrated evidence grades; publishable | Reliability diagrams, Brier/ECE per label, per task | Labels remain arbitrary UI text |
| **User-effort study (n ≥ 5)** | 2 | RQ7; measures approvals, time-to-decision, trust and error detection by real users | Task completion time, approval accuracy, SUS-style usability, false-merge caught | Human-in-the-loop claim untested |
| **Downstream ML utility study** | 3–4 | Connects cleaning to model performance (ActiveClean-style thinking) | Model metric on cleaned vs uncleaned vs ground-truth data; size of data loss from over-cleaning | Project judged as pure data entry hygiene |
| **Multi-worker / Postgres / object storage / monitoring** | 4 | Production-readiness and concurrency correctness | Parity/concurrency tests, failover, load test | "Student prototype only" criticism (acceptable if honestly scoped at mini level) |

**Do not add** (low value for this project, high cost): general BI/charting, notebook environment, streaming ingestion, drag-and-drop pipeline builder, support for 20 file formats, fine-tuning an LLM, building a custom vector database, microservices/Kubernetes in Phase 1–2, a custom agent framework, a mobile app.

---

## 5. Where the strongest technical depth and research potential lie

Prioritise depth in the following order when time is limited (for thesis quality, not feature count):

1. **Safety under uncertainty: false-repair rate + task-level correctness.** Most cleaning papers report detection/repair accuracy on single tables; a multi-file workflow evaluated simultaneously on *did the requested answer come out right* and *how much valid data was damaged* is concrete, measurable and useful. Depth levers: controlled corruption with exact labels, naturally occurring errors (CleanBench/Raha), cluster-bootstrap CIs, per-error-type strata, harmful-plan injection.
2. **Approval-policy effectiveness (RQ7, Phase 2/3 only).** Phase 1 ships **review-all only** (every operation requires explicit human approval; no auto-approval setting, state or path). Once labelled calibration exists in Phase 2, treat approval as a *candidate policy* to be studied offline and through the user study: (confidence label × risk level × operation class × dataset) → recommend / require approval / never auto. Simulated policies and real reviewer data can then test whether auto-approving `rule_confirmed` low-risk ops would save effort without increasing false repairs; any auto-approval remains out of the product until that evidence exists. Questions: what is the minimal review effort that keeps destructive false repairs at zero? Does auto-approving `rule_confirmed` low-risk ops save effort without harm?
3. **Calibration of matching/ER confidence scores into evidence labels.** Schema and entity candidates are scored numerically; turning scores into labels (`strong_evidence`/`candidate`/`speculative`) that mean the same thing across datasets is an under-addressed practical problem; evaluate with reliability diagrams on Valentine/ER pairs and D4.
4. **Guarded reusable recipes.** Recipes as *cleaning programs with schema signatures, preconditions, acceptance checks and drift warnings*; measure reuse safety, not just reuse convenience (A6). Related to TabClean's guarded programs but integrated in a human-approved workflow.
5. **Task-level validation with regression guards.** Measuring validation's detection of harmful transformations and its false-block rate; the specific check catalogue and threshold choices can be reported as an empirical study on the harmful-plan suite.
6. **Bounded LLM contribution (Phase 3).** An honest ablation-driven answer to "where does an LLM actually help in a data-cleaning workflow?" (objective parsing? plan suggestion? semantic matching?) with cost/latency/privacy trade-offs — valuable negative or positive results.

**Thesis-ready research narrative:** *"We built a deterministic, validation-first data-preparation workflow with typed operations, strict review-all human approval and independent pre-activation validation; we evaluated it on controlled and natural error benchmarks against rule-based and LLM baselines on detection, offline false-repair rate and per-dataset task-answer correctness; we then extended it with full schema matching, entity resolution, reusable recipes, cross-file operations and optional knowledge-grounded LLM assistance, measuring each addition through ablations (and studying approval policies only once labelled calibration evidence exists)."* This narrative is honest about related work (CleanAgent, AutoDCWorkflow, TR-Agent, Cocoon, TabClean, UniClean, etc. — see [02](./02_Existing_Solutions_and_Research.md); full texts and benchmark licences must be verified before final claims) and does not claim first-of-kind agentic cleaning.

---

## 6. Anti-overcomplexity rules

Written as rules to be enforced in PR reviews and supervisor meetings.

| # | Rule | Rationale |
|---|---|---|
| R1 | **No "9 agents".** The system has deterministic services plus **five bounded LLM tasks** across three functional areas (`parse_objective`, `suggest_plan`, `semantic_column_match`, `suggest_rules`, `explain_summary`), added Phase 3 after Phase 1 works. | Agent theatre adds failure modes and obscures accountability; [05](./05_AI_and_Agent_Architecture.md) explains the evaluation of each proposed task. |
| R2 | **One backend app + one worker.** No microservices, no Kubernetes in Phases 1–2; containers only as packaging (optional late Phase 1). | No independent scaling need; debugging and deployment cost dominate. |
| R3 | **No vector database until retrieval is evaluated.** Structured `rules` first; Phase 3 starts with SQLite FTS5 (+ embedding rows in the existing DB); a dedicated vector DB/`pgvector` only if corpus size/recall tests demand it. | Knowledge is small and structured; RAG must prove value (A1). |
| R4 | **No arbitrary code execution — ever.** Closed operation registry; recipes export code as text, never execute it. | Safety core; keeps LLM outputs as data only. |
| R5 | **The product must work with the LLM disabled**, and CI runs the full functional suite with LLM disabled + mock. | Guarantees AI is an optional layer, not the foundation. |
| R6 | **Every later-phase feature ships behind a flag/additive contract** and cannot break Phase 1 tests. | Protects the deliverable from research experiments. |
| R7 | **No benchmark or metric claim without a harness run** (commit SHA + dataset hash recorded). | Prevents unsupported accuracy/time-saving claims. |
| R8 | **No new file format, detector, operation or connector unless the evaluation plan says what it is tested against.** | Feature list growth is the main student-project failure mode. |
| R9 | **Time-box experiments** (e.g., LangGraph spike ≤ 3 days, Splink integration ≤ 5 days, local LLM eval ≤ 3 days). Decide by pre-declared criteria; keep or drop. | Avoids sunk-cost rabbit holes. |
| R10 | **Default conservative policy (review-all in Phase 1):** anything uncertain is flagged and requires approval; never auto-merge, auto-delete, auto-impute identifiers/dates, or auto-convert units; no auto-approval exists in the MVP. | Safety is the product. |
| R11 | **A single source of truth for scope is this documentation set.** Changes go through an ADR edit, not a side conversation. | Prevents contradictions and mid-semester scope drift. |
| R12 | **Cut from the bottom, not the middle.** When time runs short, cut polish and optional integration (Playwright depth, Docker Compose, UI refinements), never the safety invariants or the evaluation harness. | Preserves the core value proposition. |

---

## 7. Changes from the original proposal and why (transparent reconciliation)

| Proposal element | What this blueprint does | Reason |
|---|---|---|
| Nine specialized agents (profiling, detection, matching, ER, recommendation, cleaning, validation, reporting, orchestrator) | Keeps all nine **responsibilities**, but implements eight as deterministic services and one bounded optional LLM Planner + narrative in Phase 3 (see [05](./05_AI_and_Agent_Architecture.md)) | Profiling, validation, execution and orchestration must be deterministic and testable; LLM is a bounded assistant |
| "Autonomous" cleaning | **Bounded autonomy after review:** Phase 1 is **review-all** — every operation needs explicit human approval, no auto-approval exists. Any selective/auto-approval policy is Phase 2/3 research evaluated only on labelled calibration data; even then never auto for deletes/merges/identifier or date imputation/unit conversion/ambiguous dates | Resolves the autonomy-vs-human-approval contradiction without shipping uncalibrated autonomy (ADR-015, ADR-021) |
| LangGraph agent orchestration | Not in MVP; explicit DB state machine; revisit Phase 3 with stated triggers | Workflow is linear with one pause; simpler to test/replay |
| RAG over data dictionaries/business rules | Structured `rules` table in MVP; RAG Phase 3 for unstructured documents with citations | Rules are structured and small; RAG must be justified by RQ4/A1 |
| MCP connectors | Phase 4 only, read-only by default; never for internal tool calls | Not needed for a complete local product; unsafe to rush |
| Production stack (Postgres, S3, Redis, microservices) | SQLite + local blob storage + DB queue single worker for MVP; adapters for later | 12-week feasibility; upgrade is configuration + adapter swap |
| Six-phase delivery plan in the proposal | Consolidated into four phases (Phase 1 = proposal Phases 1–4; Phase 2–4 = proposal Phases 5–6 and major project) | Simpler reporting; mapping preserved in [12_Development_Roadmap.md](./12_Development_Roadmap.md) |
| "False-repair rate" listed as one metric among many | Elevated to **primary safety metric**, alongside task-answer correctness | Differentiating, measurable, aligns with conservative-repair positioning |
| CleanBench etc. as core evaluation | Planned with explicit licence/availability caveats; D3/D4 synthetic bundles are the reliable MVP foundation | Avoids schedule/availability dependency on newly released external benchmarks |

---

## 8. Academic packaging (mini vs major deliverables)

| Academic output | Mini project (Phase 1) | Major project (Phases 2–4) |
|---|---|---|
| Problem definition & literature survey | From [01](./01_Project_Vision.md), [02](./02_Existing_Solutions_and_Research.md) (update with full-text readings) | Add schema-matching/ER/RAG/LLM-cleaning literature with deeper critique |
| System design chapter | Architecture, DB, API, UX, workflow, security ([03]–[10]) | Additional designs for cross-file ops, ER review, recipes, RAG, connectors |
| Implementation chapter | Phase 1 implementation, key code decisions, screenshots | Phase 2–3 implementation, integration choices, Splink/LangGraph decisions |
| Results & evaluation chapter | Phase 1 on D3 + **D4 per-dataset tasks** + Raha subset: detection P/R/F1 (8 core types), **offline** false-repair rate / repair precision / recall vs manifests (separate from runtime validation), per-dataset task-answer correctness, runtime harmful-plan block rate, runtime/memory incl. worst-case memory, zero-LLM operation; baselines B1/B2 (+B3 if provider available, value-free card only) | Full schema F1 (Phase 2), ER P/R/F1 + false-merge + B-cubed, integrated D4 cross-file task correctness, calibration, user study, recipe repeat cost, ablations A1–A7, downstream ML utility, and any approval-policy analysis only after labelled evaluation |
| Publication / dissemination | Institute project showcase / demo | Possible workshop/conference short paper or thesis chapter on false-repair-safe multi-file preparation with review-all, evidence-graded approval; target venue TBD with supervisor; do not submit before harness results exist and related work is fully read |
| Demonstration | D4 offline demo (upload enhanced sales/customer bundle → per-dataset profiling/issues/basic schema candidates → review-all approvals → validation-before-activation → reports → rollback) | Multi-file integrated demo + ER review + recipe applied to a "new month" with schema drift warning + optional RAG/LLM assistant + MCP read-only source |

---

## 9. Decision checklist for each future feature

Before adding anything after M1, answer these six questions in writing (one paragraph in the PR/ADR):

1. Which research question or user need does it serve?
2. Which Phase 1 contract does it extend, and is the extension additive?
3. What is the evaluation that will show it helps (or the honest reason it cannot be measured)?
4. What is its worst-case failure mode, and which control (validation/approval/risk level/limit) contains it?
5. What is the time-box, and what will be cut if it overruns?
6. Does it compromise the zero-LLM, deterministic-first guarantees?

If any answer is "none" or "unclear", the feature is not built. This checklist, the anti-overcomplexity rules (R1–R12) and the phase DoDs in [12_Development_Roadmap.md](./12_Development_Roadmap.md) together are the scope contract for the project.
