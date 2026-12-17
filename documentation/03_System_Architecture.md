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
| LLM is optional | **Provider adapter** with a `disabled` mode; deterministic planner works without any LLM |
| Long-running work must not block HTTP requests | **Async job model**: API returns `202 Accepted` + job ids; worker process executes |
| Must be able to grow (Postgres, S3, Redis, RAG, MCP) without rewrite | Infrastructure behind **interfaces** (`BlobStore`, `Queue`, `LLMProvider`, repositories) selected by config |
| Independent validation | `validation` module depends on data/acceptance criteria only — never on the planner or LLM |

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
    API -.->|"optional, opt-in, redacted"| LLM["LLM Provider (disabled by default)"]
    WORKER -.->|"optional"| LLM
    API -.->|"Phase 4 only"| MCP["MCP Connectors (external sources)"]
```

**Actors:** browser user; operator (runs the server/worker); optional LLM provider; optional Phase-4 MCP servers. No other external systems in MVP.

## 3. Container and component architecture

### 3.1 Containers

| Container | Responsibility | Process / tech |
|---|---|---|
| **Frontend** | All 15 product screens; upload, dashboards, approval centre, diff/validation/report views | Next.js (App Router), React, TypeScript, Tailwind |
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
    sources/{file_id}/original.{csv|xlsx}        # immutable uploaded bytes (write-once)
    datasets/{dataset_id}/versions/{version_id}.parquet   # immutable version snapshots
    artifacts/{artifact_id}/{filename}            # reports, exports, change sets, logs
  tmp/{job_id}/                                   # per-job scratch; deleted on completion/expiry
  staging/{execution_id}/                         # working copies; atomically moved on publish
```

- **Blob keys are server-generated** (`projects/{uuid}/...`), never derived from user filenames.
- Every blob is referenced by `sha256` recorded in DB. Writes go to `*.tmp` then `os.replace` (atomic on the same volume).
- A startup/TTL sweeper deletes stale `tmp/` and orphan `staging/` directories older than N hours.
- `BlobStore` interface: `put(key, stream) -> {key, sha256, size}`, `get_path(key)`, `open(key)`, `delete(key)`, `exists(key)`.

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
    EXEC --> V2["dataset_versions v2 (Parquet) + change sets + transformation_logs"]
    V2 --> VCHECK["Validation job (independent checks)"]
    VCHECK --> VREP["validation_reports + results"]
    VREP --> REPORT["Report/artifacts job"]
    REPORT --> EXP["HTML/JSON report, cleaned CSV/XLSX, recipe, log"]
```

**Narrative:**
1. Upload bytes are streamed to a size-capped temp file, checked (extension + magic bytes + limit probe), hashed, and stored as an immutable original. A `source_files` row records metadata and validation results.
2. The user selects sheets/header options. Ingestion parses the sheet **as raw text first** (no silent type coercion), assigns stable row ids (`__row_id`) and writes an immutable **v1 Parquet snapshot**. The original file remains the source of truth; the snapshot is the analysis substrate.
3. A profile job computes the profile JSON for that version.
4. Creating a run stores the objective and input version ids and enqueues detection + matching jobs. Detectors emit issue rows with evidence and affected-row samples. Matching emits candidate relationships.
5. The planning job (deterministic recommendation engine, optionally assisted by the LLM planner) converts issues + relationships + rules into `recommendations` and a draft `plan` with ordered `plan_operations`.
6. The user reviews. All edits and decisions are stored; the backend enforces that only approved operations execute.
7. Execution loads input versions into a staging working copy, applies approved operations in order via the registry, captures change sets, writes a new Parquet version to a temp key, and **atomically publishes** it only if every executed operation succeeded.
8. Validation runs independently on the output version(s) against schema, invariants, per-operation acceptance criteria, regression guards and task-level checks. Blocking failures prevent export.
9. Reporting renders the HTML/JSON report and exports. Every artifact is recorded with checksum.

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

Rules: handlers are **idempotent** (guarded by job id + state transition check); a job that crashes is reclaimed after lease expiry and retried up to `max_attempts`; failed jobs record an error object and put the run in `needs_attention` or `failed`.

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
    U->>UI: Approve / reject / defer / edit
    UI->>API: POST /api/v1/plan-operations/{op_id}/decision
    API->>DB: Append approvals row, update op state
    U->>UI: Click "Execute approved operations"
    UI->>API: POST /api/v1/runs/{run_id}/execute
    API->>DB: Verify every selected op is approved; create execution + job
    API-->>UI: 202 Accepted {execution_id, job_id}
    W->>DB: Claim execute_plan
    W->>W: Snapshot working copy in staging
    W->>W: Apply approved operations in sequence; capture change sets
    W->>DB: Create dataset_version, transformation_logs, execution
    W->>W: Publish version atomically
    W->>DB: Enqueue validate_version
    W->>DB: Validate: pass/warn/fail checks; validation_report
    W->>DB: If no blocking failure: enqueue generate_report; run=completed
```

## 7. Workflow state machine and jobs

### 7.1 Run states

