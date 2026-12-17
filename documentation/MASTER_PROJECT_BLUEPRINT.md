# DataRescue AI — Master Project Blueprint

> **DataRescue AI: An Intelligent Autonomous Data Cleaning and Repair Platform**
> **Document:** `MASTER_PROJECT_BLUEPRINT.md` · v1.0 · 17–18 December 2026
> **Status:** **Planning only — complete.** No application code, dependencies, frontend or backend have been created. Every design statement, limit, target and metric in this documentation set is a plan to be implemented and measured, not a achieved result.
> **Purpose:** Single source of truth and navigation map for the full planning documentation set (`01`–`14` + this blueprint).

---

## 1. Executive summary

DataRescue AI is a planning-stage design for a **task-driven, multi-file data preparation web application** for B.Tech Artificial Intelligence & Data Science, starting as a 12-week mini project (Phase 1 Core MVP) and expanding into a major project (Phases 2–4).

**What it does (MVP):** a user uploads several related messy CSV/TSV/XLSX files, describes the analysis they want in plain language, and receives: profiles and a quality snapshot; detected data-quality issues with evidence and affected rows; basic cross-file schema candidates; evidence-graded cleaning recommendations with risk levels; a typed, editable, previewable cleaning plan; a human approval centre that the backend enforces; safe execution on a working copy producing a new immutable dataset version; an independent validation report with regression guards that can **block** publication; and downloadable cleaned files, reports, change logs, a recipe and an audit bundle — with originals preserved and checksummed. **The MVP works fully with no LLM at all.**

**What makes it different:**

1. **Conservative repair as a measurable safety property** — the **false-repair rate** (valid cells wrongly modified ÷ valid cells exposed) and **task-answer correctness** are primary metrics, not afterthoughts.
2. **Validation-first** — an independent validator with postconditions, regression guards and task-aggregate checks gates publication; blocking failures lock cleaned-data exports.
3. **Bounded autonomy** — default review-all; optional auto-approval only for `rule_confirmed`, low-risk operations; never auto-approve deletes, merges, identifier/date imputation, unit conversion or ambiguous-date resolution.
4. **Closed typed operation registry** — no arbitrary code, no SQL generation, no LLM-authored execution; recipes are deterministic and reusable.
5. **Optional, bounded AI** — five LLM tasks (Phase 3) behind an off-by-default adapter that sees only a redacted context card, never raw cell values, and never executes anything.

**What it does not do:** claim "first agentic/LLM/RAG data cleaning system"; run arbitrary user/LLM code; replace enterprise data-governance platforms; auto-repair unknown domain facts; certify regulatory compliance; serve as a BI tool. Related systems (CleanAgent, AutoDCWorkflow, Cocoon, RetClean, TabClean, UniClean, Raha, OpenRefine, Great Expectations, Splink, etc.) already cover many individual components — the project's contribution is the **combination and evaluation** of the safety mechanisms across multiple related files.

---

## 2. Problem, users and positioning

| Aspect | Summary |
|---|---|
| **Problem** | Analysts spend large shares of project time finding and fixing messy data; fixes are often ad hoc, undocumented and irreversible; single-table cell-repair tools do not address multi-file mismatches; LLM cleaning systems are impressive but hard to audit or reproduce. |
| **Users (MVP)** | Individual analysts / analysts-to-be (primary persona), data science students/researchers, small business owners, project guides/evaluators reviewing the workflow |
| **Job to be done** | "I have several related files that disagree with each other and I need a trustworthy cleaned dataset plus a requested summary, without silently losing or corrupting my data." |
| **Value proposition** | Safe, explainable, reversible preparation of related files with a visible approval record and an independent validation proof — usable offline and without an LLM. |
| **Product principles (P1–P10)** | Originals sacred; no silent destructive change; explainable recommendations; deterministic by default; AI as optional bounded assistant; human authority with risk-proportional review; evidence grades not fake probabilities; typed operations only; validation before publication; reproducibility and auditability ([01](./01_Project_Vision.md) §4) |
| **Success (product)** | The D4 demo scenario works end-to-end with measurable, non-spurious validation output and unmodified originals ([01](./01_Project_Vision.md) §10). |
| **Success (research)** | Measured detection P/R/F1, false-repair rate, repair precision, schema/ER metrics (Phase 2), task-answer correctness, integrity/block rates, time/memory/LLM cost, approval effort — all reported with protocol and uncertainty ([11](./11_Datasets_and_Evaluation.md)). |

---

## 3. Contradictions resolved and key judgments

The original proposal and the project title contained several tensions. This blueprint resolves them explicitly; the resolution is binding across all documents.

| # | Tension | Resolution | ADR / where |
|---|---|---|---|
| 1 | Title says **"Autonomous"**; principles/proposal require **human approval** | **Bounded autonomy**: autonomous in analysis and proposal; mutation by default needs review; opt-in auto-approval only for `rule_confirmed` + low-risk deterministic operations; never for deletes, merges, identifier/date imputation, unit conversion, ambiguous dates; approval and validation gates enforced server-side; blocking validation failures cannot be overridden in the MVP | ADR-015; 01 §4; 09 §7–8; 10 §4.3 |
| 2 | **"Nine AI agents"** framing vs deterministic reality and 12-week scope | Keep all **nine responsibilities**, but implement them as eight deterministic services plus at most **five bounded optional LLM tasks** in Phase 3 (objective parsing, plan suggestion, semantic column matching, rule suggestions, narrative). No agent loops in MVP | ADR-002, ADR-003; 05 §3; 13 §6 R1 |
| 3 | **RAG** for data dictionaries/rules in the MVP | MVP uses a **structured `rules` table** (deterministic lookup, citations). RAG is Phase 3 for unstructured documents, must prove value (A1), starts with FTS5 + local embedding rows, no standalone vector DB | ADR-008; 05 §7; 13 §4 |
| 4 | **LangGraph** orchestration | Not in MVP. Explicit DB-backed state machine + `jobs` table. Revisit Phase 3 only on stated triggers (> 3 conditional branches, multi-step LLM tool loops, replay needs) | ADR-003; 05 §6 |
| 5 | **MCP connectors** | Phase 4 only; read-only by default; controlled write to new destinations only; never used for internal tool calls | ADR-009; 05 §8 |
| 6 | **"AI-powered" positioning** vs the product must work without an LLM | LLM adapter **disabled by default**; context card only (no raw cells); CI runs full suite with LLM disabled and mock; LLM features retained only if measured to help | ADR-014; 05 §9; 11 §5 A7 |
| 7 | **Production stack** (Postgres, S3, Redis, microservices) vs solo 12-week build | MVP: modular monolith (API + worker), SQLite WAL, local blob store, DB job queue. Adapters designed for later swap to Postgres/S3/Redis; no microservices/K8s | ADR-001, 005–006, 010–012; 03 §11 |
| 8 | **Evaluation dataset optimism** (CleanBench etc. as core) vs availability/licence uncertainty | MVP evaluation rests on own deterministic D3 corruption bundle + D4 domain bundle; Raha subset as natural-error benchmark; CleanBench, AutoDCWorkflow, Valentine, Magellan used only after licence/access verification; no numbers claimed from unread papers | 11 §2; 02 §10 |
| 9 | **Recipes** promised for the MVP vs dependency on proven plans | MVP exports recipe JSON/Python text; recipe reuse/apply with schema compatibility is Phase 2 | 12 §3.1; 13 §3 |
| 10 | **Proposal's 6 phases** vs this blueprint's 4 phases | Blueprint Phases 1–4 map to proposal Phases 1–6 (Phase 1 = proposal foundations→proof; Phases 2–4 = research→major) | 12 §1; 13 §7 |

