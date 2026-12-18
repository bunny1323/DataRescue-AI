# DataRescue AI — Master Project Blueprint

> **DataRescue AI: An Intelligent Autonomous Data Cleaning and Repair Platform**
> **Document:** `MASTER_PROJECT_BLUEPRINT.md` · v1.0 · 17–18 December 2026
> **Status:** **Planning only — complete.** No application code, dependencies, frontend or backend have been created. Every design statement, limit, target and metric in this documentation set is a plan to be implemented and measured, not an achieved result.
> **Purpose:** Single source of truth and navigation map for the full planning documentation set (`01`–`14` + this blueprint).

---

## 1. Executive summary

DataRescue AI is a planning-stage design for a **task-driven, multi-file data preparation web application** for B.Tech Artificial Intelligence & Data Science, starting as a 12-week mini project (Phase 1 Core MVP) and expanding into a major project (Phases 2–4).

**What it does (MVP):** a user uploads several messy CSV/TSV/XLSX files, defines the analysis they want through a **structured objective** (form + limited predefined natural-language templates, with explicit unsupported/ambiguous handling), and receives: profiles and a quality snapshot; detected data-quality issues from **8 core detectors** of the 15-type taxonomy, with evidence and affected rows; **basic schema-matching candidates** with separate relationship decisions; evidence-graded cleaning recommendations with risk levels; a typed, editable, previewable cleaning plan; a **review-all human approval centre** enforced by the backend; safe execution of **explicitly selected approved operations** on a working copy that produces a **`pending_validation` candidate** version; an independent runtime validation pass that must succeed before a single atomic transaction activates the candidate; and downloadable cleaned files, reports, change logs, a recipe and an audit bundle — with originals preserved and checksummed. Phase 1 cleans **each dataset individually** and evaluates with **per-dataset tasks**; full multi-file analytical integration (`align_and_concat`, `join_lookup`, merged metrics) is Phase 2. **The MVP works fully with no LLM at all.**

**What makes it different:**

1. **Conservative repair as a measurable safety property** — the **offline false-repair rate** (valid cells wrongly modified ÷ valid cells exposed, computed against corruption manifests/ground truth) and **task-answer correctness** are primary metrics, not afterthoughts; runtime validation guards are separate and never compute FRR.
2. **Validation-before-publication** — execution creates a `pending_validation` candidate; an independent runtime validator checks scope, postconditions, distribution/regression guards and task expectations, then atomically activates (`active`, previous → `superseded`) or rejects (`rejected_validation`; infrastructure error → `failed`, prior `active` unchanged, run `needs_attention`). Only `active` versions can be exported.
3. **Review-all in the MVP** — every operation requires explicit human approval; there is **no auto-approval setting, state or path**. Any selective/auto-approval policy is Phase 2/3 research only after labelled calibration.
4. **Closed typed operation registry** — 11 Phase 1 single-dataset ops, no arbitrary code, no SQL generation, no arbitrary user-supplied regex (fixed reviewed patterns only), no LLM-authored execution; recipes are deterministic and reusable.
5. **Optional, bounded AI** — five bounded LLM tasks (Phase 3) behind an off-by-default adapter that sees only a **value-free context card** and **never raw cell values or sample rows — external or local**.

**What it does not do:** claim "first agentic/LLM/RAG data cleaning system"; run arbitrary user/LLM code; replace enterprise data-governance platforms; auto-repair unknown domain facts; certify regulatory compliance; serve as a BI tool. Phase 1 does not claim full five-file cross-file analytical integration or integrated cross-file task correctness. Related systems (CleanAgent, AutoDCWorkflow, Cocoon, RetClean, TabClean, UniClean, Raha, OpenRefine, Great Expectations, Splink, TR-Agent, etc.) already cover many individual components — the project's contribution is the **combination and evaluation** of the safety mechanisms across multiple related files.

---

## 2. Problem, users and positioning

| Aspect | Summary |
|---|---|
| **Problem** | Analysts spend large shares of project time finding and fixing messy data; fixes are often ad hoc, undocumented and irreversible; single-table cell-repair tools do not address multi-file mismatches; LLM cleaning systems are impressive but hard to audit or reproduce. |
| **Users (MVP)** | Individual analysts / analysts-to-be (primary persona), data science students/researchers, small business owners, project guides/evaluators reviewing the workflow |
| **Job to be done** | "I have several related files that disagree with each other and I need a trustworthy cleaned dataset plus a requested summary, without silently losing or corrupting my data." (Phase 1: profile/clean per dataset + requested per-dataset summaries; Phase 2: integrated cross-file summaries.) |
| **Value proposition** | Safe, explainable, reversible preparation of related files with a visible approval record and an independent pre-activation validation proof — usable offline and without an LLM. |
| **Product principles (P1–P10)** | Originals sacred; no silent destructive change; explainable recommendations; deterministic by default; AI as optional bounded assistant; human authority with review-all approval; evidence grades not fake probabilities; typed operations only; validation before publication; reproducibility and auditability ([01](./01_Project_Vision.md) §4) |
| **Success (product)** | The D4 demo scenario works end-to-end (upload all files, per-dataset cleaning, basic schema candidates, structured objective, explicit approvals, candidate validation/activation) with measurable, non-spurious validation output and unmodified originals ([01](./01_Project_Vision.md) §10). |
| **Success (research)** | Measured detection P/R/F1 on the 8 core issue types, **offline** false-repair rate/repair precision/recall vs manifests, per-dataset task-answer correctness, runtime integrity/harmful-plan block rates, schema/ER metrics (Phase 2), time/memory incl. worst-case memory, LLM cost, approval effort — all reported with protocol and uncertainty ([11](./11_Datasets_and_Evaluation.md)). |

---

## 3. Contradictions resolved and key judgments

The original proposal and the project title contained several tensions. This blueprint resolves them explicitly; the resolution is binding across all documents.

| # | Tension | Resolution | ADR / where |
|---|---|---|---|
| 1 | Title says **"Autonomous"**; principles/proposal require **human approval** | **Bounded autonomy, review-all in MVP:** autonomous in analysis and proposal; every mutation requires explicit human approval; **no auto-approval** setting/state/path exists. Selective/auto-approval policy is deferred to Phase 2/3 after labelled evaluation and never applies to deletes, merges, identifier/date imputation, unit conversion or ambiguous dates. Approval and validation gates are enforced server-side; execution requires explicit selected `operation_ids`; blocking validation failures cannot be overridden | ADR-015, ADR-021; 01 §4; 09 §7–8; 10 §4.3 |
| 2 | **"Nine AI agents"** framing vs deterministic reality and 12-week scope | Keep all **nine responsibilities**, implemented as deterministic services plus at most **five bounded optional LLM tasks** in Phase 3 (`parse_objective`, `suggest_plan`, `semantic_column_match`, `suggest_rules`, `explain_summary`). No agent loops in MVP | ADR-002, ADR-003; 05 §3; 13 §6 R1 |
| 3 | **RAG** for data dictionaries/rules in the MVP | MVP uses a **structured `rules` table** (deterministic lookup, citations). RAG is Phase 3 for unstructured documents, must prove value (A1), starts with FTS5 + local embedding rows, no standalone vector DB | ADR-008; 05 §7; 13 §4 |
| 4 | **LangGraph** orchestration | Not in MVP. Explicit DB-backed state machine + canonical `jobs` table. Revisit Phase 3 only on stated triggers (> 3 conditional branches, multi-step LLM tool loops, replay needs) | ADR-003; 05 §6 |
| 5 | **MCP connectors** | Phase 4 only; read-only by default; controlled write to new destinations only; connectors expose value-free evidence to LLMs; never used for internal tool calls | ADR-009; 05 §8 |
| 6 | **"AI-powered" positioning** vs product must work without LLM; contradictory LLM privacy wording | LLM adapter **disabled by default**; **single policy: no raw cell values, sample rows or free-text cell content to any LLM (external or local)**; value-free context card only; no opt-in raw-value policy; user-authored objective/rule text flagged possible PII and shown in payload inspector; no `get_sample_values`; CI runs full suite with LLM disabled and mock; LLM features retained only if measured to help | ADR-014, ADR-022; 05 §5/§9; 10 §7; 11 §5 A7 |
| 7 | **Production stack** (Postgres, S3, Redis, microservices) vs solo 12-week build | MVP: modular monolith (API + worker), SQLite WAL, local blob store, DB job queue with canonical schema. Adapters designed for later swap to Postgres/S3/Redis; no microservices/K8s | ADR-001, 005–006, 010–012; 03 §11 |
| 8 | **Evaluation dataset optimism** (CleanBench etc. as core) vs availability/licence uncertainty | MVP evaluation rests on own deterministic D3 corruption bundle + D4 domain bundle (**per-dataset tasks**); Raha subset as natural-error benchmark; CleanBench, AutoDCWorkflow (baseline shortlist B6), TR-Agent (comparison only), Valentine, Magellan/DeepMatcher used only after licence/access verification; full texts must be read and no fabricated numbers; UniClean PVLDB 2025 vs separate ICDE 2025 paper clarified | 11 §2/§13; 02 §4/§10 |
| 9 | **Recipes** promised for the MVP vs dependency on proven plans | MVP exports recipe JSON/Python text from approved plan; recipe reuse/apply with schema compatibility is Phase 2 | 12 §3.1; 13 §3 |
| 10 | **Proposal's 6 phases** vs this blueprint's 4 phases | Blueprint Phases 1–4 map to proposal Phases 1–6 (Phase 1 = proposal foundations→proof; Phases 2–4 = research→major) | 12 §1; 13 §7 |
| 11 | **Multi-file scope** claim vs Phase 1 capability | Approach A: Phase 1 = multi-file upload/profile/basic schema candidates + cleaning each dataset individually; full five-file D4 integration (`align_and_concat`, `join_lookup`, etc.) is Phase 2; Phase 1 evaluation uses per-dataset tasks implementable with Phase 1 ops; no full multi-file analytical integration claim | 01 §8; 09 §11; 11 §2 D4; 12 §3 |
| 12 | **Natural-language objective** lacks execution contract | Phase 1 = structured `Objective` form (measures, dimensions, filters, requested outputs, constraints) + limited predefined NL templates, validated with explicit unsupported/ambiguous handling, plus a **deterministic task-execution engine** (aggregations/group-bys) and per-dataset task-answer correctness checks. LLM `parse_objective` only Phase 3 | ADR-019; 03 §7; 05 §4; 07; 09 §7 |
| 13 | **Validation after publication** risk | Version lifecycle: `pending_validation` candidate → independent runtime validation → on pass one atomic DB switch candidate→`active`, previous→`superseded`, update `datasets.current_version_id`; blocking fail→`rejected_validation` (infra→`failed`), prior current unchanged, run `needs_attention`, exports locked. Only `active` versions exportable; crash reconciliation re-enqueues stale pending validation and never auto-activates; orphan blobs swept after 24 h grace; `execute_plan` `max_attempts=1` | ADR-020; 03 §6/§8; 06 §4.2; 09 §8–9; 10 §10.3 |
| 14 | **Runtime validation vs offline metrics** conflated | Runtime guard renamed **`operation_scope_guard`**; runtime checks (scope, untouched rows, null/duplicate/distribution/aggregate guards, structural/integrity/postconditions, task checks) never compute FRR/precision/recall. Offline evaluation metrics (FRR, repair precision/recall, false-positive rate) are computed only by the harness against manifests/ground truth | ADR-007; 09 §8; 10 §10.6; 11 §3.2 |
| 15 | **Unrealistic 12-week effort** | 12 weeks × 15–20 h/week = **180–240 h available**; Phase 1 **~148 h build** (A 20, B 19, C 18, D 28, E 21, F 20, G 22) **+ 32–92 h contingency/buffer**; reduced MVP scope (8 detectors, basic matcher, ~8 frontend route groups, no integrated cross-file tasks, no auto-approval); Phase 2 ~190–240 h, Phase 3 ~110–150 h (partly optional), Phase 4 ~190–240 h | 12 §1/§3/§4; 13 §2 |
| 16 | **Smaller consistency conflicts** | 15-type issue taxonomy with 8 Phase 1 core detectors (fix "14-type" mismatch); five uniform confidence labels (no `weak`); five LLM tasks (not "at most four roles"); UUIDv4 app-generated IDs (Python 3.12+); canonical job schema (`available_at`, no `run_at`/`timed_out`, statuses `queued/running/succeeded/failed/cancelled/dead`); relationship `decision` separate from plan operation approvals; `fill_missing` Phase 1 only `constant`/`dictionary` from confirmed rules (never identifiers/dates) | ADR-004, 012, 018, 023; 06; 09; 13; 14 |

