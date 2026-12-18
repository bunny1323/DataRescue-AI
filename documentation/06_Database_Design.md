# 06 — Database Design

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Logical/physical schema design only. No migrations or code exist.
> **Related:** [03_System_Architecture.md](./03_System_Architecture.md) · [07_API_Specification.md](./07_API_Specification.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md)

---

## 1. Conventions

| Convention | Rule |
|---|---|
| Naming | `snake_case`, plural table names |
| Primary keys | `id` — application-generated **UUIDv4** strings (`uuid.uuid4()`), stored as `TEXT` in SQLite and `UUID` in PostgreSQL; no time-order/sortability assumption |
| Timestamps | `created_at`, `updated_at` — UTC ISO-8601 (`TEXT` `YYYY-MM-DDTHH:MM:SS.fffZ` in SQLite, `timestamptz` in PostgreSQL) |
| Booleans | `INTEGER 0/1` in SQLite, `boolean` in PostgreSQL (SQLAlchemy handles the mapping) |
| Enumerations | `TEXT` + `CHECK (col IN (...))` in both databases (portable; avoids native enum migration pain) |
| JSON | `TEXT` containing JSON in SQLite (`JSON` SQLAlchemy type), `JSONB` in PostgreSQL; JSON is an opaque payload for small structured evidence — never queried in SQL before PostgreSQL |
| Money/cost | `NUMERIC(12,6)`/`REAL` estimate only for LLM cost accounting |
| Deletes | Hard delete only for `users` self-deletion request and ephemeral rows; projects/files use soft archive flags; audit and immutable history rows are never updated/deleted |
| Immutability | `dataset_versions`, `approvals`, `transformation_logs`, `audit_logs`, `llm_calls`, `validation_reports` are append-only |
| Row identity of data | Actual table rows live in Parquet version files, not in the relational DB. The DB references row ids (`__row_id`, integer assigned at ingestion) inside JSON evidence and change-set artifacts |

**Portability rules:** no SQLite-only or PostgreSQL-only SQL in repositories before the switch; partial indexes only via standard `CREATE INDEX ... WHERE`; `RETURNING` supported by SQLite ≥ 3.35 and PostgreSQL; concurrency relies on single-writer worker in MVP.

## 2. Entity overview

| Group | Table | Purpose | Phase |
|---|---|---|---|
| Identity | `users` | Accounts | MVP |
| Identity | `refresh_tokens` | Rotating refresh tokens + revocation | MVP |
| Projects | `projects` | Workspace, ownership, policy settings | MVP |
| Projects | `project_members` | Sharing/roles | Phase 2 |
| Sources | `source_files` | Immutable uploaded file metadata + validation | MVP |
| Sources | `datasets` | Logical tables (imported sheets or derived/merged) | MVP |
| Sources | `dataset_versions` | Immutable Parquet snapshots with lineage | MVP |
| Runs | `runs` | One preparation/cleaning session | MVP |
| Runs | `jobs` | Queue records for async work | MVP |
| Runs | `run_events` | Timeline/log events for UI and audit | MVP |
| Analysis | `profiles` | Computed dataset profiles (JSON) | MVP |
| Analysis | `relationships` | Candidate schema mappings / join keys + separate relationship `decision` | MVP (basic matcher, limited) / Phase 2 (full matcher) |
| Analysis | `issues` | Detected data-quality issues + evidence | MVP |
| Analysis | `recommendations` | Proposed repairs linked to issues | MVP |
| Analysis | `quality_snapshots` | Quality dimension metrics per version (before/after) | MVP |
| Planning | `plans` | Versioned transformation plans | MVP |
| Planning | `plan_operations` | Ordered typed operations + approval/execution state | MVP |
| Planning | `approvals` | Append-only decision history | MVP |
| Execution | `executions` | One execution of an approved plan | MVP |
| Execution | `transformation_logs` | Per-operation execution records + change-set refs | MVP |
| Validation | `validation_reports` | Header of a validation run | MVP |
| Validation | `validation_results` | Individual checks with expected/observed | MVP |
| Knowledge | `rules` | Structured data dictionary / business rules / policies | MVP (basic) / Phase 2 |
| Knowledge | `recipes` | Reusable approved plans with schema signature | Phase 2 |
| Entity res. | `entity_clusters` | Candidate/approved entity clusters | Phase 2 |
| Entity res. | `entity_cluster_members` | Rows belonging to a cluster | Phase 2 |
| Knowledge | `knowledge_documents`, `knowledge_chunks` | Phase 3 RAG corpus | Phase 3 |
| Artifacts | `artifacts` | Reports, exports, change sets, logs (blob refs + checksums) | MVP |
| Audit | `audit_logs` | Append-only security/business audit trail | MVP |
| AI | `llm_calls` | LLM invocation accounting | Phase 3 (table present in MVP) |

## 3. ER diagrams

### 3.1 Core MVP schema