---

## 4. Final architecture

### 4.1 System context and containers

```mermaid
flowchart TB
    U["Analyst (browser)"] -->|"HTTPS / localhost"| WEB["Next.js App Router frontend<br/>(React, TS, Tailwind)"]
    WEB -->|"/api/v1 proxy"| API["FastAPI API<br/>authN, object authZ, validation,<br/>state machine, enqueue jobs"]

    subgraph Server["Single machine (MVP) · modular monolith"]
        API --> DB[("SQLite (WAL)<br/>→ PostgreSQL (Phase 4)")]
        API --> BLOB[("LocalBlobStore<br/>originals, Parquet versions, artifacts<br/>→ S3-compatible (Phase 4)")]
        API -->|"enqueue / SSE events"| DB
        W["Worker process<br/>python -m app.worker"] -->|"claim jobs, lease, heartbeat"| DB
        W --> BLOB
        W --> SVC["Deterministic services<br/>profiler · detectors · matcher · recommender<br/>· executor · validator · reporter"]
        API --> SVC
        SVC --> DUCK["DuckDB + PyArrow<br/>(profiling, overlaps, diffs, XLSX reads)"]
        SVC --> PANDAS["pandas + NumPy + RapidFuzz<br/>(typed operations, detection helpers)"]
    end

    API -.->|"Phase 3, opt-in only,<br/>redacted context card"| LLM["LLM provider<br/>Disabled (default) / Mock / Local / Hosted"]
    API -.->|"Phase 4 only"| MCP["MCP external connectors<br/>read-only by default"]
```

### 4.2 Containers and their responsibilities

| Container | Technology | Responsibility (MVP) |
|---|---|---|
| **Web frontend** | Next.js App Router, React, TypeScript, Tailwind, TanStack Query/Table, Recharts | 15 pages; auth token in memory; SSE progress; review/preview/approval flows |
| **API** | FastAPI, Uvicorn, Pydantic v2 | Auth, project-scoped authorization, upload validation/probe, resource CRUD, plan/approval validation, enqueue jobs, SSE, report/artifact download, audit |
| **Worker** | `python -m app.worker` (same codebase) | Claim jobs from `jobs` table with lease/heartbeat; run `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`; atomic publish |
| **Database** | SQLite (WAL) → PostgreSQL | Metadata, runs/jobs/events, issues, recommendations, plans, approvals, executions, validation results, rules, artifacts index, audit, LLM accounting |
| **Blob store** | Local directory under `DATA_DIR` → S3-compatible | Immutable originals (`projects/{project_id}/sources/{file_id}/original.ext`), Parquet versions, artifacts; server-generated keys only; checksummed |
| **LLM provider (optional, Phase 3)** | Thin adapter: Disabled/Mock/Local/Hosted | Five bounded tasks only; allowlisted context card; structured output validation; deterministic fallback |

### 4.3 Storage layout (MVP)

```text
DATA_DIR/
  app.db
  projects/{project_id}/
    sources/{file_id}/original.{csv|tsv|xlsx}
    datasets/{dataset_id}/versions/{version_id}.parquet
    artifacts/{artifact_id}/{filename}
  tmp/{job_id}/            # per-job scratch, 24 h TTL
  staging/{execution_id}/  # working copies, atomically published then removed
```

### 4.4 Deployment views

| | MVP (local demo) | Phase 4 (production target) |
|---|---|---|
| Topology | Browser → Next.js `:3000` (proxies `/api` to FastAPI `:8000`); API + worker processes on one machine | Web (managed/container) → HTTPS → N API replicas → PostgreSQL, S3-compatible object storage, Redis/RQ workers |
| DB | SQLite file `data/app.db` | PostgreSQL |
| Storage | Local blob directory | S3-compatible bucket |
| Queue | `jobs` table + lease/heartbeat, single worker | Redis + RQ (or arq) workers, idempotent handlers |
| Optional | Docker Compose late MVP (`web`, `api`, `worker`) | Containers, monitoring, backups |

### 4.5 Architectural rules (non-negotiable)

- Every API query is **project-scoped**; foreign resources return **404** not 403.
- Only `storage/local.py` touches the filesystem; only `ai/` imports LLM client code; services depend on interfaces (`BlobStore`, `JobQueue`, `LLMProvider`).
- Heavy work is asynchronous through the durable `jobs` table; all handlers are idempotent; execution is **never auto-retried**; publish is atomic; originals are never opened for write.
- All mutations go through the **closed operation registry**; the LLM output is untrusted data and cannot execute anything.

---

## 5. Technology stack (summary)

| Layer | MVP choice | Later | Key rejected alternatives |
|---|---|---|---|
| Frontend | Next.js App Router + React + TypeScript, Tailwind (+ Radix/shadcn-style primitives), TanStack Query, TanStack Table, Recharts, openapi-typescript | Playwright E2E late MVP | GraphQL, tRPC, Streamlit, HTMX |
| Backend | Python 3.12+ (3.11+ min), FastAPI, Uvicorn, Pydantic v2 | — | Flask, Django, Litestar |
| Auth | argon2-cffi (Argon2id), PyJWT access JWT (15 min), rotating hashed refresh tokens (14 d, HttpOnly cookie, reuse detection) | SSO/OAuth, MFA | passlib, hosted auth |
| Database | SQLAlchemy 2 + Alembic, SQLite (WAL) | PostgreSQL | DuckDB as app DB, document DB |
| Data engine | pandas + NumPy for typed per-cell execution; DuckDB + PyArrow for profiling/SQL/overlaps/diffs; RapidFuzz; scikit-learn (Phase 2/3) | Polars if benchmarks demand; Splink optional Phase 2 | Spark, pandas-only, DuckDB-SQL-only ops |
| Excel / text | openpyxl (read-only values, export) + DuckDB `excel` extension (`.xlsx` reads); charset-normalizer for encoding; `.xls`/`.xlsm`/`.xlsb` rejected | python-calamine, `.xls` conversion Phase 3 | xlrd in MVP |
| Validation | Pandera + custom check framework (no Great Expectations in MVP) | GX if warehouse suites requested | Deequ, Soda |
| Jobs / storage | DB-backed queue + lease/heartbeat, single worker; LocalBlobStore | Redis + RQ; S3-compatible blob store | Celery in MVP, microservices, K8s |
| AI | Thin in-house LLM adapter (Disabled/Mock/Local/Hosted); OpenAI-compatible JSON outputs | Phase 3: prompt registry, local embeddings, SQLite FTS5 hybrid retrieval | LangGraph/LangChain in MVP, vector DB |
| Reports | Jinja2 HTML report + JSON; CSV/XLSX; recipe JSON + Python text; audit bundle ZIP | richer Phase 2 reports | ReportLab, PDF in MVP |
| Quality / DevOps | pytest, pytest-cov, httpx, ruff, Pyright/mypy (non-blocking), ESLint, Prettier, GitHub Actions; pip-audit/npm audit report-only | PostgreSQL CI service (Phase 2), Docker Compose (optional late MVP) | local-only checks |

*Version numbers are not chosen from memory; pin exact current stable versions at implementation start (doc 04 §11).*

---

## 6. AI and agent boundaries

### 6.1 The nine proposed "agents" → actual implementation