---

## 4. Final architecture

### 4.1 System context and containers

```mermaid
flowchart TB
    U["Analyst (browser)"] -->|"HTTPS / localhost"| WEB["Next.js App Router frontend<br/>(MVP ~8 route groups; 15-page reference design)"]
    WEB -->|"/api/v1 proxy"| API["FastAPI API<br/>authN, object authZ, validation,<br/>state machine, enqueue jobs"]

    subgraph Server["Single machine (MVP) · modular monolith"]
        API --> DB[("SQLite (WAL)<br/>→ PostgreSQL (Phase 4)")]
        API --> BLOB[("LocalBlobStore<br/>originals, immutable Parquet versions, artifacts<br/>→ S3-compatible (Phase 4)")]
        API -->|"enqueue / SSE events"| DB
        W["Worker process<br/>python -m app.worker"] -->|"claim jobs, lease, heartbeat"| DB
        W --> BLOB
        W --> SVC["Deterministic services<br/>profiler · 8 core detectors · basic matcher · recommender<br/>· structured objective task engine · executor · runtime validator · reporter"]
        API --> SVC
        SVC --> DUCK["DuckDB + PyArrow<br/>(read-only on immutable Parquet; profiling, overlaps, diffs)"]
        SVC --> PANDAS["pandas + NumPy + RapidFuzz<br/>(typed ops on staging working copies, detection helpers)"]
    end

    API -.->|"Phase 3 only, off by default,<br/>value-free context card (no raw values/sample rows)"| LLM["LLM provider<br/>Disabled (default) / Mock / Local / Hosted"]
    API -.->|"Phase 4 only"| MCP["MCP external connectors<br/>read-only by default"]
```

### 4.2 Containers and their responsibilities

| Container | Technology | Responsibility (MVP) |
|---|---|---|
| **Web frontend** | Next.js App Router, React, TypeScript, Tailwind, TanStack Query/Table, Recharts | MVP builds ~8 route groups of the 15-page reference design ([08](./08_Frontend_Product_Design.md) §1.1.1); auth token in memory; SSE progress; review/preview/approval flows; no auto-approval control |
| **API** | FastAPI, Uvicorn, Pydantic v2 | Auth, project-scoped authorization, upload validation/probe, structured objective validation, resource CRUD, plan/approval/status computation, explicit execution selection, enqueue jobs, SSE, active-only artifact download, audit |
| **Worker** | `python -m app.worker` (same codebase) | Claim jobs from `jobs` table with lease/heartbeat; run `upload_probe`, `import_file`, `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`; create `pending_validation` candidate then validate/activate atomically; startup reconciliation |
| **Database** | SQLite (WAL) → PostgreSQL | UUIDv4 metadata, runs/jobs/events (canonical job schema), issues, recommendations, relationships with decisions, plans, human approvals, executions, validation results, rules, artifacts index, audit, LLM accounting |
| **Blob store** | Local directory under `DATA_DIR` → S3-compatible | Immutable originals (`projects/{project_id}/sources/{file_id}/original.ext`), immutable Parquet versions (`pending_validation`/`active`/`superseded`/`rejected_validation`/`failed`), staging candidates, artifacts; server-generated keys only; checksummed; 24 h orphan grace |
| **LLM provider (optional, Phase 3)** | Thin adapter: Disabled/Mock/Local/Hosted | Five bounded tasks only; value-free allowlisted context card (no raw cell values/sample rows to external or local); user text PII warning + payload inspector; structured output validation; deterministic fallback |

### 4.3 Storage layout (MVP)

```text
DATA_DIR/
  app.db
  projects/{project_id}/
    sources/{file_id}/original.{csv|tsv|xlsx}
    datasets/{dataset_id}/versions/{version_id}.parquet   # immutable; candidate before activation
    artifacts/{artifact_id}/{filename}
  tmp/{job_id}/            # per-job scratch, 24 h TTL
  staging/{execution_id}/  # working copies; candidate written then validated, orphan blobs swept after 24 h grace
```

### 4.4 Deployment views

| | MVP (local demo) | Phase 4 (production target) |
|---|---|---|
| Topology | Browser → Next.js `:3000` (proxies `/api` to FastAPI `:8000`); API + worker processes on one machine | Web (managed/container) → HTTPS → N API replicas → PostgreSQL, S3-compatible object storage, Redis/RQ workers |
| DB | SQLite file `data/app.db` | PostgreSQL |
| Storage | Local blob directory | S3-compatible bucket |
| Queue | `jobs` table + canonical schema + lease/heartbeat + sweeper + startup reconciliation; single worker | Redis + RQ (or arq) workers, idempotent handlers |
| Optional | Docker Compose late MVP (`web`, `api`, `worker`) | Containers, monitoring, backups |

### 4.5 Architectural rules (non-negotiable)

- Every API query is **project-scoped**; foreign resources return **404** not 403.
- Only `storage/local.py` touches the filesystem; only `ai/` imports LLM client code; services depend on interfaces (`BlobStore`, `JobQueue`, `LLMProvider`).
- Heavy work is asynchronous through the durable `jobs` table; all handlers are idempotent; **`execute_plan` is never auto-retried** (`max_attempts=1`); candidates stay `pending_validation` until independent validation passes and **activation is atomic**; originals are never opened for write; **only `active` versions are exportable**. Analytics engines open immutable Parquet read-only; all mutations occur on staging working copies.
- All mutations go through the **closed operation registry** (fixed reviewed patterns only; no arbitrary user regex in MVP); the LLM output is untrusted data, receives only the value-free context card, and cannot execute anything.
- No raw cell values or sample rows are sent to any LLM (external or local).

---

## 5. Technology stack (summary)

| Layer | MVP choice | Later | Key rejected alternatives |
|---|---|---|---|
| Frontend | Next.js App Router + React + TypeScript, Tailwind (+ Radix/shadcn-style primitives), TanStack Query, TanStack Table, Recharts, openapi-typescript; ~8 route groups | Playwright E2E late MVP; deferred pages Phase 2/3 | GraphQL, tRPC, Streamlit, HTMX |
| Backend | **Python 3.12+** (standardized), FastAPI, Uvicorn, Pydantic v2; app-generated **UUIDv4** (`uuid.uuid4`) | — | Flask, Django, Litestar, UUIDv7 |
| Auth | argon2-cffi (Argon2id), PyJWT access JWT (15 min), rotating hashed refresh tokens (14 d, HttpOnly cookie, reuse detection); basic single-user auth model | SSO/OAuth, MFA (Phase 4) | passlib, hosted auth |
| Database | SQLAlchemy 2 + Alembic, SQLite (WAL), `sqlite3 .backup`, Windows notes (closed handles, same-volume `os.replace`, path limits) | PostgreSQL | DuckDB as app DB, document DB |
| Data engine | pandas + NumPy on staging working copies; DuckDB + PyArrow read-only on immutable Parquet for profiling/SQL/overlaps/diffs; RapidFuzz; scikit-learn (Phase 2/3) | Polars if benchmarks demand; Splink optional Phase 2 | Spark, pandas-only, DuckDB-SQL-only ops |
| Excel / text | openpyxl read-only values + number-format metadata; cached formula values only (never evaluate; uncached → null + warning); **CSV/TSV encoding order:** BOM (UTF-8 BOM/`utf-8-sig`, UTF-16LE/BE) → charset-normalizer → bounded UTF-8/CP1252 fallbacks **before** binary/NUL rejection; **isolated child-process parse/probe with parent-enforced 120 s kill**; `.xls`/`.xlsm`/`.xlsb` rejected | python-calamine, `.xls` conversion Phase 3 | xlrd in MVP; rejecting UTF-16 as binary |
| Validation | Pandera + custom **runtime** check framework (`schema`, `integrity`, `operation_postcondition`, `operation_scope_guard`, `distribution_guard`, `task`, `provenance`); offline metrics separate in harness | GX if warehouse suites requested | Deequ, Soda, conflating runtime checks with offline FRR |
| Jobs / storage | DB-backed queue (statuses `queued/running/succeeded/failed/cancelled/dead`; `available_at`, lease/heartbeat, `timeout_seconds` default 300, bounded retries, `execute_plan` max_attempts=1) + single worker; LocalBlobStore with 24 h orphan grace | Redis + RQ; S3-compatible blob store | Celery in MVP, microservices, K8s |
| AI | Thin in-house LLM adapter (Disabled/Mock/Local/Hosted); **value-free context card only — no raw values/sample rows to any LLM**; user-text PII warning; payload inspector; no raw-value opt-in | Phase 3: five bounded tasks (schema-validated), prompt registry, local embeddings, SQLite FTS5 hybrid retrieval | LangGraph/LangChain in MVP, vector DB, sample-value payloads |
| Reports | Jinja2 HTML report + JSON; CSV/XLSX; recipe JSON + Python text; audit bundle ZIP; active versions only | richer Phase 2 reports | ReportLab, PDF in MVP |
| Quality / DevOps | pytest, pytest-cov, httpx, ruff, Pyright/mypy (non-blocking), ESLint, Prettier, GitHub Actions (Windows + Linux), fixtures for UTF-8/UTF-8 BOM/UTF-16LE/BE/Windows-1252 and XLSX `00000`/formats/cached formulas; pip-audit/npm audit report-only | PostgreSQL CI service (Phase 2), Docker Compose (optional late MVP) | local-only checks |

*Version numbers are not chosen from memory; pin exact current stable versions at implementation start (doc 04 §11).*

---

## 6. AI and agent boundaries

### 6.1 The nine proposed "agents" → actual implementation