```mermaid
erDiagram
    users ||--o{ projects : owns
    users ||--o{ refresh_tokens : has
    projects ||--o{ source_files : contains
    projects ||--o{ datasets : contains
    source_files ||--o{ datasets : "imported as"
    datasets ||--o{ dataset_versions : "has versions"
    dataset_versions ||--o{ profiles : "profiled by"
    projects ||--o{ runs : has
    runs ||--o{ jobs : spawns
    runs ||--o{ run_events : records
    runs ||--o{ issues : detects
    dataset_versions ||--o{ issues : "affected in"
    runs ||--o{ relationships : proposes
    runs ||--o{ recommendations : suggests
    issues ||--o{ recommendations : "addressed by"
    runs ||--o{ plans : "has plans"
    plans ||--o{ plan_operations : contains
    recommendations ||--o| plan_operations : "source of"
    plan_operations ||--o{ approvals : "decided by"
    users ||--o{ approvals : reviews
    runs ||--o{ executions : executes
    plans ||--o{ executions : "executed as"
    executions ||--o{ transformation_logs : logs
    plan_operations ||--o{ transformation_logs : "applied in"
    executions ||--o{ validation_reports : validates
    validation_reports ||--o{ validation_results : contains
    dataset_versions ||--o{ quality_snapshots : "measured by"
    runs ||--o{ artifacts : produces
    dataset_versions ||--o{ artifacts : "exported as"
    projects ||--o{ audit_logs : audits
    runs ||--o{ llm_calls : "accounts for"
```

### 3.2 Knowledge, recipes, entity resolution (Phase 2/3)

```mermaid
erDiagram
    projects ||--o{ rules : defines
    projects ||--o{ recipes : owns
    recipes ||--o{ plan_operations : "templates from"
    runs ||--o{ entity_clusters : "proposes clusters"
    entity_clusters ||--o{ entity_cluster_members : includes
    dataset_versions ||--o{ entity_cluster_members : "rows from"
    projects ||--o{ knowledge_documents : uploads
    knowledge_documents ||--o{ knowledge_chunks : chunks
    runs ||--o{ validation_results : "optional task checks"
```

## 4. Table definitions

Notation: `uuid`, `text`, `int`, `bigint`, `bool`, `ts`, `json`, `real`, `num`. `FK→table` implies indexed. "std" = standard `created_at` (+ `updated_at` where mutable).

### 4.1 Identity and projects

**users**

| Column | Type | Constraints / Notes |
|---|---|---|
| id | uuid | PK |
| email | text | UNIQUE NOT NULL (stored lower-cased) |
| password_hash | text | NULL allowed only for future OAuth accounts; Argon2id encoded hash |
| display_name | text | NOT NULL |
| role | text | `admin` \| `member`; default `member` |
| is_active | bool | default true |
| token_version | int | default 0; incremented on password change/logout-all to invalidate outstanding access tokens |
| settings_json | json | User preferences (UI, defaults) |
| last_login_at | ts | nullable |
| std | | |
| — | | Index: `UNIQUE(email)` |

**refresh_tokens**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| user_id | uuid | FK→users, NOT NULL, ON DELETE CASCADE |
| family_id | uuid | NOT NULL; login session chain shared by all rotated descendants |
| token_hash | text | UNIQUE NOT NULL (SHA-256 of opaque token; never store raw) |
| expires_at | ts | NOT NULL |
| rotated_at | ts | nullable; set when exchanged via `/auth/refresh` |
| revoked_at | ts | nullable |
| replaced_by_id | uuid | FK→refresh_tokens nullable (rotation chain) |
| user_agent | text | nullable, truncated |
| ip_hash | text | nullable (salted hash, for abuse triage only) |
| created_at | ts | NOT NULL |
| — | | Index: `(user_id, expires_at)`, `(family_id)` |

*Rotation/reuse rule:* presenting a token that is already rotated or revoked revokes every token in its `family_id` (theft detection). Logout revokes the presented token's family.

**projects**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| owner_id | uuid | FK→users, NOT NULL |
| name | text | NOT NULL (1–120 chars) |
| description | text | nullable |
| domain | text | nullable (e.g., `sales`, `healthcare`, `generic`) |
| status | text | `active` \| `archived`; default `active` |
| settings_json | json | Policy & limits: `{"llm_enabled": false, "llm_provider": null, "retention_days": 30}`. No auto-approval setting exists in Phase 1 (`auto_approve_low_risk` is not stored, read, honored or exposed; auto-approval is reserved for a later phase after labelled evaluation) |
| archived_at | ts | nullable |
| std | | Index: `(owner_id, status)` |

**project_members** *(Phase 2)*

| Column | Type | Constraints |
|---|---|---|
| project_id | uuid | FK→projects, PK part |
| user_id | uuid | FK→users, PK part |
| role | text | `owner` \| `editor` \| `viewer` |
| added_by | uuid | FK→users |
| created_at | ts | |
| — | | Index: `(user_id)` |

### 4.2 Sources and versions

**source_files**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects, NOT NULL |
| original_filename | text | NOT NULL (metadata only; never used as a path) |
| detected_format | text | `csv` \| `tsv` \| `xlsx` |
| declared_extension | text | e.g., `.csv`, `.xlsx` |
| content_type | text | server-determined |
| size_bytes | bigint | NOT NULL |
| sha256 | text | NOT NULL |
| blob_key | text | NOT NULL, UNIQUE |
| encoding | text | nullable (CSV; detected BOM/UTF-8-sig/UTF-16LE/BE/charset-normalizer/CP1252 + user override) |
| delimiter | text | nullable (CSV/TSV) |
| has_header | bool | default true |
| sheet_count | int | nullable (xlsx) |
| sheets_json | json | `[{name, index, visible, max_row, max_column}]` |
| ingestion_metadata_json | json | Deterministic raw-first ingestion metadata: encoding/BOM, delimiter, Excel date system, per-column observed number-format codes + counts (e.g., `00000`, `yyyy-mm-dd`), uncached-formula/hidden-sheet warning counts; formatting metadata is not applied to stored values |
| status | text | `uploaded` \| `validated` \| `rejected` \| `quarantined` |
| validation_json | json | `{ok, warnings:[], errors:[], limits:{}}` |
| uploaded_by | uuid | FK→users |
| created_at | ts | |
| — | | Index: `(project_id, created_at)`, `(project_id, sha256)` |