| # | Proposed agent | Actual form | LLM role | Phase |
|---|---|---|---|---|
| 1 | Data Profiling Agent | **Profiler** (deterministic, DuckDB/pandas) | None | 1 |
| 2 | Data Quality Detection Agent | **Detector registry** (deterministic + statistical; ML optional) | Optional rule suggestions (Phase 3, not execution) | 1 (+3) |
| 3 | Schema Matching Agent | **Matching service** (feature-based deterministic) | Optional semantic signal (Phase 3, candidate only) | 1 basic / 2 full |
| 4 | Entity Resolution Agent | **ER service** (normalisation, blocking, comparators, clustering) | Optional adjudication signal (Phase 3) | 2 |
| 5 | Cleaning Recommendation Agent | **Recommendation engine** (rules) + optional **LLM Planner** | `parse_objective`, `suggest_plan` (candidates only) | 1 / 3 |
| 6 | Data Cleaning Agent | **Execution engine** (deterministic, registry only) | **Never** | 1 |
| 7 | Validation Agent | **Validation engine** (deterministic, independent) | **Never** | 1 |
| 8 | Report Generation Agent | **Reporting service** (templates) + optional narrative | `explain_summary` (numbers only from verified report) | 1 / 3 |
| 9 | Workflow Orchestrator | **Run state machine + job queue** | **Never** | 1 |

### 6.2 The five LLM tasks (Phase 3, all optional, all schema-validated)

| Task | Input | Output | Fallback | Constraint |
|---|---|---|---|---|
| `parse_objective` | user's objective text (≤ 2,000 chars) | structured `objective` record (entities, measures, dimensions, constraints, requested outputs, ambiguities) | deterministic parser | schema-checked; no IDs invented |
| `suggest_plan` | context card + objective + candidate issues/ops list | proposed operations referencing **registry ops** + issue ids + rationale | template deterministic plan | operations only become recommendations; risk/confidence computed deterministically; never auto-approved |
| `semantic_column_match` | column names/aggregate profiles (no raw cells) | candidate correspondence with rationale | deterministic feature matcher | serves as one extra signal; human confirmation still required |
| `suggest_rules` | rule schema + column context | candidate rule definitions (value dictionary, range, etc.) with citations | structured rule store as-is | stored only after user confirmation; cited rules verified active |
| `explain_summary` | verified `ReportJSON` only | narrative text with numeric claims sourced from report | template narrative | numeric fidelity check; labelled AI-generated |

**What the LLM never sees:** raw cell values, sample rows, free-text cells, file paths, emails/phones/IDs. **What the LLM never does:** execute operations, choose risk level or approval state, raise confidence beyond deterministic evidence, call tools that act on data, approve anything.

**Context card** (the only dataset-derived payload): schema and column names (optionally redacted to aliases for hosted providers), inferred types and semantic hints, aggregate stats (counts, null rate, distinct count, rounded range), masked categories, issue summaries by type, candidate rules as quoted evidence, and the user objective. Serializer is allowlist-based; a payload inspector shows exactly what would be sent; mock-provider tests use raw-value canaries.

### 6.3 Architecture evaluation verdicts (doc 05)

| Option | Verdict |
|---|---|
| A. Modular deterministic pipeline (no LLM) | Recommended **baseline**; product default |
| B. LLM multi-agent system | **Rejected** for this problem: unreliable, unsafe, costly, untestable |
| C. Hybrid deterministic core + bounded LLM roles | **Chosen** (ADR-002) |
| LangGraph | **Not in MVP**; revisit Phase 3 against explicit triggers (ADR-003) |
| RAG / vector DB | **Not in MVP**; structured rules; Phase 3 FTS5 + local embeddings if justified (ADR-008) |
| MCP | **Phase 4 only**, read-only by default, never internal (ADR-009) |
| Local vs hosted LLM | Local preferred for sensitive domains; same card-only contract regardless (ADR-014) |

---

## 7. Data model summary

Full schema with ER Mermaid diagrams and every column: [06_Database_Design.md](./06_Database_Design.md).

### 7.1 Table groups

| Group | Tables | Notes |
|---|---|---|
| Identity & projects | `users`, `refresh_tokens`, `projects`, `project_members` (Phase 2) | UUIDv7 app-generated IDs; Argon2id; refresh token family + rotation; settings include `auto_approve_low_risk`, `llm_enabled`, `llm_provider`, `retention_days` |
| Sources & versions | `source_files`, `datasets`, `dataset_versions` | Immutable SHA-256 originals; Parquet versions with `parent_version_id`, checksum, status (`active`/`superseded`/`rejected_validation`/`failed_validation`), column metadata |
| Runs, jobs, events | `runs`, `jobs`, `run_events` | Run state machine, DB queue with lease/heartbeat, SSE timeline |
| Analysis | `profiles`, `relationships`, `issues`, `recommendations`, `quality_snapshots` | Profiles per dataset version; mapping candidates; issues with taxonomy type, severity, evidence, sample rows; recommendations with evidence and risk/confidence; `dqsnapshot@1` quality index |
| Planning & approvals | `plans`, `plan_operations`, `approvals` | Plan versioning per run; typed ops (`target_json`, `parameters_json`, preconditions, acceptance); approval states `pending/approved/rejected/deferred/auto_approved/superseded`; append-only approvals incl. `auto_approve` with `reviewer_id NULL` |
| Execution & validation | `executions`, `transformation_logs`, `validation_reports`, `validation_results` | Staging → atomic publish; change sets; independent checks with groups and blocking flags; report overall status `passed`/`passed_with_warnings`/`blocked` |
| Knowledge & reuse | `rules` (MVP), `recipes`, `entity_clusters`, `entity_cluster_members` (Phase 2), `knowledge_documents`, `knowledge_chunks` (Phase 3) | Structured rules first; recipes with schema signature; clusters require approval; RAG chunks with FTS5/embedding |
| Artifacts, audit, AI | `artifacts`, `audit_logs`, `llm_calls` | Artifacts with checksums and kinds (`quality_report_html/json`, `cleaned_csv/xlsx`, `validation_report_json`, `change_set_parquet`, `affected_rows_json`, `recipe_json`, `recipe_python`, `audit_bundle_zip`, `sample_rows_json`, `profile_report_html`); append-only audit; LLM metadata only |

### 7.2 Core enumerations

- **Run status:** `created`, `running`, `awaiting_review`, `approved_for_execution`, `executing`, `validating`, `completed`, `needs_attention`, `failed`, `cancelled`; **stages:** `profiling`, `detecting`, `matching`, `planning`, `review`, `execution`, `validation`, `reporting`, `done`.
- **Job kinds:** `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`; **job statuses:** `queued`, `running`, `succeeded`, `failed`, `cancelled`, `dead`.
- **Issue taxonomy (14):** `missing_values`, `duplicate_rows`, `duplicate_entities`, `invalid_format`, `type_inconsistency`, `outlier`, `invalid_category`, `unit_inconsistency`, `invalid_range`, `schema_violation`, `referential_integrity`, `record_conflict`, `ambiguous_date`, `representation_inconsistency`, `functional_dependency_violation`.
- **Confidence labels:** `rule_confirmed`, `strong_evidence`, `candidate`, `speculative`, `unknown` (ordinal evidence grades, **not probabilities** — ADR-018).
- **Risk levels:** `low`, `medium`, `high`, `critical` (context can raise, never lower; medium+ always requires approval; `critical` = entity merge/unit conversion/row filter).
- **Operation approval states:** `pending`, `approved`, `rejected`, `deferred`, `auto_approved`, `superseded`; **plan status:** `draft`, `awaiting_approval`, `partially_approved`, `approved`, `rejected`, `executed`, `superseded`.

### 7.3 Cross-table invariants (excerpt)