| # | Proposed agent | Actual form | LLM role | Phase |
|---|---|---|---|---|
| 1 | Data Profiling Agent | **Profiler** (deterministic, DuckDB read-only/pandas) | None | 1 |
| 2 | Data Quality Detection Agent | **Detector registry** (deterministic + statistical; 8 core detectors of 15-type taxonomy) | Optional `suggest_rules` (Phase 3; rules stored only after user confirmation) | 1 (+3) |
| 3 | Schema Matching Agent | **Basic matcher** (name similarity, type compatibility, basic value-overlap heuristic) → Phase 2 full weighted matcher | Optional `semantic_column_match` signal (Phase 3, candidate only) | 1 basic / 2 full / 3 semantic |
| 4 | Entity Resolution Agent | **ER service** (normalisation, blocking, comparators, clustering) | Optional adjudication signal (Phase 3) | 2 |
| 5 | Cleaning Recommendation Agent | **Recommendation engine** (rules) + structured objective form/templates + deterministic task-execution engine | `parse_objective`, `suggest_plan` (Phase 3, candidates only; never auto-approved) | 1 / 3 |
| 6 | Data Cleaning Agent | **Execution engine** (deterministic, registry only; writes candidate `pending_validation`) | **Never** | 1 |
| 7 | Validation Agent | **Runtime validation engine** (deterministic, independent, pre-activation) | **Never** | 1 |
| 8 | Report Generation Agent | **Reporting service** (templates) + optional narrative | `explain_summary` (numbers only from verified report; labelled AI-generated) | 1 / 3 |
| 9 | Workflow Orchestrator | **Run state machine + canonical job queue** | **Never** | 1 |

### 6.2 The five LLM tasks (Phase 3, all optional, all schema-validated)

| Task | Input | Output | Fallback | Constraint |
|---|---|---|---|---|
| `parse_objective` | user's objective text (≤ 2,000 chars, flagged possible PII) | structured `objective` record (measures, dimensions, filters, requested outputs, constraints, ambiguities) | Phase 1 structured objective form + limited predefined NL templates; deterministic validation | schema-checked; unsupported/ambiguous explicit; no IDs invented |
| `suggest_plan` | value-free context card + structured objective + candidate issues/registry ops list | proposed operations referencing **registry ops** + issue ids + rationale | deterministic recommendation/template planner | operations only become recommendations; risk/confidence computed deterministically; never auto-approved |
| `semantic_column_match` | column names/aliases, inferred types, aggregate profiles/pattern summaries (no raw cells) | candidate correspondence with rationale | Phase 1 basic matcher / Phase 2 deterministic weighted matcher | serves as one extra signal; human confirm/reject/edit decision still required |
| `suggest_rules` | rule schema + value-free column context + user rule text (flagged possible PII) | candidate rule definitions (value dictionary, range, etc.) with citations | structured rule store as-is | stored only after user confirmation; cited rules verified active |
| `explain_summary` | verified `ReportJSON` only | narrative text with numeric claims sourced from report | template narrative | numeric fidelity check; labelled AI-generated |

**What the LLM never sees:** raw cell values, sample rows, free-text cell content, file paths, emails/phones/IDs. This applies to **external and local providers alike**. **What the LLM never does:** execute operations, choose risk level or approval state, raise confidence beyond deterministic evidence, call tools that act on data, approve anything, or access `get_sample_values` (no such tool exists).

**Context card** (the only dataset-derived payload): schema/column names and aliases, inferred types and semantic hints, aggregate stats (counts, null percentages, distinct counts, numeric ranges/bins), parse/format pattern summaries (not raw values), issue counts and evidence summaries, relationship evidence, and approved structured rules. **It never contains `sample_values`, sample rows, free-text cells or raw cell values.** User-authored objective/rule text is included only as explicitly typed user input, is flagged/warned as possibly containing PII, and is shown in the payload inspector before consent and afterward. Serializer is allowlist-based; mock-provider tests use raw-value canaries. There is **no opt-in raw-value policy**. Tool-loop helpers return only value-free aggregates/evidence. Experimental baselines using sample values are allowed only on fully synthetic datasets in a separately isolated experiment, never as a product configuration.

### 6.3 Architecture evaluation verdicts (doc 05)

| Option | Verdict |
|---|---|
| A. Modular deterministic pipeline (no LLM) | Recommended **baseline**; product default |
| B. LLM multi-agent system | **Rejected** for this problem: unreliable, unsafe, costly, untestable |
| C. Hybrid deterministic core + bounded LLM tasks | **Chosen** (ADR-002) |
| Structured objective + deterministic task engine | **Phase 1 chosen** for objective→answer contract (ADR-019); LLM `parse_objective` only Phase 3 |
| LangGraph | **Not in MVP**; revisit Phase 3 against explicit triggers (ADR-003) |
| RAG / vector DB | **Not in MVP**; structured rules; Phase 3 FTS5 + local embeddings if justified (ADR-008) |
| MCP | **Phase 4 only**, read-only by default, never internal (ADR-009) |
| Local vs hosted LLM | Same **value-free card-only** contract regardless of provider location; no raw values even locally (ADR-014, ADR-022) |

---

## 7. Data model summary

Full schema with ER Mermaid diagrams and every column: [06_Database_Design.md](./06_Database_Design.md).

### 7.1 Table groups

| Group | Tables | Notes |
|---|---|---|
| Identity & projects | `users`, `refresh_tokens`, `projects`, `project_members` (Phase 2) | **UUIDv4** app-generated IDs; Argon2id; refresh token family + rotation; settings include `llm_enabled`, `llm_provider`, `retention_days`; **no auto-approval setting exists** (`auto_approve_low_risk` not stored/read/accepted) |
| Sources & versions | `source_files`, `datasets`, `dataset_versions` | Immutable SHA-256 originals; immutable Parquet versions with `parent_version_id`, checksum, status lifecycle (`pending_validation`→`active`→`superseded`; `pending_validation`→`rejected_validation` or `failed`), column metadata; only `active` versions exportable/current; candidate blobs orphan-swept after 24 h grace |
| Runs, jobs, events | `runs`, `jobs`, `run_events` | Run state machine; canonical DB queue (`available_at`, `locked_by`/`worker_id`, `lease_expires_at`, `heartbeat_at`, `timeout_seconds` default 300, `payload_json`, `result_json`, `error_json`, bounded retries, `execute_plan` max_attempts=1); SSE timeline; startup reconciliation |
| Analysis | `profiles`, `relationships`, `issues`, `recommendations`, `quality_snapshots` | Profiles per dataset version; relationships with five confidence labels + separate `decision` (`candidate/approved/rejected/edited`) and basic matcher evidence; issues with 15-type taxonomy (Phase 1 8 core), severity, evidence, sample rows (UI-only, never LLM); recommendations with evidence/risk/confidence; `dqsnapshot@1` quality index |
| Planning & approvals | `plans`, `plan_operations`, `approvals` | Plan versioning per run; typed ops (`target_json`, `parameters_json`, preconditions, acceptance); **review-all**: approval states `pending/approved/rejected/deferred/superseded` (no `auto_approved` produced; reserved only); human `reviewer_id` NOT NULL; append-only approvals; plan statuses `draft/awaiting_approval/partially_approved/approved/rejected/executed/superseded`; relationship decisions separate |
| Execution & validation | `executions`, `transformation_logs`, `validation_reports`, `validation_results` | Staging working copy → candidate `pending_validation` version + validation job in one DB tx; independent validation → atomic activation or rejection; change sets; runtime check groups `schema/integrity/operation_postcondition/operation_scope_guard/distribution_guard/task/provenance`; report overall status `passed`/`passed_with_warnings`/`blocked`; **offline FRR/precision/recall computed only by harness vs manifests** |
| Knowledge & reuse | `rules` (MVP), `recipes`, `entity_clusters`, `entity_cluster_members` (Phase 2), `knowledge_documents`, `knowledge_chunks` (Phase 3) | Structured rules first; recipes with schema signature; clusters require approval; RAG chunks with FTS5/embedding |
| Artifacts, audit, AI | `artifacts`, `audit_logs`, `llm_calls` | Artifacts with checksums and kinds (`quality_report_html/json`, `cleaned_csv/xlsx`, `validation_report_json`, `change_set_parquet`, `affected_rows_json`, `recipe_json`, `recipe_python`, `audit_bundle_zip`, `sample_rows_json`, `profile_report_html`); cleaned-data/recipe/audit exports only from `active` versions; append-only audit; LLM metadata only (value-free payloads) |

### 7.2 Core enumerations

- **Version statuses (canonical across 03/06/14):** `pending_validation`, `active`, `superseded`, `rejected_validation`, `failed`.
- **Run status:** `created`, `running`, `awaiting_review`, `approved_for_execution`, `executing`, `validating`, `completed`, `needs_attention`, `failed`, `cancelled`; **stages:** `profiling`, `detecting`, `matching`, `planning`, `review`, `execution`, `validation`, `reporting`, `done`.
- **Job kinds:** `upload_probe`, `import_file`, `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`; **job statuses:** `queued`, `running`, `succeeded`, `failed`, `cancelled`, `dead` (no `timed_out`).
- **Issue taxonomy (15 types total; Phase 1 implements 8 core detectors in bold):** **`missing_values`**, **`duplicate_rows`**, **`type_inconsistency`**, **`invalid_format`**, **`ambiguous_date`**, **`representation_inconsistency`**, **`outlier`**, **`invalid_category`**; Phase 2 adds `duplicate_entities`, `unit_inconsistency`, `invalid_range`, `schema_violation`, `referential_integrity`, `record_conflict`, `functional_dependency_violation`.
- **Confidence labels (five uniform ordinal labels, no `weak`):** `rule_confirmed`, `strong_evidence`, `candidate`, `speculative`, `unknown` (evidence grades, **not probabilities** — ADR-018).
- **Risk levels:** `low`, `medium`, `high`, `critical` (context can raise, never lower; review-all means every level requires approval in Phase 1).
- **Relationship decisions:** `candidate`, `approved` (= confirmed), `rejected`, `edited` — separate from plan approvals; preconditions for Phase 2 cross-file operations only.
- **Operation approval states:** `pending`, `approved`, `rejected`, `deferred`, `superseded` (`auto_approve`/`auto_approved` reserved Phase 3 enum names, never produced/exposed/honoured in Phase 1); **plan status:** `draft`, `awaiting_approval`, `partially_approved`, `approved`, `rejected`, `executed`, `superseded`.

### 7.3 Cross-table invariants (excerpt)