**datasets**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects, NOT NULL |
| name | text | NOT NULL (unique per project among active datasets) |
| description | text | nullable |
| kind | text | `source_sheet` \| `derived` \| `merged` |
| source_file_id | uuid | FK→source_files, nullable (null for derived/merged) |
| sheet_name | text | nullable |
| current_version_id | uuid | FK→dataset_versions, nullable (set after v1 exists; circular FK handled by deferred update) |
| settings_json | json | header row, semantic type overrides, sample options |
| created_by | uuid | FK→users nullable (system for derived) |
| std | | Index: `(project_id, kind)`, `UNIQUE(project_id, name) WHERE archived_at IS NULL` (partial index) |
| archived_at | ts | nullable |

**dataset_versions**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| dataset_id | uuid | FK→datasets, NOT NULL |
| version_number | int | NOT NULL, ≥ 1, UNIQUE with dataset_id |
| parent_version_id | uuid | FK→dataset_versions nullable |
| origin | text | `ingest` \| `execution` \| `rollback` \| `manual` |
| created_by_run_id | uuid | FK→runs nullable |
| created_by_execution_id | uuid | FK→executions nullable (nullable FK; execution row may be inserted in same transaction) |
| created_by | uuid | FK→users nullable |
| storage_key | text | NOT NULL (Parquet blob key) |
| checksum_sha256 | text | NOT NULL |
| row_count | int | NOT NULL |
| column_count | int | NOT NULL |
| columns_json | json | `[{name, position, logical_type, semantic_type, nullable_hint}]` — logical types: `string, integer, float, decimal_string, boolean, date, datetime, category, unknown` |
| status | text | `pending_validation` \| `active` \| `superseded` \| `rejected_validation` \| `failed` |
| metadata_json | json | e.g., `{"source_row_offset": 1, "added_row_ids": 0, "removed_row_ids": 12, "format_metadata_ref": "..."}` (observed Excel number-format metadata summarized from ingestion) |
| created_at | ts | |
| — | | Index: `UNIQUE(dataset_id, version_number)`, `(dataset_id, created_at)`, `(created_by_run_id)`, `(dataset_id, status)` |

**Versioning rules:** versions are immutable. A version is created as `pending_validation` (candidate) and is **not exportable and not selectable as `current_version_id`** until independent validation passes. On pass, one atomic DB transaction switches candidate→`active`, previous `active`→`superseded`, and updates `datasets.current_version_id` to the new active version. On blocking validation failure candidate→`rejected_validation`; on validation infrastructure error candidate→`failed`; in both cases the prior current version is unchanged, the run becomes `needs_attention`, and the rejected/failed candidate is inspectable but never exportable. Crash reconciliation: a live `pending_validation` candidate without a queued/running validation job is re-enqueued for validation (never auto-activated); staged blobs with no DB row are orphan-swept only after a grace period. `dataset_versions` rows are otherwise immutable. Rollback = point `datasets.current_version_id` to a previously `active` version (creates a `rollback` event/audit entry; no bytes copied); only `active` versions may be exported or selected as inputs for new work.

### 4.3 Runs, jobs, events

**runs**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects, NOT NULL |
| created_by | uuid | FK→users, NOT NULL |
| mode | text | `profile_only` \| `clean` |
| objective_text | text | nullable (Phase 1 structured objective form + optional limited predefined template; user-authored text shown in payload inspector as possible PII if an LLM is later enabled) |
| objective_json | json | Validated structured objective: `{measures, dimensions, filters, requested_outputs, constraints, ambiguities, unsupported, source: "form"|"template"|"llm"}` |
| input_version_ids_json | json | Array of dataset_version ids analysed |
| status | text | `created` \| `running` \| `awaiting_review` \| `approved_for_execution` \| `executing` \| `validating` \| `completed` \| `needs_attention` \| `failed` \| `cancelled` |
| stage | text | `profiling` \| `detecting` \| `matching` \| `planning` \| `review` \| `execution` \| `validation` \| `reporting` \| `done` \| `null` |
| policy_json | json | Snapshot of project policy at run creation |
| llm_json | json | `{enabled, provider, model, prompt_versions}` or null |
| summary_json | json | Counts & pointers: issues by severity/type, recommendations count, current plan id, latest execution id, latest validation status, quality before/after |
| error_json | json | Fatal error info if failed |
| cancel_requested_at | ts | nullable |
| started_at, finished_at | ts | nullable |
| std | | Index: `(project_id, created_at DESC)`, `(project_id, status)`, `(status)` for active runs |

