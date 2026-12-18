# 03 — System Architecture

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Planning only. Diagrams describe the intended system; nothing is implemented.
> **Related:** [04_Technology_Stack.md](./04_Technology_Stack.md) · [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md) · [06_Database_Design.md](./06_Database_Design.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) · [10_Security_and_Reliability.md](./10_Security_and_Reliability.md)

---

## 1. Architecture drivers

| Driver | Architectural consequence |
|---|---|
| Student team, laptop-first, mini project in ~12 weeks | **Modular monolith**, one Python codebase, one Next.js app, SQLite + local filesystem; no microservices, no Kubernetes |
| Originals immutable, everything traceable | **Content-addressed source blobs** + **immutable Parquet dataset versions** + append-only logs |
| "No arbitrary code execution" safety rule | Closed **operation registry**; plans are typed JSON; orchestrator & validator are deterministic |
| Human-in-the-loop pauses may last hours/days | **Persisted run state machine** in the database, not in-memory; jobs are DB rows |
| Originals and prior outputs must never be lost on validation failure | Candidate versions are written as `pending_validation`; an independent validation pass atomically activates them (`active`), otherwise `rejected_validation`/`failed`; only `active` versions are exportable |
| LLM is optional and privacy-preserving | **Provider adapter** with a `disabled` mode; deterministic planner works without any LLM; **no raw cell values or sample rows are sent to any LLM** (external or local) — allowlisted value-free context card only |
| Long-running work must not block HTTP requests | **Async job model**: API returns `202 Accepted` + job ids; worker process executes |
| Must be able to grow (Postgres, S3, Redis, RAG, MCP) without rewrite | Infrastructure behind **interfaces** (`BlobStore`, `Queue`, `LLMProvider`, repositories) selected by config |
| Independent validation | `validation` module depends on data/acceptance criteria only — never on the planner or LLM; runtime guards are separate from offline evaluation metrics |

## 2. System context

```mermaid
flowchart LR
    User["Analyst / Researcher"] -->|"HTTPS browser"| FE["Next.js Frontend"]
    FE -->|"REST /api/v1 JSON + SSE"| API["FastAPI Backend"]
    API --> DB[("SQLite (MVP) / PostgreSQL (later)")]
    API --> BLOB[("Local blob store / S3 later")]
    API --> JOBS["Job queue (DB-backed, worker later Redis)"]
    WORKER["Background Worker"] --> JOBS
    WORKER --> DB
    WORKER --> BLOB
    API -.->|"Phase 3 optional; value-free context card only"| LLM["LLM Provider (disabled by default)"]
    WORKER -.->|"optional"| LLM
    API -.->|"Phase 4 only"| MCP["MCP Connectors (external sources)"]
```

**Actors:** browser user; operator (runs the server/worker); optional LLM provider; optional Phase-4 MCP servers. No other external systems in MVP.

## 3. Container and component architecture

### 3.1 Containers

| Container | Responsibility | Process / tech |
|---|---|---|
| **Frontend** | Phase 1 MVP builds ~8 route groups (detail in [08](./08_Frontend_Product_Design.md)): auth; dashboard/projects; project workspace + upload; dataset overview/profile; run workspace tabs (issues/recommendations/plan approvals/results-validation/history-reports); settings/rules. The full 15-page design remains the product design reference; deferred screens are not built in Phase 1 | Next.js (App Router), React, TypeScript, Tailwind |
| **API** | Auth, authorization, project/dataset/run CRUD, upload streaming, job enqueueing, read APIs, downloads, SSE progress | FastAPI + Uvicorn, Pydantic v2 |
| **Worker** | Executes queued jobs: profile, detect, match, build plan, execute plan, validate, report | Python process (`python -m app.worker`), same codebase |
| **Database** | Metadata, state, issues, plans, approvals, logs | SQLite (WAL) in MVP → PostgreSQL |
| **Blob store** | Immutable source files, dataset version Parquet, change sets, artifacts | Local disk (project-scoped dirs) → S3-compatible |
| **LLM gateway (optional)** | Single egress point for model calls with redaction, budgeting, caching, accounting | In-process adapter inside API/worker |