1. Every `dataset_versions` row has immutable `storage_key` and `checksum_sha256`; originals are never modified; only one `current_version_id` per dataset; only allowed status transitions occur (`pending_validation→active`, `pending_validation→rejected_validation`, `pending_validation→failed`, `active→superseded`); pending/rejected/failed versions are never exportable, current or selectable as inputs.
2. Activation of a candidate is one atomic DB transaction: `pending_validation→active`, previous `active→superseded`, `datasets.current_version_id` updated, audit/event written. Blocking validation failure → `rejected_validation`; infrastructure error → `failed`; in both cases prior `active` is unchanged and run becomes `needs_attention`. Startup reconciliation re-enqueues live `pending_validation` rows missing a queued/running validation job and **never auto-activates**; orphan candidate blobs swept only after 24 h grace.
3. An `executions` row references only a plan with status `approved` or `partially_approved`, at least one approved operation and **no `pending` operations anywhere**; only explicitly selected `operation_ids` with `approval_state='approved'` may execute; rejected/deferred operations are excluded and recorded; no `auto_approved` state exists in Phase 1; `plan_hash` and approval states are re-verified by the worker; relationship decisions are separate Phase 2 preconditions.
4. Every executed operation has evidence, rationale and a human approval row (`reviewer_id` NOT NULL in Phase 1).
5. `validation_reports.overall_status='blocked'` / candidate `rejected_validation` ⇒ cleaned-data/recipe/audit export requests return 409; validation JSON and reports for the rejected candidate remain inspectable/downloadable for diagnosis (never cleaned data); only `active` versions are exportable.
6. Jobs follow the canonical status/field schema; no `timed_out` status; `execute_plan` always `max_attempts=1` and is never auto-retried; stale job leases recovered by sweeper; startup reconciliation never retries `execute_plan`.
7. Audit log is append-only; no cell values in audit metadata; no `operation.auto_approved` event exists in Phase 1.

---

## 8. API overview

Full contract: [07_API_Specification.md](./07_API_Specification.md). Base path `/api/v1`; JSON UTF-8; **UUIDv4 opaque IDs** (no time-ordering claim; explicit timestamps/sequence used); ISO-8601 UTC; Bearer access token; refresh cookie `HttpOnly; Secure; SameSite=Strict` scoped to `/api/v1/auth`; RFC 9457 Problem JSON errors; `202 Accepted` + job references for async work (e.g., `POST /files/{file_id}/import` returns `202 {job_id, file_id}` and enqueues `import_file`; `upload_probe` job kind exists); SSE `GET /runs/{run_id}/stream` (with polling fallback); pagination `{items, total, limit, offset}`; `Idempotency-Key` on uploads/runs/execute/reports; OpenAPI 3.1 generated by FastAPI, TypeScript types generated in CI.

| Group | Representative endpoints |
|---|---|
| Auth & users | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`; `GET /auth/me`; `PATCH /users/me`; `POST /users/me/password` |
| Projects | `POST/GET /projects`; `GET/PATCH /projects/{id}`; `POST /projects/{id}/archive|restore`; `DELETE /projects/{id}?confirm=true`; `GET /projects/{id}/overview`, `/audit-logs`; project settings (retention, LLM status; **no auto-approval field**) |
| Files & ingestion | `POST /projects/{id}/files` (1–10 files multipart); `GET /projects/{id}/files`; `GET /files/{id}`; `GET /files/{id}/preview` (optional `preview_values` are UI-only, never sent to LLM); `POST /files/{id}/import` → `202 {job_id, file_id}`; `DELETE /files/{id}` |
| Datasets & versions | `GET /projects/{id}/datasets`; `GET /datasets/{id}`; `GET /datasets/{id}/versions`; `GET /datasets/{id}/versions/{vid}`; `GET .../profile`; `POST /datasets/{id}/rollback` |
| Runs, jobs, events | `POST /projects/{id}/runs` (accepts **structured objective** record or template selection; unsupported/ambiguous returns structured 422); `GET /projects/{id}/runs`; `GET /runs/{id}`; `POST /runs/{id}/cancel`, `/replan`; `GET /runs/{id}/jobs`, `/events`, `/stream`; `GET /jobs/{id}` |
| Issues & relationships | `GET /runs/{id}/issues`; `GET /issues/{id}`; `GET /issues/{id}/affected-rows`; `PATCH /issues/{id}`; `GET /runs/{id}/relationships`; `POST /relationships/{id}/decision` (`candidate/approved/rejected/edited`) |
| Recommendations, plan, approvals | `GET /runs/{id}/recommendations`; `PATCH /recommendations/{id}`; `GET /runs/{id}/plan`; `POST /runs/{id}/plan/operations`; `PATCH/DELETE /plan-operations/{id}`; `POST /plan-operations/{id}/preview`, `/decision`; `POST /plans/{id}/bulk-decisions`; `POST /runs/{id}/execute` with `{plan_id, operation_ids:[...]}` |
| Executions, validation, comparison | `GET /runs/{id}/executions`; `GET /executions/{id}`, `/operations`, `/changes`; `GET /runs/{id}/validation`; `GET /validation-reports/{id}`; `GET /runs/{id}/comparison` |
| Reports & artifacts | `POST /runs/{id}/reports`; `GET /runs/{id}/artifacts`; `GET /projects/{id}/artifacts`; `GET /artifacts/{id}`; `GET /artifacts/{id}/download` (**active versions only**); `GET /runs/{id}/reports/latest` |
| Rules (MVP) | `GET/POST /projects/{id}/rules`; `GET/PATCH/DELETE /rules/{id}` (new version / deactivate) |
| Reserved Phase 2–4 | recipes, entity clusters, members, knowledge documents/search, MCP connectors |

**Permission model:** MVP owner-only per project; Phase 2 adds `owner`/`editor`/`viewer`. Cross-tenant resources return 404. Execution is refused (409) unless `plan_id` and explicit `operation_ids` are supplied, every selected operation is `approved`, the plan has ≥ 1 approved operation and **no `pending` operations anywhere**; rejected/deferred operations are excluded and recorded. No auto-approved operation exists in Phase 1. Only `active` versions can be downloaded or used as inputs.

---

## 9. Frontend and UX summary

Full page specs: [08_Frontend_Product_Design.md](./08_Frontend_Product_Design.md). Design intent: calm, evidence-first, trust-building UI for non-experts; every proposed change shows what, where, why, evidence, confidence label, risk, expected impact and preview; nothing consequential happens without an explicit visible decision.

The **15-page design is the product reference**, but Phase 1 **builds a reduced set of ~8 route groups** (auth; minimal landing optional; dashboard & projects; project workspace/upload & rules tab; dataset overview & profile; run workspace tabs for issues/recommendations/relationships; run workspace tabs for plan approvals/results-validation/reports-history; settings). Roadmap effort reflects only this MVP subset.

| # | Page | Route | MVP Phase 1 build |
|---|---|---|---|
| 1 | Landing | `/` | Minimal/optional (group 2) |
| 2 | Authentication | `/login`, `/register` | Built (group 1) |
| 3 | Main dashboard | `/dashboard` | Built (group 3) |
| 4 | Project workspace | `/projects/[projectId]` | Built (group 4) |
| 5 | File upload interface | `/projects/[projectId]/upload` | Built (group 4) |
| 6 | Dataset overview | `/datasets/[datasetId]` | Built (group 5) |
| 7 | Data profiling dashboard | `/datasets/[datasetId]/profile` | Built (group 5) |
| 8 | Data-quality issues | `/runs/[runId]/issues` | Built (group 6) |
| 9 | Cleaning recommendations | `/runs/[runId]/recommendations` | Built (group 6) |
| 10 | Transformation review (plan + approvals) | `/runs/[runId]/plan` | Built (group 7; review-all, explicit execute selection, no auto-approval control) |
| 11 | Before-and-after comparison | `/runs/[runId]/results` | Built (group 7) |
| 12 | Validation results | `/runs/[runId]/validation` | Built (group 7; candidate statuses, runtime checks, offline metrics separate) |
| 13 | Processing history | `/runs/[runId]/history` (+ project History tab) | Built (group 7) |
| 14 | Reports & downloads | `/runs/[runId]/reports` | Built (group 7; active versions only) |
| 15 | Settings (account/privacy/defaults; project settings + rules) | `/settings`, `/projects/[projectId]/settings`, `/rules` | Built (group 8/4; no auto-approval toggle, value-free LLM consent + payload inspector) |

Deferred/merged (designed but not built in Phase 1): full Relationship mapper side-by-side breakdown UI (Phase 2; Phase 1 only basic candidate decisions), entity cluster review, recipe library, knowledge base, connectors, dedicated overview/profile polish, marketing-rich landing variants, and any Phase 3 AI-assistance screens. UI state matrix, edge/empty/error states, accessibility (keyboard, contrast, ARIA), performance (virtualised tables) and content rules are specified in doc 08 §2–5.

---

## 10. End-to-end workflow summary

Full 14-step table with API calls, DB writes and failure handling: [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) §12.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js UI
    participant API as FastAPI
    participant DB as Database
    participant W as Worker
    U->>FE: Create project, upload files, pick sheets, import
    FE->>API: POST /files, /files/{id}/import (202 job_id)
    API->>DB: validate upload, store immutable original, enqueue upload_probe/import_file
    W->>DB: import_file → raw-first Parquet v1, dataset version, profile jobs
    W->>DB: profile_dataset → profiles, quality_snapshots (read-only analytics)
    U->>FE: Create run (select datasets, fill structured objective / templates)
    FE->>API: POST /runs (structured objective validated)
    API->>DB: run(created), jobs detect_issues, match_schemas
    W->>DB: issues (8 core detectors), basic relationship candidates; deterministic task expectations; build_plan → recommendations, draft plan(pending), run awaiting_review
    U->>FE: Review issues/recs/relationships, edit/preview ops, approve/reject/defer (review-all)
    FE->>API: decisions (relationship decisions separate)
    API->>DB: approvals (human only), compute plan status, audit
    U->>FE: Execute explicitly selected approved operations
    FE->>API: POST /runs/{id}/execute {plan_id, operation_ids:[...]}
    API->>DB: verify explicit selection, approvals, no pending ops, plan_hash; execution + execute_plan job (max_attempts=1)
    W->>DB: stage working copy, apply ops, create candidate pending_validation + validate_version job in one DB tx
    W->>DB: independent runtime validation (schema/integrity/postconditions/operation_scope_guard/distribution_guard/task/provenance)
    alt validation passed
        W->>DB: atomic tx: candidate→active, previous active→superseded, update current_version_id; generate_report artifacts, run completed
        U->>FE: Download cleaned data, reports, recipe, audit bundle (active version only)
    else blocking failure or infra error
        W->>DB: candidate rejected_validation (infra→failed), prior active unchanged, run needs_attention, cleaned/recipe/audit exports locked; validation JSON inspectable
        U->>FE: revise plan and re-execute; reports/validation inspectable
    end
```

Step-by-step in one line: **1** create project → **2** upload files (validated/rejected individually; encoding detection before binary/NUL rejection; isolated probe) → **3** preview sheets and async import (`202`, `import_file`) to raw-first Parquet v1 → **4** profiling + dashboard (immutable Parquet, read-only analytics) → **5** create run with structured objective/templates + deterministic task expectations → **6** detect issues (8 core detectors) → **7** basic schema candidate matching with separate relationship decisions → **8** recommendations + draft typed plan → **9** review-all: edit params, preview dry-run, approve/reject/defer; **[P2]** full schema mapper, entity cluster review → **10** execute explicitly selected approved operations (server re-verifies state, approval and hash) → **11** stage working copy, create `pending_validation` candidate + validation job, independent runtime validation → **12** on pass atomic activation; on blocking failure candidate `rejected_validation`/`failed`, prior active unchanged, revise and re-execute → **13** inspect comparison/report and download artifacts from `active` version only → **14** [P2/P3] save/apply recipe, optional AI assistant (value-free context card only).