**jobs**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects, NOT NULL |
| run_id | uuid | FK→runs nullable (null for standalone jobs) |
| kind | text | `upload_probe` \| `import_file` \| `profile_dataset` \| `detect_issues` \| `match_schemas` \| `build_plan` \| `execute_plan` \| `validate_version` \| `generate_report` \| `export_bundle` |
| status | text | `queued` \| `running` \| `succeeded` \| `failed` \| `cancelled` \| `dead` (no `timed_out` status; timeouts are failures recorded in `error_json`) |
| priority | int | default 100 (lower = sooner) |
| available_at | ts | NOT NULL; earliest claim time (equals `queued_at` initially; pushed forward by retry backoff) — replaces `run_at` |
| locked_by | text | nullable; worker id holding the current lease (same value exposed as `worker_id` in some docs/API views) |
| lease_expires_at | ts | nullable |
| heartbeat_at | ts | nullable; updated by worker heartbeat |
| timeout_seconds | int | default 300 |
| payload_json | json | Job inputs (ids, options; no raw cell values) |
| result_json | json | Output references/summary |
| progress_pct | int | 0–100 |
| attempt | int | default 0 |
| max_attempts | int | default 2 (bounded retries for profiling/analysis/validation/report jobs; **`execute_plan` forced 1**, never auto-retried) |
| error_json | json | `{code, message, retryable}` |
| queued_at | ts | NOT NULL |
| started_at, finished_at | ts | nullable |
| updated_at | ts | NOT NULL |
| — | | Index: `(status, priority, available_at)` [queue claim], `(run_id, queued_at)`, `(status, lease_expires_at)` [sweeper] |

**run_events**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK (or bigint autoincrement for ordering; UUID plus `seq`) |
| run_id | uuid | FK→runs, NOT NULL |
| seq | int | monotonic per run |
| ts | ts | NOT NULL |
| level | text | `info` \| `warn` \| `error` |
| event_type | text | e.g., `run.created`, `stage.started`, `job.succeeded`, `issue.detected`, `plan.created`, `operation.approved`, `execution.published`, `validation.failed` |
| message | text | human-readable, no cell values |
| data_json | json | small payload (ids, counts) |
| — | | Index: `UNIQUE(run_id, seq)` |

### 4.4 Analysis tables

**profiles**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| dataset_version_id | uuid | FK→dataset_versions, NOT NULL |
| run_id | uuid | FK→runs nullable (null for standalone profile) |
| profile_schema_version | text | NOT NULL (e.g., `1.0`) |
| summary_json | json | Shape, total missing, duplicate row count, quality snapshot ref |
| columns_json | json | Per column: inferred type, semantic hint, null count/rate, sentinel candidates, distinct count, top-k, numeric/date/string stats, pattern list |
| correlations_json | json | Numeric pairs above threshold (computed on sample) |
| candidate_keys_json | json | `[{columns, uniqueness, null_count, row_count}]` |
| sample_rows_json | json | First N sanitised rows for UI display only (small; cells truncated); **never included in LLM context cards or LLM tool payloads** |
| created_at | ts | |
| — | | Index: `(dataset_version_id, created_at DESC)`, `(run_id)` |

**relationships** *(MVP: basic name-normalisation/type-compatibility/value-overlap-contain-ment heuristic; Phase 2: full weighted feature scorer)*

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects, NOT NULL |
| run_id | uuid | FK→runs, NOT NULL |
| left_version_id | uuid | FK→dataset_versions NOT NULL |
| left_column | text | NOT NULL |
| right_version_id | uuid | FK→dataset_versions NOT NULL |
| right_column | text | NOT NULL |
| relation_type | text | `same_concept` \| `join_key` \| `alias` |
| score | real | NOT NULL (0–1, internal score, not a probability) |
| confidence_label | text | One of five ordinal labels: `rule_confirmed` \| `strong_evidence` \| `candidate` \| `speculative` \| `unknown` (no `weak` label) |
| evidence_json | json | Per-feature values (Phase 1 subset: `{name_score, type_compatible, value_overlap, containment}`; Phase 2 adds pattern similarity, distribution distance) |
| decision | text | `candidate` \| `approved` (= confirmed) \| `rejected` \| `edited` — **relationship-level decision, separate from plan-operation approvals**; precondition for Phase 2 cross-file operations |
| decided_by | uuid | FK→users nullable |
| decided_at | ts | nullable |
| decision_note | text | nullable |
| created_at | ts | |
| — | | Index: `(run_id, decision)`, `(project_id, decision)` |

**issues**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| run_id | uuid | FK→runs NOT NULL |
| dataset_id | uuid | FK→datasets NOT NULL |
| dataset_version_id | uuid | FK→dataset_versions NOT NULL |
| column_name | text | nullable (dataset-level issues) |
| issue_type | text | Enum §5.1 |
| severity | text | `info` \| `low` \| `medium` \| `high` \| `critical` |
| status | text | `open` \| `in_review` \| `fix_planned` \| `resolved` \| `dismissed` \| `unresolved` |
| title | text | NOT NULL (short plain-language title) |
| description | text | NOT NULL |
| detection_method | text | `rule` \| `statistical` \| `ml` \| `cross_file` \| `manual` |
| detector_id | text | e.g., `missing_values@1`, `exact_duplicate_rows@1` |
| confidence_label | text | nullable |
| affected_count | int | NOT NULL |
| affected_ratio | real | nullable (0–1) |
| evidence_json | json | Detector parameters, statistics, thresholds, bucket distributions |
| sample_row_ids | json | Up to N affected `__row_id` values (N configurable, default 50) |
| affected_rows_artifact_id | uuid | FK→artifacts nullable (full list when > sample) |
| fingerprint | text | Hash of `(dataset_version_id, detector_id, column, issue_type, key evidence)` for dedupe/re-runs |
| resolved_in_version_id | uuid | FK→dataset_versions nullable |
| created_at, updated_at | ts | |
| — | | Index: `(run_id, issue_type)`, `(run_id, severity)`, `(dataset_version_id, issue_type)`, `(fingerprint)`, `(run_id, status)` |