**Why one monolith and one worker:** the workload is CPU/memory-bound batch processing on modest files with a single human in the loop. There is no independent scaling requirement, no heterogeneous runtime, and no team-per-service. Splitting into microservices would multiply deployment, auth and debugging cost with zero benefit for a 12-week project (see [14](./14_Technical_Decisions.md) ADR-001).

### 3.2 Component diagram (backend modules)

```mermaid
flowchart TB
    subgraph FE["Frontend (Next.js)"]
        PAGES["Pages and components"]
        APICLIENT["Typed API client"]
        PAGES --> APICLIENT
    end

    subgraph API["API process (FastAPI)"]
        ROUTERS["Routers: auth, projects, files, datasets, runs, issues, plans, executions, validations, reports, artifacts, rules"]
        AUTHZ["Auth and project-scope guard"]
        SCHEMAS["Pydantic request/response schemas"]
        ROUTERS --> AUTHZ --> SCHEMAS
    end

    subgraph SERVICES["Domain services (shared package app.services)"]
        PROJECTSVC["ProjectService"]
        INGEST["IngestionService"]
        PROFSVC["ProfilingService"]
        DETSVC["DetectionService"]
        MATCHSVC["MatchingService"]
        ERSVC["EntityResolutionService"]
        PLANSVC["PlanningService: RecommendationEngine + optional LlmPlanner"]
        EXECSVC["ExecutionService"]
        VALIDSVC["ValidationService"]
        REPSVC["ReportingService"]
        KNOWSVC["KnowledgeService: structured rules"]
        AUDIT["AuditService"]
    end

    subgraph ENGINES["Deterministic engines (no LLM imports)"]
        PARSE["File parsers, sniffers, limit checks"]
        DUCK["DuckDB profiling and diff SQL"]
        PANDAS["pandas operation implementations"]
        REGISTRY["Operation registry and plan schema"]
        CHECKS["Invariant checks + Pandera schemas"]
        RENDER["Report templates and export writers"]
    end

    subgraph INFRA["Infrastructure adapters"]
        REPOS["Repositories (SQLAlchemy)"]
        BLOBS["BlobStore: Local, S3 later"]
        QUEUE["JobQueue: DatabaseQueue, RedisQueue later"]
        LLMADAPTER["LlmProvider: Disabled, Local, Hosted"]
        FILES["Original file store"]
    end

    APICLIENT --> ROUTERS
    SCHEMAS --> PROJECTSVC
    SCHEMAS --> INGEST
    SCHEMAS --> PLANSVC
    SCHEMAS --> EXECSVC
    SCHEMAS --> REPSVC

    INGEST --> PARSE --> BLOBS
    PROFSVC --> DUCK --> BLOBS
    DETSVC --> DUCK
    DETSVC --> PANDAS
    MATCHSVC --> DUCK
    ERSVC --> PANDAS
    PLANSVC --> REGISTRY
    PLANSVC --> KNOWSVC
    PLANSVC -.->|"optional"| LLMADAPTER
    EXECSVC --> REGISTRY --> PANDAS --> BLOBS
    VALIDSVC --> CHECKS
    VALIDSVC --> DUCK
    REPSVC --> RENDER --> BLOBS
    SERVICES --> REPOS --> DB[("Database")]
    SERVICES --> QUEUE
    AUDIT --> REPOS
```

**Backend package layout (proposed, not yet created):**