**Run state machine (excerpt):** `created → running → awaiting_review → approved_for_execution → executing → validating → completed | needs_attention | failed`; `cancelled` from non-terminal states; revisions return `needs_attention/awaiting_review → awaiting_review`; rollback switches `current_version_id` to an earlier validated version and never deletes versions. **Version lifecycle:** `pending_validation → active` (atomic with previous `active → superseded` and pointer update) or `pending_validation → rejected_validation` (blocking failure) / `failed` (infrastructure error); `active → superseded`; only `active` exportable.

---

## 11. The safety model in one page

### 11.1 Decision policy (Capability F)

For each issue, the recommendation engine decides **leave / flag / replace / ask / reject** using deterministic rules: evidence strength, applicable structured rules, risk level of the candidate operation, and data class (identifier, key, date, free text). It never "guesses": missing emails, ambiguous dates, possible outliers and unknown categories are **flagged/kept**, not rewritten; recoverable values (e.g., category typo against a confirmed dictionary, unambiguous format normalisation) are replaced with evidence and confidence label. Phase 1 `fill_missing` supports **only `constant` and `dictionary`** strategies from confirmed structured rules, **never identifiers/keys/dates** (mean/median/mode only Phase 2 if evaluated; model imputation Phase 3).

### 11.2 Operation registry (closed set)

- **MVP (11):** `rename_column`, `normalize_text`, `normalize_missing_tokens`, `standardize_date`, `cast_type`, `map_category`, `fill_missing` (only `constant`/`dictionary` from confirmed rules; never identifiers/dates), `add_flag_column`, `deduplicate_exact`, `handle_outlier` (flag-only default; clipping is high risk), `replace_values`.
- **Phase 2 (6):** `align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns` (plus optional `mean`/`median`/`mode` fill strategies only after evaluation).
- **Phase 3 (2):** `impute_model`, `filter_rows`.
- Row selectors are structured predicate DSLs, bounded, never SQL. Every op has typed params, preconditions, acceptance checks and an op version (`op@1`). **No arbitrary user-supplied regex in MVP:** fixed reviewed patterns with bounded execution only. No `eval`/`exec`/SQL generation/LLM-authored execution.

### 11.3 Validation catalogue (Capability I)

Independent **runtime** validation runs **before activation** in groups: `schema`, `integrity`, `operation_postcondition`, **`operation_scope_guard`** (renamed from `valid_cell_modification_guard`), `distribution_guard` (`quality_delta_guard`, `null_increase_guard`, `distribution_shift_guard`, `aggregate_drift_guard`, `duplicate_reintroduction_guard`, `untouched_rows_identity_guard`), `task` (requested per-dataset aggregates/answers), and `provenance`. Each check reports `pass/fail/warn/skip`, severity, blocking flag, expected vs observed, value-free message. **Blocking failure → candidate `rejected_validation` (infrastructure error → `failed`), prior `active` unchanged, run `needs_attention`, cleaned-data/recipe/audit exports locked**; report/validation JSON for the candidate remain inspectable; only `active` versions exportable; user revises the plan and re-executes from the original input. **Offline evaluation metrics (FRR, repair precision/recall, false-positive rate) are computed only by the harness against manifests/ground truth — never by the runtime validator.**

### 11.4 Reporting and exports (Capability J)

HTML + JSON quality report (same `ReportJSON`), cleaned CSV/XLSX, validation report JSON, change-set Parquet, affected-rows JSON, sample rows JSON (UI/inspection only, never LLM), recipe JSON + Python text, audit bundle ZIP, profile report HTML. **Cleaned-data/recipe/audit exports are available only from `active` validated versions**; rejected/failed candidates expose validation/report inspection only. CSV/XLSX exports neutralise formula-leading text cells (documented in export options); XLSX writes such cells as text. Reports contain the full provenance chain: source checksum → version checksum → issues/rules → recommendation → approval → operation → change set → validation → artifact checksum.

---

## 12. Security, privacy and reliability summary

Full threat model and controls: [10_Security_and_Reliability.md](./10_Security_and_Reliability.md).

| Area | Key controls |
|---|---|
| Upload security | Streamed hard size cap (50 MB/file, ≤ 10 files); extension + magic bytes; `.xlsx` = valid OOXML zip; **reject macros** (`xl/vbaProject.bin`), `.xls/.xlsm/.xlsb`, encrypted/password files; zip-bomb guards (≤ 200 MB uncompressed, ≤ 100:1 ratio, ≤ 2,000 entries, no `..` paths); **BOM/UTF-16LE/BE/UTF-8-sig/charset-normalizer/CP1252 detection before binary/NUL rejection**; parse/probe in **isolated child process killed on parent-enforced 120 s timeout** (not `asyncio.wait_for` around sync code); CSV strict (no silent row dropping); limits ≤ 250k rows × 50 cols × 20 sheets; async import `202 {job_id}` |
| Excel policy | Underlying cell values stored deterministically (datetimes→ISO-8601, dates→`YYYY-MM-DD`, numbers→shortest round-trip decimal, booleans→`true`/`false`); observed **number-format metadata** recorded separately (`00000`, `yyyy-mm-dd`, `#,##0.00`); formula cells **never evaluated** — cached values only; uncached formulas → `null` + warning; leading-zero IDs documented (numeric `00000` → `"0"`, text preserved); tests for `00000`, formatted dates, numeric formats, cached/uncached formulas |
| Formula safety | Formulas never evaluated; cached values only; text-leading `= + - @ tab CR` neutralised in CSV (`'` prefix) and written as text cells in XLSX; numeric negatives preserved; exact values remain in Parquet/JSON |
| Auth | Argon2id (≥ 10 chars, common-password check); JWT access 15 min with `tv` token version; rotating refresh token family (SHA-256 hash stored, `HttpOnly; Secure; SameSite=Strict`, path `/api/v1/auth`, 14 d, reuse detection revokes family); access token in memory only; auth rate limit 10/min/IP; generic login errors; basic single-user auth model in MVP |
| Authorization | Project-scoped object authorization on every route; foreign resource → 404; 403 only for role denial; nested resources via parent; SSE/downloads checked; negative tests mandatory |
| Execution gate | Review-all only; server-side state machine + `plan_hash` + every **explicitly selected** operation approval state verified in API transaction and re-verified by worker; edits reset approval; plan must have ≥ 1 approved op and no pending ops; rejected/deferred excluded and recorded; relationship decisions separate; **no auto-approval setting/state/path**; **candidate stays `pending_validation` until independent validation passes**; blocking failures cannot be overridden; exports only from `active` versions |
| No arbitrary code / regex | Closed registry, typed params, predicate DSL, no `eval`/`exec`/SQL text; recipes exported as text only; **no arbitrary user-supplied regex in MVP** — fixed reviewed patterns with bounded execution |
| Privacy | LLM disabled by default; **value-free context card only** (allowlist serializer, canary tests, payload inspector); **no raw cell values or sample rows to any LLM — external or local**; no opt-in raw-value policy; user-authored objective/rule text flagged/warned possibly PII and shown in payload inspector; tool helpers return only value-free aggregates/evidence, no `get_sample_values`; logs never contain cell values/tokens/prompts; retention: project data until purge, temp/staging 24 h TTL, rejected uploads deleted immediately, audit tombstone after purge; synthetic-only isolated sample-value experiments only if at all |
| Injection/XSS/CSRF | React escaping, Jinja2 autoescape, CSP, no `dangerouslySetInnerHTML` on data, tokens in `Authorization` header, `SameSite=Strict` refresh cookie + Origin check, CORS allowlist |
| Reliability | Canonical job queue statuses `queued/running/succeeded/failed/cancelled/dead` (no `timed_out`) with lease + heartbeat + `timeout_seconds` default 300 + stale sweeper; default bounded retries 2; **`execute_plan` `max_attempts=1` never auto-retried**; idempotent handlers; staging + **validation-before-publish candidate lifecycle**: `pending_validation` → atomic activation (`active`/`superseded` + pointer) or `rejected_validation`/`failed` with prior active unchanged; startup reconciliation re-enqueues stale pending validation, never auto-activates; orphan candidate blobs swept after 24 h grace; crash-recovery tests; SQLite WAL + `.backup` + closed-handle/same-volume `os.replace` Windows notes; documented restore; kill switches (`LLM_ENABLED=false`, per-project LLM off, pause job claim, disable registration, maintenance mode); health endpoint |
| Resource limits | Default job `timeout_seconds` 300 s; parse/probe isolated child 120 s parent kill; plan ≤ 25 ops; predicate ≤ 20 conditions; **no user regex in MVP** (fixed reviewed patterns); JSON body ≤ 1 MB; pagination ≤ 200; in-process rate limits; LLM calls/tokens per run + daily cap; benchmark runtime **and worst-case memory** before claiming supported performance |
| Verification | Security test matrix in doc 10 §14 (authZ, state enforcement incl. no auto-approval and explicit selection, candidate lifecycle/activation, upload attacks incl. UTF-16/BOM/CP1252, Excel policy, parser isolation, path safety/Windows, formula injection, LLM value-free canary, audit, recovery, resource limits) — required for Phase 1 DoD |

**Explicit limitations:** single-machine trust model; basic single-user auth (no MFA/email verification/password reset in MVP); heuristic PII detection for user-authored text warnings; no certified compliance or formal penetration test; in-process rate limits are per API process; fixed reviewed format patterns only (no user regex); no auto-approval in MVP; no full cross-file execution/integration in Phase 1; benchmark targets pending measurement incl. worst-case memory.

---

## 13. Evaluation summary

Full plan: [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md).