1. Every `dataset_versions` row has immutable `storage_key` and `checksum_sha256`; originals are never modified; only one `current_version_id` per dataset.
2. An `executions` row references only a plan whose status is `approved` or `partially_approved`; only operations with `approval_state IN ('approved','auto_approved')` may execute; `plan_hash` is re-verified by the worker.
3. Every executed operation has evidence, rationale and an approval row (human or policy).
4. `validation_reports.overall_status='blocked'` ⇒ cleaned-data/recipe/audit export requests return 409; reports/validation JSON still downloadable.
5. `auto_approved` only for deterministic `rule_confirmed` + `low` risk ops; never for the forbidden classes; assigned only server-side.
6. Audit log is append-only; no cell values in audit metadata.

---

## 8. API overview

Full contract: [07_API_Specification.md](./07_API_Specification.md). Base path `/api/v1`; JSON UTF-8; UUIDv7 opaque IDs; ISO-8601 UTC; Bearer access token; refresh cookie `HttpOnly; Secure; SameSite=Strict` scoped to `/api/v1/auth`; RFC 9457 Problem JSON errors; `202 Accepted` + job references for async work; SSE `GET /runs/{run_id}/stream` (with polling fallback); pagination `{items, total, limit, offset}`; `Idempotency-Key` on uploads/runs/execute/reports; OpenAPI 3.1 generated by FastAPI, TypeScript types generated in CI.

| Group | Representative endpoints |
|---|---|
| Auth & users | `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`; `GET /auth/me`; `PATCH /users/me`; `POST /users/me/password` |
| Projects | `POST/GET /projects`; `GET/PATCH /projects/{id}`; `POST /projects/{id}/archive|restore`; `DELETE /projects/{id}?confirm=true`; `GET /projects/{id}/overview`, `/audit-logs` |
| Files & ingestion | `POST /projects/{id}/files` (1–10 files multipart); `GET /projects/{id}/files`; `GET /files/{id}`; `GET /files/{id}/preview`; `POST /files/{id}/import`; `DELETE /files/{id}` |
| Datasets & versions | `GET /projects/{id}/datasets`; `GET /datasets/{id}`; `GET /datasets/{id}/versions`; `GET /datasets/{id}/versions/{vid}`; `GET .../profile`; `POST /datasets/{id}/rollback` |
| Runs, jobs, events | `POST /projects/{id}/runs`; `GET /projects/{id}/runs`; `GET /runs/{id}`; `POST /runs/{id}/cancel`, `/replan`; `GET /runs/{id}/jobs`, `/events`, `/stream`; `GET /jobs/{id}` |
| Issues & relationships | `GET /runs/{id}/issues`; `GET /issues/{id}`; `GET /issues/{id}/affected-rows`; `PATCH /issues/{id}`; `GET /runs/{id}/relationships`; `POST /relationships/{id}/decision` |
| Recommendations, plan, approvals | `GET /runs/{id}/recommendations`; `PATCH /recommendations/{id}`; `GET /runs/{id}/plan`; `POST /runs/{id}/plan/operations`; `PATCH/DELETE /plan-operations/{id}`; `POST /plan-operations/{id}/preview`, `/decision`; `POST /plans/{id}/bulk-decisions`; `POST /runs/{id}/execute` |
| Executions, validation, comparison | `GET /runs/{id}/executions`; `GET /executions/{id}`, `/operations`, `/changes`; `GET /runs/{id}/validation`; `GET /validation-reports/{id}`; `GET /runs/{id}/comparison` |
| Reports & artifacts | `POST /runs/{id}/reports`; `GET /runs/{id}/artifacts`; `GET /projects/{id}/artifacts`; `GET /artifacts/{id}`; `GET /artifacts/{id}/download`; `GET /runs/{id}/reports/latest` |
| Rules (MVP) | `GET/POST /projects/{id}/rules`; `GET/PATCH/DELETE /rules/{id}` (new version / deactivate) |
| Reserved Phase 2–4 | recipes, entity clusters, members, knowledge documents/search, MCP connectors |

**Permission model:** MVP owner-only per project; Phase 2 adds `owner`/`editor`/`viewer`. Cross-tenant resources return 404. Execution is refused (409) unless the plan is in a valid state and every selected operation is approved/auto-approved.

---

## 9. Frontend and UX summary

Full page specs: [08_Frontend_Product_Design.md](./08_Frontend_Product_Design.md). Design intent: calm, evidence-first, trust-building UI for non-experts; every proposed change shows what, where, why, evidence, confidence label, risk, expected impact and preview; nothing consequential happens without an explicit visible decision.

| # | Page | Route |
|---|---|---|
| 1 | Landing | `/` |
| 2 | Authentication | `/login`, `/register` |
| 3 | Main dashboard | `/dashboard` |
| 4 | Project workspace | `/projects/[projectId]` |
| 5 | File upload interface | `/projects/[projectId]/upload` |
| 6 | Dataset overview | `/datasets/[datasetId]` |
| 7 | Data profiling dashboard | `/datasets/[datasetId]/profile` |
| 8 | Data-quality issues | `/runs/[runId]/issues` |
| 9 | Cleaning recommendations | `/runs/[runId]/recommendations` |
| 10 | Transformation review (plan + approvals) | `/runs/[runId]/plan` |
| 11 | Before-and-after comparison | `/runs/[runId]/results` |
| 12 | Validation results | `/runs/[runId]/validation` |
| 13 | Processing history | `/runs/[runId]/history` (+ project History tab) |
| 14 | Reports & downloads | `/runs/[runId]/reports` |
| 15 | Settings (account/privacy/defaults; project settings + rules) | `/settings`, `/projects/[projectId]/settings`, `/rules` |

Phase 2/3 screens designed but not built in MVP: schema mapping review, entity cluster review, recipe library, knowledge base, AI assistant panel, member management. UI state matrix, edge/empty/error states, accessibility (keyboard, contrast, ARIA), performance (virtualised tables) and content rules are specified in doc 08 §2–5.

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
    FE->>API: POST /files, /files/{id}/import
    API->>DB: validate, store immutable original, Parquet v1, datasets, profile jobs
    W->>DB: claim profile_dataset → profiles, quality_snapshots
    U->>FE: Create run (select datasets, enter objective)
    FE->>API: POST /runs
    API->>DB: run(created), jobs detect_issues, match_schemas
    W->>DB: issues, relationships; build_plan → recommendations, draft plan(pending), run awaiting_review
    U->>FE: Review issues/recs, edit/preview, approve/reject/defer
    FE->>API: decisions
    API->>DB: approvals, plan status, audit
    U->>FE: Execute approved operations
    FE->>API: POST /runs/{id}/execute
    API->>DB: verify approvals + plan_hash, execution, job execute_plan
    W->>DB: staging apply → atomic publish new version, change sets, validate_version
    alt validation passed
        W->>DB: generate_report artifacts, run completed
        U->>FE: Download cleaned data, reports, recipe, audit bundle
    else blocking failure
        W->>DB: run needs_attention, validation blocked, cleaned exports locked
        U->>FE: revise plan and re-execute; reports still downloadable
    end