```text
backend/
  app/
    main.py                 # FastAPI app factory
    worker.py               # worker entrypoint: polls jobs, dispatches handlers
    api/                    # routers + dependencies (auth, pagination, errors)
    domain/                 # Pydantic models, enums, IDs, state machines
    services/               # orchestration-facing services (thin, testable)
    ingestion/              # sniffing, parsing, sheet enumeration, limits
    profiling/              # profile computation (DuckDB + pandas)
    detection/              # detectors registry, one module per issue family
    matching/               # schema matching features + scorer
    entity_resolution/      # Phase 2
    planning/               # recommendation engine, plan builder, risk policy
    operations/             # operation registry + typed parameter models
    execution/              # executor, working copy, change-set capture
    validation/             # check registry, regression guards, task checks
    reporting/              # report builders, CSV/XLSX export, recipe export
    knowledge/              # structured rules; Phase 3 retrieval
    ai/                     # LLM adapter interface, prompts, redaction, budget, mock
    jobs/                   # queue abstraction, handlers, leases, progress
    storage/                # BlobStore interface + LocalBlobStore
    db/                     # SQLAlchemy models, repositories, Alembic migrations
  tests/                    # unit, integration, golden fixtures, security
```

**Dependency rules (enforced in review / import-linter later):**
1. `api → services → engines → infra interfaces`. Never the reverse.
2. `execution` must not import `ai` or `planning`.
3. `validation` must not import `planning` or `ai`; it receives data + acceptance criteria only.
4. `detection`, `profiling`, `matching` must not import `execution`.
5. Only `ai/` may import an LLM SDK. Only `storage/local.py` may touch filesystem paths directly.

## 4. Storage layout

```text
DATA_DIR/
  projects/{project_id}/
    sources/{file_id}/original.{csv|tsv|xlsx}            # immutable uploaded bytes (write-once)
    datasets/{dataset_id}/versions/{version_id}.parquet  # immutable version snapshots
    artifacts/{artifact_id}/{filename}                   # reports, exports, change sets, logs
  tmp/{job_id}/                                          # per-job scratch; deleted on completion/expiry
  staging/{execution_id}/                                # working copies; candidate written before DB row, then removed after activation/rejection
  quarantine/                                            # optional rejected uploads (if retained) until TTL cleanup
```

- **Blob keys are server-generated** (`projects/{uuid}/...`), never derived from user filenames.
- Every blob is referenced by `sha256` recorded in DB. Writes go to `*.tmp` in the **same directory/volume**, `flush` + `fsync`, close all handles, then `os.replace` (atomic on the same volume). Never use cross-volume rename; never replace while a reader handle is open on Windows.
- A startup/TTL sweeper deletes stale `tmp/` and orphan `staging/` directories older than N hours. Orphan candidate blobs with no matching `dataset_versions` row are swept only after a grace period (default 24 h) so a crash between blob write and DB transaction cannot delete a live candidate before recovery; a stale `pending_validation` row with no queued/running validation job is re-enqueued, never assumed valid.
- `BlobStore` interface: `put(key, stream) -> {key, sha256, size}`, `get_path(key)`, `open(key)`, `delete(key)`, `exists(key)`.
- **Windows handling (tested in Windows CI):** all paths built with `pathlib` and project-scoped containment checks; the 260-character path limit / long-path configuration is documented; reserved device names (`CON`, `NUL`, `AUX`, etc.) avoided in generated names; `os.replace` used only after handles are closed; SQLite WAL requires same-directory temp files and clean connection close; backups use the `sqlite3` backup API (not raw copy of a live WAL DB) and include a blob-store snapshot.

## 5. Data flow (primary path)