| Element | Summary |
|---|---|
| **Primary questions** | **RQ0** multi-file correctness vs false repairs (Phase 1 multi-file upload + per-dataset cleaning/per-dataset tasks; Phase 2 integrated cross-file tasks); **RQ1** structured objective/templates + deterministic task engine → intended result (LLM parsing Phase 3); **RQ2** full schema matching evidence (Phase 2; Phase 1 basic matcher); **RQ3** ER cross-file evidence (Phase 2); **RQ4** rules/RAG reduce unsupported repairs; **RQ5** typed executor + pre-activation validation prevent harm; **RQ6** recipes cut repeat cost; **RQ7** human approval under review-all vs no approval/approve-all, and (Phase 2/3) whether a labelled-evaluation-backed selective policy reduces effort without increasing false repairs; plus A7 LLM on/off |
| **Datasets** | **D3** synthetic corruption bundle (ours, exact labels via corruption manifest); **D4** domain multi-file bundle (customers, products, sales Jan/Feb, returns; Phase 1 reference outputs are **per-dataset tasks** implementable with Phase 1 ops; Phase 2 adds integrated cross-file tasks); **D1** Raha benchmark tables (Hospital, Flights, Address, Beers, Rayyan, Movies, IT, Tax — verified sizes/rates); **D2** CleanBench (1,000 tables, 1,409 labelled erroneous cells of 364,804; repo MIT; data licence/access to verify); **D5** Valentine (schema matching) + Magellan/DeepMatcher ER pairs (licences to verify per dataset); **D6** AutoDCWorkflow benchmark (96 tables, 142 purposes; on published-system baseline shortlist B6; access to verify) with TR-Agent (2026) as comparison only if access permits; **D7** optional UCI/OpenML robustness sets. UniClean PVLDB 2025 (Ding et al.) and separate ICDE 2025 UniClean paper must be distinguished. Full texts must be read before final claims; licences/access verified at use time |
| **Splits** | By base table/domain; no test-set tuning; seeds and dataset hashes recorded; licences recorded in `evaluation/datasets/LICENSES.md` |
| **Primary metrics** | **Offline false-repair rate** (valid cells wrongly modified ÷ valid cells exposed, vs corruption manifest; plus destructive FRR and absolute count), **task-answer correctness** (Phase 1 per-dataset; Phase 2 integrated), offline repair precision/recall vs manifest, detection precision/recall/F1 per type (Phase 1 8 core types), integrity pass rate / runtime block rate on harmful plans |
| **Secondary metrics** | Schema-matching P/R/F1 and candidate recall@k (Phase 2), ER pairwise P/R/F1, false-merge rate, B-cubed, pair completeness (Phase 2), confidence-label calibration, runtime/peak memory (incl. worst-case), LLM calls/tokens/cost, human approval rate and review effort |
| **Baselines** | B1 analyst pandas workflow; B2 fixed rule-based cleaning; B3 single LLM prompt → plan through registry using **value-free context card only** (guarded & unguarded; optional sample-values variant only on fully synthetic data in a separately isolated experiment, never product/public); B4 LLM without rules/retrieval; B5 DataRescue ablations; B6 optional published/released system shortlist (AutoDCWorkflow if usable terms; Raha-style detector; CleanAgent/UniClean if runnable; TR-Agent comparison only) |
| **Ablations** | A1 rules/RAG; A2 cross-file schema evidence; A3 cross-file ER; A4 approval policy (Phase 1 simulated reviewer under review-all + Phase 2 user study; selective/auto-approval policy study only Phase 2/3 after labelled calibration); A5 runtime validation suite; A6 recipe cache; A7 LLM on/off |
| **Protocol** | Freeze datasets/tasks → run all systems → **simulated reviewer under review-all** (approve iff confidence ∈ {`rule_confirmed`, `strong_evidence`} and risk ≤ medium; variants approve-all/reject-all/counterfactual policy for RQ7 clearly labelled) → automatic scoring from manifests → harmful-plan injection set → seeds/repetitions → cluster-bootstrap CIs by table, paired tests (McNemar/Wilcoxon), pre-specified primary outcomes; runtime validation blocking separate from offline FRR/precision metrics |
| **Targets (NOT results)** | Offline FRR ≤ 0.5% on controlled deterministic set (review-all); auto-approved operations **N/A in Phase 1** (no auto-approval exists; any selective policy only Phase 2/3 after labelled evaluation); offline repair precision ≥ 95%; detection F1 ≥ 0.90 patterned / ≥ 0.75 fuzzy; **per-dataset** task-answer correctness 100% on D4 Phase 1 reference plan (no integrated five-file MVP correctness claim); 100% harmful plans blocked with ≤ 5% false blocks; originals unchanged 100%; determinism; profiling 100k×30 ≤ 30 s, preview ≤ 5 s p95, D4 per-dataset runs ≤ 3 min without LLM (all pending benchmark incl. worst-case memory); 100% zero-LLM pass |
| **Honesty rules** | No claim without a harness run (commit SHA + dataset hash); negative results reported; sparse-error benchmarks never reported as FRR alone; licence/access checks for CleanBench/AutoDCWorkflow/TR-Agent/Magellan/DeepMatcher/Valentine; UniClean PVLDB vs ICDE distinguished; 2026 papers cited from verified metadata only until full texts are read; no fabricated numbers or comparability |

---

## 14. Roadmap summary

Full plan with tasks, estimates and DoDs: [12_Development_Roadmap.md](./12_Development_Roadmap.md).

| Phase | Theme | Scope headline | Gate / DoD headline |
|---|---|---|---|
| **1 — Core MVP** | Mini project, ~12 weeks; **180–240 h available** (15–20 h/week); **~148 h build** (A 20, B 19, C 18, D 28, E 21, F 20, G 22) **+ 32–92 h buffer** | Auth/projects, CSV/TSV/XLSX ingestion (encoding order BOM/UTF-16/charset-normalizer/CP1252, isolated child-process parse 120 s, Excel policy + number-format metadata, async `import_file`), raw-first Parquet, profiler, **8 core detectors** of 15, **basic schema candidates + separate relationship decisions**, structured rules, **structured objective + templates + deterministic task-execution engine**, recommendation engine, 11 typed ops (`fill_missing` only constant/dictionary; fixed reviewed patterns), **review-all** approval centre/preview/explicit execute selection (no auto-approval), executor → **`pending_validation` candidate**, independent runtime validator + **validation-before-publish atomic activation/rejection + reconciliation**, reports/exports active-only, canonical job queue/state machine/SSE, LLM adapter stub with value-free context-card contract, tests + evaluation harness on D3 + **D4 per-dataset tasks** + Raha subset; **~8 frontend route groups** | M1: MVP acceptance checklist complete, all Phase 1 security/state/determinism/encoding/parser/Windows tests green, evaluation tables generated with LLM disabled (runtime validation vs offline metrics separated), 10-min offline demo within per-dataset scope, hours tracked against budget |
| **2 — Advanced Data Intelligence** | Major sem. 1, **~190–240 h** (≈ 232 h task sum) | Full weighted schema matching + review UI, ER with blocking/comparators/clusters (optional Splink) + review, remaining 7 issue detectors, cross-file operations (`align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`), optional `fill_missing` mean/median/mode only if evaluated, recipes (schema signature, apply, drift warnings), richer rules/reports, members/roles, Phase 2 evaluation (integrated D4 tasks, Valentine, ER pairs, user study, ablations A2/A3/A6) | M2: matching/ER/recipes evaluated; no unapproved cluster/mapping executable; Phase 1 tests unchanged |
| **3 — Agentic AI Layer** | Major sem. 1–2, **~110–150 h** (≈ 134 h, partly optional) | Providers (Local/Hosted) + prompt registry + budgets + payload inspector, five bounded tasks (`parse_objective`, `suggest_plan`, `semantic_column_match`, `suggest_rules`, `explain_summary`) all on **value-free context card only**, RAG knowledge base with citations (FTS5 + local embeddings), `impute_model` (optional), LangGraph re-evaluation, expanded security/privacy tests, ablations A1/A7, calibration and auto-approval policy evaluation only after labelled calibration | M3: every kept AI feature beats deterministic fallback by pre-declared margin or is cut/optional; citations verified; zero-raw-value privacy tests green; LLM-off suite passes |
| **4 — Advanced Capabilities & Production** | Major sem. 2, **~190–240 h** (≈ 234 h task sum) | MCP read-only connectors + controlled export to new destinations, PostgreSQL/S3/Redis adapters + multi-worker, Docker/deployment, monitoring/alerts, governance/retention/admin, larger file formats (Parquet/JSONL, `.xls` path), optional downstream ML utility study, load tests/runbooks | M4: same suite passes on production topology; connector demo with audit; monitoring + runbooks exercised |

**12-week mini-project timeline:** W1–2 scope freeze, docs, scaffold, generators; W3–4 auth, blob, queue, upload validation/encoding/isolated probe, async import, ingestion UI; W5 profiling incl. memory check; W6 detection (8 core) + basic matching + issues explorer; W7 structured objective + deterministic task engine, recommendations/planning; W8 review-all approval centre (`{plan_id, operation_ids}`); W9 execution + `pending_validation` candidate + change sets; W10 runtime validation, atomic activation/rejection, reconciliation, report; W11 active-only exports, evaluation, security/e2e tests; W12 hardening, demo, writeup (**buffer week, no new features**). Cut-line order defined in doc 12 §4 — never cut validation-before-activation, approval enforcement/explicit selection/no auto-approval, encoding/Excel policy, formula neutralisation, original immutability, determinism tests or offline false-repair measurement.

---

## 15. Mini-to-major strategy summary

Full strategy: [13_Mini_to_Major_Project_Strategy.md](./13_Mini_to_Major_Project_Strategy.md).

- **Mini = one complete, safe, measured vertical slice** on CSV/TSV/XLSX, single machine, deterministic core, review-all approval, validation-before-publish, tests, per-dataset evaluation on D3 + D4 tasks + Raha subset, **~8 frontend route groups**, **~148 h build within 180–240 h**. Basic schema candidates stay in; full matching, ER, cross-file ops, remaining 7 detectors, recipes reuse, mean/median/mode or model imputation, real LLM, RAG, MCP, Postgres/S3/Redis, monitoring, auto-approval are deferred deliberately.
- **Major = widen the slice along research-relevant axes** using the same contracts: full weighted matching & ER with evaluation, cross-file operations & integrated D4 tasks, reusable guarded recipes, five bounded LLM tasks + RAG with citations (value-free card only), MCP connectors, production adapters/monitoring, calibration/user-effort/downstream-ML studies, and any approval-policy study only after labelled evaluation.
- **Strongest depth areas (priority order):** (1) false-repair rate + task-level correctness (Phase 1 per-dataset, Phase 2 integrated multi-file); (2) approval-policy effectiveness only after labelled calibration (Phase 2/3; MVP review-all); (3) calibration of matching/ER evidence labels; (4) guarded reusable recipes; (5) runtime validation vs offline false-repair evaluation study; (6) honest ablation of where value-free LLMs help.
- **Anti-overcomplexity rules (R1–R12):** no "9 agents" (five bounded LLM tasks max, Phase 3); one backend + one worker; no vector DB until retrieval is evaluated; never execute arbitrary code or arbitrary user regex; must work with LLM disabled; no raw cell values/sample rows to any LLM (external or local); later features additive behind flags; no metric claim without a harness run; no new feature without an evaluation plan; time-box experiments; review-all conservative policy in MVP; this documentation set is the scope contract; cut polish not safety.
- **Thesis narrative:** deterministic, validation-first multi-file data preparation with typed operations, review-all human approval, pre-activation validation and honest offline evaluation plus task-answer correctness; then extended and ablated with full matching, ER, cross-file operations, recipes and value-free optional LLM assistance — honest about related work (AutoDCWorkflow, TR-Agent, UniClean PVLDB vs ICDE, etc.), no first-of-kind agentic cleaning claims, full texts and licences verified before precise claims.

---

## 16. Prioritised features: now, later, never