```mermaid
stateDiagram-v2
    [*] --> created
    created --> running: jobs enqueued
    running --> awaiting_review: detection + matching + planning complete
    running --> failed: blocking job failure
    awaiting_review --> approved_for_execution: at least one op approved
    awaiting_review --> cancelled: user cancels
    approved_for_execution --> executing: execute requested
    executing --> failed: execution error (no version published)
    executing --> validating: new version published
    validating --> completed: no blocking failures
    validating --> needs_attention: blocking failure
    needs_attention --> awaiting_review: user revises plan
    needs_attention --> cancelled: user abandons
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

A run has a `stage` field for UI granularity: `profiling`, `detecting`, `matching`, `planning`, `review`, `execution`, `validation`, `reporting`, `done`.

### 7.2 Job queue (MVP)

- Table `jobs` acts as the queue. Column `status ∈ {queued, running, succeeded, failed, cancelled, timed_out}`.
- Worker claims with a single transaction: `UPDATE jobs SET status='running', worker_id=?, lease_expires_at=now+lease, attempt=attempt+1 WHERE id = (SELECT id FROM jobs WHERE status='queued' AND (run_at IS NULL OR run_at <= now) ORDER BY priority, queued_at LIMIT 1) RETURNING *` (SQLite: `BEGIN IMMEDIATE`; PostgreSQL: `FOR UPDATE SKIP LOCKED`).
- Heartbeat updates `lease_expires_at`; a sweeper requeues expired `running` jobs (attempt < max).
- Job kinds: `profile_dataset`, `detect_issues`, `match_schemas`, `build_plan`, `execute_plan`, `validate_version`, `generate_report`, `export_bundle`.
- Progress: handler writes `progress_pct` + `run_events` rows (throttled).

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
| Worker crash / OOM | Lease expiry, exit code | Job retried up to N; execution temp discarded | Staging dir removed; no version published |
| Operation precondition fails mid-plan | Executor raises typed error | Execution marked failed, staging deleted, no publish; log records last op | Input version untouched |
| Validation blocking failure | Validation engine | Run → `needs_attention`; cleaned-data exports locked | Output version exists but is quarantined (`status='failed_validation'`) |
| LLM timeout / invalid JSON / hallucinated op | Schema validation, enum & ID checks, timeout, budget | Deterministic fallback: template planner plan; run continues | LLM output never executed directly |
| Queue stall | Heartbeat/metrics | Stale lease sweeper requeues | Idempotent handlers |
| DB write conflict (SQLite) | IntegrityError / locked | Short retry with backoff; single-writer pattern in worker | Transactions wrap state transitions |
| Disk full | OS error | Job fails cleanly; temp cleanup | Originals and committed versions untouched |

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
    API2 -.->|"opt-in redacted payload"| EXT["External LLM API"]
    API2 --> F1
    LLM2["LLM response"] --> F3
    F3 -->|"schema + ID validation only"| API2
```

- Every API request is authenticated and **every query is scoped by project membership** (object-level authorization).
- Uploaded files, cell values and LLM responses are untrusted input. Parsers are sandboxed by limits; LLM output is validated as data and never interpreted as code. Details and threat model: [10_Security_and_Reliability.md](./10_Security_and_Reliability.md).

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
| Execution memory | pandas working copy of a single dataset; operations per dataset; plan limits (e.g., ≤ 250k rows) | DuckDB SQL executor for set ops in Phase 2 |
| Diff computation | DuckDB join of two Parquet versions on `__row_id` (on demand, not persisted fully) | Persist diff summaries |
| Concurrent jobs | Single worker process, sequential claim | Multiple workers + Redis when multi-user |
| API latency | All heavy work async; list endpoints indexed | Add caching (ETags) if needed |

## 13. Configuration and observability

- **Config (env + `.env` in dev):** `DATABASE_URL`, `DATA_DIR`, `MAX_UPLOAD_MB`, `MAX_ROWS_PER_SHEET`, `MAX_COLUMNS`, `MAX_SHEETS`, `JOB_LEASE_SECONDS`, `LLM_ENABLED`, `LLM_PROVIDER`, `LLM_MODEL`, `LLM_API_KEY`, `LLM_MAX_CALLS_PER_RUN`, `LLM_MAX_TOKENS_PER_RUN`, `ACCESS_TOKEN_TTL_MIN`, `CORS_ORIGINS`, `LOG_LEVEL`.
- **Structured logs:** JSON lines with `request_id`, `run_id`, `job_id`, `project_id`, durations. Never log cell values or secrets.
- **Metrics (lightweight):** job counts/duration/failures, rows processed, run stage timings, `llm_calls` table rows (provider, model, tokens, latency, status, estimated cost). No external APM in MVP.
- **Health:** `GET /api/v1/health` checks DB, blob dir writable, worker heartbeat freshness.

## 14. Architecture decisions originating here

ADR-001 (modular monolith), ADR-003 (no LangGraph in MVP), ADR-005 (immutable Parquet versions), ADR-010 (SQLite→Postgres), ADR-012 (DB-backed queue) — see [14_Technical_Decisions.md](./14_Technical_Decisions.md).