```mermaid
flowchart LR
    UP["Upload file"] --> VAL["Validate: size, magic bytes, parse probe"]
    VAL --> SRC["source_files row + immutable original blob"]
    SRC --> IMP["Import sheet"]
    IMP --> V1["dataset_versions v1 (raw Parquet snapshot, all columns as text)"]
    V1 --> PROF["Profile job"]
    PROF --> PROFD["profiles row (JSON)"]
    V1 --> RUN["Create run with objective"]
    RUN --> DET["Detect issues job"]
    DET --> ISSUES["issues rows (evidence, affected rows)"]
    RUN --> MATCH["Match schemas job"]
    MATCH --> RELS["relationships rows (candidates)"]
    ISSUES --> PLAN["Planning job: recommendations + plan draft"]
    RELS --> PLAN
    RULES["rules (data dictionary, business rules)"] --> PLAN
    PLAN --> REVIEW["User review: approve / edit / reject / defer"]
    REVIEW --> EXEC["Execute job (approved ops only)"]
    EXEC --> CAND["dataset_versions candidate (pending_validation) + change sets + transformation_logs"]
    CAND --> VCHECK["Validation job (independent runtime checks)"]
    VCHECK -->|"pass: atomic DB switch"| ACTIVE["Candidate active; previous active superseded; dataset.current_version_id updated"]
    VCHECK -->|"fail: rejected_validation (or failed on infra error)"| REJ["Prior current unchanged; run needs_attention; exports locked"]
    ACTIVE --> REPORT["Report/artifacts job from active version"]
    REPORT --> EXP["HTML/JSON report, cleaned CSV/XLSX, recipe, log"]
```

**Narrative:**
1. Upload bytes are streamed to a size-capped temp file, checked (extension + magic bytes + limit probe; CSV BOM/UTF-16LE/BE/UTF-8-sig/CP1252 detection before binary/NUL rejection), hashed, and stored as an immutable original. PDF/zip/office binaries mislabelled as CSV/TSV are rejected; UTF-16 with NUL bytes is decoded as text, not rejected. A `source_files` row records metadata and validation results.
2. The user selects sheets/header options. Ingestion parses the sheet **as raw text first** (no silent type coercion; deterministic Excel value conversion + observed number-format metadata), assigns stable row ids (`__row_id`) and writes an immutable **v1 Parquet snapshot** directly `active`. The original file remains the source of truth; the snapshot is the analysis substrate. Parse/probe runs in an isolated child process with a parent-enforced 120 s timeout.
3. A profile job computes the profile JSON for that version.
4. Creating a run stores the structured objective (form + limited predefined text templates) and input version ids and enqueues detection + matching jobs. Phase 1 detectors emit issues for the 8 core types; matching emits basic candidate relationships (Phase 2 adds the full scorer and remaining detectors).
5. The planning job (deterministic recommendation engine; optional LLM planner only Phase 3) converts issues + relationships + rules into `recommendations` and a draft `plan` with ordered `plan_operations` (Phase 1: single-dataset operations only). All operations start `pending`; no auto-approval exists in Phase 1.
6. The user reviews (review-all). Edits reset that operation to `pending`; reject/defer decisions are recorded. The backend enforces that only explicitly selected, approved operations execute.
7. Execution loads input versions into a staging working copy, applies approved operations in order via the registry, captures change sets, writes candidate Parquet version(s) to staging, and in one DB transaction inserts `dataset_versions` with status `pending_validation`, execution/change-set/log rows, and a `validate_version` job. Candidate write order is: staged blob → DB row+validation job (same transaction) → validation job. Execution failures before that transaction create no version and are never auto-retried (`execute_plan` `max_attempts=1`); the staging sweeper removes remnants.
8. Validation runs independently on the **candidate** version(s) against schema, integrity, per-operation acceptance criteria, runtime regression guards and deterministic task-expectation checks (offline FRR/repair metrics are not computed here). On pass, one atomic DB transaction sets candidate→`active`, previous active→`superseded`, updates `datasets.current_version_id`; on fail, candidate→`rejected_validation` (infrastructure error→`failed`), the previous current version stays unchanged, and the run becomes `needs_attention`.
9. Reporting renders the HTML/JSON report and exports **only from `active` versions**. Every artifact is recorded with checksum. If crash occurs before candidate activation, startup reconciliation re-enqueues a missing validation job for live `pending_validation` rows; orphan blobs are swept after a grace period; exports remain impossible.

## 6. Request flow

### 6.1 Long-running pattern (all jobs)