```

Step-by-step in one line: **1** create project → **2** upload files (validated/rejected individually) → **3** preview sheets and import to raw-first Parquet v1 → **4** profiling + dashboard → **5** create run with objective → **6** detect issues → **7** (MVP basic / Phase 2 full) schema relationship candidates → **8** recommendations + draft typed plan → **9** review: edit params, preview dry-run, approve/reject/defer; **[P2]** entity cluster review → **10** execute approved operations (server re-verifies state and hash) → **11** atomic publish new version + independent validation (blocking failure → `needs_attention`, exports locked) → **12** revise plan and re-execute if blocked → **13** inspect comparison, generate report and download artifacts → **14** [P2/P3] save/apply recipe, optional AI assistant.

**Run state machine (excerpt):** `created → running → awaiting_review → approved_for_execution → executing → validating → completed | needs_attention | failed`; `cancelled` from non-terminal states; revisions return `needs_attention/awaiting_review → awaiting_review`; rollback switches `current_version_id` and never deletes versions.

---

## 11. The safety model in one page

### 11.1 Decision policy (Capability F)

For each issue, the recommendation engine decides **leave / flag / replace / ask / reject** using deterministic rules: evidence strength, applicable structured rules, risk level of the candidate operation, and data class (identifier, key, date, free text). It never "guesses": missing emails, ambiguous dates, possible outliers and unknown categories are **flagged/kept**, not rewritten; recoverable values (e.g., category typo against a confirmed dictionary, unambiguous format normalisation) are replaced with evidence and confidence label.

### 11.2 Operation registry (closed set)

- **MVP (11):** `rename_column`, `normalize_text`, `normalize_missing_tokens`, `standardize_date`, `cast_type`, `map_category`, `fill_missing`, `add_flag_column`, `deduplicate_exact`, `handle_outlier` (flag-only default; clipping is high risk), `replace_values`.
- **Phase 2 (6):** `align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`.
- **Phase 3 (2):** `impute_model`, `filter_rows`.
- Row selectors are structured predicate DSLs, bounded, never SQL. Every op has typed params, preconditions, acceptance checks and an op version (`op@1`).

### 11.3 Validation catalogue (Capability I)

Independent checks in six groups: `schema`, `integrity`, `operation_postcondition`, `regression_guard` (`quality_delta_guard`, `valid_cell_modification_guard`, `null_increase_guard`, `distribution_shift_guard`, `aggregate_drift_guard`, `duplicate_reintroduction_guard`, `untouched_rows_identity_guard`), `task` (requested aggregates/answers) and `provenance`. Each check reports `pass/fail/warn/skip`, severity, blocking flag, expected vs observed, value-free message. **Blocking failure → `validation_reports.overall_status='blocked'`, run `needs_attention`, cleaned-data/recipe/audit exports locked**; report/validation JSON remain downloadable; user revises the plan and re-executes (new version) from the original input.

### 11.4 Reporting and exports (Capability J)

HTML + JSON quality report (same `ReportJSON`), cleaned CSV/XLSX, validation report JSON, change-set Parquet, affected-rows JSON, sample rows JSON, recipe JSON + Python text, audit bundle ZIP, profile report HTML. CSV/XLSX exports neutralise formula-leading text cells (documented in export options); XLSX writes such cells as text. Reports contain the full provenance chain: source checksum → version checksum → issues/rules → recommendation → approval → operation → change set → validation → artifact checksum.

---

## 12. Security, privacy and reliability summary

Full threat model and controls: [10_Security_and_Reliability.md](./10_Security_and_Reliability.md).

| Area | Key controls |
|---|---|
| Upload security | Streamed hard size cap (50 MB/file, ≤ 10 files); extension + magic bytes; `.xlsx` must be valid OOXML zip; **reject macros** (`xl/vbaProject.bin`), `.xls/.xlsm/.xlsb`, encrypted/password files; zip-bomb guards (≤ 200 MB uncompressed, ≤ 100:1 ratio, ≤ 2,000 entries, no `..` paths); parse timeout 120 s; limits ≤ 250k rows × 50 cols × 20 sheets; CSV strict (no silent row dropping) |
| Formula safety | Formulas never evaluated; cached values only; text-leading `= + - @ tab CR` neutralised in CSV (`'` prefix) and written as text cells in XLSX; numeric negatives preserved; exact values remain in Parquet/JSON |
| Auth | Argon2id (≥ 10 chars, common-password check); JWT access 15 min with `tv` token version; rotating refresh token family (SHA-256 hash stored, `HttpOnly; Secure; SameSite=Strict`, path `/api/v1/auth`, 14 d, reuse detection revokes family); access token in memory only; auth rate limit 10/min/IP; generic login errors |
| Authorization | Project-scoped object authorization on every route; foreign resource → 404; 403 only for role denial; nested resources via parent; SSE/downloads checked; negative tests mandatory |
| Execution gate | Server-side state machine + `plan_hash` + per-op approval state verified in API transaction and re-verified by worker; edits reset approval; auto-approval only server-side for `rule_confirmed` + low risk; blocking validation failures cannot be overridden |
| No arbitrary code | Closed registry, typed params, predicate DSL, no `eval`/`exec`/SQL text, recipes exported as text only |
| Privacy | LLM disabled by default; context card only (allowlist serializer, canary tests, payload inspector); PII hints advisory; logs never contain cell values/tokens/prompts; retention: project data until purge, temp/staging 24 h TTL, rejected uploads deleted immediately, audit tombstone after purge |
| Injection/XSS/CSRF | React escaping, Jinja2 autoescape, CSP, no `dangerouslySetInnerHTML` on data, tokens in `Authorization` header, `SameSite=Strict` refresh cookie + Origin check, CORS allowlist |
| Reliability | Durable job queue with lease + heartbeat + stale sweeper; idempotent handlers; execution not auto-retried; staging + atomic publish (no partial versions); crash-recovery scenarios; SQLite WAL + backups (`.backup` + blob snapshot); documented restore; kill switches (`LLM_ENABLED=false`, per-project LLM off, pause job claim, disable registration, maintenance mode); health endpoint |
| Resource limits | Job wall clock 300 s; plan ≤ 25 ops; predicate ≤ 20 conditions; regex ≤ 200 chars; JSON body ≤ 1 MB; pagination ≤ 200; in-process rate limits; LLM calls/tokens per run + daily cap |
| Verification | Security test matrix in doc 10 §14 (authZ, state enforcement, upload attacks, path safety, formula injection, auth, XSS, LLM privacy, audit, recovery) — required for Phase 1 DoD |

**Explicit limitations:** single-machine trust model; no MFA/email verification/password reset in MVP; heuristic PII detection; no certified compliance or formal penetration test; in-process rate limits are per API process.

---

## 13. Evaluation summary

Full plan: [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md).

