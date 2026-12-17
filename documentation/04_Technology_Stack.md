# 04 — Technology Stack

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Evaluation and recommendation. No dependency has been installed.
> **Related:** [03_System_Architecture.md](./03_System_Architecture.md) · [14_Technical_Decisions.md](./14_Technical_Decisions.md)

---

## 1. Evaluation criteria

Each technology is judged on: **fit for the job**, **student-team learning cost**, **cost**, **licence**, **ecosystem compatibility**, **maintenance activity** (GitHub API snapshot, 17 Dec 2026, where applicable), **performance at our limits** (≤ 50 MB/file, ≤ 250k rows/sheet, ≤ 50 columns), and **migration path** to the major project. Default posture: free/open-source, one tool per job, no tool adopted "to look advanced".

### 1.1 Decision summary

| Layer | MVP choice | Later / Phase | Alternatives considered |
|---|---|---|---|
| Frontend framework | **Next.js (App Router) + React + TypeScript** | — | Vite + React SPA, Remix, SvelteKit |
| Styling / UI | **Tailwind CSS** (+ small Radix/shadcn-style primitives) | — | MUI, Chakra, Ant Design |
| Client data layer | **TanStack Query**; **TanStack Table**; **Recharts** | — | SWR, Redux Toolkit, AG Grid |
| API typing | **openapi-typescript** generated client from FastAPI OpenAPI | — | hand-written types, tRPC |
| Backend | **Python 3.12+ (3.11+ minimum), FastAPI, Uvicorn, Pydantic v2** | — | Flask, Django, Litestar |
| ORM / migrations | **SQLAlchemy 2 + Alembic** | — | SQLModel, raw SQL |
| Relational DB | **SQLite (WAL)** | **PostgreSQL** | DuckDB as app DB (no) |
| Data processing | **pandas + NumPy**; **DuckDB**; **PyArrow** | Polars if benchmarks demand | Polars-first, Spark |
| Excel I/O | **openpyxl** (sheet listing, formatting, export) + **DuckDB `excel` extension** (fast read, `.xlsx` only) | python-calamine | xlrd (legacy `.xls`) |
| Encoding detection | **charset-normalizer** | — | chardet |
| Validation | **Pandera** + custom invariant checks | Great Expectations if expectation suites requested | Deequ, Soda |
| Fuzzy matching | **RapidFuzz** | — | fuzzywuzzy, jellyfish |
| Statistical/ML | **scikit-learn** | Sentence-Transformers (Phase 2/3), Cleanlab (optional Phase 2/3) | Spark ML, Prophet (no) |
| Entity resolution | RapidFuzz + custom blocking/scoring | **Splink** (optional Phase 2), dedupe (optional) | DeepMatcher, Zingg |
| LLM access | **Thin in-house provider adapter** (Disabled / Mock / Local / Hosted); OpenAI-compatible JSON-schema outputs | optional LiteLLM gateway | LangChain abstractions, direct SDK calls everywhere |
| Orchestration | **Explicit Python state machine + DB job table** | **LangGraph** only if branching justifies it (Phase 3) | Celery canvas, Prefect, Temporal |
| Auth | **argon2-cffi** password hashing, **PyJWT** access tokens, DB refresh tokens | OAuth provider | passlib (slower release cadence), Auth0/Clerk (hosted) |
| Job runner | **DB-backed queue + `python -m app.worker`** | **Redis + RQ** | Celery (heavier), arq, Dramatiq |
| File storage | **LocalBlobStore** (content-addressed, atomic writes) | **S3-compatible** (MinIO dev, R2/S3 prod) | GridFS, DB blobs |
| Reporting | **Jinja2 HTML templates** + JSON; CSV/XLSX export | WeasyPrint/Playwright PDF if print-to-PDF is insufficient | ReportLab, Puppeteer |
| Vector store / RAG | **None in MVP** (structured rules) | SQLite **FTS5** + embedding rows (sqlite-vec/pgvector optional) | Chroma, FAISS, Pinecone |
| Tests | **pytest, pytest-cov, httpx TestClient, Playwright (E2E, late MVP)** | k6/locust (load) | unittest (baseline only) |
| Lint/format | **ruff**, Pyright/mypy (non-blocking), ESLint, Prettier | — | flake8/black stack |
| Container/dev | **Docker Compose** (optional in late MVP), venv + pnpm/npm locally | managed containers | Kubernetes (no) |
| CI | **GitHub Actions**: lint, unit, integration, frontend build, security scan of deps | — | local-only checks |