```mermaid
sequenceDiagram
    participant UI as Next.js UI
    participant API as FastAPI
    participant DB as Database
    participant W as Worker
    UI->>API: POST /api/v1/projects/{id}/runs
    API->>API: Validate objective, input versions, policy
    API->>DB: Insert run (status=created) and jobs (status=queued)
    API-->>UI: 202 Accepted {run_id, job_ids}
    loop polling or SSE
        UI->>API: GET /api/v1/runs/{run_id}
        API->>DB: Read run and job status
        API-->>UI: status, stage, progress, summary
    end
    W->>DB: Claim next queued job (lease, attempt+1)
    W->>W: Run handler
    W->>DB: Write results; update job succeeded; advance run state
    W-->>UI: SSE event via GET /api/v1/runs/{run_id}/stream
```

Rules: handlers are **idempotent** (guarded by job id + state transition check); a job that crashes is reclaimed after lease expiry and retried only if `attempt < max_attempts`. Defaults: `execute_plan` has `max_attempts=1` (never auto-retried; crash → failed job/staging cleanup, no version), while parse/profiling/analysis/validation/report jobs use bounded retries (default `max_attempts=2`). Exhausted retryable jobs become `dead`; failed jobs record an error object and put the run in `needs_attention` or `failed`. `timeout_seconds` defaults to 300 s per job.

### 6.2 Approval and execution flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant API as FastAPI
    participant DB as Database
    participant W as Worker
    U->>UI: Review plan operations, dry-run previews
    UI->>API: POST /api/v1/plan-operations/{op_id}/preview
    API->>API: Validate params against registry (no writes)
    API-->>UI: preview counts, samples, warnings
    U->>UI: Approve / reject / defer / edit (review-all; no auto-approval)
    UI->>API: POST /api/v1/plan-operations/{op_id}/decision (or bulk decisions)
    API->>DB: Append approvals row, update op state, recalc plan status
    U->>UI: Click "Execute selected approved operations"
    UI->>API: POST /api/v1/runs/{run_id}/execute {plan_id, operation_ids:[...]}
    API->>DB: Verify all selected ops approved, no pending in plan, plan hash; create execution + job
    API-->>UI: 202 Accepted {execution_id, job_id}
    W->>DB: Claim execute_plan (max_attempts=1)
    W->>W: Snapshot working copy in staging
    W->>W: Apply selected approved operations in sequence; capture change sets
    W->>DB: Insert candidate dataset_version(s) (pending_validation) + logs + validate_version job (one tx)
    alt Validation passed
        W->>DB: Atomic switch candidate→active; previous→superseded; update current_version_id
        W->>DB: Enqueue generate_report; run=completed
    else Blocking validation failure
        W->>DB: Candidate→rejected_validation; prior current unchanged; run=needs_attention; exports locked
    end
```

## 7. Workflow state machine and jobs

### 7.1 Run states

```mermaid
stateDiagram-v2
    [*] --> created
    created --> running: jobs enqueued
    running --> awaiting_review: detection + matching + planning complete
    running --> failed: blocking job failure
    awaiting_review --> approved_for_execution: ≥1 op approved and no pending ops
    awaiting_review --> cancelled: user cancels
    approved_for_execution --> executing: execute requested with plan_id + operation_ids
    executing --> failed: execution error/crash (no candidate activated)
    executing --> validating: candidate version pending_validation + validate_version job
    validating --> completed: validation passed; candidate atomically activated
    validating --> needs_attention: candidate rejected_validation/failed; prior current unchanged
    needs_attention --> awaiting_review: user revises plan
    needs_attention --> cancelled: user abandons
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

A run has a `stage` field for UI granularity: `profiling`, `detecting`, `matching`, `planning`, `review`, `execution`, `validation`, `reporting`, `done`.

**Schema-matching scope in Phase 1:** the pipeline profiles and detects per dataset and produces only *basic* candidate relationships; cross-file ops are not in the plan validator in Phase 1. Plan/operation statuses are detailed in §6 and [06](./06_Database_Design.md) §4.5.