| Element | Summary |
|---|---|
| **Primary questions** | RQ0 multi-file correctness vs false repairs; RQ1 objective→plan; RQ2 schema matching evidence; RQ3 ER cross-file evidence; RQ4 rules/RAG reduce unsupported repairs; RQ5 typed executor + validation prevent harm; RQ6 recipes cut repeat cost; RQ7 approval policy effect; plus A7 LLM on/off |
| **Datasets** | **D3** synthetic corruption bundle (ours, exact labels via corruption manifest); **D4** domain multi-file bundle (customers, products, sales Jan/Feb, returns; expected aggregates from reference script); **D1** Raha benchmark tables (Hospital, Flights, Address, Beers, Rayyan, Movies, IT, Tax — verified sizes/rates); **D2** CleanBench (1,000 tables, 1,409 labelled erroneous cells of 364,804; repo MIT; data licence/access to verify); **D5** Valentine (schema matching) + Magellan/DeepMatcher ER pairs (licences to verify per dataset); **D6** AutoDCWorkflow benchmark (96 tables, 142 purposes; access to verify); **D7** optional UCI/OpenML robustness sets |
| **Splits** | By base table/domain; no test-set tuning; seeds and dataset hashes recorded; licences recorded in `evaluation/datasets/LICENSES.md` |
| **Primary metrics** | **False-repair rate** (valid cells wrongly modified ÷ valid cells exposed; plus destructive FRR and absolute count), **task-answer correctness**, repair precision/recall, detection precision/recall/F1 per type, integrity pass rate / block rate, harmful-plan block & false-block rate |
| **Secondary metrics** | Schema-matching P/R/F1 and candidate recall@k (Phase 2), ER pairwise P/R/F1, false-merge rate, B-cubed, pair completeness (Phase 2), confidence-label calibration, runtime/peak memory, LLM calls/tokens/cost, human approval rate and review effort |
| **Baselines** | B1 analyst pandas workflow; B2 fixed rule-based cleaning; B3 single LLM prompt → plan through registry (guarded & unguarded); B4 LLM without rules/retrieval; B5 DataRescue ablations; B6 optional published system |
| **Ablations** | A1 rules/RAG; A2 cross-file schema evidence; A3 cross-file ER; A4 approval gate; A5 validation suite; A6 recipe cache; A7 LLM on/off |
| **Protocol** | Freeze datasets/tasks → run all systems → simulated reviewer policy (approves `rule_confirmed`/`strong_evidence` with risk ≤ medium; variants) → automatic scoring → harmful-plan injection set → seeds/repetitions → cluster-bootstrap CIs by table, paired tests (McNemar/Wilcoxon), pre-specified primary outcomes |
| **Targets (NOT results)** | FRR ≤ 0.5% on controlled deterministic set; 0 false repairs for auto-approved ops; repair precision ≥ 95%; detection F1 ≥ 0.90 patterned / ≥ 0.75 fuzzy; 100% task-answer correctness on D4 reference plan; 100% harmful plans blocked with ≤ 5% false blocks; originals unchanged 100%; determinism; profiling 100k×30 ≤ 30 s; preview ≤ 5 s p95; D4 full run ≤ 3 min without LLM; 100% zero-LLM pass |
| **Honesty rules** | No claim without a harness run (commit SHA + dataset hash); negative results reported; sparse-error benchmarks never reported as FRR alone; 2026 papers cited from verified metadata, full texts to be read before specific numeric claims |

---

## 14. Roadmap summary

Full plan with tasks, estimates and DoDs: [12_Development_Roadmap.md](./12_Development_Roadmap.md).

| Phase | Theme | Scope headline | Gate / DoD headline |
|---|---|---|---|
| **1 — Core MVP** | Mini project, ~12 weeks (~62–70 ideal days) | Auth/projects, CSV/TSV/XLSX ingestion (raw-first Parquet), profiler, core detectors, basic schema candidates, structured rules, deterministic objective parser, recommendation engine, 11 typed ops, plan + preview + approval centre, executor, independent validator with regression guards + export lock, reports/exports, run state machine/jobs/SSE, LLM adapter stub, tests + evaluation harness on D3/D4 | M1: MVP acceptance checklist complete, all Phase 1 security/state/determinism tests green, evaluation tables generated with LLM disabled, 10-min offline demo |
| **2 — Advanced Data Intelligence** | Major sem. 1, ~45–55 ideal days | Full schema matching + review UI, ER with blocking/comparators/clusters (optional Splink) + review, cross-file detectors/ops (`align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`), recipes (schema signature, apply, drift warnings), richer rules/reports, members/roles, Phase 2 evaluation (Valentine, ER pairs, user study, ablations A2/A3/A6) | M2: matching/ER/recipes evaluated; no unapproved cluster/mapping executable; Phase 1 tests unchanged |
| **3 — Agentic AI Layer** | Major sem. 1–2, ~35–45 ideal days (partly optional) | Providers (Local/Hosted) + prompt registry + budgets + payload inspector, `parse_objective`/`suggest_plan`/`semantic_column_match`/`suggest_rules`/`explain_summary`, RAG knowledge base with citations (FTS5 + local embeddings), `impute_model` (optional), LangGraph re-evaluation, expanded security tests, ablations A1/A7 | M3: every kept AI feature beats deterministic fallback by pre-declared margin or is cut/optional; citations verified; LLM-off suite passes |
| **4 — Advanced Capabilities & Production** | Major sem. 2, ~45–55 ideal days | MCP read-only connectors + controlled export to new destinations, PostgreSQL/S3/Redis adapters + multi-worker, Docker/deployment, monitoring/alerts, governance/retention/admin, larger file formats (Parquet/JSONL, `.xls` path), optional downstream ML utility study, load tests/runbooks | M4: same suite passes on production topology; connector demo with audit; monitoring + runbooks exercised |

**12-week mini-project timeline:** W1–2 scope freeze, docs, scaffold, generators; W3–4 auth, blob, queue, upload validation, ingestion end-to-end in browser; W5–6 profiling, detection, basic matching, issues explorer; W7–8 planning, recommendations, approval centre; W9–10 execution, validation, report generation; W11 exports, evaluation, security & e2e tests; W12 hardening, demo, writeup (**buffer week, no new features**). Cut-line order defined in doc 12 §4 — never cut approval enforcement, validation blocking, formula neutralisation, original immutability, determinism tests or false-repair measurement.

---

## 15. Mini-to-major strategy summary

Full strategy: [13_Mini_to_Major_Project_Strategy.md](./13_Mini_to_Major_Project_Strategy.md).

- **Mini = one complete, safe, measured vertical slice** on CSV/TSV/XLSX, single machine, deterministic core, approval, validation, tests, evaluation on the synthetic bundles. Basic schema candidates stay in; full matching, ER, cross-file ops, recipes reuse, real LLM, RAG, MCP, Postgres/S3/Redis, monitoring are deferred deliberately.
- **Major = widen the slice along research-relevant axes** using the same contracts: full matching & ER with evaluation, cross-file operations & reusable guarded recipes, optional LLM planner + RAG with citations, MCP connectors, production adapters/monitoring, calibration/user-effort/downstream-ML studies.
- **Strongest depth areas (priority order):** (1) false-repair rate + task-level correctness on multi-file workflows; (2) risk-graded approval policy effectiveness; (3) calibration of matching/ER evidence labels; (4) guarded reusable recipes; (5) validation regression-guard study; (6) honest ablation of where LLMs help.
- **Anti-overcomplexity rules (R1–R12):** no "9 agents"; one backend + one worker; no vector DB until retrieval is evaluated; never execute arbitrary code; must work with LLM disabled; later features additive behind flags; no metric claim without a harness run; no new feature without an evaluation plan; time-box experiments; default conservative policy; this documentation set is the scope contract; cut polish not safety.
- **Thesis narrative:** deterministic, validation-first multi-file data preparation with typed operations, risk-graded approval and independent validation, evaluated on detection, **false-repair rate** and task-answer correctness against baselines, then extended and ablated — honest about related work, no first-of-kind agentic cleaning claims.

---

## 16. Prioritised features: now, later, never