**recommendations**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| run_id | uuid | FK→runs NOT NULL |
| project_id | uuid | FK→projects NOT NULL |
| issue_id | uuid | FK→issues nullable (some recommendations cover several issues) |
| issue_ids_json | json | Array of issue ids addressed |
| operation_type | text | Must be a registry operation name (§6 of doc 09) |
| target_json | json | `{dataset_id, column?}` |
| parameters_json | json | Validated defaults for the operation |
| rationale_text | text | Plain-language reason |
| evidence_json | json | Detector evidence + **evidence refs** (`rule_ids`, `issue_ids`, `relationship_ids`) |
| confidence_label | text | `rule_confirmed` \| `strong_evidence` \| `candidate` \| `speculative` \| `unknown` |
| risk_level | text | `low` \| `medium` \| `high` \| `critical` |
| requires_approval | bool | default true |
| expected_impact_json | json | `{rows_affected_estimate, cells_affected_estimate, rows_removed_estimate}` |
| source | text | `template` \| `llm` \| `human` |
| status | text | `proposed` \| `selected` \| `rejected` \| `deferred` \| `superseded` |
| created_by | uuid | FK→users nullable (system/human) |
| std | | Index: `(run_id, status)`, `(issue_id)` |

**quality_snapshots**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| dataset_version_id | uuid | FK→dataset_versions NOT NULL |
| run_id | uuid | FK→runs nullable |
| metrics_json | json | `{completeness, uniqueness, validity, consistency, composite, details:{...}}` (null when dimension not computable) |
| formula_version | text | NOT NULL (e.g., `dqsnapshot@1`) |
| created_at | ts | |
| — | | Index: `(dataset_version_id, created_at DESC)` |

### 4.5 Planning and approvals

**plans**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| run_id | uuid | FK→runs NOT NULL |
| version | int | NOT NULL, unique with run_id |
| status | text | `draft` \| `awaiting_approval` \| `partially_approved` \| `approved` \| `rejected` \| `executed` \| `superseded` |
| created_by | text | `system` \| `llm` \| `user` |
| summary_text | text | nullable |
| llm_call_id | uuid | FK→llm_calls nullable |
| created_at | ts | |
| approved_at | ts | nullable |
| approved_by | uuid | FK→users nullable |
| — | | Index: `UNIQUE(run_id, version)`, `(run_id, status)` |

**plan_operations**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| plan_id | uuid | FK→plans NOT NULL |
| run_id | uuid | FK→runs NOT NULL (denormalised for scoping/indexes) |
| sequence | int | NOT NULL, ≥ 1, unique with plan_id |
| operation_type | text | Registry name |
| target_json | json | `{dataset_id, columns:[...], row_selector?: {...}}` (structured predicate DSL, no SQL) |
| parameters_json | json | Validated per operation Pydantic model |
| source_recommendation_id | uuid | FK→recommendations nullable |
| issue_ids_json | json | Array |
| rationale_text | text | |
| evidence_refs_json | json | `{rule_ids:[], relationship_ids:[], issue_ids:[], llm_call_id?}` |
| confidence_label | text | |
| risk_level | text | |
| requires_approval | bool | default true |
| approval_state | text | `pending` \| `approved` \| `rejected` \| `deferred` \| `superseded` (`auto_approved`/`auto_approve` are reserved enum values for a later phase, never produced/exposed/honored in Phase 1). Editing params/target/sequence resets to `pending`. Rejected/deferred are excluded from execution and recorded; execution requires ≥1 approved op, no `pending` ops in the plan, and explicit selection of approved `operation_ids` |
| decided_by | uuid | FK→users nullable |
| decided_at | ts | nullable |
| decision_comment | text | nullable |
| preconditions_json | json | Machine-checkable preconditions (e.g., column exists, parse rate ≥ x; Phase 2 cross-file ops require an approved relationship) |
| acceptance_json | json | Postconditions for the runtime validator (`{check_id, params, blocking}`) |
| execution_status | text | `pending` \| `executed` \| `failed` \| `skipped` |
| std | | Index: `UNIQUE(plan_id, sequence)`, `(run_id, approval_state)`, `(plan_id, approval_state)` |

**approvals** *(append-only)*

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| plan_operation_id | uuid | FK→plan_operations NOT NULL |
| reviewer_id | uuid | FK→users NOT NULL in Phase 1 (NULL is reserved for Phase 3 `auto_approve` only) |
| decision | text | `approve` \| `reject` \| `defer` \| `request_edit` (`auto_approve` reserved Phase 3, never produced in Phase 1) |
| comment | text | nullable |
| created_at | ts | |
| — | | Index: `(plan_operation_id, created_at)`, `(project_id, created_at)` |

*Review-all policy (Phase 1):* every plan operation requires an explicit human approval stored in `approvals`; there is **no auto-approval policy, setting, enum value or audit event** in Phase 1. `auto_approve_low_risk`, `auto_approved`, `auto_approve` and `operation.auto_approved` are reserved for Phase 2/3 only after labelled/calibration evaluation shows auto-approval is safe, and even then never apply to deletes, merges, identifier/date imputation, unit conversion or ambiguous-date resolution. Execution gates check plan state and the approved status of every explicitly selected operation (defence in depth).

### 4.6 Execution and validation

**executions**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| run_id | uuid | FK→runs NOT NULL |
| plan_id | uuid | FK→plans NOT NULL |
| status | text | `queued` \| `running` \| `succeeded` \| `failed` \| `cancelled` |
| input_version_ids_json | json | Snapshot of inputs |
| output_version_ids_json | json | Nullable until publish |
| ops_total, ops_succeeded, ops_failed, ops_skipped | int | default 0 |
| summary_json | json | Rows in/out, cells changed, rows removed, duration |
| error_json | json | nullable |
| started_at, finished_at | ts | nullable |
| created_by | uuid | FK→users |
| created_at | ts | |
| — | | Index: `(run_id, created_at DESC)`, `(status)` |