---

## 2. Frontend

### 2.1 Next.js (App Router) + React + TypeScript

- **Purpose.** Application shell, routing, server-side rendering for public pages, client interactions for dashboards.
- **Why suitable.** Largest React ecosystem and hiring/tutorial corpus; App Router gives file-based routing, layouts, server components for fast initial loads; API proxy/rewrites avoid CORS in dev; TypeScript matches our Pydantic API types closely.
- **Alternatives.** Vite + React SPA (simpler, but we lose SSR/proxy conventions and file routing); Remix; SvelteKit (smaller ecosystem for data-grid/chart components).
- **Advantages.** Mature; strong docs; easy deployment; good DX.
- **Disadvantages.** App Router concepts (server vs client components, caching) can confuse a student team; framework churn between versions. *Mitigation:* keep the frontend mostly client components using TanStack Query against the REST API; no business logic in server components.
- **Verdict.** **MVP.** Pin a version verified at implementation start (Node LTS).

### 2.2 Tailwind CSS (+ Radix/shadcn-style primitives)

- **Purpose.** Utility-first styling and accessible headless components (dialogs, tabs, dropdowns, toasts).
- **Why suitable.** Fast, consistent design system without inventing CSS architecture; Radix primitives cover accessibility (focus management, keyboard) that a data app needs.
- **Alternatives.** MUI/Chakra/Ant Design (opinionated visual language, heavier); CSS Modules.
- **Advantages.** Small bundle with purging; design tokens in config; good fit for a "modern SaaS" look.
- **Disadvantages.** Verbose class names; needs discipline for reusable components (we will create a small `components/ui` set).
- **Verdict.** **MVP.**

### 2.3 Client libraries

| Library | Use | Why | MVP? |
|---|---|---|---|
| **TanStack Query** | API fetching, caching, polling job/run status, mutations | Removes hand-written loading/error/retry state; polling built in | Yes |
| **TanStack Table** | Headless tables (issues, schema, plan operations, diff) | Sorting/filtering/virtualisation with our own styling | Yes |
| **Recharts** | Charts (missingness bars, distributions, before/after) | Simple composable React charts; good enough for profile visuals | Yes |
| **openapi-typescript** | Generate TypeScript types from `/openapi.json` | Keeps FE/BE contracts honest; cheap in CI | Yes (late Phase 1) |
| **Zod** | Form validation on the client | Optional; server remains source of truth | Optional |
| **Playwright** | E2E happy-path + approval gating tests | Real browser coverage of critical safety flows | Late MVP |
| Redux/Zustand | Global state | Not needed: server state in TanStack Query, local UI state in components | No |

---

## 3. Backend

### 3.1 Python 3.12+ and FastAPI (+ Uvicorn, Pydantic v2)

- **Purpose.** Typed REST API, request validation, OpenAPI generation, upload streaming, SSE.
- **Why suitable.** Python is the native environment for pandas/DuckDB/scikit-learn; FastAPI's Pydantic v2 integration gives schema validation that we reuse for plan operations and LLM structured outputs; automatic OpenAPI powers the typed frontend client.
- **Alternatives.** Django + DRF (batteries included but heavier, async/streaming less ergonomic for our job model); Flask (no native typing/OpenAPI); Litestar (less familiar).
- **Advantages.** Fast development, async support, great docs, dependency injection for auth/DB.
- **Disadvantages.** Sync CPU-heavy code inside async routes blocks the event loop — *rule:* heavy work only in jobs, previews limited; use `def` endpoints (threadpool) for DuckDB calls or offload to thread.
- **Verdict.** **MVP.**