| Priority | Features |
|---|---|
| **NOW — Phase 1 MVP** | Multi-file CSV/TSV/XLSX ingestion with strict validation and raw-first Parquet versions; profiling + quality snapshot; 8+ core detectors on the taxonomy; structured rules store; deterministic objective parser; recommendation engine with decision policy/risk/confidence; basic schema candidates with confirm/reject; 11 typed operations; plan builder + dry-run preview; approval centre with server-side enforcement and opt-in low-risk auto-approval; executor with atomic publish and change sets; validation engine with regression guards + task checks + export gating; report/exports (HTML/JSON/CSV/XLSX/recipe/audit bundle); run state machine, job queue, SSE; rollback; full test suite incl. security; evaluation harness + D3/D4 + Raha subset; LLM adapter stub |
| **SOON — Phase 2** | Full schema-matching scorer + review UI; entity resolution (blocking, comparators, clusters, optional Splink) + review UI + hard-negative tests; cross-file detectors; 6 cross-file operations; recipes with compatibility checks; richer rules/reports; member roles; Phase 2 evaluation (Valentine, ER pairs, user study) |
| **LATER — Phase 3** | LLM providers + prompt registry + budgets + payload inspector; five LLM tasks; RAG knowledge base with citations; `impute_model`; LangGraph decision; ablation A1/A7; calibration study |
| **LATER — Phase 4** | MCP read-only connectors + controlled export to new destinations; PostgreSQL/S3/Redis/multi-worker; Docker deployment; monitoring & alerts; governance/retention/admin; Parquet/JSONL & `.xls` paths; downstream ML utility study; load tests/runbooks |
| **NEVER (explicit non-goals)** | Executing user/LLM-supplied code, macros or raw SQL; auto-deleting suspicious rows; auto-merging entities; auto-resolving ambiguous dates; auto-converting units; auto-imputing identifiers; streaming/100M-row engine; BI/notebook/dashboard builder; custom vector DB or agent framework; microservices/K8s in Phases 1–2; regulatory-compliance claims; "first AI data cleaning agent" claims |

---

## 17. Top technical risks and mitigations

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | **Over-scoping** (9 agents, LLM, RAG, ER, MCP, prod stack in 12 weeks) | Nothing finished well | Phase gates, anti-overcomplexity rules R1–R12, M0 scope freeze, cut-line order in doc 12 §4 |
| 2 | **False repairs / destructive changes** (wrong date order, eager missing imputation, wrong merge) | Core value destroyed | Conservative decision policy, raw-first ingestion, ambiguity preserved & flagged, confidence/risk labels, approval gate, validation regression guards, FRR as primary metric |
| 3 | **False merges in entity resolution** (Phase 2) | Severe data corruption | Multi-attribute evidence, blocking + comparators, hard-negative tests (shared phone/address), risk `critical`, never auto-merge, human cluster review |
| 4 | **Validation blocks legitimate work or misses harm** | Trust or safety failure | Test on valid reference plans (false-block rate), harmful-plan injection set, configurable tolerances with conservative defaults, blocking cannot be overridden in MVP |
| 5 | **LLM hallucination / prompt injection / privacy leak** | Unsafe suggestion, privacy breach | LLM off by default, context card only, allowlist serializer + canary tests, untrusted-output validation, registry-only ops, LLM never executes/approves/raises confidence, payload inspector, budgets/circuit breaker |
| 6 | **Parser/upload attacks and crashes** (zip bombs, macros, malformed CSV/XLSX, huge files) | Worker outage, security incident | Hard streaming caps, archive guards, strict validation, parse timeouts, job lease/timeouts, staging cleanup, security tests |
| 7 | **Performance at 250k rows** misses targets | Poor demo/UX | DuckDB columnar analytics, vectorised pandas, sampling where appropriate, benchmark at Week 6, Polars evaluation as fallback |
| 8 | **Scope ambiguity in evaluation** (CleanBench/AutoDCWorkflow/Valentine access/licence, "LLM demo" pressure) | Delays or unsupported claims | Own D3/D4 as reliable core; licence checks before use; no claim without harness run; targets marked as targets |
| 9 | **Solo-developer schedule slip** (exams, illness, frontend overrun) | Incomplete MVP | ~30–35% buffer, API-first development, weekly milestones, explicit cut-line, buffer week 12 |
| 10 | **Architecture drift / contradictions between docs and code** | Rework, thesis inconsistency | This blueprint + ADRs as source of truth; ADR change process; additive migrations behind flags; contract tests |
| 11 | **Schema/ER matcher overfits demo patterns** | Weak generalisation | Public benchmark evaluation (Valentine, ER pairs), per-scenario reporting, visible feature evidence, calibrated bands |
| 12 | **Multi-worker/Postgres upgrade bugs** (Phase 4) | Production unreliability | Dual-dialect CI from Phase 2, idempotent handlers + conditional lease writes, concurrency tests, adapter abstraction |

---

## 18. Research opportunities (honest)

1. **Safety–utility evaluation of multi-file preparation**: joint measurement of detection/repair, **false-repair rate**, and **task-answer correctness** on controlled + natural error benchmarks, with cluster-level uncertainty.
2. **Risk-graded approval policy**: empirical study of approval thresholds and auto-approval eligibility on false repairs, task correctness and reviewer effort (simulated policies + small user study; RQ7).
3. **Calibration of schema/ER evidence grades**: mapping matcher scores to ordinal labels that mean the same thing across datasets; reliability diagrams on Valentine/ER pairs and the domain bundle.
4. **Guarded reusable recipes**: schema-signature compatibility and drift warnings; measuring reuse safety and cost reduction (A6), connecting to recent guarded-cleaning-program work (e.g., TabClean) without claiming priority.
5. **Regression-guard validation study**: which independent post-checks catch which harmful transformations, and at what false-block cost (harmful-plan injection suite).
6. **Where LLMs actually help**: ablation-driven evidence on objective parsing, plan suggestion, semantic matching and narrative — reporting negative results too.

---

## 19. MVP acceptance checklist (from the proposal, with targets)

- [ ] User can create a project and upload multiple CSV/XLSX files.
- [ ] Original files are preserved and have stable identifiers and checksums (SHA-256; verified unchanged after runs).
- [ ] Profiles show schema, row counts, nulls, duplicates and basic numeric/date statistics.
- [ ] Issue records point to the affected dataset, column and row(s), with evidence.
- [ ] Schema mappings are presented as candidates and can be confirmed or rejected.
- [ ] The natural-language request results in a typed plan using only supported operations.
- [ ] Approval decisions are recorded and enforced by the backend.
- [ ] Execution runs on a copy and writes a new dataset version.
- [ ] Critical validation failures block final publication (cleaned-data/recipe exports locked; reports downloadable).
- [ ] User can download cleaned output, report, pipeline/recipe and audit details.
- [ ] A test suite covers parser errors, ambiguous dates, duplicates, false-merge cases (duplicate-row false positives in MVP; entity hard-negatives in Phase 2), failed validations and rollback.
- [ ] The demonstration reports measured metrics, including false-repair rate, produced by the evaluation harness — not unsupported accuracy claims.

---

## 20. Documentation index

