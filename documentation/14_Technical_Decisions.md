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
| [ADR-005](#adr-005--immutable-originals-immutable-parquet-versions-and-validated-active-lifecycle) | Immutable originals, immutable Parquet versions, and validated-active lifecycle | Accepted | 03, 06, 09, 10 |
| [ADR-006](#adr-006--pandas-for-per-cell-execution-duckdb--pyarrow-for-profiling-sql-and-diffs) | pandas for per-cell execution; DuckDB + PyArrow for profiling, SQL and diffs | Accepted | 04, 09, 10 |
| [ADR-007](#adr-007--pandera--custom-runtime-validation-checks-instead-of-great-expectations-in-the-mvp) | Pandera + custom runtime validation checks instead of Great Expectations in the MVP | Accepted | 04, 09, 10, 11 |
| [ADR-008](#adr-008--structured-rules-instead-of-ragvector-db-in-the-mvp) | Structured rules instead of RAG/vector DB in the MVP | Accepted | 04, 05, 09 |
| [ADR-009](#adr-009--mcp-only-in-phase-4-read-only-by-default-never-for-internal-tool-calls) | MCP only in Phase 4, read-only by default, never for internal tool calls | Accepted | 05 |
| [ADR-010](#adr-010--sqlite-in-the-mvp-postgresql-later-sqlalchemy-2--alembic) | SQLite in the MVP, PostgreSQL later; SQLAlchemy 2 + Alembic | Accepted | 04, 06, 10 |
| [ADR-011](#adr-011--local-blob-store-in-the-mvp-s3-compatible-object-storage-later) | Local blob store in the MVP; S3-compatible object storage later | Accepted | 03, 10 |
| [ADR-012](#adr-012--db-backed-job-queue-with-leases-in-the-mvp-redis-backed-workers-later) | DB-backed job queue with leases in the MVP; Redis-backed workers later | Accepted | 03, 06, 10 |
| [ADR-013](#adr-013--nextjs-app-router-frontend-with-restopenapi-contract) | Next.js App Router frontend with REST/OpenAPI contract | Accepted | 04, 07, 08 |
| [ADR-014](#adr-014--pluggable-llm-adapter-disabled-by-default-value-free-context-card-only) | Pluggable LLM adapter, disabled by default, value-free context card only | Accepted | 05, 10 |
| [ADR-015](#adr-015--bounded-autonomy-review-all-human-approval-with-server-side-enforcement) | Bounded autonomy: review-all human approval with server-side enforcement | Accepted | 01, 06, 07, 09, 10 |
| [ADR-016](#adr-016--raw-first-ingestion-all-cells-as-text-in-v1) | Raw-first ingestion (all cells as text in v1) | Accepted | 04, 09, 10 |
| [ADR-017](#adr-017--csvtsvxlsx-only-in-the-mvp-reject-macros-and-legacy-formats) | CSV/TSV/XLSX only in the MVP; reject macros and legacy formats | Accepted | 04, 09, 10 |
| [ADR-018](#adr-018--confidence-labels-are-ordinal-evidence-grades-not-probabilities) | Confidence labels are ordinal evidence grades, not probabilities | Accepted | 06, 09, 11 |
| [ADR-019](#adr-019--structured-objective-and-deterministic-task-execution-engine) | Structured objective and deterministic task-execution engine | Accepted | 01, 03, 05, 07, 09, 11 |
| [ADR-020](#adr-020--validation-before-publish-candidate-lifecycle) | Validation-before-publish candidate lifecycle | Accepted | 03, 06, 09, 10, 12 |
| [ADR-021](#adr-021--auto-approval-deferred-until-labelled-evaluation-supports-it) | Auto-approval deferred until labelled evaluation supports it | Accepted | 06, 07, 09, 10, 11, 13 |
| [ADR-022](#adr-022--no-raw-cell-values-or-sample-rows-to-any-llm) | No raw cell values or sample rows to any LLM | Accepted | 05, 10, 11 |
| [ADR-023](#adr-023--basic-schema-matcher-in-phase-1-full-weighted-matcher-in-phase-2) | Basic schema matcher in Phase 1; full weighted matcher in Phase 2 | Accepted | 02, 05, 09, 11, 12 |

### 1.1 Decision dependency sketch

```mermaid
flowchart LR
    A1["ADR-001 monolith+worker"] --> A12["ADR-012 DB queue"]
    A1 --> A10["ADR-010 SQLite→Postgres"]
    A1 --> A11["ADR-011 local blobs→S3"]
    A2["ADR-002 deterministic core + bounded AI"] --> A3["ADR-003 no LangGraph MVP"]
    A2 --> A8["ADR-008 structured rules, no RAG MVP"]
    A2 --> A14["ADR-014 LLM adapter off by default"]
    A2 --> A22["ADR-022 no raw values to any LLM"]
    A2 --> A23["ADR-023 basic matcher Phase 1 / full scorer Phase 2"]
    A14 --> A22
    A4["ADR-004 closed op registry, fixed patterns"] --> A15["ADR-015 review-all approval + server-side enforcement"]
    A4 --> A19["ADR-019 structured objective + deterministic task engine"]
    A15 --> A21["ADR-021 auto-approval deferred to Phase 2/3"]
    A15 --> A18["ADR-018 ordinal evidence labels"]
    A5["ADR-005 immutable originals + versions"] --> A16["ADR-016 raw-first + encoding/Excel policy"]
    A5 --> A11
    A5 --> A20["ADR-020 validation-before-publish candidate lifecycle"]
    A6["ADR-006 pandas+DuckDB"] --> A7["ADR-007 Pandera + custom runtime validation"]
    A7 --> A20
    A13["ADR-013 Next.js+REST"] --> A3
    A17["ADR-017 CSV/TSV/XLSX only; isolated parse"] --> A16
    A16 --> A20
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

**Context.** The proposal lists nine "agents" and frames the product as an intelligent autonomous platform. However, most steps (profiling statistics, rule-based detection, typed execution, validation, orchestration) are exact, verifiable computations where an LLM adds latency, cost, non-determinism and risk. Conversely, a few steps (understanding a free-text objective, suggesting a cleaning plan, semantic column similarity, drafting structured rules, narrative summaries) can benefit from language understanding. The project must remain fully useful without any LLM provider and must satisfy the no-raw-data-leakage privacy requirement.

**Decision.** Adopt a **hybrid architecture**:
1. A **deterministic core** implements all data-touching capabilities as pure, testable Python services with a closed operation registry (ADR-004) and a deterministic structured-objective/task-execution engine (ADR-019).
2. An **optional AI layer** exposes **five bounded LLM tasks** across three functional areas — `parse_objective`, `suggest_plan`, `semantic_column_match`, `suggest_rules`, `explain_summary` — each returning structured JSON validated against schemas, enums and server-side ID whitelists, and never executing anything ([05](./05_AI_and_Agent_Architecture.md)).
3. The LLM is **disabled by default** (ADR-014) and every AI-assisted output degrades to a deterministic fallback.
4. In the MVP the AI layer exists only as an interface (`Disabled`/`Mock` providers); LLM features are added in Phase 3 after measurement (A7). No LLM task sends raw cell values or sample rows (ADR-022).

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

**Decision.** All mutations happen through a **closed registry** of typed operations. Each operation declares: a name, a Pydantic parameter model with bounds, target schema, preconditions, postconditions/acceptance checks, default risk level (which context can raise, never lower), implementation version (`op@1`), and change-set recording behaviour. Row selection uses a **structured predicate DSL** (column, operator, typed literal; combinable with AND/OR/NOT to a bounded depth) — never SQL text, regex-with-backtracking bombs, or Python expressions.

**Phase 1 scope inside the registry:**
- 11 single-dataset operations: `rename_column`, `normalize_text`, `normalize_missing_tokens`, `standardize_date`, `cast_type`, `map_category`, `fill_missing`, `add_flag_column`, `deduplicate_exact`, `handle_outlier`, `replace_values`.
- `fill_missing` supports **only `constant` and `dictionary`** strategies from confirmed structured rules; **never identifiers/keys/dates**; no `mean`/`median`/`mode` until Phase 2 and no model imputation until Phase 3.
- **No arbitrary user-supplied regex in the MVP.** `invalid_format` and text operations use **fixed, reviewed patterns with bounded execution**. A restricted safe regex subset or timeout-capable `regex` operation in an isolated execution context is later-phase work only.
- Cross-file operations (`align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`) are Phase 2 additions under the same discipline.

Unknown operation types or parameters are rejected at plan creation, preview and execution. Recipes export JSON (canonical) and generated Python **text** that calls the registry functions; the server never imports or executes generated files. No `eval`, `exec`, `pickle` of untrusted data, `subprocess` or dynamic imports on untrusted input.

**Consequences.**
- *Positive:* small auditable attack surface; preview = same implementation as execution; acceptance checks can be tied to each op; parameter edits are automatically re-approvable; recipes are safe documents.
- *Negative:* users cannot express exotic transformations until an operation is added (acceptable: adding an op is the extension mechanism); some cleaning wishes will be answered "not supported" (flagged/left as-is instead); fixed patterns cannot cover every user-specific format until a reviewed pattern or safe subset exists.
- *Neutral:* Phase 2/3 operations are added by extending the registry with the same discipline, not by weakening it.

**Alternatives considered.** User-supplied SQL on DuckDB (rejected: exfiltration via `read_csv`/extensions, hard to validate, breaks safety story); user-supplied Python/pandas (rejected: arbitrary code execution); LLM-generated code executed in a sandbox (rejected: sandbox escape risk and non-reproducibility; also unnecessary because LLM can only choose registry ops); arbitrary user-supplied regex (rejected for MVP: ReDoS risk); generic JSONLogic/expression languages (rejected: still needs sandboxing and lacks typed operations/semantics).

**Revisit trigger.** Never for arbitrary code; registry expansion only. Regex widening requires a recorded ADR amendment plus timeout/isolation and ReDoS tests.

---

## ADR-005 — Immutable originals, immutable Parquet versions, and validated-active lifecycle

**Status:** Accepted · 17 Dec 2026 (amended by ADR-020)

**Context.** The product promise is "no silent loss of original data": originals must never be modified, every cleaning step must be reproducible and auditable, and users must be able to roll back. Data must be stored in a format that preserves raw strings exactly (avoiding silent coercion like `00123` → `123`) and supports efficient columnar scans. Validation must happen **before** a result is treated as the dataset.

**Decision.**
1. **Source files** are stored write-once as content-addressed blobs keyed by server-generated IDs; `source_files.sha256` is computed at upload and verified on read. Originals are never opened for writing.
2. Every imported table becomes an **immutable Parquet dataset version** (`dataset_versions.storage_key`), with reserved `__row_id` (int64) and `__source_row` columns, and a `checksum_sha256`. **Raw-first**: v1 stores all data cells as strings exactly as read (ADR-016).
3. Versions form a tree/DAG via `parent_version_id`. Execution never mutates an input version: it writes a **candidate** version from a staged working copy. Candidate versions start as `pending_validation` and are created together with a validation job in one DB transaction. Validation runs independently; on pass, **one atomic DB transaction** switches candidate → `active`, previous `active` → `superseded`, and updates `datasets.current_version_id`. On blocking validation failure candidate → `rejected_validation`; on infrastructure error candidate → `failed`; in both cases the prior current version is unchanged, the run becomes `needs_attention`, and the candidate is inspectable but never exportable. **Only `active` versions may be exported or selected as inputs for new work.** Full protocol: ADR-020 and [10](./10_Security_and_Reliability.md) §10.3.
4. **Rollback** is a pointer switch (`datasets.current_version_id`) to an earlier validated (formerly `active`) version, audited; the replaced version becomes `superseded`; older versions are retained.
5. Blobs are referenced by DB rows; a startup/TTL GC sweep removes unreferenced orphan blobs only after a grace period (default **24 h**) so crash-window staged blobs are never mistaken for live versions; stale `pending_validation` rows without a queued/running validation job are re-enqueued for validation, never auto-activated.
6. Analytics engines (DuckDB/PyArrow) open immutable Parquet **read-only**; all mutations happen on staging working copies, never on active or superseded blobs.

**Consequences.**
- *Positive:* strong immutability/reproducibility guarantees; checksums make tampering/corruption detectable; Parquet is compact and fast for DuckDB; rollback is trivial; change sets reference stable row ids; no unvalidated data is ever exported or used downstream.
- *Negative:* storage grows with each version (acceptable at MVP scale: ~10–40 MB per 250k × 30 raw Parquet; retention policy handles purging); no in-place edits (intentional); an extra validation job round-trip before activation.
- *Neutral:* derived/merged tables from Phase 2 cross-file ops are also stored as versions of a dataset with lineage via `parent_version_id`/relationships.

**Alternatives considered.** Mutating the uploaded file in place (rejected: violates core promise); storing only the DB/CSV (rejected: no checksummed binary immutability, poor typing); storing versions in the DB as BLOBs (rejected: bloats SQLite, poor tooling); delta-only storage (rejected: complexity without need at this scale); publishing/activating before validation with post-hoc rejection (rejected: unvalidated data could be exported or consumed).

---

## ADR-006 — pandas for per-cell execution; DuckDB + PyArrow for profiling, SQL and diffs

**Status:** Accepted · 17 Dec 2026

**Context.** Two different workloads exist: (a) columnar analytics over Parquet (profiling metrics, distinct counts, value overlap, key checks, diffing versions) where a vectorised SQL engine shines; (b) many small, precisely specified, per-cell transformations with string/datetime semantics where imperative pandas code is straightforward to write, test and debug op-by-op. Polars is a strong modern alternative but less familiar and its strict typing can complicate raw-string edge cases during rapid development.

**Decision.** Use **both, with clear roles**:
- **DuckDB + PyArrow** (directly on immutable Parquet files, read-only, also the Excel extension for `.xlsx` reads where helpful): profiling aggregations, pattern/value-distribution analysis, value overlap for schema matching, candidate-key/null checks, quality snapshots, before/after diffs (join on `__row_id`), CSV→Parquet reading. Analytics queries never write to version blobs.
- **pandas + NumPy** as the primary **execution engine**: each registry operation is a small, typed, unit-tested function on a pandas DataFrame **staging working copy** (strings stay `object`/string dtype in raw-first mode; no silent coercion). Mutations are persisted only as new candidate Parquet files via staging.
- Value-level string comparison uses **RapidFuzz**; numeric/statistical detection uses NumPy/SciPy-style implementations; ML only in later phases (scikit-learn).
- Parsing/probing untrusted files runs in an **isolated child process** with a parent-enforced 120 s timeout (ADR-017); execution jobs are bounded by `timeout_seconds` and job leases (ADR-012).

**Consequences.**
- *Positive:* each tool does what it is best at; DuckDB avoids loading full tables for analytics; pandas keeps operations simple and debuggable; Parquet is the shared interchange format; PyArrow zero-copy bridges; read-only analytics protects immutability.
- *Negative:* two mental models and conversion boundaries; team must track pandas copy-on-write/memory behaviour for the 250k × 50 ceiling (bounded by limits); worst-case memory must be benchmarked before supported-performance claims.
- *Neutral:* the operation layer is isolated so an alternative engine could replace pandas for heavy ops later.

**Alternatives considered.** pandas only (rejected: slower/awkward for value-overlap and profiling SQL); DuckDB SQL only (rejected: per-cell cleaning ops become SQL strings, harder to express precisely and test, conflicts with ADR-004's typed ops); Polars primary (deferred: benchmark later; not ruled out for scale work in Phase 4 — decision recorded as future evaluation).

---

## ADR-007 — Pandera + custom runtime validation checks instead of Great Expectations in the MVP

**Status:** Accepted · 17 Dec 2026

**Context.** Validation is a first-class capability: after execution, an independent **runtime validation engine** must verify schema, integrity, operation scope, distribution/regression guards against the before-version, task-expectation checks and provenance **before a candidate version activates**. Great Expectations (Apache-2.0, active) is powerful but heavy in concepts, configuration and dependencies, and its suite-centric output model does not match our per-run DB-backed check catalogue and blocking semantics. Pandera (MIT, active) offers lightweight dataframe schema/constraint checks as Python functions. In addition, **offline evaluation metrics** (false-repair rate, repair precision/recall, false-positive rate) require ground truth/manifests and must never be mixed with runtime checks.

**Decision.** Build the validation engine as a **lightweight custom check framework** with a stable catalogue of check groups and check IDs:
- Groups: `schema`, `integrity`, `operation_postcondition`, `operation_scope_guard` (**renamed from `valid_cell_modification_guard`**), `distribution_guard` (`quality_delta_guard`, `null_increase_guard`, `distribution_shift_guard`, `aggregate_drift_guard`, `duplicate_reintroduction_guard`, `untouched_rows_identity_guard`), `task`, `provenance`.
- Use **Pandera** where schema/column constraint checks fit naturally; statistical and cross-version guards are custom functions over DuckDB/pandas results.
- Each check returns a structured `validation_results` row: `check_group`, `check_id@version`, `status` (pass/fail/warn/skip), `severity`, `blocking`, `expected`, `observed`, `message` (value-free).
- **Runtime vs offline separation:** runtime checks only evaluate declarative invariants and deterministic expectations; they never know corruption manifests and never emit FRR/precision/recall. Offline evaluation is a separate harness that compares run outputs and change sets against ground truth ([11](./11_Datasets_and_Evaluation.md) §3.2). Harmful-plan injection is offline test data used to probe the runtime engine's blocking behaviour.
- No Great Expectations dependency in the MVP.

**Consequences.**
- *Positive:* checks are ordinary Python functions with unit tests; thresholds live in params stored per plan operation (`acceptance_json`); the catalogue maps directly to the UI and reports; blocking/activation-gating is our own deterministic transaction logic; fewer dependencies; honest metrics.
- *Negative:* we must implement statistical guards ourselves (well-understood formulas, tested on fixtures); no ready-made data-docs ecosystem (not needed).
- *Neutral:* Great Expectations can be evaluated in Phase 4 for warehouse-style ongoing suites if scope grows; it is not required for run-scoped validation.

**Alternatives considered.** Great Expectations in MVP (rejected: heavyweight integration, checkpoint/store concepts duplicate our DB model, steep config for a solo 12-week build); Soda/Deequ (rejected: same mismatch, Deequ is Spark-oriented); ad-hoc asserts only (rejected: no catalogue, no structured results/blocking semantics); computing offline quality metrics inside the runtime validator (rejected: requires ground truth unavailable at runtime and conflates validation with evaluation).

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

**Decision.** **No MCP in the MVP or Phases 2–3.** In Phase 4, add an **MCP integration layer** for external data sources and destinations: **read-only connectors by default** with sampling/row limits and explicit scopes; writes only to **new destinations** after explicit approval and never back to the source system; connector credentials in environment/secret storage, never in the DB; every connector read/write audited. Read-only MCP connector tools return only aggregate/profile evidence — the same value-free contract as internal LLM tools; no raw sample rows are exposed to an LLM via connectors. Internal tool calls remain direct typed function calls. The spec revision in use must be pinned and verified against `spec.modelcontextprotocol.io` at implementation time (secondary sources observed revision 2026-07-28 on 17 Dec 2026; confirm before coding).

**Consequences.**
- *Positive:* the MVP has a complete local upload workflow without protocol/ecosystem risk; Phase 4 connectors plug into existing source/ingestion contracts; no self-inflicted protocol complexity internally.
- *Negative:* no live external source demo until Phase 4 (fine for the degree timeline).
- *Neutral:* if MCP spec/tooling changes, only the Phase 4 adapter layer is affected.

**Alternatives considered.** MCP in MVP (rejected: schedule risk, auth complexity, no need); direct REST/SDK integrations without MCP (viable fallback if MCP tooling is unsuitable; evaluate in Phase 4); MCP for internal orchestration/tool calls (rejected: needless indirection and attack surface).

---

## ADR-010 — SQLite in the MVP, PostgreSQL later; SQLAlchemy 2 + Alembic

**Status:** Accepted · 17 Dec 2026

**Context.** The MVP is single-user, single-machine and modest in size (~0.5–3 MB DB growth per run). PostgreSQL adds a service to install and operate during the 12-week build but is the right target for multi-user concurrency, JSONB/FTS and production operations in Phase 4 (and possibly Phase 2 when shared projects begin). ORM choice and migration discipline determine how cheap the switch is.

**Decision.** Use **SQLAlchemy 2.x** models and **Alembic** migrations against **SQLite (WAL mode, foreign keys ON, busy_timeout 5000)** in the MVP, keeping SQL portable:
- **Identifiers are application-generated UUIDv4** (`uuid.uuid4`, Python **3.12+** standard library) stored as text/UUID columns. No UUIDv7/time-order claim is made; ordering uses explicit timestamps/sequence columns.
- JSON columns via SQLAlchemy `JSON` (no SQLite-specific SQL, no reliance on JSON querying); job-queue claim SQL implemented behind a repository with two dialect implementations (`BEGIN IMMEDIATE` on SQLite, `FOR UPDATE SKIP LOCKED` on PostgreSQL); full-text search uses FTS5 in SQLite and `tsvector` in PostgreSQL (Phase 3).
- **Windows development notes:** SQLite WAL mode with bounded busy timeout and short transactions; backups use `sqlite3 .backup` (not file copy while open); all file handles around version blobs and temp files are closed before replace/delete; `os.replace` only within the same volume; `fsync` durability practices and path-length limits documented in [04](./04_Technology_Stack.md) and [10](./10_Security_and_Reliability.md).
- CI runs SQLite always; a PostgreSQL service container is added in CI by Phase 2 so migrations and queries are tested on both dialects before any production deployment. A separate Alembic branch is not maintained — one migration history must work on both.

**Consequences.**
- *Positive:* zero-ops local development and demo; portable schema; the PostgreSQL upgrade is a URL + adapter configuration change plus migration run; tests cover both dialects early; UUIDv4 is available everywhere with no extra dependency.
- *Negative:* some features (row-level locking, JSONB indexes, concurrent writers) are unavailable until PostgreSQL (accepted at MVP scale); SQLite writer contention requires short transactions and retry-on-locked; UUIDv4 has no natural ordering (queries sort by explicit timestamps).
- *Neutral:* `sqlite3 .backup` is the MVP backup mechanism; `pg_dump`/PITR later.

**Alternatives considered.** PostgreSQL from day one (rejected for MVP: setup/ops overhead; will be used for major production); Postgres-only ORM features (rejected: portability); raw SQL instead of ORM (rejected: migrations and type safety worse); document DB (rejected: relational structure and audit are core); UUIDv7 (rejected: extra dependency/non-standard availability and unnecessary for MVP).

---

## ADR-011 — Local blob store in the MVP; S3-compatible object storage later

**Status:** Accepted · 17 Dec 2026

**Context.** Originals, Parquet versions, change sets and artifacts are binary objects with write-once semantics. The MVP runs on one machine; the production target needs durable shared object storage. Storage code must not leak filesystem assumptions into services.

**Decision.** Define a small **`BlobStore` interface** (`put`, `get_path`/open, `delete`, `exists`, checksum/size metadata) with two implementations: **`LocalBlobStore`** for the MVP (root `DATA_DIR`, server-generated keys `projects/{project_id}/...`, temp file in the **same directory/volume** followed by `fsync` and atomic `os.replace`, all handles closed before replace/delete, path-containment assertion, sha256 verification) and **`S3BlobStore`** for Phase 4 (S3-compatible: AWS S3/MinIO). Only `storage/local.py` touches the filesystem directly. Services receive the `BlobStore` via dependency injection. Keys are logical and identical across implementations.

**Crash safety:** candidate version blobs are written to staging; a staged blob with no matching `dataset_versions` row (crash between blob write and DB transaction) is orphan-swept only after a **24 h grace period**. Startup reconciliation re-enqueues validation for live `pending_validation` rows with no queued/running validation job and never activates anything automatically.

**Consequences.**
- *Positive:* simple MVP with no external dependency; upgrade is an adapter swap; path traversal and key-guessing risks are structurally reduced; immutable object semantics map naturally to S3; Windows rename-lock issues are handled explicitly.
- *Negative:* local disk is single point of failure in MVP (mitigated by backup/snapshot guidance in [10](./10_Security_and_Reliability.md) §12); moving existing blobs on upgrade requires a documented copy/migration step; 24 h orphan grace delays disk reclamation for crash leftovers (acceptable).
- *Neutral:* streaming downloads use the interface's `open`/`get_path`.

**Alternatives considered.** Direct filesystem calls throughout (rejected: untestable and non-portable, path-safety risk); database BLOBs (rejected: DB bloat and poor large-file behaviour); S3/MinIO from day one (rejected for MVP: extra service to run during demos; optional Docker Compose MinIO is acceptable for Phase 2 testing).

---

## ADR-012 — DB-backed job queue with leases in the MVP; Redis-backed workers later

**Status:** Accepted · 17 Dec 2026

**Context.** All heavy work (upload probing/import, profiling, detection, matching, planning, execution, validation, reporting, exports) is asynchronous. Jobs must survive worker crashes, not run twice concurrently, and be observable through the API. The MVP has one worker and one machine; a broker is unnecessary operational weight. Phase 4 needs multiple workers and higher throughput.

**Decision.** Implement a **`jobs` table** as the queue with one **canonical schema across docs 03/06/12/14**:
- `kind` ∈ `upload_probe | import_file | profile_dataset | detect_issues | match_schemas | build_plan | execute_plan | validate_version | generate_report | export_bundle`.
- `status` ∈ `queued | running | succeeded | failed | cancelled | dead` — **no `timed_out` status**; a timeout is a failure recorded in `error_json`.
- Fields: `id`, `project_id`, `run_id` (nullable), `kind`, `status`, `priority`, `attempt`, `max_attempts`, **`available_at`** (earliest claim time; replaces `run_at`), `locked_by` (worker id, exposed as `worker_id` in API views), `lease_expires_at`, `heartbeat_at`, **`timeout_seconds`** (default **300**), `payload_json`, `result_json`, `error_json`, `progress_pct`, `queued_at`, `started_at`, `finished_at`, `updated_at`.
- Claiming uses an atomic conditional update (`BEGIN IMMEDIATE` SQLite / `FOR UPDATE SKIP LOCKED` PostgreSQL); the worker renews its lease every ~15 s; a sweeper requeues or dead-letters jobs with expired leases; every handler is **idempotent** (writes results for its job/run stage inside a transaction conditional on holding the lease).
- **Retries:** bounded retries (default `max_attempts=2`) for analysis/profile/detection/matching/validation/report jobs. **`execute_plan` is forced to `max_attempts=1` and is never auto-retried**; re-execution requires an explicit user request. Over-limit failures move to `dead` (terminal) and surface in run state.
- **Startup reconciliation:** stale `pending_validation` versions missing a queued/running `validate_version` job are re-enqueued; stale running jobs with expired leases are recovered by the sweeper; orphan candidate blobs are swept only after 24 h grace. `execute_plan` jobs are never auto-re-enqueued.
- Define a `JobQueue` interface so a Redis/RQ or arq implementation can replace the claim loop in Phase 4 while handlers stay unchanged. Progress is written to `run_events` and streamed via SSE.

**Consequences.**
- *Positive:* no extra infrastructure; job state is queryable/auditable in SQL; transactions couple job completion with business state; lease/heartbeat gives crash recovery; testable with a fake clock; consistent schema prevents cross-doc drift.
- *Negative:* polling adds up to ~1 s claim latency (irrelevant for multi-second jobs); single worker limits throughput (fine for MVP); SQLite write locking needs short transactions.
- *Neutral:* queue semantics (at-least-once + idempotent handlers) remain when moving to Redis.

**Alternatives considered.** FastAPI `BackgroundTasks` / threads (rejected: no durability, lost on restart, blocks process); Celery/RQ in MVP (rejected: Redis broker + worker deployment + serialization overhead for one worker); APScheduler (rejected: scheduler, not durable queue); external cloud queue (rejected: not local-first).

---

## ADR-013 — Next.js App Router frontend with REST/OpenAPI contract

**Status:** Accepted · 17 Dec 2026

**Context.** The product needs a review-heavy, data-dense web UI (upload, profiling dashboards, issue explorer, plan review with previews, validation results, reports). The API must be explicit, testable and documented for the thesis and for automated evaluation adapters. The team is one developer; generated types reduce drift between backend and frontend. The 15-page product design in [08](./08_Frontend_Product_Design.md) is the full reference, but building all 15 pages in a 12-week solo mini project does not fit the 180–240 h budget.

**Decision.** Frontend: **Next.js (App Router) + React + TypeScript + Tailwind CSS**, with Radix/shadcn-style accessible primitives, TanStack Query (server state), TanStack Table (virtualised data grids), Recharts (profile charts), in-memory access token + single-flight refresh, and `EventSource`/fetch-streaming for SSE. **Phase 1 builds a reduced set of ~8 route groups** (auth, dashboard/projects, project workspace/upload, dataset profile, run workspace with tabs for issues / recommendations / plan approvals / results-validation / reports-history, settings) per [08](./08_Frontend_Product_Design.md) §1.1.1; remaining design pages (full relationship mapper, ER review, recipes library, knowledge base, admin, etc.) are merged or deferred to Phase 2/3. Roadmap effort reflects this MVP subset. Backend: **FastAPI** REST endpoints under `/api/v1`, Pydantic v2 request/response models generating **OpenAPI 3.1**, `openapi-typescript` generating `frontend/src/types/api.d.ts` in CI with a contract test failing on drift. Errors follow RFC 9457 Problem JSON. Successful resource-creating calls return 201; async work returns 202 with job refs (e.g., `POST /files/{file_id}/import` → `202 {job_id, file_id}`); lists use `{items, total, limit, offset}`. Next.js rewrites `/api/*` to FastAPI in development (same-origin, no CORS in prod proxy setup).

**Consequences.**
- *Positive:* typed end-to-end contract; clear resource model that the evaluation harness can drive via HTTP; server components/streaming available where helpful; rich accessible components from Radix primitives; REST fits request/response CRUD + jobs naturally; reduced MVP route set keeps the 12-week scope realistic.
- *Negative:* SSE requires custom fetch streaming (EventSource can't set Authorization header); keeping generated types in sync needs CI discipline (mitigated by contract test); Next.js/Node toolchain adds a second runtime to set up; reduced MVP UI defers some planned screens.
- *Neutral:* no GraphQL/tRPC — REST is simpler to document in the thesis and test from Python.

**Alternatives considered.** GraphQL (rejected: extra schema/resolver complexity, caching, no batch-fetch need); tRPC (rejected: ties client to TS server, worse for Python backend/evaluation adapters); SPA with Vite + React Router (viable; Next.js chosen for routing, SSR for landing/auth pages, and image/script conventions); Streamlit/Gradio (rejected: not a production-quality review UX, hard to express approval state machine and audit flows, weak frontend skill demonstration); HTMX/Jinja (rejected: weaker interactive table/chart experience).

---

## ADR-014 — Pluggable LLM adapter, disabled by default, value-free context card only

**Status:** Accepted · 17 Dec 2026 (reinforced by ADR-022)

**Context.** Some tasks may benefit from an LLM (Phase 3), but uploading users' data to any provider is a privacy risk and a cost/latency/reliability dependency. Requirements: **no raw cell values or sample rows are sent to any LLM — external or local**; works with no provider configured; reproducible prompts and accounting; vendor churn tolerated. User-authored objective or rule text can itself contain PII, so it must be flagged and visible in a payload inspector.

**Decision.**
1. A thin **in-house `LLMProvider` adapter** with four implementations/modes: `Disabled` (default; raises `LLMNotConfigured` which the service layer converts to deterministic fallback), `Mock` (fixed deterministic responses for tests/CI), `Local` (OpenAI-compatible endpoint, e.g., a local model server), `Hosted` (explicitly configured external provider).
2. **Off by default** at server level (`LLM_ENABLED=false`) and per project (`settings.llm_enabled=false`). There is **no opt-in raw-value policy** in the product: enabling an LLM does not enable sending cell contents.
3. The **only dataset-derived payload** that may be sent is the **value-free context card** (defined in [05](./05_AI_and_Agent_Architecture.md) §5.2): schema/column names and aliases, inferred types, aggregate statistics, null percentages, parse/format pattern summaries (not raw values), issue counts/evidence, relationship evidence, and approved structured rules. It contains **no `sample_values`, sample rows, free-text cell content, or raw cell values** for any provider (external or local). The serializer is allowlist-based field-by-field and tested with raw-value canary values.
4. **User-authored text** (objective text, rule descriptions, notes) is included only as explicitly typed user input, is flagged/warned as possibly containing PII, and is shown to the user in the **payload inspector** before consent and afterward. Caller-supplied text is not scanned as data; the warning is visible and auditable.
5. All LLM responses are **untrusted structured data**: parsed as JSON, validated against schemas/enums, IDs whitelisted server-side, operations restricted to the registry, and **never executed**. Failures/timeouts/invalid JSON degrade to deterministic fallback; normal flows never fail because of the LLM.
6. Tool-loop-style helpers (if any in Phase 3) return only **value-free aggregates/evidence** (e.g., column profile, value overlap, issue evidence, rules list); there is **no `get_sample_values` tool**.
7. Model/prompt versions are pinned and recorded; prompts live in a small versioned registry (`prompt_id`, `prompt_version`); calls are logged in `llm_calls` (metadata, context hash, tokens, latency, status, estimated cost — not raw payloads); per-run call/token budgets and circuit breaker apply.
8. **Synthetic-only exploratory baselines:** comparisons involving sample values to LLMs are allowed only on fully synthetic datasets in a **separately isolated experiment**, never on public/real datasets and never as a product configuration; they are labelled accordingly in the thesis.
9. No vendor SDK is imported outside `ai/`; providers are called over plain HTTP(S) where practical to limit dependency surface.

**Consequences.**
- *Positive:* privacy-by-design and testable (canary tests); zero LLM cost for the default product and CI; provider swap by configuration; honest ablation measurement of LLM value; local model deployment does not create a weaker privacy guarantee.
- *Negative:* building/prompting an adapter is extra work compared with using a framework (small, contained); the context card must be carefully designed to preserve usefulness without raw data; deterministic fallbacks mean LLM features must degrade gracefully; PII in user-authored text must be surfaced via warnings.
- *Neutral:* "no raw values leave the server" applies regardless of provider location by policy; local providers receive the same value-free card.

**Alternatives considered.** LLM enabled by default (rejected: privacy, cost, reproducibility); sending sample rows for better context (rejected: raw data leak even to local models; not needed for supported tasks); per-project raw-value opt-in (rejected: product policy is single and non-negotiable; synthetic-only isolated experiments cover research curiosity); LangChain/LlamaIndex abstraction (rejected in MVP: unnecessary dependency weight; thin adapter is auditable); direct vendor SDK calls scattered in services (rejected: untestable, leaky); no LLM at all (rejected: Phase 3 value not explored).

---

## ADR-015 — Bounded autonomy: review-all human approval with server-side enforcement

**Status:** Accepted · 17 Dec 2026 (auto-approval clause amended by ADR-021)

**Context.** The project title says "Autonomous", the product principles and proposal demand human oversight and no silent destructive repairs. These conflict unless autonomy is given a precise, bounded meaning. In a 12-week MVP there is no labelled calibration evidence to justify auto-approving any change, and every operation is a potential false repair.

**Decision.**
1. The system is autonomous in **analysis and proposal** (it profiles, detects, matches, generates recommendations and drafts a plan without being asked step-by-step). It is **not autonomous in data mutation**.
2. **Phase 1 is review-all.** Every plan operation requires an explicit human decision (`approve` / `reject` / `defer`); parameter edits reset `approval_state` to `pending`. There is **no auto-approval setting, UI, API field, schema state, enum value, audit event or code path** in Phase 1. `auto_approve_low_risk` is removed/not accepted; `auto_approve`/`auto_approved` are reserved later-phase enum values that are never produced, exposed or honoured in Phase 1.
3. **Explicit execution selection:** `POST /runs/{run_id}/execute` requires `{plan_id, operation_ids:[...]}`. All selected ids must be approved; rejected/deferred ids are excluded and recorded. Plan must have ≥ 1 approved operation and **no `pending` operations anywhere**. Plan statuses (computed): `draft`, `awaiting_approval`, `partially_approved`, `approved`, `rejected`, `executed`, `superseded`.
4. **Relationship decisions are separate** from plan-operation approvals. `relationships` rows have their own `decision` (`candidate | approved | rejected | edited`, where approved = confirmed) and are preconditions for Phase 2 cross-file operations only; they never execute operations or satisfy plan approval.
5. **Never auto-approved, if/when any policy is later proposed:** deletes/drops, entity merges, identifier or date imputation, unit conversion, ambiguous-date resolution, `filter_rows`, `impute_model`, and any operation with `medium`, `high` or `critical` risk. Risk is computed deterministically by the policy engine; the LLM can never raise confidence or lower risk.
6. **Server-side enforcement of the gate:** execution is allowed only when the state machine, plan status and every **explicitly selected** operation's approval state agree; the worker re-verifies `plan_hash` and approval states inside the execution transaction. **Auto-approval is deferred to evaluation** (ADR-021).
7. **Validation gates activation:** blocking validation failures reject the candidate (`rejected_validation`, infrastructure → `failed`), leave prior `active` unchanged, put the run in `needs_attention`, and lock cleaned-data/recipe/audit export. Reports and validation results remain available for the rejected candidate so the user can revise the plan and re-execute.
8. Risk levels: `low`, `medium`, `high`, `critical`; the default risk per operation is fixed in the registry and context can only raise it (e.g., affected-row ratio, column is an identifier/key, rule absence).

**Consequences.**
- *Positive:* resolves the autonomy contradiction; users stay in control of consequential changes; approval model is simple to enforce and test; enables future RQ7 evaluation only with evidence; auditable.
- *Negative:* more clicks for users (mitigated by bulk decisions and evidence summaries); some automated convenience is given up (intentional).
- *Neutral:* approval policy is data (risk/confidence per op) so future policy research can change thresholds without code changes, subject to ADR-021.

**Alternatives considered.** Fully autonomous repair (rejected: unsafe, contradicts requirements, false-repair risk); opt-in auto-approval in MVP (rejected: no calibration evidence; deferred by ADR-021); review-all with no auto-approval ever (kept as current policy; research may revisit only after Phase 2 evidence); client-side enforcement only (rejected: trivially bypassed); LLM decides risk/approval (rejected: non-deterministic and unauditable).

---

## ADR-016 — Raw-first ingestion (all cells as text in v1)

**Status:** Accepted · 17 Dec 2026

**Context.** Automatic type inference during ingestion silently corrupts identifiers, dates and mixed columns (e.g., `00123` → `123`, `03/04/2024` resolved arbitrarily, Excel serial dates, numeric-looking IDs losing precision). Downstream type detection and repair must be explicit, visible and reversible. Real uploads also arrive in many encodings and Excel formats.

**Decision.**
1. Import every sheet/CSV with `all_varchar`-equivalent reading: data cells are stored as their text representations in v1 Parquet (with documented deterministic conversions for non-string Excel cell types: datetimes → ISO-8601, dates → `YYYY-MM-DD`, numbers → shortest round-trip decimal string, booleans → `true`/`false`, cached formula values preserved, error cells preserved literally). Reserved columns `__row_id` (int64, 1..N) and `__source_row` are added.
2. **CSV/TSV encoding detection order:** inspect BOM first (UTF-8 BOM/`utf-8-sig`, UTF-16LE, UTF-16BE), then `charset-normalizer` on a bounded sample (up to 256 KB), then bounded fallbacks (`utf-8-sig` → `utf-8` → `cp1252`), each validated by decoding the sample. Detection/decoding happens **before** any binary/NUL rejection, so legitimate UTF-16 files (which contain NUL bytes) are not rejected as binary. Required fixtures: UTF-8, UTF-8 BOM, UTF-16LE, UTF-16BE, Windows-1252.
3. **Excel policy:** read with openpyxl `read_only=True`, `data_only=True`, `keep_links=False`; formulas are **never evaluated** — cached formula values are imported; a formula cell with no cached value imports as `null` with a warning. Store **underlying cell values deterministically** (never display-formatted strings): a numeric cell formatted `00000` with underlying value `0` is stored as `"0"`; leading zeros were display formatting and are recorded in metadata, not silently reconstructed. Record observed number-format codes and counts per column (e.g., `00000`, `yyyy-mm-dd`, `#,##0.00`) plus warning counts in ingestion metadata. Minimum tests: leading-zero IDs (`00000`), formatted dates, numeric formats, cached formula values, uncached formulas. Document cell-level/column-level behavior and limitations.
4. Type and semantic hints are inferred by the profiler as metadata (`logical_type`, `semantic_type`) without altering stored values. Casting happens only via explicit approved operations (`cast_type`) producing a new version, with validation checks. Original header strings are preserved in `datasets.settings_json`.

**Consequences.**
- *Positive:* zero silent coercion; undoes the most common data-cleaning harm; parsing decisions (date formats, decimal separators) become explicit operations with evidence and postconditions; profiling can honestly report "type inconsistency"; uploads with Windows/Excel encodings work.
- *Negative:* stored strings use more space than typed columns (acceptable at limits); every operation must handle string parsing carefully with per-op parsing rules; report numerics require casts (which are explicit plan operations); Excel display formatting (leading zeros) is not reconstructed as data unless a rule/op adds it.
- *Neutral:* profiling type hints let the UI show types as if typed while storage stays raw; number-format metadata is available for recommendations.

**Alternatives considered.** Inference-on-ingest (rejected: silent coercion, irreversible ambiguity); store both raw and inferred typed columns (rejected for v1: doubles complexity; can be added later as derived views); pandas default parsing (rejected for the same reason as inference-on-ingest); display-formatted Excel strings as values (rejected: lossy and hides underlying values); rejecting NUL bytes before encoding detection (rejected: breaks legitimate UTF-16).

---

## ADR-017 — CSV/TSV/XLSX only in the MVP; reject macros and legacy formats

**Status:** Accepted · 17 Dec 2026

**Context.** Supporting many file formats multiplies parser attack surface and testing burden. Excel `.xlsx` is a ZIP of XML and can carry macros and zip bombs. Legacy `.xls`/`.xlsb` need different parsers; DuckDB's Excel extension supports `.xlsx` but not `.xls`. The demo domain (sales/customer master) uses CSV and XLSX. Parsing untrusted files synchronously in the worker risks hangs and blocks the event loop/worker.

**Decision.** MVP accepts **`.csv`, `.tsv`, `.xlsx`** only. Reject `.xls`, `.xlsm`, `.xlsb`, password-protected and encrypted workbooks, files containing `xl/vbaProject.bin`, and mismatched magic bytes with actionable error codes. Parse XLSX read-only with `keep_links=False`, values only (no formula evaluation; cached values only per ADR-016). Apply zip-bomb guards (uncompressed ≤ 200 MB, ratio ≤ 100:1, entries ≤ 2,000, no path traversal entries) and limits (≤ 50 MB/file, ≤ 250k rows, ≤ 50 cols, ≤ 20 sheets per file).

**Parser isolation and timeouts:** probe/parse of untrusted files runs in an **isolated child process** with a **parent-enforced 120 s timeout**; on expiry the parent kills the child and records a structured failure. Do **not** use `asyncio.wait_for` around synchronous parsing code (it cannot interrupt blocking CPU/IO). `upload_probe` and `import_file` are job kinds; `POST /files/{file_id}/import` is asynchronous (`202 {job_id, file_id}`).

**Regex safety:** no arbitrary user-supplied regex in the MVP — only fixed, reviewed patterns with bounded execution. Later phases may add a restricted safe subset or a timeout-capable `regex` operation running in an isolated execution context.

Later formats in priority order: Parquet/JSONL (Phase 2), `.xls` via dedicated parser/conversion (Phase 3+), external sources via MCP (Phase 4).

**Consequences.**
- *Positive:* small, testable parser surface; strong upload security story; clear error messages instead of corrupt imports; a hung/malicious file cannot stall the worker forever; ReDoS not exposed to users.
- *Negative:* some users have `.xls` files (documented workaround: convert to `.xlsx`/`.csv`); `.xlsm` users must save as `.xlsx` without macros (macros are never executed anyway); fixed patterns limit arbitrary format validation.
- *Neutral:* limit constants are configuration and can be revisited with performance evidence.

**Alternatives considered.** Accept `.xls` via `xlrd`/LibreOffice (rejected for MVP: extra dependency/conversion service); accept `.xlsm` and strip macros (rejected: risky, little benefit); CSV only (rejected: many real datasets arrive as multi-sheet Excel with the demo scenario requiring it); in-process parsing with `asyncio.wait_for` (rejected: cannot cancel blocking parser code); user-supplied regex (rejected: ReDoS).

---

## ADR-018 — Confidence labels are ordinal evidence grades, not probabilities

**Status:** Accepted · 17 Dec 2026

**Context.** Users need to see how much to trust a recommendation. Numeric "confidence: 87%" values from heuristics or LLMs look precise but are usually uncalibrated and invite misplaced trust. The decision policy needs a small, explainable ordering for approval/risk mapping. The same evidence-grade vocabulary is used for recommendations and relationship candidates.

**Decision.** Use five **ordinal evidence grades** with defined meanings:
- `rule_confirmed` — deterministically derived from an explicit, applicable user/system rule or exact computation (e.g., value in a confirmed dictionary, exact duplicate under a dedupe key, format fully determined by unambiguous patterns).
- `strong_evidence` — multiple independent deterministic signals agree and no contradicting evidence (e.g., parse succeeds under one dominant format for ≥ 99% of values; pattern/majority agreement).
- `candidate` — one plausible signal or partial evidence; needs human judgement.
- `speculative` — heuristic/LLM suggestion without deterministic corroboration.
- `unknown` — insufficient information.

There is **no `weak` label**; the same five labels are used everywhere (issues/recommendations/relationships). The labels are **not probabilities** and are not displayed as percentages. Mapping to actions in Phase 1: **all grades require human approval under review-all**; `rule_confirmed` and `strong_evidence` do not bypass review. Eligibility for any future auto-approval policy would be only `rule_confirmed` + low risk + deterministic source, and only after labelled calibration in Phase 2/3 (ADR-021); `strong_evidence` still requires approval; `candidate`/`speculative`/`unknown` can never auto-approve. In Phase 2–3 we **evaluate and report calibration** of these labels against empirical correctness on benchmarks (and may add numeric scores behind them for research), but the UI/contract keeps the ordinal grades. Relationship confidence uses the same five labels, with a separate `decision` field for human confirm/reject/edit.

**Consequences.**
- *Positive:* honest UX; deterministic assignment; easy to explain in reports ("why does this say rule_confirmed?"); enables the safety policy without fake precision; calibration becomes a research contribution rather than an unverified UI number; consistent vocabulary across docs.
- *Negative:* less granular than a numeric score for some users (the evidence details provide granularity); thresholds for `strong_evidence` are heuristic until calibrated (documented, tuned on dev split only).
- *Neutral:* LLM can only lower or leave a grade unchanged (never promote above deterministic evidence); scores from matching models can be mapped into grades by explicit band thresholds.

**Alternatives considered.** Numeric probability from heuristics (rejected: uncalibrated, misleading); LLM self-reported confidence (rejected: unreliable); binary trusted/untrusted (rejected: too coarse for the risk model); a separate `weak` relationship label (rejected: broke uniform ordinal vocabulary; use `speculative`/`candidate`).

---

## ADR-019 — Structured objective and deterministic task-execution engine

**Status:** Accepted · 17 Dec 2026

**Context.** The original planning let a user type a free-text objective that an LLM (or an under-specified rule parser) would map to a plan. That has no execution contract: it is unclear what counts as a complete answer, how answers are checked, and what the system should do with unsupported or ambiguous requests. It also risks silently interpreting an objective as an integrated multi-file analysis the Phase 1 engine cannot execute.

**Decision.**
1. **Phase 1 objective input is structured:** a typed `Objective` record (`measures`, `dimensions`, `filters`, `requested_outputs`, `constraints`, optional title/notes) captured through a form and a **limited set of predefined natural-language templates** that map deterministically to that structure. Free-form natural-language parsing is not part of the MVP.
2. The objective is **validated** against the current dataset/profile/operation capabilities on submission. Unsupported requests (unknown measure, missing dimension, unsupported cross-file operation, unsupported output) and ambiguous mappings return explicit structured errors/warnings, never silent guesses.
3. A **deterministic task-execution engine** executes supported aggregations and group-bys over the immutable/active Parquet versions (read-only DuckDB) to compute **requested outputs** and per-dataset **task-expectation checks** used by runtime validation (e.g., expected row/group counts, aggregate consistency). It uses no LLM and produces reproducible answers.
4. Phase 1 plans and tasks are **per-dataset**: multi-file upload/profile/basic schema candidates are supported, but integrated cross-file analysis (`join_lookup`, `align_and_concat`, merged metrics) is Phase 2. Phase 1 evaluation uses per-dataset tasks implementable with Phase 1 operations.
5. In Phase 3, the optional bounded LLM task `parse_objective` may pre-fill the structured objective from free text, with the same validation and explicit unsupported/ambiguous handling; the user confirms before planning. Deterministic structured input remains the fallback and canonical contract.

**Consequences.**
- *Positive:* objective → answer contract is testable and repeatable; task-answer correctness is meaningful in Phase 1; no hidden free-text interpretation; works with LLM disabled; clean extension point for the Phase 3 LLM parser.
- *Negative:* users cannot type arbitrary requests in Phase 1 (limited to form/templates; unsupported requests are surfaced); deterministic task engine covers aggregations/group-bys only.
- *Neutral:* structured `Objective` JSON is stored on runs and shown in the UI; template text is versioned.

**Alternatives considered.** Free-text NL objective with regex/keyword parser (rejected: brittle, ambiguous); LLM-only objective parsing in MVP (rejected: non-deterministic, privacy/cost, no fallback contract); claiming full multi-file analytical objective handling in Phase 1 (rejected: out of scope; defer to Phase 2).

---

## ADR-020 — Validation-before-publish candidate lifecycle

**Status:** Accepted · 17 Dec 2026

**Context.** A transformation execution cannot safely write directly to the dataset's current version or publish before validation: if validation blocks the result, unvalidated data may already be visible/exported or the prior good version may be lost. Crash windows between blob writing, DB state and validation job creation must be recoverable without ever auto-activating unvalidated data.

**Decision.**
1. **Version statuses** are standardised across docs 03/06/14: `pending_validation`, `active`, `superseded`, `rejected_validation`, `failed` (no `failed_validation`). Every execution creates a **candidate** version in `pending_validation`, never directly `active`.
2. Execution stages a candidate blob; in **one DB transaction** it writes the `pending_validation` `dataset_versions` row and enqueues a `validate_version` job. `execute_plan` has `max_attempts=1` and is **never auto-retried**.
3. The **independent runtime validation engine** (separate code path from executor) runs guard groups: `schema`, `integrity`, `operation_postcondition`, `operation_scope_guard`, `distribution_guard`, `task`, `provenance` (ADR-007). It does not compute offline FRR/precision/recall.
4. **Pass:** one atomic DB transaction sets candidate → `active`, previous `active` → `superseded`, updates `datasets.current_version_id`, and emits audit/event records. Only `active` versions are exportable or accepted as inputs.
5. **Blocking failure:** candidate → `rejected_validation`, prior `active` unchanged, run → `needs_attention`, cleaned-data/recipe/audit export locked; validation JSON and report remain inspectable. **Infrastructure error** during validation: candidate → `failed` with the same prior-current immutability and `needs_attention`; retry policy bounded.
6. **Crash reconciliation:** a staged blob with no matching DB row is an orphan and is swept only after a **24 h grace period**; a live `pending_validation` row with no queued/running `validate_version` job is re-enqueued at startup; startup **never auto-activates** a pending version. Expired job leases are recovered by the sweeper; `execute_plan` is not auto-retried.
7. Exports/downloads/reports check candidate status server-side: `active` only for cleaned data/recipes/audits; rejected/failed candidates expose inspection metadata only.

**Consequences.**
- *Positive:* unvalidated bytes are never "the dataset"; failure leaves prior active intact; crash recovery is deterministic and safe; export gating is simple and testable; version statuses consistent across docs.
- *Negative:* activation has a validation-job round-trip latency; candidate blobs consume space until validation/sweep; more DB state to test.
- *Neutral:* validation failure handling is a normal user-visible outcome, not an error page.

**Alternatives considered.** Validate after publish and roll back (rejected: exports/consumers can see unvalidated data; no atomic guarantee); synchronous validation inside the execution transaction (rejected: long-running validation holds write locks/SQLite busy; worker crash kills both); auto-activating on timeout/restart (rejected: violates validation gate); deleting candidate blobs immediately on failure (rejected: loses inspectable evidence; retention/sweep handles later).

---

## ADR-021 — Auto-approval deferred until labelled evaluation supports it

**Status:** Accepted · 17 Dec 2026 (amends ADR-015)

**Context.** Earlier planning included an opt-in `auto_approve_low_risk` setting that auto-approved `rule_confirmed` + low-risk deterministic operations. The audit found this untested, uncalibrated and contradictory to the MVP's safety claim; it also leaked references into settings, UI, API and schema. There is no labelled calibration evidence in Phase 1 to justify any reviewer-less mutation.

**Decision.**
1. **Remove auto-approval from Phase 1 completely:** no setting, UI toggle, API field, DB column/state, enum value produced, audit event or code path. `auto_approve_low_risk` is rejected in API options; `auto_approve`/`auto_approved` are **reserved** values only for a possible later phase and are never produced, exposed or honoured in the MVP.
2. **Phase 1 is review-all only:** every plan operation must be explicitly approved by a human; execution requires explicit selected `operation_ids`.
3. **Evaluation only in Phase 2/3:** any selective/auto-approval policy is a research question (RQ7) evaluated offline with simulated reviewer policies and in the Phase 2 user study after labelled calibration of confidence labels/risk levels. It may only be proposed if: calibration data exists, false-repair/false-merge rate is not worse than review-all, and the policy never applies to deletes, merges, identifier/date imputation, unit conversion, ambiguous-date resolution, `filter_rows`, `impute_model` or medium/high/critical risk.
4. **MVP evaluation targets:** remove "0 false repairs for auto-approved operations" (mark as Phase 3 conditional only if a policy is ever accepted). Phase 1 reports FRR under review-all. `risk-graded approval` language is replaced by review-all with risk labels shown to the reviewer.
5. Adopting any policy later requires a new ADR superseding this one with evidence.

**Consequences.**
- *Positive:* no unvalidated autonomy; simpler schema/API/UI; consistent safety story; evaluation honest about what exists.
- *Negative:* fewer convenience features in the demo; approval click effort stays higher (user study measures it).
- *Neutral:* reserved enum values kept in documentation only to prevent accidental reuse confusion; databases do not store them in MVP.

**Alternatives considered.** Keep opt-in auto-approval hidden behind a config flag (rejected: still exposes untested path); auto-approve only in demo mode (rejected: confuses claims and code paths); remove enum names entirely (rejected: reserved names document intentional absence and migration path if ever adopted).

---

## ADR-022 — No raw cell values or sample rows to any LLM

**Status:** Accepted · 17 Dec 2026

**Context.** Earlier drafts were inconsistent: some sections said no raw values externally but allowed sample values with consent or to local models; the context card schema included `sample_values`; tool lists included `get_sample_values`; evaluation baselines allowed sample values under consent. Mixed policies are hard to enforce and audit, and local models are not a weaker privacy boundary in policy terms. User-authored objective/rule text may also contain PII.

**Decision.** Adopt a **single product-wide policy**: **no raw cell values, sample rows, or free-text cell content are sent to any LLM — external or local**.
1. The context card is strictly **value-free** (schema/aliases, inferred types, aggregate stats, null percentages, parse/format pattern summaries, issue counts, relationship evidence, approved structured rules). `sample_values` is removed from the context card and LLM task inputs.
2. **No opt-in raw-value policy** exists in the product for any provider.
3. **User-authored text** (objective/rule/note text) may be included as explicitly typed input; it is flagged/warned as possibly containing PII and displayed in the payload inspector before consent and afterwards.
4. Tool-loop tools return only value-free aggregates/evidence; **no `get_sample_values` tool** exists.
5. Hosted consent wording reflects the value-free card and PII warning.
6. **Experimental baselines with sample values** are allowed only on **fully synthetic datasets in a separately isolated experiment**, clearly labelled and never as a product configuration or on public/real data.
7. Privacy tests (canary raw values in datasets, payload inspector snapshot) enforce the allowlist; serializer is field-by-field allowlist, not denylist.

**Consequences.**
- *Positive:* one auditable rule across providers; no accidental leakage via local model proxies or eval baselines; simpler consent UX; tests can be strict.
- *Negative:* some LLM tasks (semantic matching, planning) lose potential signal from sample values; may reduce LLM usefulness (acceptable; measured in A7).
- *Neutral:* aggregate statistics and pattern summaries still give LLM useful structure without raw cells.

**Alternatives considered.** Allow sample values to local models only (rejected: inconsistent policy, local endpoints may proxy/cloud); per-project consent opt-in for raw values (rejected: audit and UX complexity, no Phase 1 need); allow sample values in evaluation baselines on public data (rejected: PII/licence risk; synthetic-only isolated experiment covers exploratory research).

---

## ADR-023 — Basic schema matcher in Phase 1; full weighted matcher in Phase 2

**Status:** Accepted · 17 Dec 2026

**Context.** Multi-file upload and basic relationship candidates are in Phase 1, but a full multi-signal schema-matching scorer (normalisation + token similarity + type compatibility + value overlap + pattern similarity + distribution distance) and its evaluation require time and labelled relation data. Earlier docs contradicted each other on whether the full matcher was Phase 1 or Phase 2.

**Decision.**
1. **Phase 1 basic matcher:** normalised name similarity, type compatibility, and a basic value-overlap/containment heuristic on key-like columns; produces candidate `relationships` with the five ordinal confidence labels (ADR-018) and explainable evidence summaries. Relationship `decision` (`candidate | approved | rejected | edited`) is separate from plan-operation approvals. It is clearly labelled as basic; it does not claim calibrated accuracy.
2. Phase 1 cross-file **execution** is deferred: basic candidates exist for display/decisions and Phase 2 preconditions, but no join/align/concat runs in Phase 1.
3. **Phase 2 full weighted matcher:** adds pattern similarity and distribution distance features, weighted scoring, score bands mapped to the five labels, per-feature UI breakdown, and evaluation (Valentine subset, D4) for RQ2.
4. Phase 3 may add `semantic_column_match` LLM signals (value-free) to the Phase 2 feature set, never as a replacement for deterministic features or decisions.

**Consequences.**
- *Positive:* consistent scope; Phase 1 keeps relationships contract real without over-scoping; Phase 2 evaluation has a clear baseline to improve on.
- *Negative:* Phase 1 candidate quality may be noisy; labelled honestly and kept advisory.
- *Neutral:* `relationships` schema supports both phases without migration.

**Alternatives considered.** Full weighted matcher in Phase 1 (rejected: schedule and evaluation burden); no matcher in Phase 1 (rejected: breaks multi-file story and Phase 2 contract); heuristic-only forever (rejected: misses RQ2 evaluation contribution).

---

## 2. Open questions (not yet decided — decide at the trigger point, add ADR then)

| # | Question | Decide by | Needed inputs |
|---|---|---|---|
| Q1 | Exact Polars introduction trigger for large-file handling (Phase 4) | After Phase 1 profiling/diff benchmarks on limit-sized files | Measured runtime/memory (incl. worst-case memory) at 250k rows; Phase 4 large-file tests |
| Q2 | Embedding model and storage format for Phase 3 hybrid retrieval | Phase 3 kickoff | Corpus size measurements; local embedding runtime evaluation; value-free input constraints |
| Q3 | Whether to adopt Splink as an ER backend or keep our weight model | Phase 2 ER design | Benchmark comparison on D4/labelled pairs; licence (MIT) already checked |
| Q4 | Whether LangGraph triggers are hit | Phase 3 mid-point | Branch/loop counts and replay requirements (ADR-003 triggers) |
| Q5 | Hosted LLM provider choice for Phase 3 experiments | Phase 3 kickoff | Data-processing terms, model performance on value-free context-card tasks, cost; policy must satisfy ADR-014/ADR-022 (no raw values) |
| Q6 | Authentication extensions (email verification, password reset) before any multi-user deployment | Before public deployment (Phase 4) | Deployment context |
| Q7 | Retention default `retention_days` semantics (currently documented as 30-day temp/staging TTL; project data kept until purge) | Phase 4 governance design | Privacy notice wording |
| Q8 | PostgreSQL timing (Phase 2 vs Phase 4) | Phase 2 planning | Whether project sharing/roles begin in Phase 2 |
| Q9 | Whether any selective/auto-approval policy should ever be proposed | After Phase 2 calibration/user-study evidence | Labelled calibration, FRR/false-merge vs review-all, user effort study; requires superseding ADR-021 |

---

## 3. How decisions are changed

- Superseding an ADR requires a new numbered ADR (ADR-019 onward) that references the old one and states the reason and migration impact; the old one's status changes to "Superseded by ADR-0xx" (or "Amended").
- The master blueprint ([MASTER_PROJECT_BLUEPRINT.md](./MASTER_PROJECT_BLUEPRINT.md)) summarises the current state of all decisions and must be updated in the same change.
- This document, the architecture, workflow and roadmap documents are mutually consistent; if an implementation finding contradicts a decision, update the ADRs first, then code.
- Benchmark/licence/access status (CleanBench data terms, AutoDCWorkflow access, Magellan/DeepMatcher pair licences, Valentine terms, MCP spec revision 2026-07-28, UniClean PVLDB 2025 vs separate ICDE 2025 paper) must be re-verified at use time; full texts must be read before final thesis claims, and no benchmark numbers may be fabricated.