**transformation_logs** *(append-only)*

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| execution_id | uuid | FK→executions NOT NULL |
| run_id | uuid | FK→runs NOT NULL |
| plan_operation_id | uuid | FK→plan_operations NOT NULL |
| sequence | int | NOT NULL |
| operation_type | text | NOT NULL |
| params_snapshot_json | json | Exact params used (even if plan edited later) |
| input_version_id | uuid | FK→dataset_versions NOT NULL |
| output_version_id | uuid | FK→dataset_versions nullable (set when version created) |
| target_column | text | nullable |
| rows_scanned | int | |
| rows_affected | int | |
| cells_changed | int | |
| rows_added, rows_removed | int | default 0 |
| change_set_artifact_id | uuid | FK→artifacts nullable (Parquet change set, or sampled) |
| change_sample_json | json | Up to 20 changes `{row_id, column, before, after, change_type}` (before/after stored as display strings, truncated) |
| status | text | `succeeded` \| `failed` \| `skipped` |
| error_json | json | nullable |
| started_at, finished_at | ts | |
| duration_ms | int | |
| — | | Index: `(execution_id, sequence)`, `(run_id)`, `(plan_operation_id)` |

**validation_reports**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| run_id | uuid | FK→runs NOT NULL |
| execution_id | uuid | FK→executions nullable |
| dataset_version_ids_json | json | Versions validated |
| overall_status | text | `passed` \| `warned` \| `failed` \| `blocked` (`blocked` = blocking failure present) |
| blocking_failure_count | int | default 0 |
| warning_count | int | default 0 |
| passed_count | int | default 0 |
| task_checks_json | json | Task-level computed aggregates vs baseline/spec |
| quality_comparison_json | json | `{before: snapshot_ids, after: snapshot_ids, deltas: {...}}` |
| summary_text | text | nullable |
| llm_call_id | uuid | FK→llm_calls nullable |
| created_at | ts | |
| — | | Index: `(run_id, created_at DESC)`, `(execution_id)` |

**validation_results**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| validation_report_id | uuid | FK→validation_reports NOT NULL |
| check_group | text | `schema` \| `integrity` \| `operation_postcondition` \| `operation_scope_guard` \| `distribution_guard` \| `task` \| `provenance` (`operation_scope_guard` is the corrected name for the runtime `valid_cell_modification_guard`; offline false-repair rate/repair precision/recall are **not** stored or computed here — they are offline evaluation metrics computed against corruption manifests/ground truth) |
| check_id | text | e.g., `pk_uniqueness@1`, `row_loss_bound@1`, `aggregate_drift@1` |
| dataset_id | uuid | FK→datasets nullable |
| column_name | text | nullable |
| status | text | `pass` \| `warn` \| `fail` \| `skipped` \| `error` |
| severity | text | `info` \| `low` \| `medium` \| `high` \| `critical` |
| blocking | bool | default false |
| expected_json | json | |
| observed_json | json | |
| message | text | plain-language explanation |
| created_at | ts | |
| — | | Index: `(validation_report_id, status)`, `(validation_report_id, check_group)` |

### 4.7 Knowledge, reuse, entity resolution (MVP partial → later)

**rules**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects nullable (null = global template) |
| name | text | NOT NULL |
| rule_type | text | `value_dictionary` \| `business_rule` \| `quality_policy` \| `column_definition` \| `range_constraint` \| `unit_definition` |
| description | text | nullable |
| definition_json | json | Structured: allowed values/aliases, column pattern, range, mapping, policy flags |
| applies_to_json | json | Selector: `{dataset_id?, column_pattern?, semantic_type?, tags?}` |
| source_citation | text | nullable (document title/URL/version) |
| version | int | default 1 |
| supersedes_id | uuid | FK→rules nullable |
| is_active | bool | default true |
| created_by | uuid | FK→users nullable |
| std | | Index: `(project_id, rule_type, is_active)` |

**recipes** *(Phase 2)*

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| name | text | NOT NULL |
| description | text | nullable |
| source_run_id | uuid | FK→runs nullable |
| source_plan_id | uuid | FK→plans nullable |
| schema_signature_json | json | Required columns/types semantic signature for compatibility check |
| operations_template_json | json | Operation templates with placeholders + acceptance criteria |
| version | int | default 1 |
| status | text | `draft` \| `approved` \| `deprecated` |
| created_by | uuid | FK→users |
| last_used_at | ts | nullable |
| std | | Index: `(project_id, status)` |

**entity_clusters** *(Phase 2)* · **entity_cluster_members** *(Phase 2)*

| Table | Column | Type | Notes |
|---|---|---|---|
| entity_clusters | id | uuid | PK |
| | project_id, run_id | uuid | FKs NOT NULL |
| | cluster_key | text | Deterministic hash of sorted member ids |
| | canonical_row_ref_json | json | `{dataset_id, row_id}` chosen representative |
| | status | text | `candidate` \| `approved` \| `rejected` |
| | score_summary_json | json | Min/avg pair score, attributes agreeing |
| | evidence_json | json | Comparator breakdown |
| | created_at | ts | |
| entity_cluster_members | id | uuid | PK |
| | cluster_id | uuid | FK→entity_clusters NOT NULL |
| | dataset_id, version_id | uuid | FKs NOT NULL |
| | row_id | int | `__row_id` in the version |
| | score_to_canonical | real | nullable |
| | attributes_json | json | Normalised comparison attributes snapshot |
| | — | | Index: `(cluster_id)`, `(version_id, row_id)` |