### 7.2 Job queue (MVP)

- Table `jobs` acts as the queue. Canonical fields (consistent across docs 06/07/12/14): `id`, `run_id`, `kind`, `status ∈ {queued, running, succeeded, failed, cancelled, dead}`, `priority`, `available_at` (earliest claim time; not `run_at`), `locked_by` (worker id holding the lease), `lease_expires_at`, `heartbeat_at`, `timeout_seconds` (default 300), `attempt`, `max_attempts`, `payload_json`, `result_json`, `error_json`, `created_at`, `started_at`, `finished_at`, `updated_at`. There is no `timed_out` status; timeouts are failures recorded via `error_json` and sweeper policy.
- Worker claims with a single transaction: `UPDATE jobs SET status='running', locked_by=:worker_id, lease_expires_at=now+lease, heartbeat_at=now, attempt=attempt+1, started_at=COALESCE(started_at, now) WHERE id = (SELECT id FROM jobs WHERE status='queued' AND available_at <= now ORDER BY priority DESC, available_at, id LIMIT 1) RETURNING *` (SQLite: `BEGIN IMMEDIATE`; PostgreSQL: `FOR UPDATE SKIP LOCKED`).
- Heartbeat updates `heartbeat_at` and `lease_expires_at`; a sweeper requeues expired `running` jobs when `attempt < max_attempts` (setting backoff `available_at`), otherwise marks them `dead`/`failed`. `execute_plan` is created with `max_attempts=1`: lease expiry or worker crash **never auto-retries execution**; staging is swept and the run becomes `failed`/`needs_attention` with no candidate activated.
- Job kinds: `upload_probe`, `import_file`, `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`. Default retries: `max_attempts=2` for idempotent probe/import/profiling/analysis/validation/report jobs, `max_attempts=1` for `execute_plan` (bounded, no auto-retry).
- Progress: handler writes `progress_pct` + `run_events` rows (throttled). Delivery is at-least-once with idempotent handlers; lease expiration cannot double-execute an operation because execution writes results conditional on holding the lease and checks idempotency keys/run state.

## 8. Agent interaction flow (high level)

The "agents" of the proposal are implemented mostly as deterministic services. Only the planning job contains an optional LLM call. Full specification: [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md).

```mermaid
flowchart LR
    ORC["Deterministic orchestrator (run state machine)"] --> J1["profile_dataset: deterministic"]
    ORC --> J2["detect_issues: deterministic + statistical"]
    ORC --> J3["match_schemas: deterministic features, optional embeddings/LLM later"]
    ORC --> J4["build_plan: template recommender + optional LLM planner"]
    ORC --> J5["execute_plan: deterministic registry executor"]
    ORC --> J6["validate_version: independent deterministic checks"]
    ORC --> J7["generate_report: templates + optional LLM narrative"]
    J4 -.->|"typed JSON, schema-validated, ID-checked"| LLM["LLM provider (optional)"]
    J7 -.->|"explains computed numbers only"| LLM
```

## 9. Failure handling