### 3.2 SQLAlchemy 2 + Alembic

- **Purpose.** Typed ORM/Core access and schema migrations.
- **Why suitable.** Works identically on SQLite and PostgreSQL; Alembic migrations make the SQLite→PostgreSQL path realistic; repository pattern isolates SQL.
- **Alternatives.** SQLModel (nice but thinner), raw SQL with a tiny query builder, Django ORM.
- **Advantages.** One model layer for both databases; good testing support.
- **Disadvantages.** JSON columns behave differently (SQLite TEXT vs PostgreSQL JSONB) — *rule:* store JSON as text via `JSON` type, query inside JSON only via PostgreSQL later; use app-generated UUIDs (UUIDv7 strings).
- **Verdict.** **MVP.**

### 3.3 Authentication libraries

- **argon2-cffi** for password hashing (Argon2id; current OWASP-style recommendation over bcrypt for new systems — verify current guidance at implementation).
- **PyJWT** for short-lived access tokens; opaque refresh tokens hashed in DB with rotation/revocation.
- **Alternatives.** passlib (wraps hashers; historically slow maintenance — verify), hosted identity (Auth0/Clerk — cost/privacy, unnecessary for local-first MVP), secure cookie session via `itsdangerous`.
- **Verdict.** **MVP.** Details in [10](./10_Security_and_Reliability.md).

---

## 4. Data processing

### 4.1 pandas + NumPy

- **Purpose.** Typed per-column transformation implementations, cleaning operations, integration with scikit-learn/Pandera.
- **Why suitable.** Ecosystem gravity for cleaning libraries; students know it; fast enough at ≤ 250k rows.
- **Alternatives.** Polars (faster, smaller ML/validation ecosystem), Dask/Spark (overkill), DuckDB-only (no row-wise Python semantics).
- **Advantages.** Everything works together; excellent string/date accessor APIs; easy testing.
- **Disadvantages.** Memory-bound; silent coercion on read (mitigated: **read raw as strings/dtype=str** at ingestion, then cast explicitly via approved ops); object dtype overhead.
- **Verdict.** **MVP primary execution engine.** Benchmarks decide whether Polars is introduced later (ADR-006).

### 4.2 DuckDB + PyArrow

- **Purpose.** Parquet storage format (PyArrow); SQL profiling, aggregations, value overlap, candidate keys, version diffs; reading CSV/XLSX via extensions.
- **Why suitable.** Embedded (no server), very fast columnar scans, zero-copy Arrow, reads/writes Parquet, `excel` extension reads `.xlsx` (not `.xls`), handles joins better than pandas for candidate matching.
- **Alternatives.** pandas-only (slower scans, more memory); SQLite for analytics (row store, poor for wide aggregations); Polars lazy engine.
- **Advantages.** Simplifies profiling SQL; out-of-core spilling; single dependency.
- **Disadvantages.** Extension autoload may need network once (pre-install `excel` in setup/Docker); some Excel quirks (type inference based on first row unless `all_varchar=true` — we will read `all_varchar=true` to preserve raw values); SQL dialect differs from Postgres in small ways.
- **Verdict.** **MVP** for profiling, matching support, diff, and Excel reading; **PyArrow/Parquet required** for version snapshots.

### 4.3 Excel handling: openpyxl (+ optional python-calamine)

- **Purpose.** Sheet enumeration + metadata (names, dimensions, hidden state), controlled cell reading when needed, writing formatted XLSX exports.
- **Why suitable.** Pure-Python, MIT, reliable for `.xlsx`; can open read-only/write-only to limit memory.
- **Limitations.** Slow on big sheets; does not read legacy `.xls`; must enforce zip/size limits (see 10 §3).
- **Alternatives.** DuckDB `excel` extension (fast read; limited to rectangular range inference; no formatting); python-calamine (fast Rust reader; verify licence/version) — optional accelerator; xlrd (legacy `.xls` only — not supported in MVP).
- **Verdict.** **MVP:** openpyxl for sheet listing/export, DuckDB or pandas/openpyxl for reading depending on benchmark.