| Doc | Title | What it contains | Read if you need… |
|---|---|---|---|
| [01](./01_Project_Vision.md) | Project Vision | Vision, principles P1–P10, personas, objectives O1–O10, capability map A–J, scope by phase, FR-01…FR-14, NFR targets, success criteria, glossary, assumptions | The "why", scope boundaries and requirements |
| [02](./02_Existing_Solutions_and_Research.md) | Existing Solutions and Research | Deep analysis of OpenRefine, pandas/Polars/DuckDB, Great Expectations, Pandera, Deequ, Cleanlab, Data Wrangler, ydata-profiling, auto-sklearn; classical research; 2025–26 LLM/agentic papers (verified metadata); ER & schema matching; LangGraph/RAG/MCP; licence/activity snapshot (17 Dec 2026); verification status; differentiation & do-not-claim list | Related work chapter and honest positioning |
| [03](./03_System_Architecture.md) | System Architecture | Drivers, context/container/component Mermaid diagrams, package layout and dependency rules, storage layout, data flow, approval sequence, run state machine, job-queue design, agent interaction flow, failure handling table, trust boundaries, dev/prod deployment views, scaling, config & observability | How the system is structured and runs |
| [04](./04_Technology_Stack.md) | Technology Stack | Per-technology purpose/alternatives/pros/cons/MVP verdict (frontend, backend, data processing, validation, AI/ML, storage, queue, reporting, testing); rejected options; costs; version-pinning policy | What we build with and why |
| [05](./05_AI_and_Agent_Architecture.md) | AI and Agent Architecture | A/B/C architecture comparison; detailed evaluation of all nine proposed agents; recommended hybrid; five LLM tasks; context card; structured output validation; tool-calling policy; LangGraph evaluation; RAG design (Phase 3); MCP evaluation; local vs hosted; hallucination controls; cost/latency budgets; failure mitigations | Where AI is allowed, bounded, and how it is evaluated |
| [06](./06_Database_Design.md) | Database Design | Conventions, ER diagrams (MVP + Phase 2/3), full column specs per table, enums, cross-table invariants, indexes, storage mapping, retention & deletion, SQLite→PostgreSQL notes, capacity estimate | Schema, invariants and persistence |
| [07](./07_API_Specification.md) | API Specification | Conventions, RFC 9457 error model, JSON resource examples, all endpoints by group with errors, auth, permission matrix, Phase 2/3 reserved endpoints, OpenAPI/client notes | Exact REST contract |
| [08](./08_Frontend_Product_Design.md) | Frontend Product Design | Design goals, IA/sitemap Mermaid, UX patterns and design system, detailed spec for all 15 pages, Phase 2/3 screens, critical flows, UI state matrix, edge states, accessibility/performance/content rules | Screen-by-screen build spec |
| [09](./09_Data_Processing_Workflow.md) | Data Processing Workflow | Pipeline overview and shared contracts; capabilities A–J: ingestion, profiling (+quality snapshot), detection taxonomy and detectors, schema matching, entity resolution, recommendations/decision policy/confidence/risk/operation registry, human-in-the-loop contract, execution, full validation catalogue, reporting; 14-step end-to-end workflow with API/DB/failure mapping and phase table | How data is actually processed, step by step |
| [10](./10_Security_and_Reliability.md) | Security, Privacy and Reliability | Objectives, threat catalogue T-01…T-21, upload/zip-bomb/macro/formula-injection controls, path safety, authorization model, auth/session policy, API/frontend security, AI privacy & prompt-injection defences, PII/logging/retention, audit logging, job reliability & crash consistency, atomic publish, limits, backup/DR, kill switches, security test plan, explicit limitations | Threat model and safety controls |
| [11](./11_Datasets_and_Evaluation.md) | Datasets and Evaluation Plan | Research questions RQ0–RQ7, dataset portfolio D1–D7 with licences/verification status, synthetic corruption bundle spec and manifest format, domain multi-file bundle, metric definitions (FRR primary), baselines B1–B6, ablations A1–A7, protocol, harmful-plan injection set, statistical reporting, **targets (not results)**, harness layout, ethics, threats to validity, phase mapping | How claims will be measured |
| [12](./12_Development_Roadmap.md) | Development Roadmap | Four phases with features, dependencies, tasks + estimates, deliverables, testing requirements, risks, DoDs; 12-week week-by-week mini-project timeline; dependency graph; milestone gates M0–M4; MVP acceptance checklist mapping; FR traceability | What to build, in what order, when it is done |
| [13](./13_Mini_to_Major_Project_Strategy.md) | Mini-to-Major Project Strategy | Strategic decision, mini non-negotiables, deferral table with cheap-exit design, major additions with evidence requirements, strongest depth/research areas, anti-overcomplexity rules R1–R12, proposal reconciliation, academic packaging (thesis/demo/publication), feature decision checklist | What belongs in mini vs major and how to avoid over-scoping |
| [14](./14_Technical_Decisions.md) | Technical Decisions (ADRs) | ADR-001…ADR-018 with context, decision, consequences, alternatives, revisit triggers; decision dependency sketch; open questions; how to change an ADR | The authoritative "why" behind each architectural choice |
| **MASTER** | Master Project Blueprint (this file) | Consolidated summary of everything above, resolved contradictions, final architecture, priority lists, risks, research opportunities, checklist, index | The one document to read first or share |

### 20.1 Key cross-document anchors (quick reference)

| Topic | Value |
|---|---|
| Run statuses | `created, running, awaiting_review, approved_for_execution, executing, validating, completed, needs_attention, failed, cancelled` |
| Run stages | `profiling, detecting, matching, planning, review, execution, validation, reporting, done` |
| Job kinds | `profile_dataset, detect_issues, match_schemas, build_plan, execute_plan, validate_version, generate_report, export_bundle` |
| Artifact kinds | `profile_report_html, quality_report_html, quality_report_json, cleaned_csv, cleaned_xlsx, validation_report_json, change_set_parquet, affected_rows_json, recipe_json, recipe_python, audit_bundle_zip, sample_rows_json` |
| Limits (MVP defaults) | 50 MB/file, 10 files/request, 250k rows/sheet, 50 columns, 20 sheets, 200 MB uncompressed / 100:1 ratio / 2,000 entries (XLSX), 120 s parse timeout, 300 s job wall clock, ≤ 25 ops/plan, JSON ≤ 1 MB, upload rate 20/min/user, auth rate 10/min/IP |
| Auth | Argon2id; access JWT 15 min; refresh token 14 d rotating, family reuse detection, hashed, HttpOnly SameSite=Strict cookie at `/api/v1/auth` |
| Validation groups | `schema, integrity, operation_postcondition, regression_guard, task, provenance` |
| LLM tasks (Phase 3) | `parse_objective, suggest_plan, semantic_column_match, suggest_rules, explain_summary` |
| Recorded dates | Documentation dated 17 December 2026; date-sensitive external facts (papers, repo licences/activity, MCP spec revision) verified on 17 Dec 2026 and must be re-verified before thesis submission or implementation |

### 20.2 Items to verify before implementation or citation

1. **2026 papers** (CleanAgent, AutoDCWorkflow, Cocoon, TabClean, TR-Agent, UniClean, "Cleaning or Recalling?", CleanBench, and others in doc 02): metadata verified (title/venue/abstract) on 17 Dec 2026; **full texts not yet read** — read before citing specific numbers or methods.
2. **Dataset licences/access:** CleanBench data terms, AutoDCWorkflow benchmark access, Magellan/DeepMatcher pair-set licences, Valentine Zenodo terms, Raha dataset licence details; record in `evaluation/datasets/LICENSES.md`.
3. **MCP specification** revision and details against `spec.modelcontextprotocol.io` before Phase 4.
4. **Exact dependency versions** (PyPI/npm) at implementation start; Python 3.12 compatibility check (doc 04 §11).
5. **Commercial product capabilities** before any comparison table (dated citations required).
6. **SQLite/Windows behaviour** of `os.replace`, WAL and backup under concurrent access during setup.

---

## 21. Planning outcome

This documentation set (`documentation/01_Project_Vision.md` … `14_Technical_Decisions.md` + `MASTER_PROJECT_BLUEPRINT.md`) is the complete planning deliverable for DataRescue AI. It defines what to build first, what to defer, how the system is structured and secured, how its claims will be measured, and what will not be claimed. **Planning stops here:** the next action is the Week 1 implementation preparation described in [12_Development_Roadmap.md](./12_Development_Roadmap.md) §4 — M0 scope review, repository scaffold, and dataset-generation scripts.