| Priority | Features |
|---|---|
| **NOW — Phase 1 MVP** | Multi-file CSV/TSV/XLSX upload + async import with strict validation (encoding/BOM/UTF-16/CP1252 before NUL rejection, isolated child parse 120 s, Excel policy + number-format metadata) and raw-first Parquet versions; profiling + quality snapshot (read-only analytics); **8 core detectors of 15-type taxonomy**; structured rules store; **structured objective form + limited predefined NL templates + deterministic task-execution engine** with unsupported/ambiguous handling and per-dataset tasks; recommendation engine with decision policy/risk/five confidence labels; **basic schema candidates with separate relationship decisions**; 11 typed operations (`fill_missing` only `constant`/`dictionary`, never identifiers/dates; fixed reviewed patterns, no user regex); plan builder + dry-run preview; **review-all approval centre** with server-side enforcement, explicit `operation_ids` selection and **no auto-approval**; executor creating **`pending_validation` candidate**; independent runtime validation with scope/distribution/task guards and **validation-before-publish atomic activation/rejection + reconciliation**; report/exports **active-only** (HTML/JSON/CSV/XLSX/recipe/audit bundle); canonical job queue/state machine/SSE; rollback; ~8 frontend route groups; full test suite incl. security/encoding/Excel/parser isolation/Windows; evaluation harness + D3 + **D4 per-dataset tasks** + Raha subset; LLM adapter stub with value-free context-card contract |
| **SOON — Phase 2** | Full weighted schema-matching scorer + review UI; entity resolution (blocking, comparators, clusters, optional Splink) + review UI + hard-negative tests; remaining 7 detectors; 6 cross-file operations + integrated D4 tasks; optional `mean`/`median`/`mode` fill strategies only if evaluated; recipes with compatibility checks; richer rules/reports; member roles; Phase 2 evaluation (Valentine, ER pairs, user study, ablations) |
| **LATER — Phase 3** | LLM providers + prompt registry + budgets + payload inspector (value-free context card only, no raw values/sample rows); five bounded LLM tasks; RAG knowledge base with citations; `impute_model`; LangGraph decision; auto-approval policy evaluation only after labelled calibration (not shipped automatically); ablation A1/A7; calibration study |
| **LATER — Phase 4** | MCP read-only connectors + controlled export to new destinations; PostgreSQL/S3/Redis/multi-worker; Docker deployment; monitoring & alerts; governance/retention/admin; Parquet/JSONL & `.xls` paths; downstream ML utility study; load tests/runbooks |
| **NEVER (explicit non-goals)** | Executing user/LLM-supplied code, macros or raw SQL; arbitrary user-supplied regex in MVP; sending raw cell values or sample rows to any LLM (external or local); auto-approving operations without labelled evidence (no auto-approval in MVP); auto-deleting suspicious rows; auto-merging entities; auto-resolving ambiguous dates; auto-converting units; auto-imputing identifiers/dates; streaming/100M-row engine; BI/notebook/dashboard builder; custom vector DB or agent framework; microservices/K8s in Phases 1–2; regulatory-compliance claims; "first AI data cleaning agent" claims |

---

## 17. Top technical risks and mitigations

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | **Over-scoping** (9 agents, LLM, RAG, ER, MCP, prod stack, full frontend in 12 weeks) | Nothing finished well | Phase gates, anti-overcomplexity rules R1–R12, M0 scope freeze, cut-line order in doc 12 §4, ~8 frontend route groups, 148 h build vs 180–240 h budget |
| 2 | **False repairs / destructive changes** (wrong date order, eager missing imputation, wrong merge) | Core value destroyed | Conservative decision policy, raw-first ingestion, ambiguity preserved & flagged, `fill_missing` only constant/dictionary from confirmed rules (never identifiers/dates), confidence/risk labels, review-all approval, validation-before-activation, offline FRR as primary metric |
| 3 | **False merges in entity resolution** (Phase 2) | Severe data corruption | Multi-attribute evidence, blocking + comparators, hard-negative tests (shared phone/address), risk `critical`, never auto-merge, human cluster review; relationship decisions separate from plan approvals |
| 4 | **Publishing unvalidated data / crash windows** (validation after publish, worker crash mid-run) | Unsafe data exported; lost good version | Candidate lifecycle `pending_validation` → independent validation → atomic activation (`active`/`superseded` + pointer) or `rejected_validation`/`failed` with prior active unchanged; startup reconciliation re-enqueues stale pending validation, never auto-activates; orphan blobs swept after 24 h grace; `execute_plan` max_attempts=1 never auto-retried |
| 5 | **Validation blocks legitimate work or misses harm** | Trust or safety failure | Test on valid reference plans (false-block rate), harmful-plan injection set, configurable tolerances with conservative defaults, blocking cannot be overridden; runtime validator separate from offline FRR/precision metrics |
| 6 | **LLM hallucination / prompt injection / privacy leak** | Unsafe suggestion, privacy breach | LLM off by default, **value-free context card only for external and local**, no raw cell values/sample rows, allowlist serializer + canary tests, PII warning on user-authored text + payload inspector, no raw-value opt-in, no `get_sample_values`, untrusted-output validation, registry-only ops, LLM never executes/approves/raises confidence, budgets/circuit breaker |
| 7 | **Parser/upload attacks and crashes** (zip bombs, macros, malformed CSV/XLSX, huge files, encoding confusion, hangs) | Worker outage, security incident | Hard streaming caps, archive guards, strict validation, **encoding detection before binary/NUL rejection**, isolated child-process parse/probe with parent-enforced 120 s kill, Excel value/format/formula policy, fixed reviewed patterns (no user regex), job lease/timeouts, staging cleanup, security tests |
| 8 | **Performance at 250k rows** misses targets | Poor demo/UX | DuckDB read-only columnar analytics, vectorised pandas on staging, sampling where appropriate, benchmark runtime **and worst-case memory** before claiming supported performance, Week 6 gate, Polars evaluation as fallback |
| 9 | **Scope ambiguity in evaluation** (CleanBench/AutoDCWorkflow/TR-Agent/Valentine access/licence, "LLM demo" pressure, UniClean PVLDB vs ICDE confusion) | Delays or unsupported claims | Own D3/D4 as reliable core; licence/access checks and full-text reading before use; per-dataset tasks Phase 1; no claim without harness run; targets marked as targets; no fabricated numbers/comparability |
| 10 | **Solo-developer schedule slip** (exams, illness, frontend overrun) | Incomplete MVP | **148 h build vs 180–240 h available = 32–92 h buffer (~18–38%)**; reduced MVP route set; API-first development; weekly milestones; explicit cut-line; buffer week 12; cut optional polish, not safety invariants |
| 11 | **Architecture drift / contradictions between docs and code** | Rework, thesis inconsistency | This blueprint + ADRs (001–023) as source of truth; ADR change process; additive migrations behind flags; contract tests; cross-doc schema/enum consistency checks |
| 12 | **Schema/ER matcher overfits demo patterns** | Weak generalisation | Phase 1 basic matcher clearly separated from Phase 2 full weighted scorer; public benchmark evaluation (Valentine, ER pairs), per-scenario reporting, visible feature evidence, calibrated bands |
| 13 | **Multi-worker/Postgres upgrade bugs** (Phase 4) | Production unreliability | Dual-dialect CI from Phase 2, idempotent handlers + conditional lease writes, canonical job schema under concurrency, adapter abstraction |
| 14 | **Windows-specific file handling issues** (locked files, cross-volume replace, path limits, SQLite WAL/backup) | Data corruption/lost time | Same-volume `os.replace`, closed handles, `fsync`, path containment, SQLite WAL/backup notes, Windows CI tests, path-agnostic code |

---

## 18. Research opportunities (honest)

1. **Safety–utility evaluation of multi-file preparation**: joint measurement of detection/repair, **offline false-repair rate**, and **task-answer correctness** on controlled + natural error benchmarks (Phase 1 per-dataset, Phase 2 integrated cross-file), with cluster-level uncertainty.
2. **Approval-policy effectiveness (Phase 2/3 only)**: empirical study of review-all vs approve-all and, only after labelled calibration, whether a selective/auto-approval policy could reduce reviewer effort without increasing false repairs (simulated policies + small user study; RQ7). Not shipped in MVP.
3. **Calibration of schema/ER evidence grades**: mapping matcher scores to ordinal labels that mean the same thing across datasets; reliability diagrams on Valentine/ER pairs and the domain bundle.
4. **Guarded reusable recipes**: schema-signature compatibility and drift warnings; measuring reuse safety and cost reduction (A6), connecting to recent guarded-cleaning-program work (e.g., TabClean) without claiming priority.
5. **Runtime validation vs offline quality study**: which independent pre-activation checks catch which harmful transformations, at what false-block cost, and how runtime guard outcomes relate to offline manifest-based FRR/precision (harmful-plan injection suite).
6. **Where value-free LLMs actually help**: ablation-driven evidence on structured-objective parsing, plan suggestion, semantic matching and narrative — using only the value-free context card for public/real data, reporting negative results too, with any sample-value exploration restricted to isolated synthetic experiments.

---

## 19. MVP acceptance checklist (from the proposal, with targets)

- [ ] User can create a project and upload multiple CSV/XLSX files; sheet selection and async import (`POST /files/{id}/import` → `202 {job_id, file_id}`) work.
- [ ] Original files are preserved with stable UUIDv4 identifiers and checksums (SHA-256; verified unchanged after runs).
- [ ] Profiles show schema, row counts, nulls, duplicates and basic numeric/date statistics.
- [ ] Issue records point to the affected dataset, column and row(s), with evidence, covering the 8 core detector types.
- [ ] Basic schema mappings are presented as candidates (name similarity, type compatibility, basic value overlap) with separate relationship decisions (confirm/reject/edit) and independent of plan approvals.
- [ ] The structured objective (form or limited predefined NL template) maps to a validated `Objective`; unsupported/ambiguous requests are surfaced; the deterministic task-execution engine computes per-dataset requested outputs/answers.
- [ ] Review-all approval decisions are recorded and enforced by the backend; no auto-approval setting/state/path exists; execution requires explicit `{plan_id, operation_ids}` where all selected are approved and no operation is pending.
- [ ] Execution runs on a staged working copy and creates a candidate dataset version in `pending_validation`, leaving the current version and original untouched; `execute_plan` has `max_attempts=1`.
- [ ] Independent runtime validation gates activation: on pass one atomic transaction sets candidate `active`, previous `active` `superseded` and updates `current_version_id`; on blocking failure candidate is `rejected_validation` (infrastructure error → `failed`), prior active unchanged, run `needs_attention`, cleaned-data/recipe/audit exports locked while validation JSON remains inspectable; startup reconciliation re-enqueues stale pending validation and never auto-activates; orphan candidate blobs swept after 24 h grace.
- [ ] User can download cleaned output, report, pipeline/recipe and audit details — cleaned data/recipes only from `active` validated versions.
- [ ] Test suite covers parser/encoding errors (UTF-8/UTF-8 BOM/UTF-16LE/BE/Windows-1252), Excel policy (`00000`, formats, cached/uncached formulas), isolated parser timeout kill, ambiguous dates, duplicates, false-merge cases (duplicate-row false positives in MVP; entity hard-negatives in Phase 2), failed validations/candidate rejection and rollback.
- [ ] The demonstration reports measured metrics produced by the evaluation harness — including **offline false-repair rate/repair precision** vs manifests, per-dataset task-answer correctness and runtime validation block rate, clearly separated — not unsupported accuracy claims; no integrated five-file cross-file correctness claim.

*Scope note:* items 1, 5 and 8 refer to multi-file upload and per-dataset cleaning in Phase 1; integrated cross-file tables/analysis are Phase 2 and are not part of M1 acceptance.

---

## 20. Documentation index