### 4.8 Knowledge base for RAG (Phase 3)

**knowledge_documents:** `id uuid PK`, `project_id uuid FK`, `title text`, `doc_type text (glossary|sop|data_dictionary|other)`, `filename text`, `source_version text`, `content_hash text`, `status text (uploaded|indexed|failed)`, `uploaded_by uuid FK`, `created_at ts`.

**knowledge_chunks:** `id uuid PK`, `document_id uuid FK NOT NULL`, `chunk_index int NOT NULL`, `content text NOT NULL`, `section_path text`, `effective_date date nullable`, `metadata_json json`, `embedding blob/vector nullable`, `embedding_model text nullable`, `created_at ts`. Lexical index: SQLite FTS5 virtual table `knowledge_chunks_fts(content, chunk_id UNINDEXED)`; PostgreSQL later: `tsvector` + optional pgvector. Index: `(document_id, chunk_index)`.

### 4.9 Artifacts, audit, AI accounting

**artifacts**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects NOT NULL |
| run_id | uuid | FK→runs nullable |
| dataset_version_id | uuid | FK→dataset_versions nullable |
| kind | text | `profile_report_html` \| `quality_report_html` \| `quality_report_json` \| `cleaned_csv` \| `cleaned_xlsx` \| `validation_report_json` \| `change_set_parquet` \| `affected_rows_json` \| `recipe_json` \| `recipe_python` \| `audit_bundle_zip` \| `sample_rows_json` |
| filename | text | NOT NULL (download name, sanitised) |
| content_type | text | NOT NULL |
| size_bytes | bigint | NOT NULL |
| sha256 | text | NOT NULL |
| blob_key | text | NOT NULL UNIQUE |
| metadata_json | json | e.g., row counts, export options |
| created_by | uuid | FK→users nullable |
| created_at | ts | |
| expires_at | ts | nullable |
| — | | Index: `(project_id, kind, created_at DESC)`, `(run_id)`, `(dataset_version_id)` |

**audit_logs** *(append-only)*

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id | uuid | FK→projects nullable |
| actor_type | text | `user` \| `system` \| `worker` \| `llm` |
| actor_id | uuid | nullable |
| action | text | e.g., `project.created`, `file.uploaded`, `file.rejected`, `run.created`, `plan.approved`, `operation.rejected`, `execution.started`, `execution.published`, `validation.failed`, `export.downloaded`, `version.rolled_back`, `rule.created` |
| target_type | text | e.g., `project`, `source_file`, `run`, `plan_operation`, `dataset_version`, `artifact`, `user` |
| target_id | uuid | nullable |
| metadata_json | json | small context (no cell values; ids/counts/reasons) |
| created_at | ts | |
| — | | Index: `(project_id, created_at DESC)`, `(target_type, target_id)`, `(actor_type, actor_id)` |

**llm_calls**

| Column | Type | Constraints |
|---|---|---|
| id | uuid | PK |
| project_id, run_id | uuid | FKs nullable (job may be standalone) |
| task | text | `parse_objective` \| `suggest_plan` \| `semantic_column_match` \| `suggest_rules` \| `explain_summary` |
| provider, model | text | NOT NULL |
| prompt_id, prompt_version | text | NOT NULL |
| context_hash | text | Hash of the context card (for caching/reproducibility) |
| request_meta_json | json | Options (temperature, max tokens), NOT the raw prompt |
| tokens_in, tokens_out | int | nullable |
| latency_ms | int | nullable |
| status | text | `succeeded` \| `invalid_output` \| `timeout` \| `provider_error` \| `budget_exceeded` \| `cached` |
| validation_errors_json | json | nullable |
| estimated_cost | num | nullable |
| created_at | ts | |
| — | | Index: `(run_id, task)`, `(project_id, created_at)` |

## 5. Enumerations

### 5.1 Issue taxonomy (`issues.issue_type`)

`missing_values`, `duplicate_rows`, `duplicate_entities`, `invalid_format`, `type_inconsistency`, `outlier`, `invalid_category`, `unit_inconsistency`, `invalid_range`, `schema_violation`, `referential_integrity`, `record_conflict`, `ambiguous_date`, `representation_inconsistency`, `functional_dependency_violation`.

### 5.2 Other enums

Defined with their columns above: run status/stage/job kind/job status, plan & operation states, relation types, confidence labels, risk levels, validation groups/statuses, artifact kinds, rule types.

## 6. Cross-table invariants

