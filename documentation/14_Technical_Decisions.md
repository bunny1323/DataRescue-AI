# 14 — Technical Decisions (Architecture Decision Records)

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** All ADRs are **Accepted for planning**; none is implemented or benchmarked yet. Each ADR records the context, the decision, consequences and the alternatives that were rejected. Implementation must either follow these decisions or supersede them with a new ADR that updates this file.
> **Related:** all other documents; each ADR lists its primary sources.

---

## 1. Index

| ADR | Title | Status | Primary docs |
|---|---|---|---|
| [ADR-001](#adr-001--modular-monolith-with-a-single-background-worker) | Modular monolith with a single background worker | Accepted | 03, 04, 12 |
| [ADR-002](#adr-002--hybrid-architecture-deterministic-core-with-optional-bounded-ai) | Hybrid architecture: deterministic core with optional bounded AI | Accepted | 03, 05 |
| [ADR-003](#adr-003--no-langgraph-in-the-mvp-explicit-db-backed-state-machine) | No LangGraph in the MVP; explicit DB-backed state machine | Accepted | 03, 05 |
| [ADR-004](#adr-004--closed-typed-operation-registry-no-arbitrary-code-execution) | Closed typed operation registry; no arbitrary code execution | Accepted | 03, 09, 10 |
| [ADR-005](#adr-005--immutable-originals-and-immutable-parquet-dataset-versions) | Immutable originals and immutable Parquet dataset versions | Accepted | 03, 06, 09 |
| [ADR-006](#adr-006--pandas-for-per-cell-execution-duckdb--pyarrow-for-profiling-sql-and-diffs) | pandas for per-cell execution; DuckDB + PyArrow for profiling, SQL and diffs | Accepted | 04, 09 |
| [ADR-007](#adr-007--pandera--custom-validation-checks-instead-of-great-expectations-in-the-mvp) | Pandera + custom validation checks instead of Great Expectations in the MVP | Accepted | 04, 09 |
| [ADR-008](#adr-008--structured-rules-instead-of-ragvector-db-in-the-mvp) | Structured rules instead of RAG/vector DB in the MVP | Accepted | 04, 05, 09 |
| [ADR-009](#adr-009--mcp-only-in-phase-4-read-only-by-default-never-for-internal-tool-calls) | MCP only in Phase 4, read-only by default, never for internal tool calls | Accepted | 05 |
| [ADR-010](#adr-010--sqlite-in-the-mvp-postgresql-later-sqlalchemy-2--alembic) | SQLite in the MVP, PostgreSQL later; SQLAlchemy 2 + Alembic | Accepted | 04, 06 |
| [ADR-011](#adr-011--local-blob-store-in-the-mvp-s3-compatible-object-storage-later) | Local blob store in the MVP; S3-compatible object storage later | Accepted | 03, 10 |
| [ADR-012](#adr-012--db-backed-job-queue-with-leases-in-the-mvp-redis-backed-workers-later) | DB-backed job queue with leases in the MVP; Redis-backed workers later | Accepted | 03, 10 |
| [ADR-013](#adr-013--nextjs-app-router-frontend-with-restopenapi-contract) | Next.js App Router frontend with REST/OpenAPI contract | Accepted | 04, 07, 08 |
| [ADR-014](#adr-014--pluggable-llm-adapter-disabled-by-default-redacted-context-card-only) | Pluggable LLM adapter, disabled by default, redacted context card only | Accepted | 05, 10 |
| [ADR-015](#adr-015--bounded-autonomy-risk-graded-human-approval-with-server-side-enforcement) | Bounded autonomy: risk-graded human approval with server-side enforcement | Accepted | 01, 09, 10 |
| [ADR-016](#adr-016--raw-first-ingestion-all-cells-as-text-in-v1) | Raw-first ingestion (all cells as text in v1) | Accepted | 09 |
| [ADR-017](#adr-017--csvtsvxlsx-only-in-the-mvp-reject-macros-and-legacy-formats) | CSV/TSV/XLSX only in the MVP; reject macros and legacy formats | Accepted | 04, 09, 10 |
| [ADR-018](#adr-018--confidence-labels-are-ordinal-evidence-grades-not-probabilities) | Confidence labels are ordinal evidence grades, not probabilities | Accepted | 09, 11 |

### 1.1 Decision dependency sketch

```mermaid
flowchart LR
    A1["ADR-001 monolith+worker"] --> A12["ADR-012 DB queue"]
    A1 --> A10["ADR-010 SQLite→Postgres"]
    A1 --> A11["ADR-011 local blobs→S3"]
    A2["ADR-002 deterministic core + bounded AI"] --> A3["ADR-003 no LangGraph MVP"]
    A2 --> A8["ADR-008 structured rules, no RAG MVP"]
    A2 --> A14["ADR-014 LLM adapter off by default"]
    A4["ADR-004 closed op registry"] --> A15["ADR-015 bounded autonomy"]
    A5["ADR-005 immutable originals+versions"] --> A16["ADR-016 raw-first"]
    A5 --> A11
    A6["ADR-006 pandas+DuckDB"] --> A7["ADR-007 Pandera+custom checks"]
    A13["ADR-013 Next.js+REST"] --> A3
    A15 --> A18["ADR-018 ordinal evidence labels"]
```

---

## ADR-001 — Modular monolith with a single background worker

**Status:** Accepted · 17 Dec 2026

**Context.** The workload is CPU/memory-bound batch processing of files up to 250k rows × 50 columns with one human in the loop. The project is a 12-week solo mini project followed by a part-time major project. There is no independent scaling requirement, no heterogeneous runtime and no team-per-service. Heavy work (profiling, detection, execution, validation, reporting) must not block HTTP requests and must be recoverable after crashes.

**Decision.** Build **one FastAPI backend process** (API) and **one Python worker process** (`python -m app.worker`) from the same codebase, deployed on one machine with SQLite and a local data directory in the MVP. The backend is organised as a **modular monolith** with explicit packages (`api`, `services`, `domain`, `processing`, `execution`, `validation`, `reporting`, `ai`, `storage`, `jobs`) and dependency rules (routers → services → domain/processing; only `storage/local.py` touches the filesystem; only `ai/` imports an LLM SDK). A Next.js frontend is a separate process.

**Consequences.**
- *Positive:* one deployable, one transaction boundary, simple debugging and testing, no network serialization between components, easy refactoring; the worker boundary isolates heavy work and matches the future multi-worker/queue upgrade path.
- *Negative:* API and worker share the SQLite file (mitigated by WAL, short transactions, single writer pattern in the worker); cannot scale API and worker independently without an adapter swap (deferred and designed for).
- *Neutral:* package boundaries must be enforced by review/import-linter rules to avoid a "big ball of mud".

**Alternatives considered.** Microservices (rejected: deployment, auth, debugging overhead with zero benefit now); serverless functions (rejected: stateful batch jobs, local file handling, cold starts); single process doing background work in threads (rejected: crash isolation, long CPU-bound tasks block serving, no durable job state); Celery/Redis in MVP (rejected: another moving part; DB queue is sufficient for a single worker — ADR-012).

**Revisit trigger.** Need for concurrent API/worker scaling or multiple simultaneous users doing heavy runs (Phase 4) — handled by adapters, not a rewrite.

---

## ADR-002 — Hybrid architecture: deterministic core with optional bounded AI

**Status:** Accepted · 17 Dec 2026

**Context.** The proposal lists nine "agents" and frames the product as an intelligent autonomous platform. However, most steps (profiling statistics, rule-based detection, typed execution, validation, orchestration) are exact, verifiable computations where an LLM adds latency, cost, non-determinism and risk. Conversely, a few steps (understanding a free-text objective, suggesting a cleaning plan, semantic column similarity, narrative summaries) can benefit from language understanding. The project must remain fully useful without any LLM provider and must satisfy the no-raw-data-leakage privacy requirement.

**Decision.** Adopt a **hybrid architecture**:
1. A **deterministic core** implements all data-touching capabilities as pure, testable Python services with a closed operation registry.
2. An **optional AI layer** exposes at most five bounded LLM tasks — `parse_objective`, `suggest_plan`, `semantic_column_match`, `suggest_rules`, `explain_summary` — each returning structured JSON validated against schemas, enums and server-side ID whitelists, and never executing anything.
3. The LLM is **disabled by default** (ADR-014) and every AI-assisted output degrades to a deterministic fallback.
4. In the MVP the AI layer exists only as an interface (`Disabled`/`Mock` providers); LLM features are added in Phase 3 after measurement (A7).

**Consequences.**
- *Positive:* deterministic reproducibility for everything that changes data; simple testing; privacy-preserving default; LLM claims can be evaluated by ablation; no vendor lock-in.
- *Negative:* the product is less impressive in a demo with LLM off (accepted — honesty over theatre); two code paths (deterministic + LLM-assisted) need contract tests and shared output schemas.
- *Neutral:* "agent" language in the thesis must describe services and bounded AI roles honestly; related-work positioning avoids "agentic cleaning" novelty claims.

**Alternatives considered.** Full LLM-agent architecture (rejected: unreliable, untestable, data-leak risk, cost, contradicted by safety requirements); no AI at all (rejected: leaves natural-language objective parsing and narrative value on the table and under-delivers the project's AI degree framing); LLM as executor (rejected absolutely: arbitrary code/SQL risk).

**Revisit trigger.** Evidence from Phase 3 ablation that an LLM task exceeds deterministic fallback by a pre-declared margin on its metric without safety regression.

---

## ADR-003 — No LangGraph in the MVP; explicit DB-backed state machine

**Status:** Accepted · 17 Dec 2026

**Context.** LangGraph (MIT, active) is a popular framework for stateful, graph-based agent orchestration with checkpointers and human-in-the-loop interrupts. The DataRescue workflow is a short, mostly linear pipeline (profile → detect → match → plan → pause for human approval → execute → validate → report) with **one human pause** and a small number of states. Run state must survive restarts, be inspectable in the DB, be replayable for audit, and be tested deterministically.

**Decision.** Do **not** use LangGraph in the MVP. Implement the run lifecycle as an **explicit DB-backed state machine**: `runs.status` and `runs.stage` columns, validated transitions in the service layer, a `jobs` table with handlers and a `run_events` table for the timeline. The worker is a simple claim–execute–complete loop.

**Consequences.**
- *Positive:* full control and testability; no framework learning curve inside the 12-week calendar; state visible to the API/UI directly; trivial to unit-test transitions; no hidden checkpoint format.
- *Negative:* conditional branching and retries must be hand-coded (manageable for the current state count); no out-of-the-box graph visualisation/tool loops (not needed).
- *Neutral:* the domain services are framework-agnostic, so LangGraph could later wrap them without rewriting business logic.

**Alternatives considered.** LangGraph in MVP (rejected: solves problems we do not have yet; would add dependency and debugging overhead); Celery canvas/chains (rejected: queue-only orchestration, still needs explicit state); Temporal (rejected: server infrastructure).

**Revisit trigger (Phase 3).** Adopt an orchestration framework (LangGraph first candidate) only if at least one holds: (a) workflow gains more than ~3 conditional branches with multi-step LLM tool loops; (b) durable pause/resume across long-lived human steps needs graph checkpoints; (c) replay/diff of alternative agent trajectories becomes a product requirement. Re-evaluate with a time-boxed spike and record the outcome in an ADR update.

---

## ADR-004 — Closed typed operation registry; no arbitrary code execution

**Status:** Accepted · 17 Dec 2026

**Context.** Cleaning transformations are where data gets damaged. Letting users, LLM outputs, or recipe scripts supply arbitrary Python/SQL/expressions would make the system impossible to validate and a security liability (threats T-13 and T-14 in [10](./10_Security_and_Reliability.md)). At the same time, exported recipes should be readable and reproducible.

**Decision.** All mutations happen through a **closed registry** of typed operations. Each operation declares: a name, a Pydantic parameter model with bounds, target schema, preconditions, postconditions/acceptance checks, default risk level (which context can raise, never lower), implementation version (`op@1`), and change-set recording behaviour. Row selection uses a **structured predicate DSL** (column, operator, typed literal; combinable with AND/OR/NOT to a bounded depth) — never SQL text, regex-with-backtracking bombs, or Python expressions. Unknown operation types or parameters are rejected at plan creation, preview and execution. Recipes export JSON (canonical) and generated Python **text** that calls the registry functions; the server never imports or executes generated files. No `eval`, `exec`, `pickle` of untrusted data, `subprocess` or dynamic imports on untrusted input.

**Consequences.**
- *Positive:* small auditable attack surface; preview = same implementation as execution; acceptance checks can be tied to each op; parameter edits are automatically re-approvable; recipes are safe documents.
- *Negative:* users cannot express exotic transformations until an operation is added (acceptable: adding an op is the extension mechanism); some cleaning wishes will be answered "not supported" (flagged/left as-is instead).
- *Neutral:* Phase 2/3 ops (`join_lookup`, `apply_entity_merge`, `convert_unit`, `impute_model`, `filter_rows`, …) are added by extending the registry with the same discipline, not by weakening it.

**Alternatives considered.** User-supplied SQL on DuckDB (rejected: exfiltration via `read_csv`/extensions, hard to validate, breaks safety story); user-supplied Python/pandas (rejected: arbitrary code execution); LLM-generated code executed in a sandbox (rejected: sandbox escape risk and non-reproducibility; also unnecessary because LLM can only choose registry ops); generic JSONLogic/expression languages (rejected: still needs sandboxing and lacks typed operations/semantics).

**Revisit trigger.** Never for arbitrary code; registry expansion only.

---

## ADR-005 — Immutable originals and immutable Parquet dataset versions

**Status:** Accepted · 17 Dec 2026

**Context.** The product promise is "no silent loss of original data": originals must never be modified, every cleaning step must be reproducible and auditable, and users must be able to roll back. Data must be stored in a format that preserves raw strings exactly (avoiding silent coercion like `00123` → `123`) and supports efficient columnar scans.

**Decision.**
1. **Source files** are stored write-once as content-addressed blobs keyed by server-generated IDs; `source_files.sha256` is computed at upload and verified on read. Originals are never opened for writing.
2. Every imported table becomes an **immutable Parquet dataset version** (`dataset_versions.storage_key`), with reserved `__row_id` (int64) and `__source_row` columns, and a `checksum_sha256`. **Raw-first**: v1 stores all data cells as strings exactly as read (ADR-016).
3. Versions form a tree/DAG via `parent_version_id`. Execution never mutates an input version; it writes new version(s) from a staged working copy and publishes atomically (temp file + `os.replace` + DB transaction).
4. **Rollback** is a pointer switch (`datasets.current_version_id`) to an older `active` version, audited; older versions are retained.
5. Blobs are referenced by DB rows; a GC sweep removes unreferenced orphan blobs after crash recovery.

**Consequences.**
- *Positive:* strong immutability/reproducibility guarantees; checksums make tampering/corruption detectable; Parquet is compact and fast for DuckDB; rollback is trivial; change sets reference stable row ids.
- *Negative:* storage grows with each version (acceptable at MVP scale: ~10–40 MB per 250k × 30 raw Parquet; retention policy handles purging); no in-place edits (intentional).
- *Neutral:* derived/merged tables from Phase 2 cross-file ops are also stored as versions of a dataset with lineage via `parent_version_id`/relationships.

**Alternatives considered.** Mutating the uploaded file in place (rejected: violates core promise); storing only the DB/CSV (rejected: no checksummed binary immutability, poor typing); storing versions in the DB as BLOBs (rejected: bloats SQLite, poor tooling); delta-only storage (rejected: complexity without need at this scale).

---

## ADR-006 — pandas for per-cell execution; DuckDB + PyArrow for profiling, SQL and diffs

**Status:** Accepted · 17 Dec 2026

**Context.** Two different workloads exist: (a) columnar analytics over Parquet (profiling metrics, distinct counts, value overlap, key checks, diffing versions) where a vectorised SQL engine shines; (b) many small, precisely specified, per-cell transformations with string/datetime semantics where imperative pandas code is straightforward to write, test and debug op-by-op. Polars is a strong modern alternative but less familiar and its strict typing can complicate raw-string edge cases during rapid development.

**Decision.** Use **both, with clear roles**:
- **DuckDB + PyArrow** (directly on Parquet files, also the Excel extension for `.xlsx` reads where helpful): profiling aggregations, pattern/value-distribution analysis, value overlap for schema matching, candidate-key/null checks, quality snapshots, before/after diffs (join on `__row_id`), CSV→Parquet reading.
- **pandas + NumPy** as the primary **execution engine**: each registry operation is a small, typed, unit-tested function on a pandas DataFrame working copy (strings stay `object`/string dtype in raw-first mode; no silent coercion).
- Value-level string comparison uses **RapidFuzz**; numeric/statistical detection uses NumPy/SciPy-style implementations; ML only in later phases (scikit-learn).

**Consequences.**
- *Positive:* each tool does what it is best at; DuckDB avoids loading full tables for analytics; pandas keeps operations simple and debuggable; Parquet is the shared interchange format; PyArrow zero-copy bridges.
- *Negative:* two mental models and conversion boundaries; team must track pandas copy-on-write/memory behaviour for the 250k × 50 ceiling (bounded by limits).
- *Neutral:* the operation layer is isolated so an alternative engine could replace pandas for heavy ops later.

**Alternatives considered.** pandas only (rejected: slower/awkward for value-overlap and profiling SQL); DuckDB SQL only (rejected: per-cell cleaning ops become SQL strings, harder to express precisely and test, conflicts with ADR-004's typed ops); Polars primary (deferred: benchmark later; not ruled out for scale work in Phase 4 — decision recorded as future evaluation).

---

## ADR-007 — Pandera + custom validation checks instead of Great Expectations in the MVP

**Status:** Accepted · 17 Dec 2026

**Context.** Validation is a first-class capability: after execution, an independent engine must verify schema, integrity, operation postconditions, regression guards against the before-version, task-aggregate checks and provenance. Great Expectations (Apache-2.0, active) is powerful but heavy in concepts, configuration and dependencies, and its suite-centric output model does not match our per-run DB-backed check catalogue and blocking semantics. Pandera (MIT, active) offers lightweight dataframe schema/constraint checks as Python functions.

**Decision.** Build the validation engine as a **lightweight custom check framework** with a stable catalogue of check IDs (`schema_*`, `duplicate_reintroduction_guard`, `valid_cell_modification_guard`, `null_increase_guard`, `distribution_shift_guard`, `aggregate_drift_guard`, `untouched_rows_identity_guard`, postconditions, task checks, provenance). Use **Pandera** where schema/column constraint checks fit naturally; statistical and cross-version guards are custom functions over DuckDB/pandas results. Each check returns a structured `validation_results` row: `check_group`, `check_id@version`, `status` (pass/fail/warn/skip), `severity`, `blocking`, `expected`, `observed`, `message` (value-free). No Great Expectations dependency in the MVP.

**Consequences.**
- *Positive:* checks are ordinary Python functions with unit tests; thresholds live in params stored per plan operation (`acceptance_json`); the catalogue maps directly to the UI and reports; blocking/export-gating is our own deterministic transaction logic; fewer dependencies.
- *Negative:* we must implement statistical guards ourselves (well-understood formulas, tested on fixtures); no ready-made data-docs ecosystem (not needed).
- *Neutral:* Great Expectations can be evaluated in Phase 4 for warehouse-style ongoing suites if scope grows; it is not required for run-scoped validation.

**Alternatives considered.** Great Expectations in MVP (rejected: heavyweight integration, checkpoint/store concepts duplicate our DB model, steep config for a solo 12-week build); Soda/Deequ (rejected: same mismatch, Deequ is Spark-oriented); ad-hoc asserts only (rejected: no catalogue, no structured results/blocking semantics).

---

## ADR-008 — Structured rules instead of RAG/vector DB in the MVP

**Status:** Accepted · 17 Dec 2026

**Context.** Recommendations should be grounded in domain knowledge (allowed category values, ranges, units, defined metrics, quality policies). The proposal mentions RAG over data dictionaries and business rules. Most MVP knowledge is **structured and small** (hundreds to thousands of entries); deterministic lookup is exact, explainable and testable. Vector retrieval adds moving parts (embeddings, index, chunking, recall failures) and is not justified until unstructured documents (SOPs, policies) are needed and shown to improve outcomes.

**Decision.** In the MVP and Phase 2, domain knowledge lives in the relational **`rules`** table (`value_dictionary`, `range_constraint`, `business_rule`, `quality_policy`, `column_definition`) with versioning, `source_citation`, and structured `definition_json` validated by rule type. Recommendations cite `rule_ids` in their evidence; detectors use rules directly. **No RAG, no embeddings, no vector database in the MVP.** In Phase 3, if evaluation shows unstructured knowledge is needed, add a **hybrid retrieval** layer — SQLite FTS5 lexical search plus local embedding rows stored in the existing DB, with citations and retrieval debug — before considering a dedicated vector store (`pgvector` etc.) at Phase 4 scale.

**Consequences.**
- *Positive:* deterministic, auditable, fast, zero extra infrastructure; rules are first-class entities users can review and version; falsifiable evaluation (rules on/off); privacy-friendly (documents stay local).
- *Negative:* does not ingest free-form documents in the MVP (documented limitation; Phase 3); knowledge entry is manual (acceptable for the demo domain).
- *Neutral:* the `rules` table and citation format are reused as the target of Phase 3 document authoring and RAG suggestions.

**Alternatives considered.** Vector DB in MVP (rejected: no unstructured corpus yet, operational overhead, untestable value); Chroma/FAISS embedded stores (deferred: Phase 3 may use simple embedding rows first; standalone vector DB only with corpus/recall evidence); LLM-prompted "knowledge" without storage (rejected: hallucination, no citations).

---

## ADR-009 — MCP only in Phase 4, read-only by default, never for internal tool calls

**Status:** Accepted · 17 Dec 2026

**Context.** The Model Context Protocol (MCP) is an open standard for connecting AI applications to external tools/resources (JSON-RPC; tools/resources/prompts; stdio and Streamable HTTP transports; OAuth 2.1 for protected remote servers). The proposal lists external connectors (Google Sheets, databases, object storage) as a major-project extension. Internal calls between our own components are in-process typed Python functions; routing them through MCP would add serialization, auth and failure modes with no benefit.

**Decision.** **No MCP in the MVP or Phases 2–3.** In Phase 4, add an **MCP integration layer** for external data sources and destinations: **read-only connectors by default** with sampling/row limits and explicit scopes; writes only to **new destinations** after explicit approval and never back to the source system; connector credentials in environment/secret storage, never in the DB; every connector read/write audited. Internal tool calls remain direct typed function calls. The spec revision in use must be pinned and verified against `spec.modelcontextprotocol.io` at implementation time (secondary sources observed revision 2026-07-28 on 17 Dec 2026; confirm before coding).

**Consequences.**
- *Positive:* the MVP has a complete local upload workflow without protocol/ecosystem risk; Phase 4 connectors plug into existing source/ingestion contracts; no self-inflicted protocol complexity internally.
- *Negative:* no live external source demo until Phase 4 (fine for the degree timeline).
- *Neutral:* if MCP spec/tooling changes, only the Phase 4 adapter layer is affected.

**Alternatives considered.** MCP in MVP (rejected: schedule risk, auth complexity, no need); direct REST/SDK integrations without MCP (viable fallback if MCP tooling is unsuitable; evaluate in Phase 4); MCP for internal orchestration/tool calls (rejected: needless indirection and attack surface).

---

## ADR-010 — SQLite in the MVP, PostgreSQL later; SQLAlchemy 2 + Alembic

**Status:** Accepted · 17 Dec 2026

**Context.** The MVP is single-user, single-machine and modest in size (~0.5–3 MB DB growth per run). PostgreSQL adds a service to install and operate during the 12-week build but is the right target for multi-user concurrency, JSONB/FTS and production operations in Phase 4 (and possibly Phase 2 when shared projects begin). ORM choice and migration discipline determine how cheap the switch is.

**Decision.** Use **SQLAlchemy 2.x** models and **Alembic** migrations against **SQLite (WAL mode, foreign keys ON, busy_timeout 5000)** in the MVP, keeping SQL portable: application-generated **UUIDv7** identifiers stored as text/UUID columns; JSON columns via SQLAlchemy `JSON` (no SQLite-specific SQL, no reliance on JSON querying); job-queue claim SQL implemented behind a repository with two dialect implementations (`BEGIN IMMEDIATE` on SQLite, `FOR UPDATE SKIP LOCKED` on PostgreSQL); full-text search uses FTS5 in SQLite and `tsvector` in PostgreSQL (Phase 3). CI runs SQLite always; a PostgreSQL service container is added in CI by Phase 2 so migrations and queries are tested on both dialects before any production deployment. A separate Alembic branch is not maintained — one migration history must work on both.

**Consequences.**
- *Positive:* zero-ops local development and demo; portable schema; the PostgreSQL upgrade is a URL + adapter configuration change plus migration run; tests cover both dialects early.
- *Negative:* some features (row-level locking, JSONB indexes, concurrent writers) are unavailable until PostgreSQL (accepted at MVP scale); SQLite writer contention requires short transactions and retry-on-locked.
- *Neutral:* `sqlite3 .backup` is the MVP backup mechanism; `pg_dump`/PITR later.

**Alternatives considered.** PostgreSQL from day one (rejected for MVP: setup/ops overhead; will be used for major production); Postgres-only ORM features (rejected: portability); raw SQL instead of ORM (rejected: migrations and type safety worse); document DB (rejected: relational structure and audit are core).

---

## ADR-011 — Local blob store in the MVP; S3-compatible object storage later

**Status:** Accepted · 17 Dec 2026

**Context.** Originals, Parquet versions, change sets and artifacts are binary objects with write-once semantics. The MVP runs on one machine; the production target needs durable shared object storage. Storage code must not leak filesystem assumptions into services.

**Decision.** Define a small **`BlobStore` interface** (`put`, `get_path`/open, `delete`, `exists`, checksum/size metadata) with two implementations: **`LocalBlobStore`** for the MVP (root `DATA_DIR`, server-generated keys `projects/{project_id}/...`, atomic temp-then-`os.replace`, path-containment assertion, sha256 verification) and **`S3BlobStore`** for Phase 4 (S3-compatible: AWS S3/MinIO). Only `storage/local.py` touches the filesystem directly. Services receive the `BlobStore` via dependency injection. Keys are logical and identical across implementations.

**Consequences.**
- *Positive:* simple MVP with no external dependency; upgrade is an adapter swap; path traversal and key-guessing risks are structurally reduced; immutable object semantics map naturally to S3.
- *Negative:* local disk is single point of failure in MVP (mitigated by backup/snapshot guidance in [10](./10_Security_and_Reliability.md) §12); moving existing blobs on upgrade requires a documented copy/migration step.
- *Neutral:* streaming downloads use the interface's `open`/`get_path`.

**Alternatives considered.** Direct filesystem calls throughout (rejected: untestable and non-portable, path-safety risk); database BLOBs (rejected: DB bloat and poor large-file behaviour); S3/MinIO from day one (rejected for MVP: extra service to run during demos; optional Docker Compose MinIO is acceptable for Phase 2 testing).

---

## ADR-012 — DB-backed job queue with leases in the MVP; Redis-backed workers later

**Status:** Accepted · 17 Dec 2026

**Context.** All heavy work (profiling, detection, matching, planning, execution, validation, reporting, exports) is asynchronous. Jobs must survive worker crashes, not run twice concurrently, and be observable through the API. The MVP has one worker and one machine; a broker is unnecessary operational weight. Phase 4 needs multiple workers and higher throughput.

**Decision.** Implement a **`jobs` table** as the queue: `kind`, `status` (`queued|running|succeeded|failed|cancelled|dead`), `priority`, `attempt`, `max_attempts`, `available_at`, `locked_by`, `lease_expires_at`, `heartbeat_at`, `payload_json`, `error_json`. Claiming uses an atomic conditional update (`BEGIN IMMEDIATE` SQLite / `FOR UPDATE SKIP LOCKED` PostgreSQL); the worker renews its lease every ~15 s; a sweeper requeues or fails jobs with expired leases; every handler is **idempotent** (writes results for its job/run stage inside a transaction conditional on holding the lease). Retries: up to 2 for analysis jobs, **never automatic for `execute_plan`** (re-execution requires explicit user request). Define a `JobQueue` interface so a Redis/RQ or arq implementation can replace the claim loop in Phase 4 while handlers stay unchanged. Progress is written to `run_events` and streamed via SSE.

**Consequences.**
- *Positive:* no extra infrastructure; job state is queryable/auditable in SQL; transactions couple job completion with business state; lease/heartbeat gives crash recovery; testable with a fake clock.
- *Negative:* polling adds up to ~1 s claim latency (irrelevant for multi-second jobs); single worker limits throughput (fine for MVP); SQLite write locking needs short transactions.
- *Neutral:* queue semantics (at-least-once + idempotent handlers) remain when moving to Redis.

**Alternatives considered.** FastAPI `BackgroundTasks` / threads (rejected: no durability, lost on restart, blocks process); Celery/RQ in MVP (rejected: Redis broker + worker deployment + serialization overhead for one worker); APScheduler (rejected: scheduler, not durable queue); external cloud queue (rejected: not local-first).

---

## ADR-013 — Next.js App Router frontend with REST/OpenAPI contract

**Status:** Accepted · 17 Dec 2026

**Context.** The product needs a review-heavy, data-dense web UI (upload, profiling dashboards, issue explorer, plan review with previews, validation results, reports). The API must be explicit, testable and documented for the thesis and for automated evaluation adapters. The team is one developer; generated types reduce drift between backend and frontend.

**Decision.** Frontend: **Next.js (App Router) + React + TypeScript + Tailwind CSS**, with Radix/shadcn-style accessible primitives, TanStack Query (server state), TanStack Table (virtualised data grids), Recharts (profile charts), in-memory access token + single-flight refresh, and `EventSource`/fetch-streaming for SSE. Backend: **FastAPI** REST endpoints under `/api/v1`, Pydantic v2 request/response models generating **OpenAPI 3.1**, `openapi-typescript` generating `frontend/src/types/api.d.ts` in CI with a contract test failing on drift. Errors follow RFC 9457 Problem JSON. Successful resource-creating calls return 201; async work returns 202 with job refs; lists use `{items, total, limit, offset}`. Next.js rewrites `/api/*` to FastAPI in development (same-origin, no CORS in prod proxy setup).

**Consequences.**
- *Positive:* typed end-to-end contract; clear resource model that the evaluation harness can drive via HTTP; server components/streaming available where helpful; rich accessible components from Radix primitives; REST fits request/response CRUD + jobs naturally.
- *Negative:* SSE requires custom fetch streaming (EventSource can't set Authorization header); keeping generated types in sync needs CI discipline (mitigated by contract test); Next.js/Node toolchain adds a second runtime to set up.
- *Neutral:* no GraphQL/tRPC — REST is simpler to document in the thesis and test from Python.

**Alternatives considered.** GraphQL (rejected: extra schema/resolver complexity, caching, no batch-fetch need); tRPC (rejected: ties client to TS server, worse for Python backend/evaluation adapters); SPA with Vite + React Router (viable; Next.js chosen for routing, SSR for landing/auth pages, and image/script conventions); Streamlit/Gradio (rejected: not a production-quality review UX, hard to express approval state machine and audit flows, weak frontend skill demonstration); HTMX/Jinja (rejected: weaker interactive table/chart experience).

---

## ADR-014 — Pluggable LLM adapter, disabled by default, redacted context card only

**Status:** Accepted · 17 Dec 2026

**Context.** Some tasks may benefit from an LLM (Phase 3), but uploading users' data to an external provider is a privacy risk and a cost/latency/reliability dependency. Requirements: no raw cell values to any external model unless explicitly opted in per project; local models supported; works with no provider configured; reproducible prompts and accounting; vendor churn tolerated.

**Decision.**
1. A thin **in-house `LLMProvider` adapter** with four implementations/modes: `Disabled` (default; raises `LLMNotConfigured` which the service layer converts to deterministic fallback), `Mock` (fixed deterministic responses for tests/CI), `Local` (OpenAI-compatible endpoint, e.g., a local model server), `Hosted` (explicitly configured external provider).
2. **Off by default** at server level (`LLM_ENABLED=false`) and per project (`settings.llm_enabled=false`).
3. The **only dataset-derived payload** that may be sent is the **redacted context card** (defined in [05](./05_AI_and_Agent_Architecture.md) §5.2): schema, types, semantic hints, aggregate statistics, masked categories, user-authored objective/rule text — **never raw cell values, sample rows, or free-text cells**. The serializer is allowlist-based and tested with canary values. A **payload inspector** shows the exact JSON before consent and later.
4. All LLM responses are **untrusted structured data**: parsed as JSON, validated against schemas/enums, IDs whitelisted server-side, operations restricted to the registry, and **never executed**. Failures/timeouts/invalid JSON degrade to deterministic fallback; normal flows never fail because of the LLM.
5. Model/prompt versions are pinned and recorded; prompts live in a small versioned registry (`prompt_id`, `prompt_version`); calls are logged in `llm_calls` (metadata, context hash, tokens, latency, status, estimated cost — not raw payloads); per-run call/token budgets and circuit breaker apply.
6. No vendor SDK is imported outside `ai/`; providers are called over plain HTTP(S) where practical to limit dependency surface.

**Consequences.**
- *Positive:* privacy-by-design and testable (canary tests); zero LLM cost for the default product and CI; provider swap by configuration; honest ablation measurement of LLM value; local model deployment for sensitive domains.
- *Negative:* building/prompting an adapter is extra work compared with using a framework (small, contained); the context card must be carefully designed to preserve usefulness without raw data; deterministic fallbacks mean LLM features must degrade gracefully.
- *Neutral:* "raw data never leaves the server" applies regardless of provider location by policy; local provider still receives the same card.

**Alternatives considered.** LLM enabled by default (rejected: privacy, cost, reproducibility); sending sample rows for better context (rejected: raw data leak; not needed for supported tasks); LangChain/LlamaIndex abstraction (rejected in MVP: unnecessary dependency weight; thin adapter is auditable); direct vendor SDK calls scattered in services (rejected: untestable, leaky); no LLM at all (rejected: Phase 3 value not explored).

---

## ADR-015 — Bounded autonomy: risk-graded human approval with server-side enforcement

**Status:** Accepted · 17 Dec 2026

**Context.** The project title says "Autonomous", the product principles and proposal demand human oversight and no silent destructive repairs. These conflict unless autonomy is given a precise, bounded meaning. Users differ in expertise and risk appetite; reviewing every trivial whitespace fix is tedious, but auto-applying merges/unit conversions is dangerous.

**Decision.**
1. The system is autonomous in **analysis and proposal** (it profiles, detects, matches, generates recommendations and drafts a plan without being asked step-by-step). It is **not autonomous in data mutation** by default.
2. **Default: review-all.** Every plan operation requires a human decision (`approve` / `reject` / `defer`); parameter edits reset approval to `pending`.
3. **Opt-in auto-approval** per project (`auto_approve_low_risk=true`) applies **only** to operations that are simultaneously: confidence label `rule_confirmed`, `risk_level='low'`, and produced by a deterministic rule/template (never an LLM-only suggestion). Auto-approval is applied and recorded **server-side** (`approval_state='auto_approved'`, `approvals.decision='auto_approve'`, audit entry) and is visible/revocable in the UI like a human decision.
4. **Never auto-approved, regardless of settings:** deletes/drops (Phase 2), entity merges (`apply_entity_merge`, `deduplicate_by_key` merges), identifier or date imputation, unit conversion, ambiguous-date resolution, `filter_rows`, `impute_model`, and any operation with `medium`, `high` or `critical` risk. Risk is computed deterministically by the policy engine; the LLM can never raise confidence or lower risk.
5. **Server-side enforcement of the gate:** execution is allowed only when the state machine, plan status and every selected operation's approval state agree; the worker re-verifies `plan_hash` and approval states inside the execution transaction.
6. **Validation gates publication:** blocking validation failures put the run in `needs_attention`, lock cleaned-data/recipe/audit export and cannot be overridden by an approval in the MVP. Reports and validation results remain downloadable so the user can revise the plan and re-execute.
7. Risk levels: `low`, `medium`, `high`, `critical`; the default risk per operation is fixed in the registry and context can only raise it (e.g., affected-row ratio, column is an identifier/key, rule absence).

**Consequences.**
- *Positive:* resolves the autonomy contradiction; users stay in control of consequential changes; auto-approval is limited to provably safe operations and is auditable; enables RQ7 evaluation of approval policies.
- *Negative:* more clicks for users in default mode (mitigated by bulk decisions, evidence summaries and opt-in low-risk auto-approval); some automated convenience is given up (intentional).
- *Neutral:* approval policy is data (risk/confidence per op) so future policy research can change thresholds without code changes.

**Alternatives considered.** Fully autonomous repair (rejected: unsafe, contradicts requirements, false-repair risk); review-all with no auto-approval ever (viable but loses safe convenience and the policy-research angle); client-side enforcement only (rejected: trivially bypassed); LLM decides risk/approval (rejected: non-deterministic and unauditable).

---

## ADR-016 — Raw-first ingestion (all cells as text in v1)

**Status:** Accepted · 17 Dec 2026

**Context.** Automatic type inference during ingestion silently corrupts identifiers, dates and mixed columns (e.g., `00123` → `123`, `03/04/2024` resolved arbitrarily, Excel serial dates, numeric-looking IDs losing precision). Downstream type detection and repair must be explicit, visible and reversible.

**Decision.** Import every sheet/CSV with `all_varchar`-equivalent reading: data cells are stored as their text representations in v1 Parquet (with documented deterministic conversions for non-string Excel cell types: datetimes → ISO-8601, dates → `YYYY-MM-DD`, numbers → shortest round-trip decimal string, booleans → `true`/`false`, cached formula values preserved, error cells preserved literally). Reserved columns `__row_id` (int64, 1..N) and `__source_row` are added. Type and semantic hints are inferred by the profiler as metadata (`logical_type`, `semantic_type`) without altering stored values. Casting happens only via explicit approved operations (`cast_type`) producing a new version, with validation checks. Original header strings are preserved in `datasets.settings_json`.

**Consequences.**
- *Positive:* zero silent coercion; undoes the most common data-cleaning harm; parsing decisions (date formats, decimal separators) become explicit operations with evidence and postconditions; profiling can honestly report "type inconsistency".
- *Negative:* stored strings use more space than typed columns (acceptable at limits); every operation must handle string parsing carefully with per-op parsing rules; report numerics require casts (which are explicit plan operations).
- *Neutral:* profiling type hints let the UI show types as if typed while storage stays raw.

**Alternatives considered.** Inference-on-ingest (rejected: silent coercion, irreversible ambiguity); store both raw and inferred typed columns (rejected for v1: doubles complexity; can be added later as derived views); pandas default parsing (rejected for the same reason as inference-on-ingest).

---

## ADR-017 — CSV/TSV/XLSX only in the MVP; reject macros and legacy formats

**Status:** Accepted · 17 Dec 2026

**Context.** Supporting many file formats multiplies parser attack surface and testing burden. Excel `.xlsx` is a ZIP of XML and can carry macros and zip bombs. Legacy `.xls`/`.xlsb` need different parsers; DuckDB's Excel extension supports `.xlsx` but not `.xls`. The demo domain (sales/customer master) uses CSV and XLSX.

**Decision.** MVP accepts **`.csv`, `.tsv`, `.xlsx`** only. Reject `.xls`, `.xlsm`, `.xlsb`, password-protected and encrypted workbooks, files containing `xl/vbaProject.bin`, and mismatched magic bytes with actionable error codes. Parse XLSX read-only with `keep_links=False`, values only (no formula evaluation). Apply zip-bomb guards (uncompressed ≤ 200 MB, ratio ≤ 100:1, entries ≤ 2,000, no path traversal entries) and limits (≤ 50 MB/file, ≤ 250k rows, ≤ 50 cols, ≤ 20 sheets per sheet/file). Later formats in priority order: Parquet/JSONL (Phase 2), `.xls` via dedicated parser/conversion (Phase 3+), external sources via MCP (Phase 4).

**Consequences.**
- *Positive:* small, testable parser surface; strong upload security story; clear error messages instead of corrupt imports.
- *Negative:* some users have `.xls` files (documented workaround: convert to `.xlsx`/`.csv`); `.xlsm` users must save as `.xlsx` without macros (macros are never executed anyway).
- *Neutral:* limit constants are configuration and can be revisited with performance evidence.

**Alternatives considered.** Accept `.xls` via `xlrd`/LibreOffice (rejected for MVP: extra dependency/conversion service); accept `.xlsm` and strip macros (rejected: risky, little benefit); CSV only (rejected: many real datasets arrive as multi-sheet Excel with the demo scenario requiring it).

---

## ADR-018 — Confidence labels are ordinal evidence grades, not probabilities

**Status:** Accepted · 17 Dec 2026

**Context.** Users need to see how much to trust a recommendation. Numeric "confidence: 87%" values from heuristics or LLMs look precise but are usually uncalibrated and invite misplaced trust. The decision policy needs a small, explainable ordering for approval/risk mapping.

**Decision.** Use five **ordinal evidence grades** with defined meanings:
- `rule_confirmed` — deterministically derived from an explicit, applicable user/system rule or exact computation (e.g., value in a confirmed dictionary, exact duplicate under a dedupe key, format fully determined by unambiguous patterns).
- `strong_evidence` — multiple independent deterministic signals agree and no contradicting evidence (e.g., parse succeeds under one dominant format for ≥ 99% of values; pattern/majority agreement).
- `candidate` — one plausible signal or partial evidence; needs human judgement.
- `speculative` — heuristic/LLM suggestion without deterministic corroboration.
- `unknown` — insufficient information.

The labels are **not probabilities** and are not displayed as percentages. Mapping to actions: `rule_confirmed` (and low risk, deterministic source) is eligible for opt-in auto-approval; `strong_evidence` still requires approval (medium risk at least); `candidate`/`speculative`/`unknown` are flagged as needing review and cannot auto-approve. In Phase 2–3 we **evaluate and report calibration** of these labels against empirical correctness on benchmarks (and may add numeric scores behind them for research), but the UI/contract keeps the ordinal grades.

**Consequences.**
- *Positive:* honest UX; deterministic assignment; easy to explain in reports ("why does this say rule_confirmed?"); enables the safety policy without fake precision; calibration becomes a research contribution rather than an unverified UI number.
- *Negative:* less granular than a numeric score for some users (the evidence details provide granularity); thresholds for `strong_evidence` are heuristic until calibrated (documented, tuned on dev split only).
- *Neutral:* LLM can only lower or leave a grade unchanged (never promote above deterministic evidence); scores from matching models can be mapped into grades by explicit band thresholds.

**Alternatives considered.** Numeric probability from heuristics (rejected: uncalibrated, misleading); LLM self-reported confidence (rejected: unreliable); binary trusted/untrusted (rejected: too coarse for the risk model).

---

## 2. Open questions (not yet decided — decide at the trigger point, add ADR then)

| # | Question | Decide by | Needed inputs |
|---|---|---|---|
| Q1 | Exact Polars introduction trigger for large-file handling (Phase 4) | After Phase 1 profiling/diff benchmarks on limit-sized files | Measured runtime/memory at 250k rows; Phase 4 large-file tests |
| Q2 | Embedding model and storage format for Phase 3 hybrid retrieval | Phase 3 kickoff | Corpus size measurements; local embedding runtime evaluation |
| Q3 | Whether to adopt Splink as an ER backend or keep our weight model | Phase 2 ER design | Benchmark comparison on D4/labelled pairs; licence (MIT) already checked |
| Q4 | Whether LangGraph triggers are hit | Phase 3 mid-point | Branch/loop counts and replay requirements (ADR-003 triggers) |
| Q5 | Hosted LLM provider choice for Phase 3 experiments | Phase 3 kickoff | Data-processing terms, model performance on context-card tasks, cost |
| Q6 | Authentication extensions (email verification, password reset) before any multi-user deployment | Before public deployment (Phase 4) | Deployment context |
| Q7 | Retention default `retention_days` semantics (currently documented as 30-day temp/staging TTL; project data kept until purge) | Phase 4 governance design | Privacy notice wording |
| Q8 | PostgreSQL timing (Phase 2 vs Phase 4) | Phase 2 planning | Whether project sharing/roles begin in Phase 2 |

---

## 3. How decisions are changed

- Superseding an ADR requires a new numbered ADR (ADR-019 onward) that references the old one and states the reason and migration impact; the old one's status changes to "Superseded by ADR-0xx" (or "Amended").
- The master blueprint ([MASTER_PROJECT_BLUEPRINT.md](./MASTER_PROJECT_BLUEPRINT.md)) summarises the current state of all decisions and must be updated in the same change.
- This document, the architecture, workflow and roadmap documents are mutually consistent; if an implementation finding contradicts a decision, update the ADRs first, then code.