| Failure | Detection | System response | Data safety |
|---|---|---|---|
| Unsupported/corrupt upload | Magic bytes, parser exception | Reject file with reason; no DB dataset created | Nothing stored except rejected `source_files` row + quarantined blob (or deleted) |
| Zip bomb / oversize | Pre-parse size, ratio, sheet/row/col limits | Reject with 413/422 | Hard limits before parsing |
| Worker crash / OOM during analysis | Lease expiry, exit code | Retryable job retried up to `max_attempts` (default 2) after backoff | Idempotent handler; no version published |
| Worker crash / OOM during `execute_plan` | Lease expiry, exit code, `max_attempts=1` | **Never auto-retried**; job ends failed/dead; staging swept; run failed/needs_attention with no candidate version activated | Input and prior active versions untouched |
| Operation precondition fails mid-plan | Executor raises typed error | Execution marked failed, staging deleted, no candidate row/version; log records last op | Input version untouched |
| Validation blocking failure | Independent validation engine on `pending_validation` candidate | Candidate → `rejected_validation`; run → `needs_attention`; cleaned-data/recipe/audit exports locked | Prior current version unchanged; rejected candidate inspectable but not exportable |
| Validation infrastructure error | Validator exception/timeout after bounded retry | Candidate → `failed`; run → `needs_attention`; prior current unchanged | No export; reconciliation records failure |
| Crash after candidate blob before DB tx | Startup/TTL orphan sweep | Blob unreferenced; swept only after grace period (default 24 h) | No orphan is treated as a dataset version |
| Crash leaving stale `pending_validation` row | Reconciler finds no queued/running validation job (or expired job) | Re-enqueue `validate_version` for the same candidate; never auto-activate | Candidate remains non-exportable until validation passes |
| LLM timeout / invalid JSON / hallucinated op | Schema validation, enum & ID checks, timeout, budget | Deterministic fallback: template planner plan; run continues; no raw cells were sent | LLM output never executed directly |
| Queue stall | Heartbeat/metrics | Stale lease sweeper requeues bounded jobs; execution stays dead | Idempotent handlers |
| DB write conflict (SQLite) | IntegrityError / locked | Short retry with backoff; single-writer pattern in worker; Windows WAL/busy-timeout tests | Transactions wrap state transitions |
| Disk full | OS error | Job fails cleanly; temp cleanup; fsync errors propagated | Originals and committed active versions untouched; no partial candidate activation |

## 10. Security boundaries

```mermaid
flowchart TB
    subgraph Trusted["Trusted: operator-controlled server"]
        subgraph App["Application boundary"]
            API2["API (JWT auth, project-scope authorization)"]
            W2["Worker (no inbound network)"]
            DB2[("Database")]
            BLOB2[("Blob store")]
        end
        subgraph UntrustedData["Untrusted data (never executed)"]
            F1["Uploaded files (parsed with limits)"]
            F2["Cell values / documents (data, not instructions)"]
            F3["LLM output (untrusted text validated against schema)"]
        end
    end
    USER2["User browser (untrusted network)"] -->|"HTTPS"| API2
    API2 -.->|"Phase 3 optional: value-free context card only (no raw cells)"| EXT["External or local LLM API"]
    API2 --> F1
    LLM2["LLM response"] --> F3
    F3 -->|"schema + ID validation only"| API2
```

- Every API request is authenticated and **every query is scoped by project membership** (object-level authorization).
- Uploaded files and cell values are untrusted input. Ingest/parse/probe runs in an isolated child process with a parent-enforced timeout (120 s) that is killed on expiry; parsers are bounded by zip/archive/size/row/column limits. Fixed reviewed regex patterns are used in Phase 1 (no arbitrary user-supplied regex). LLM responses (Phase 3) are untrusted data validated against schema/enums/IDs and never interpreted as code. **Privacy invariant:** context cards and tool outputs never contain raw cell values, sample rows or free-text cell content; the serializer is allowlist-based and all provider modes (external and local) obey the same rule. Details and threat model: [10_Security_and_Reliability.md](./10_Security_and_Reliability.md).

## 11. Deployment views

### 11.1 Development / mini-project demo (MVP)

```mermaid
flowchart LR
    B["Browser"] -->|"http://localhost:3000"| NEXT["Next.js dev/prod server"]
    NEXT -->|"rewrite /api to :8000"| FAST["Uvicorn API :8000"]
    FAST --> SQLITE[("data/app.db")]
    FAST --> LOCAL[("data/projects/... on disk")]
    WORKER["python -m app.worker"] --> SQLITE
    WORKER --> LOCAL
```

- One machine; two processes (`uvicorn` + worker) or a dev script that runs both; optional Docker Compose in late Phase 1 (`api`, `worker`, `web`).
- Next.js proxies `/api/*` to FastAPI (same-origin cookies optional; CORS allowlist if separate origins).