1. `source_files.blob_key` is write-once; checksum re-verified on download if configured.
2. `dataset_versions` rows are immutable after insert; only the allowed status transitions occur: `pending_validation → active` (atomic with previous `active → superseded` and `datasets.current_version_id` update in one transaction), `pending_validation → rejected_validation` (blocking validation failure) or `pending_validation → failed` (infrastructure error), and `active → superseded` (rollback/replacement). Rejected/failed/pending versions are never exportable or selectable as current.
3. A `dataset_version` with `origin='execution'` must reference a `transformation_logs`/`executions` record; original ingest version never references an execution.
4. `executions` can only reference a plan with status `approved` or `partially_approved` and at least one approved operation with no `pending` operations remaining; only explicitly selected operations with `approval_state='approved'` may be executed. Rejected/deferred/superseded operations are excluded and recorded. No `auto_approved` state exists in Phase 1. Relationship-level decisions are separate preconditions for Phase 2 cross-file operations only.
5. `transformation_logs` rows exist only for approved operations (`plan_operation_id` must be approved at execution time).
6. Independent runtime validation runs on a `pending_validation` candidate before activation. A `validation_report` with `blocking_failure_count > 0` sets `overall_status='blocked'`, transitions the candidate to `rejected_validation` (never active), leaves the prior current version unchanged, and blocks cleaned-data/recipe exports; only `active` versions may produce export/cleaned-data artifacts.
7. `issues.run_id` and `plan_operations.run_id` must equal the run of their parent plan/version.
8. Unique `(project_id, name)` for active datasets; unique `(dataset_id, version_number)`; unique `(plan_id, sequence)`; unique `(run_id, plan.version)`.
9. `approvals` never updated or deleted; every Phase 1 approval has a non-null `reviewer_id`.
10. `rules` updates are new rows (`version+1`, `supersedes_id`), old rows become `is_active=false`.
11. `jobs.status` transitions follow the canonical enum `queued|running|succeeded|failed|cancelled|dead`; there is no `timed_out` status. Jobs with `kind='execute_plan'` always have `max_attempts=1` and are never auto-retried or claimed after lease expiry; validation/profiling/analysis/report jobs may retry up to `max_attempts` (default 2).
12. A live `pending_validation` version must have a corresponding active/queued/running validation job (or be picked up by startup reconciliation and re-enqueued); no component auto-activates a candidate without a passing independent validation report.

## 7. Indexing summary

Indexes are listed with each table. Key access patterns covered:

| Access pattern | Index |
|---|---|
| Dashboard project's latest runs | `runs(project_id, created_at DESC)` |
| Worker queue claim | `jobs(status, priority, available_at)` |
| Stale lease sweep | `jobs(status, lease_expires_at)` |
| Issue explorer filters | `issues(run_id, issue_type)`, `issues(run_id, severity)`, `issues(dataset_version_id, issue_type)` |
| Plan review screen | `plan_operations(run_id, approval_state)`, `plan_operations(plan_id, approval_state)` |
| Report/artifact lists | `artifacts(project_id, kind, created_at DESC)` |
| Audit timeline | `audit_logs(project_id, created_at DESC)` |
| Token cleanup | `refresh_tokens(user_id, expires_at)` |
| LLM accounting | `llm_calls(run_id, task)` |

## 8. Storage mapping (DB ↔ blobs)

| DB record | Blob |
|---|---|
| `source_files.blob_key` | immutable original bytes (`sources/{file_id}/original.ext`) |
| `dataset_versions.storage_key` | Parquet snapshot (`datasets/{dataset_id}/versions/{version_id}.parquet`) |
| `artifacts.blob_key` | report/export/change set file |
| `transformation_logs.change_set_artifact_id` | Parquet change set (`row_id, column, old_value, new_value, change_type`) |
| `issues.affected_rows_artifact_id` | JSON/Parquet list of affected row ids when count > sample cap |

## 9. Retention and deletion

- **Project archive:** hides project; data retained until purge.
- **Project purge (owner-initiated):** delete blobs, derived datasets, artifacts, and project-scoped rows in FK-safe order; audit logs retained with `project_id` set to null-able tombstone record (or purged with a purge audit entry — choose one policy and document it in the privacy notice; default: purge all project data and keep a single `project.purged` audit row without user data).
- **Deleted user:** anonymise `created_by`/`reviewer_id` references only if FK policy allows (default: block deletion while projects exist; offer account deletion that purges owned projects).
- **Temp/staging:** TTL sweeper deletes `tmp/{job_id}`, `staging/{execution_id}` older than 24 h; rejected uploads removed immediately unless `quarantine` enabled.
- **Stale refresh tokens / expired jobs events:** periodic cleanup job (not implemented in MVP; documented).

## 10. SQLite → PostgreSQL migration notes

- Alembic autogenerate from SQLAlchemy models; keep both dialects tested in CI (SQLite always; PostgreSQL service container in CI from Phase 2).
- SQLite connection settings: `PRAGMA journal_mode=WAL; PRAGMA foreign_keys=ON; PRAGMA busy_timeout=5000; PRAGMA synchronous=NORMAL`.
- UUIDs: application-generated UUIDv4 strings (`uuid.uuid4()`, no sortability/time-order assumption, no DB-specific UUID functions needed).
- `jobs` claim SQL has two equivalent implementations behind the repository (`BEGIN IMMEDIATE` for SQLite; `FOR UPDATE SKIP LOCKED` for PostgreSQL).
- JSON: use SQLAlchemy `JSON` type; never query inside JSON until PostgreSQL (then optional JSONB indexes).
- Full-text search (Phase 3): FTS5 virtual table on SQLite; `tsvector` on PostgreSQL.
- Backups: SQLite `.backup` API or file copy while WAL checkpointed + blob directory snapshot; PostgreSQL `pg_dump` + object storage versioning.

## 11. Capacity estimate (sanity check, planning only)

| Data | Estimate for a 250k-row × 30-col dataset |
|---|---|
| Raw Parquet version | ~10–40 MB compressed |
| Profile JSON | ~0.2–1 MB (top-k values, stats) |
| Issue rows | 10–200 rows typical; sample ids capped |
| Change set Parquet | proportional to changed cells (~1–20 MB) |
| Report HTML/JSON | < 2 MB |
| SQLite DB growth per run | ~0.5–3 MB without artifacts |

Comfortably within a laptop/demo VPS. PostgreSQL becomes relevant for concurrency and multi-user, not size.