### 4.4 Encoding and delimiter detection

- **charset-normalizer** for encoding detection (pure Python, maintained, better than chardet's historical accuracy); fallback to `utf-8-sig`, then `cp1252`/`latin-1`; always show detection result and allow user override before import.
- **Delimiter detection:** own heuristic scorer (counts of candidate delimiters `, ; \t |` per line consistency on a 50-row sample + `csv.Sniffer` as a hint), not Sniffer alone.

### 4.5 Validation: Pandera + custom checks

- **Pandera (MIT, active)** for expected output schema checks (columns, dtypes, nullable, uniqueness) derived from plan acceptance criteria.
- **Custom validation engine** for invariants, regression guards and task-level checks (see 09 §9).
- **Great Expectations** — **not in MVP**; reconsider only if users need authorable expectation suites (Phase 3+).
- **Deequ** — not adopted (Spark/JVM dependency).
- **Soda Core** — evaluated as alternative (YAML checks, Python) but adds a second rule language; custom checks + Pandera cover MVP.

### 4.6 Fuzzy matching and statistics

- **RapidFuzz (MIT, active):** string similarity (`ratio`, `token_set_ratio`, `WRatio`), fast C++ implementation, used for category alias suggestions and entity pair comparators.
- **scikit-learn (BSD-3):** `IsolationForest` for multivariate outlier screening, `StratifiedShuffleSplit`/metrics for evaluation, logistic regression for optional pair scoring.
- **NumPy:** vectorised numeric checks (IQR, robust z via MAD).
- **python-dateutil:** only for ISO-like fallback parsing; **explicit `strptime` formats are the primary mechanism** to avoid ambiguous guessing.

---

## 5. AI / ML stack

### 5.1 LLM access — thin provider adapter (recommended)

- **Interface:** `LlmProvider.complete_structured(task_name, context, schema, options) -> validated model | abstain`; `complete_text(task_name, context, options) -> str`. Providers: `DisabledProvider` (default), `MockProvider` (tests), `LocalProvider` (Ollama/llama.cpp/Transformers), `HostedProvider` (OpenAI-compatible chat completions with JSON Schema response format; adapters for other vendors).
- **Why in-house adapter instead of LangChain:** we need exactly two call shapes (structured JSON, short text) with redaction, budgeting, prompt versioning and logging. LangChain adds abstraction and version churn without solving a problem we have. A ~200-line adapter is testable and model-independent.
- **Structured output handling:** request JSON Schema when supported; otherwise strict parsing; Pydantic validation; **max 2 repair retries**; on failure → deterministic fallback + `llm_calls.status='rejected'`.
- **Alternatives:** LiteLLM proxy (multi-provider gateway — can be added later if many providers are needed); Instructor (structured output helper — optional); LangChain/LlamaIndex (not adopted for core).
- **Verdict.** **MVP:** adapter + Disabled/Mock only (so the product is complete without keys). **Phase 3:** Local/Hosted providers, budget & redaction hardening.

### 5.2 Sentence-Transformers (optional, Phase 2/3)

- **Purpose.** Embedding column name+sample signatures for schema matching; optional entity/name blocking; RAG chunks.
- **Why deferred.** Deterministic signals (names, types, value overlap) already cover most matching on our bundle; a local model adds ~hundreds of MB download and slow CPU inference; hosted embeddings raise privacy/cost questions.
- **When justified:** evaluation shows schema-matching recall plateau without semantics, or RAG (Phase 3) is implemented. Prefer small local models (e.g., MiniLM-class) — verify licence and size at adoption.
- **Alternatives:** hosted embedding APIs (privacy/cost), TF-IDF char n-grams (already used, cheap).

### 5.3 Splink / recordlinkage (optional, Phase 2)

- **Splink (MIT, active):** Fellegi–Sunter + EM on DuckDB, interactive diagnostics; strong default for probabilistic linkage when we need calibrated weights without labels.
- **Alternatives:** Python Record Linkage Toolkit (classical, lighter), dedupe (active-learning clustering), custom logistic scorer.
- **Verdict.** MVP: deterministic comparators + weighted score (no new dependency). Phase 2: add Splink as an optional scorer if evaluation requires probabilistic weights.

### 5.4 LangGraph (evaluated, not adopted in MVP)

- **What it offers.** Stateful graph nodes, checkpointers, interrupts for human-in-the-loop, streaming.
- **Why not in MVP.** Our run graph has a linear pipeline plus one review pause persisted in the DB (`runs.status`, `plans`, `plan_operations`). A DB-backed explicit state machine is simpler, fully testable, and has no framework lock-in. LangGraph's benefits (dynamic branching, many tool loops) do not outweigh the integration cost for 6–8 deterministic jobs.
- **Revisit criteria (Phase 3):** more than ~3 conditional branches/loops in the workflow, multi-step LLM tool loops, or need for time-travel replay of agent state. Then wrap job handlers as LangGraph nodes behind the same service interfaces.
- **Verdict.** **Not in MVP; optional Phase 3** (ADR-003).

### 5.5 Cleanlab (optional, Phase 2/3)

- Only for labelled ML datasets; issues only (never auto-repair). Apache-2.0 verified. Not core.

---

## 6. Persistence, storage, queue

### 6.1 SQLite (MVP) → PostgreSQL (production)

- **SQLite** zero-ops, file-based, WAL mode, good for single-user/small-team. Limits: single writer (fine with one worker), weak concurrency, JSON/text types, partial indexing caveats.
- **PostgreSQL** for multi-user, concurrent workers, `SKIP LOCKED` queue, JSONB, pgvector option.
- **Compatibility rules:** app-generated UUIDv7 ids (TEXT in SQLite / UUID in PG); ISO timestamps in UTC; enums stored as TEXT + CHECK; no PG-only SQL in repositories until the switch; migrations via Alembic; boolean as INTEGER in SQLite handled by SQLAlchemy.
- **Verdict.** ADR-010.

### 6.2 Local blob store → S3-compatible object storage

- `LocalBlobStore` writes under `DATA_DIR` with atomic replace + checksum. `S3BlobStore` later (MinIO for dev, Cloudflare R2 / AWS S3 for prod). Presigned URLs optional for downloads (API streaming is fine in MVP).

### 6.3 Job queue: DB-backed → Redis + RQ

- **MVP:** `jobs` table queue, lease + heartbeat, single worker process. Zero extra infrastructure, jobs survive restarts, visible in DB for UI.
- **Later:** Redis + RQ (simple Python queue with retries; lighter learning curve than Celery) when concurrency or multi-user demands it. Celery is capable but heavier than needed; Temporal/Airflow/Prefect are overkill for this project.
- **Verdict.** Keep the `JobQueue` interface identical across both.

### 6.4 Vector database — not adopted

Rationale in [05](./05_AI_and_Agent_Architecture.md) §7 and ADR-008: knowledge is small and mostly structured in MVP; Phase 3 hybrid retrieval can use SQLite FTS5 plus embedding rows in the existing DB. Chroma/FAISS/pgvector are evaluated only if corpus size/recall tests demand it.

---

## 7. Reporting and exports

- **HTML report:** Jinja2 server-side templates rendered to an artifact (self-contained CSS; all values HTML-escaped; CSP-friendly inline styles allowed for downloaded file). Simple, inspectable, printable to PDF from the browser.
- **JSON report:** machine-readable canonical report (schema versioned).
- **PDF:** Phase 1 uses browser "Print → Save as PDF" of the HTML report. Server-side PDF (WeasyPrint) only if a downloadable PDF artifact is required and HTML print is insufficient.
- **XLSX export:** openpyxl writer; typed cells (dates as dates, numbers as numbers), sanitised text cells (formula injection defence), frozen header row, provenance sheet.
- **CSV export:** UTF-8 with BOM optional for Excel compatibility; formula-injection prefixing for text cells starting with `= + - @` (numeric negatives written as numbers, not prefixed).
- **Recipe export:** JSON plan + deterministic template-rendered Python script (pure translation of registry ops; contains no LLM output).

---

## 8. Testing, quality and DevOps

| Tool | Purpose | MVP? |
|---|---|---|
| pytest, pytest-cov | Unit/integration tests, coverage | Yes |
| httpx / FastAPI TestClient | API tests, auth boundary tests | Yes |
| Fixture corpus | Small malformed/encoded/edge-case CSV+XLSX files | Yes |
| Golden files | Profile JSON and issue lists for fixed fixtures | Yes |
| Playwright | E2E: upload → run → approve → execute → validate → download | Late Phase 1 |
| ruff (+ formatter) | Lint/format Python | Yes |
| ESLint + Prettier | Frontend lint/format | Yes |
| mypy/pyright | Progressive typing | Optional |
| pre-commit | Run linters/tests locally | Recommended |
| GitHub Actions | CI: backend tests, frontend build/lint, dependency audit (`pip-audit`, `npm audit`) | Recommended |
| Docker Compose | Reproducible dev/demo stack (api, worker, web) | Late Phase 1 (optional) |
| Locust/k6 | Load sanity on limits | Phase 2 |

---

## 9. Rejected options (with reasons)

| Option | Why rejected for now |
|---|---|
| Microservices / Kubernetes | Operational complexity with no scaling need; contradicts 12-week scope (ADR-001) |
| Celery + RabbitMQ/Redis in MVP | Extra broker + worker model; DB queue suffices for single worker |
| LangChain chains/agents in MVP | Abstraction churn; two call shapes covered by a thin adapter |
| LangGraph in MVP | Workflow is linear with one pause; DB state machine is simpler (ADR-003) |
| Vector DB (Chroma/FAISS/Pinecone) in MVP | No RAG in MVP; structured rules suffice (ADR-008) |
| Spark/Deequ | JVM cluster weight; laptop-first product |
| Great Expectations in MVP | Configuration surface > MVP need; Pandera + custom checks suffice |
| Spark/Dask/Polars-first | 250k-row limit fits pandas/DuckDB; revisit on benchmark evidence |
| `.xls` legacy support | DuckDB excel extension doesn't support it; requires extra parser; defer with clear error (libreoffice conversion docs for users) |
| Server-side PDF in MVP | Browser print of HTML report covers demo need |
| Hosted auth provider | Cost/privacy; local auth is simple and sufficient |
| Storing data in MongoDB | Tabular analytics need relational + Parquet; no benefit |

---

## 10. External API and model costs

| Item | Cost |
|---|---|
| All libraries/tools above | Free / open source (licences verified §9 of doc 02) |
| Hosting (MVP demo) | Local machine: zero; optional small VPS / free-tier container later |
| LLM (Phase 3, optional) | Provider-dependent, tracked per call in `llm_calls` with tokens, latency and estimated cost; hard per-run budget caps (`LLM_MAX_CALLS_PER_RUN`, `LLM_MAX_TOKENS_PER_RUN`); caching by `(prompt_version, context_hash)`; default disabled |
| Embeddings (Phase 3, optional) | Local sentence-transformers: CPU time only |

## 11. Version pinning policy

- Pin exact versions in `requirements.txt`/lockfile and `package.json` lockfile at implementation start; do not trust version numbers from memory (knowledge cutoffs vary; verify current stable on PyPI/npm).
- Verify Python 3.12 compatibility of every dependency at setup; document chosen versions in `documentation/` or `README` at that time.
- Renovate/Dependabot optional after Phase 1; monthly dependency review during major project.