### 11.2 Major-project production target

```mermaid
flowchart LR
    U2["Browser"] -->|"HTTPS"| WEB["Next.js (managed or container)"]
    WEB -->|"HTTPS"| API3["FastAPI containers (stateless, N replicas)"]
    API3 --> PG[("PostgreSQL")]
    API3 --> S3[("S3-compatible object storage")]
    API3 --> REDIS[("Redis / RQ or arq queue")]
    W3["Worker containers (CPU/memory limits, no inbound)"]
    W3 --> REDIS
    W3 --> PG
    W3 --> S3
    API3 -.->|"optional"| LLM3["LLM provider / local model"]
```

Upgrade path is configuration + adapter swap: `BlobStore → S3BlobStore`, `JobQueue → RedisQueue`, DB URL → PostgreSQL, worker pool scaling. No domain rewrite.

## 12. Scaling and performance notes

| Concern | MVP approach | When to change |
|---|---|---|
| Profiling large tables | DuckDB columnar scans on Parquet; sampling for correlations; exact distinct up to a threshold then approximate | Polars / chunking if limits raised |
| Execution memory | pandas working copy of a single dataset; operations per dataset; default limits ≤ 250k rows × 50 cols; **supported-performance claims require benchmark results including worst-case memory** | DuckDB SQL executor for set ops in Phase 2 |
| Diff computation | DuckDB join of two Parquet versions on `__row_id` (on demand, not persisted fully) | Persist diff summaries |
| Concurrent jobs | Single worker process, sequential claim; SQLite WAL + one writer process; execution `max_attempts=1` | Multiple workers + Redis when multi-user |
| API latency | All heavy work async; list endpoints indexed; parsing isolated in subprocess | Add caching (ETags) if needed |
| Windows file operations | Same-volume temp + `os.replace`, closed handles before rename/delete, fsync before replace, reserved-name/long-path awareness, SQLite backup API for WAL snapshots | Benchmark and test on Windows CI before relying on limits/performance |

## 13. Configuration and observability

- **Config (env + `.env` in dev):** `DATABASE_URL`, `DATA_DIR`, `MAX_UPLOAD_MB`, `MAX_ROWS_PER_SHEET`, `MAX_COLUMNS`, `MAX_SHEETS`, `PARSE_TIMEOUT_SECONDS` (default 120), `JOB_TIMEOUT_SECONDS` (default 300), `JOB_LEASE_SECONDS`, `JOB_MAX_ATTEMPTS_DEFAULT` (2; `execute_plan` forced 1), `LLM_ENABLED`, `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY`, `LLM_MAX_CALLS_PER_RUN`, `LLM_MAX_TOKENS_PER_RUN`, `ACCESS_TOKEN_TTL_MIN`, `CORS_ORIGINS`, `LOG_LEVEL`. `auto_approve_low_risk` is not read/honored in Phase 1 and is not exposed in settings/API/UI.
- **Structured logs:** JSON lines with `request_id`, `run_id`, `job_id`, `project_id`, durations. Never log cell values, raw prompts, tokens or secrets. Logs may include aggregate counts/values-free ids.
- **Metrics (lightweight):** job counts/duration/failures, rows processed, run stage timings, `llm_calls` table rows (provider, model, tokens, latency, status, estimated cost). No external APM in MVP.
- **Health:** `GET /api/v1/health` checks DB, blob dir writable, worker heartbeat freshness.
- **Benchmarks before claims:** profile preview/runtime/memory defaults are targets until measured at limit-sized files, including worst-case memory; Windows CI must cover same-volume `os.replace`, fsync, closed handles, SQLite WAL/backup, path limits.

## 14. Architecture decisions originating here

ADR-001 (modular monolith), ADR-003 (no LangGraph in MVP), ADR-005 (immutable Parquet versions), ADR-010 (SQLite→Postgres), ADR-012 (DB-backed queue) — see [14_Technical_Decisions.md](./14_Technical_Decisions.md).