| Doc | Title | What it contains | Read if you need… |
|---|---|---|---|
| [01](./01_Project_Vision.md) | Project Vision | Vision, principles P1–P10, personas, objectives O1–O10, capability map A–J, scope by phase, FR-01…FR-14, NFR targets, success criteria, glossary, assumptions; Phase 1 structured objective + per-dataset scope + validation-before-publish | The "why", scope boundaries and requirements |
| [02](./02_Existing_Solutions_and_Research.md) | Existing Solutions and Research | Deep analysis of OpenRefine, pandas/Polars/DuckDB, Great Expectations, Pandera, Deequ, Cleanlab, Data Wrangler, ydata-profiling, auto-sklearn; classical research; 2025–26 LLM/agentic papers (verified metadata; AutoDCWorkflow vs TR-Agent comparison; UniClean PVLDB vs ICDE clarification); ER & schema matching; LangGraph/RAG/MCP; licence/activity snapshot (17 Dec 2026); verification status; differentiation & do-not-claim list | Related work chapter and honest positioning |
| [03](./03_System_Architecture.md) | System Architecture | Drivers, context/container/component Mermaid diagrams, package layout and dependency rules, storage layout, data flow, approval sequence, run state machine, canonical job-queue design, candidate version lifecycle, agent interaction flow, failure handling table, trust boundaries, dev/prod deployment views, scaling, config & observability, Windows notes | How the system is structured and runs |
| [04](./04_Technology_Stack.md) | Technology Stack | Per-technology purpose/alternatives/pros/cons/MVP verdict (frontend, backend, data processing, validation, AI/ML, storage, queue, reporting, testing); Python 3.12+; UUIDv4; encoding/Excel policy; isolated parse timeout; rejected options; costs; version-pinning policy | What we build with and why |
| [05](./05_AI_and_Agent_Architecture.md) | AI and Agent Architecture | A/B/C architecture comparison; detailed evaluation of all nine proposed agents; recommended hybrid; five LLM tasks; value-free context card (no `sample_values`); no raw values to any LLM; tool tools value-free; structured output validation; LangGraph evaluation; RAG design (Phase 3); MCP evaluation; local vs hosted; hallucination controls; cost/latency budgets; failure mitigations | Where AI is allowed, bounded, and how it is evaluated |
| [06](./06_Database_Design.md) | Database Design | Conventions (UUIDv4), ER diagrams (MVP + Phase 2/3), full column specs per table, enums (version statuses, canonical job schema, relationship decisions, approval states), cross-table invariants, indexes, storage mapping, retention & deletion, SQLite→PostgreSQL notes, capacity estimate | Schema, invariants and persistence |
| [07](./07_API_Specification.md) | API Specification | Conventions, RFC 9457 error model, JSON resource examples, all endpoints by group with errors, structured objective input, async import 202, plan selection/execution explicit `operation_ids`, relationship decisions, active-only downloads, auth, permission matrix, Phase 2/3 reserved endpoints, OpenAPI/client notes | Exact REST contract |
| [08](./08_Frontend_Product_Design.md) | Frontend Product Design | Design goals, IA/sitemap Mermaid, ~8 MVP route groups vs full 15-page reference, UX patterns and design system, detailed specs for all 15 pages (deferred ones marked), Phase 2/3 screens, critical flows, UI state matrix, edge states, accessibility/performance/content rules | Screen-by-screen build spec (MVP subset) |
| [09](./09_Data_Processing_Workflow.md) | Data Processing Workflow | Pipeline overview and shared contracts; capabilities A–J: ingestion (encoding/isolated parse/Excel policy), profiling (+quality snapshot), detection (15-type taxonomy; 8 Phase 1 detectors), schema matching (basic Phase 1 vs full Phase 2), entity resolution, recommendations/decision policy/confidence/risk/operation registry, human-in-the-loop contract, execution, runtime validation catalogue (vs offline metrics), reporting; 14-step end-to-end workflow with API/DB/failure mapping and phase table | How data is actually processed, step by step |
| [10](./10_Security_and_Reliability.md) | Security, Privacy and Reliability | Objectives, threat catalogue T-01…T-21, upload/zip-bomb/macro/formula-injection controls, encoding/Excel/parser isolation, path safety + Windows notes, authorization model, auth/session policy, API/frontend security, value-free AI privacy & prompt-injection defences, PII/logging/retention, audit logging, canonical job reliability & crash consistency, validation-before-publish candidate lifecycle, limits, backup/DR, kill switches, security test plan, explicit limitations | Threat model and safety controls |
| [11](./11_Datasets_and_Evaluation.md) | Datasets and Evaluation Plan | Research questions RQ0–RQ7, dataset portfolio D1–D7 with licences/verification status, synthetic corruption bundle spec and manifest format, domain multi-file bundle (Phase 1 per-dataset tasks; Phase 2 integrated), metric definitions (offline FRR vs runtime validation), baselines B1–B6 (AutoDCWorkflow shortlist; value-free B3), ablations A1–A7, protocol, harmful-plan injection set, statistical reporting, **targets (not results)**, harness layout, ethics, threats to validity, phase mapping | How claims will be measured |
| [12](./12_Development_Roadmap.md) | Development Roadmap | Four phases with features, dependencies, tasks + **hour estimates**, deliverables, testing requirements, risks, DoDs; 12-week week-by-week timeline with 180–240 h budget (~148 h build + buffer); dependency graph; milestone gates M0–M4; MVP acceptance checklist mapping; FR traceability | What to build, in what order, when it is done |
| [13](./13_Mini_to_Major_Project_Strategy.md) | Mini-to-Major Project Strategy | Strategic decision, mini non-negotiables (8 core detectors, review-all, validation-before-publish, structured objective), deferral table with cheap-exit design, major additions with evidence requirements, strongest depth/research areas, anti-overcomplexity rules R1–R12, proposal reconciliation, academic packaging (thesis/demo/publication), feature decision checklist | What belongs in mini vs major and how to avoid over-scoping |
| [14](./14_Technical_Decisions.md) | Technical Decisions (ADRs) | ADR-001…ADR-023 with context, decision, consequences, alternatives, revisit triggers; decision dependency sketch; open questions Q1–Q9; how to change an ADR | The authoritative "why" behind each architectural choice |
| **MASTER** | Master Project Blueprint (this file) | Consolidated summary of everything above, resolved contradictions, final architecture, priority lists, risks, research opportunities, checklist, index | The one document to read first or share |

### 20.1 Key cross-document anchors (quick reference)

| Topic | Value |
|---|---|
| Identifiers | **UUIDv4** application-generated (`uuid.uuid4`); Python **3.12+**; ordering via timestamps/sequence |
| Version statuses | `pending_validation, active, superseded, rejected_validation, failed` (only `active` exportable/current) |
| Run statuses | `created, running, awaiting_review, approved_for_execution, executing, validating, completed, needs_attention, failed, cancelled` |
| Run stages | `profiling, detecting, matching, planning, review, execution, validation, reporting, done` |
| Plan statuses | `draft, awaiting_approval, partially_approved, approved, rejected, executed, superseded` (computed; execution needs ≥1 approved and no pending; explicit `operation_ids`) |
| Operation approval states | `pending, approved, rejected, deferred, superseded` (review-all only; `auto_approve`/`auto_approved` reserved, never produced) |
| Relationship confidence labels & decision | Confidence: `rule_confirmed, strong_evidence, candidate, speculative, unknown` (no `weak`); Decision: `candidate, approved, rejected, edited` |
| Issue taxonomy | 15 types total; Phase 1 implements 8 core: `missing_values, duplicate_rows, type_inconsistency, invalid_format, ambiguous_date, representation_inconsistency, outlier, invalid_category` |
| Job kinds | `upload_probe, import_file, profile_dataset, detect_issues, match_schemas, build_plan, execute_plan, validate_version, generate_report, export_bundle` |
| Job schema | Statuses `queued, running, succeeded, failed, cancelled, dead` (no `timed_out`); fields include `available_at`, `locked_by`/`worker_id`, `lease_expires_at`, `heartbeat_at`, `timeout_seconds` default 300, `attempt`, `max_attempts` default 2 (`execute_plan` forced 1), `priority`, `payload_json`, `result_json`, `error_json` |
| Artifact kinds | `profile_report_html, quality_report_html, quality_report_json, cleaned_csv, cleaned_xlsx, validation_report_json, change_set_parquet, affected_rows_json, recipe_json, recipe_python, audit_bundle_zip, sample_rows_json` |
| Validation groups (runtime) | `schema, integrity, operation_postcondition, operation_scope_guard, distribution_guard, task, provenance`; offline metrics separate in harness |
| Limits (MVP defaults) | 50 MB/file, 10 files/request, 250k rows/sheet, 50 columns, 20 sheets, 200 MB uncompressed / 100:1 ratio / 2,000 entries (XLSX), 120 s parse/probe isolated child timeout, 300 s default job `timeout_seconds`, ≤ 25 ops/plan, JSON ≤ 1 MB, upload rate 20/min/user, auth rate 10/min/IP, no user-supplied regex |
| Frontend MVP scope | ~8 route groups of 15-page reference design (doc 08 §1.1.1) |
| Phase budget | Phase 1 ~148 h build + 32–92 h buffer within 180–240 h; Phase 2 ~190–240 h; Phase 3 ~110–150 h (partly optional); Phase 4 ~190–240 h |
| LLM tasks (Phase 3) | `parse_objective, suggest_plan, semantic_column_match, suggest_rules, explain_summary`; value-free context card only; no raw values/sample rows to any LLM (external or local) |
| Recorded dates | Documentation dated 17 December 2026 (updated 18 December 2026 for audit reconciliation); date-sensitive external facts (papers, repo licences/activity, MCP spec revision) verified on 17 Dec 2026 and must be re-verified before thesis submission or implementation |

### 20.2 Items to verify before implementation or citation

1. **2026 papers** (CleanAgent, AutoDCWorkflow, Cocoon, TabClean, TR-Agent, UniClean, "Cleaning or Recalling?", CleanBench, and others in doc 02): metadata verified (title/venue/abstract) on 17 Dec 2026; **full texts not yet read** — read before citing specific numbers, methods or claims. Distinguish **UniClean PVLDB 2025 (Ding et al.)** from the separate **ICDE 2025 UniClean paper**; verify bibliographic metadata.
2. **Dataset licences/access:** CleanBench data terms, AutoDCWorkflow benchmark access, Magellan/DeepMatcher pair-set licences, Valentine Zenodo terms, Raha dataset licence details; record in `evaluation/datasets/LICENSES.md`; no fabricated numbers or comparability.
3. **MCP specification** revision (2026-07-28 observed on 17 Dec 2026) and details against `spec.modelcontextprotocol.io` before Phase 4.
4. **Exact dependency versions** (PyPI/npm) at implementation start; **Python 3.12+** compatibility check (doc 04 §11).
5. **Commercial product capabilities** before any comparison table (dated citations required).
6. **SQLite/Windows behaviour** of `os.replace`, WAL, closed handles, path limits and `.backup` under concurrent access during setup.

---

## 21. Planning outcome

This documentation set (`documentation/01_Project_Vision.md` … `14_Technical_Decisions.md` + `MASTER_PROJECT_BLUEPRINT.md`) is the complete planning deliverable for DataRescue AI. It defines what to build first, what to defer, how the system is structured and secured, how its claims will be measured, and what will not be claimed. **Planning stops here:** the next action is the Week 1 implementation preparation described in [12_Development_Roadmap.md](./12_Development_Roadmap.md) §4 — M0 scope review, repository scaffold, and dataset-generation scripts.
