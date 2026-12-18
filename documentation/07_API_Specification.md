# 07 — API Specification

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Contract design only. No routes are implemented. The FastAPI app will generate OpenAPI 3.1 from these definitions; this document is the human-readable source of truth.
> **Related:** [06_Database_Design.md](./06_Database_Design.md) · [08_Frontend_Product_Design.md](./08_Frontend_Product_Design.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) · [10_Security_and_Reliability.md](./10_Security_and_Reliability.md)

---

## 1. Conventions

| Topic | Rule |
|---|---|
| Base path | `/api/v1` |
| Format | JSON UTF-8; uploads `multipart/form-data`; downloads streamed |
| IDs | Opaque application-generated UUIDv4 strings (`uuid.uuid4()`, optional `proj_...`-style prefixes; clients treat as opaque; no sortability assumption) |
| Timestamps | ISO-8601 UTC with `Z` |
| Auth | `Authorization: Bearer <access_token>` on every route except `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `GET /health` |
| Refresh token | Opaque, stored in `HttpOnly; Secure; SameSite=Strict` cookie scoped to `/api/v1/auth`; rotated on every refresh; never returned in JSON |
| Authorization | Every project-scoped resource checks that the authenticated user owns (MVP) or is a member of (Phase 2) the project. A resource that exists but belongs to another user returns **404** (not 403) to avoid existence disclosure; 403 is reserved for role/permission denial inside an accessible project |
| Pagination | `limit` (default 50, max 200) + `offset`; response envelope `{items, total, limit, offset}` |
| Filtering/sorting | Query parameters documented per endpoint; default sort `created_at DESC` |
| Idempotency | `Idempotency-Key` header supported on `POST .../files`, `POST .../runs`, `POST .../execute`, `POST .../reports`; replay within 24 h returns the original response |
| Long-running work | `202 Accepted` + `{job_id, ...}`; poll `GET /jobs/{job_id}` or `GET /runs/{run_id}` or subscribe to SSE `GET /runs/{run_id}/stream` |
| Conditional reads | `ETag` on immutable resources (dataset versions, profiles, artifacts); `If-None-Match` → 304 (optional MVP) |
| Validation errors | FastAPI/Pydantic 422 converted to Problem JSON with `errors[]` field paths |
| Rate limits (planned) | Auth endpoints: 10/min/IP; uploads: 20/min/user; LLM-enabled routes: budget-capped per run (not per-request); return 429 with `Retry-After` |
| Request size | Upload limited by `MAX_UPLOAD_MB` (default 50) per file, max 10 files per request; JSON bodies ≤ 1 MB (previews/decisions small) |
| API evolution | Additive changes within v1; breaking changes under `/api/v2`. `GET /meta` reports API version, limits and feature flags |

### 1.1 Error model (RFC 9457 `application/problem+json`)

```json
{
  "type": "https://datarescue.local/problems/state-invalid-transition",
  "title": "Invalid state transition",
  "status": 409,
  "detail": "Operations with approval_state 'pending' cannot be executed. Approve or reject them first.",
  "instance": "/api/v1/runs/0192.../execute",
  "code": "state.invalid_transition",
  "errors": [{"field": "plan_id", "message": "plan is awaiting_approval"}]
}
```

| HTTP | When | Representative `code` values |
|---|---|---|
| 400 | Malformed JSON/query | `request.malformed` |
| 401 | Missing/expired/invalid token | `auth.unauthenticated`, `auth.token_expired` |
| 403 | Authenticated but not allowed (role, inactive) | `auth.forbidden` |
| 404 | Not found or not owned by caller | `resource.not_found` |
| 409 | State conflict / uniqueness conflict | `state.invalid_transition`, `resource.conflict`, `plan.no_approved_operations`, `export.blocked_by_validation`, `file.in_use` |
| 413 | File/upload too large | `upload.too_large` (also when a sheet exceeds row/column limits during probe: `upload.limit_exceeded`) |
| 415 | Unsupported media/signature | `upload.unsupported_type`, `upload.macro_enabled` |
| 422 | Semantic validation (parameters, plan schema) | `validation.failed` |
| 429 | Rate limited | `rate_limited` |
| 500 | Unexpected error (request id included) | `internal.error` |
| 503 | Dependency unavailable (DB, worker heartbeat) | `service.unavailable`, `llm.provider_unavailable` (LLM errors never surface as 5xx for normal flows; they degrade to fallback) |

---

## 2. Resource representations (compact)

```json
// Project
{"id":"...","name":"Q1 Sales Cleanup","description":"Monthly sales and customers","domain":"sales",
 "status":"active","settings":{"llm_enabled":false,"llm_provider":null,"retention_days":30},
 "created_at":"2026-12-17T10:00:00Z","updated_at":"2026-12-17T10:00:00Z"}

// SourceFile
{"id":"...","project_id":"...","original_filename":"Sales January.xlsx","detected_format":"xlsx",
 "size_bytes":48211,"sha256":"9f2c...","status":"validated","encoding":null,"delimiter":null,
 "sheet_count":3,"sheets":[{"name":"Sales","index":0,"visible":true,"max_row":1043,"max_column":7}],
 "ingestion_metadata":{"excel_date_system":"1900","column_formats":{"Amount":["#,##0.00"],"Customer_ID":["00000"]},"uncached_formula_count":0,"warnings":[]},
 "validation":{"ok":true,"warnings":["Sheet 'Notes' appears empty"],"errors":[]},
 "created_at":"2026-12-17T10:01:00Z"}

// Dataset
{"id":"0192...","project_id":"0192...","name":"sales_january","kind":"source_sheet",
 "source_file_id":"0192...","sheet_name":"Sales","row_count":1042,"column_count":7,
 "current_version_id":"0192...","created_at":"2026-12-17T10:02:00Z"}

// DatasetVersion
{"id":"0192...","dataset_id":"0192...","version_number":1,"origin":"ingest","parent_version_id":null,
 "row_count":1042,"column_count":7,"checksum_sha256":"ab12...","status":"active",
 "columns":[{"name":"Customer_ID","position":0,"logical_type":"string","semantic_type":"identifier"},
            {"name":"Order_Date","position":1,"logical_type":"string","semantic_type":"date_like"},
            {"name":"Amount","position":2,"logical_type":"string","semantic_type":"currency_like"}],
 "created_at":"2026-12-17T10:02:00Z"}

// Run
{"id":"...","project_id":"...","mode":"clean",
 "objective_text":null,
 "objective":{"measures":["net_revenue"],"dimensions":["month"],"filters":[],
              "requested_outputs":["monthly_net_revenue"],"constraints":["refunds are negative amounts to keep"],
              "ambiguities":[],"unsupported":[],"source":"form"},
 "status":"awaiting_review","stage":"review",
 "input_version_ids":["...","..."],
 "policy":{"llm_enabled":false},
 "summary":{"issues_total":14,"issues_by_severity":{"high":3,"medium":8,"low":3},
            "recommendations":9,"current_plan_id":"...","latest_execution_id":null,
            "latest_validation_status":null,"quality_before":{"composite":0.78},"quality_after":null},
 "created_at":"2026-12-17T10:05:00Z","started_at":"2026-12-17T10:05:01Z","finished_at":null,"error":null}

// Job
{"id":"...","run_id":"...","kind":"detect_issues","status":"succeeded",
 "priority":100,"available_at":"2026-12-17T10:05:01Z","locked_by":"worker-1",
 "lease_expires_at":null,"heartbeat_at":"2026-12-17T10:05:08Z","timeout_seconds":300,
 "progress_pct":100,"attempt":1,"max_attempts":2,
 "payload":{"input_version_ids":["..."],"options":{}},"result":{"issue_count":14},"error":null,
 "queued_at":"2026-12-17T10:05:01Z","started_at":"2026-12-17T10:05:02Z",
 "finished_at":"2026-12-17T10:05:09Z"}

// Issue
{"id":"0192...","run_id":"0192...","dataset_id":"0192...","dataset_version_id":"0192...",
 "column_name":"Order_Date","issue_type":"representation_inconsistency","severity":"medium","status":"open",
 "title":"Date column uses 2 different formats","description":"Order_Date mixes dd-mm-yyyy and yyyy/mm/dd values; 38 rows use a different pattern from the majority.",
 "detection_method":"rule","detector_id":"representation_inconsistency@1","confidence_label":"rule_confirmed",
 "affected_count":38,"affected_ratio":0.0365,
 "evidence":{"formats":[{"pattern":"dd-mm-yyyy","count":1004},{"pattern":"yyyy/mm/dd","count":38}],
             "parse_success_with_candidate_formats":1.0},
 "sample_rows":[14, 27, 108], "created_at":"2026-12-17T10:05:09Z","updated_at":"2026-12-17T10:05:09Z"}

// Recommendation
{"id":"0192...","run_id":"0192...","issue_id":"0192...","issue_ids":["0192..."],
 "operation_type":"standardize_date","target":{"dataset_id":"0192...","column":"Order_Date"},
 "parameters":{"source_formats":["%d-%m-%Y","%Y/%m/%d"],"target_format":"%Y-%m-%d","ambiguous_values":"preserve_and_flag"},
 "rationale_text":"All 1042 values parse unambiguously with the two explicit formats; ambiguous values will be kept unchanged and flagged.",
 "evidence":{"issue_ids":["0192..."],"rule_ids":[],"relationship_ids":[]},
 "confidence_label":"rule_confirmed","risk_level":"medium","requires_approval":true,
 "expected_impact":{"rows_affected_estimate":1042,"cells_affected_estimate":1004,"rows_removed_estimate":0},
 "source":"template","status":"proposed","created_at":"2026-12-17T10:06:10Z"}

// PlanOperation
{"id":"0192...","plan_id":"0192...","run_id":"0192...","sequence":2,
 "operation_type":"standardize_date","target":{"dataset_id":"0192...","column":"Order_Date"},
 "parameters":{"source_formats":["%d-%m-%Y","%Y/%m/%d"],"target_format":"%Y-%m-%d","ambiguous_values":"preserve_and_flag"},
 "source_recommendation_id":"0192...","issue_ids":["0192..."],
 "rationale_text":"...","evidence_refs":{"rule_ids":[],"relationship_ids":[],"issue_ids":["0192..."]},
 "confidence_label":"rule_confirmed","risk_level":"medium","requires_approval":true,
 "approval_state":"pending","decided_by":null,"decided_at":null,"decision_comment":null,
 "preconditions":[{"check":"column_exists","params":{"column":"Order_Date"}}],
 "acceptance":[{"check_id":"parse_rate_min","params":{"column":"Order_Date","min_rate":0.99},"blocking":true},
               {"check_id":"unparseable_preserved","params":{"column":"Order_Date"},"blocking":true}],
 "execution_status":"pending"}

// ValidationReport
{"id":"0192...","run_id":"0192...","execution_id":"0192...","overall_status":"blocked",
 "blocking_failure_count":1,"warning_count":2,"passed_count":23,
 "quality_comparison":{"before":{"completeness":0.91,"uniqueness":0.97,"validity":0.84,"consistency":null,"composite":0.91},
                       "after":{"completeness":0.91,"uniqueness":1.0,"validity":0.93,"consistency":null,"composite":0.95}},
 "checks":[{"id":"0192...","check_group":"operation_scope_guard","check_id":"aggregate_drift@1","status":"fail","severity":"critical",
            "blocking":true,"expected":{"max_relative_delta":0.02},"observed":{"relative_delta":0.07},
            "message":"Monthly net revenue changed by 7% after duplicate removal; expected at most 2%. Candidate rejected; prior active version unchanged."}],
 "created_at":"2026-12-17T10:12:00Z"}

// Artifact
{"id":"0192...","project_id":"0192...","run_id":"0192...","kind":"cleaned_csv",
 "filename":"sales_february_cleaned_v2.csv","content_type":"text/csv","size_bytes":102233,"sha256":"cd34...",
 "created_at":"2026-12-17T10:13:00Z","download_url":"/api/v1/artifacts/0192.../download"}
```

---

## 3. Authentication

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `POST /auth/register` | Create account | `{email, password, display_name}` (password ≥ 10 chars, checked against common-password list) | `201 {user, access_token, token_type:"bearer", expires_in}` + refresh cookie | 409 `resource.conflict` (email exists), 422 |
| `POST /auth/login` | Sign in | `{email, password}` | `200 {user, access_token, token_type, expires_in}` + refresh cookie | 401 `auth.invalid_credentials` (generic message), 429 |
| `POST /auth/refresh` | Rotate refresh token, new access token | cookie only | `200 {access_token, expires_in}` + rotated cookie | 401 `auth.token_expired` / `auth.session_revoked` |
| `POST /auth/logout` | Revoke current refresh token | cookie | `204` + cleared cookie | 401 |
| `GET /auth/me` | Current user | — | `200 User` | 401 |
| `PATCH /users/me` | Update display name / preferences | `{display_name?, settings?}` | `200 User` | 422 |
| `POST /users/me/password` | Change password (revokes other refresh tokens) | `{current_password, new_password}` | `204` | 401, 422 |

Token policy: access token TTL 15 min (configurable); refresh TTL 14 days with rotation and reuse detection (reuse of a rotated token revokes the chain). Details in [10](./10_Security_and_Reliability.md).

---

## 4. Projects

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `POST /projects` | Create project | `{name, description?, domain?}` | `201 Project` | 422 |
| `GET /projects` | List caller's projects | `?status=active|archived&limit&offset&q=` | `200 {items:[Project], total, limit, offset}` | 401 |
| `GET /projects/{project_id}` | Get project | — | `200 Project` | 404 |
| `PATCH /projects/{project_id}` | Update name/description/domain/settings | `{name?, description?, domain?, settings?:{llm_enabled?, llm_provider?, retention_days?}}` (no auto-approval setting exists in Phase 1) | `200 Project` | 404, 422, 409 (enabling LLM without provider config → 422 `llm.not_configured`; Phase 1 has no real provider adapters) |
| `POST /projects/{project_id}/archive` | Archive (hide, retain data) | — | `200 Project` | 404, 409 (already archived) |
| `POST /projects/{project_id}/restore` | Unarchive | — | `200 Project` | 404 |
| `DELETE /projects/{project_id}?confirm=true` | Permanently purge project data and blobs | query `confirm=true` required | `204` | 400 `confirm_required`, 404 |
| `GET /projects/{project_id}/overview` | Dashboard aggregates | — | `200 {project, counts:{files,datasets,runs,open_issues}, recent_runs:[RunSummary], latest_activity:[AuditEntry]}` | 404 |
| `GET /projects/{project_id}/audit-logs` | Audit trail | `?action&limit&offset` | `200 {items:[AuditLogEntry], total,...}` | 404 |

---

## 5. Files and ingestion

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `POST /projects/{project_id}/files` | Upload 1–10 files (CSV/TSV/XLSX); probe in isolated subprocess with parent-enforced 120 s timeout | `multipart/form-data`: `files` (repeated), optional `Idempotency-Key` | `201 {files:[SourceFile]}` — per-file validation results; a rejected file gets `status="rejected"` with reasons in `validation.errors` (request still succeeds if at least one is validated; if all rejected → 422 with per-file errors) | 400, 401, 404, 413 `upload.limit_exceeded`, 415 `upload.unsupported_type` / `upload.macro_enabled`, 422 `parse.timeout` (per-file rejected) |
| `GET /projects/{project_id}/files` | List files | `?status=` | `200 {items:[SourceFile],...}` | 404 |
| `GET /files/{file_id}` | File metadata + sheets | — | `200 SourceFile` | 404 |
| `GET /files/{file_id}/preview` | Preview raw rows of a sheet (UI-only; never sent to LLM) | `?sheet_name=&limit=50&encoding=&delimiter=&has_header=` (overrides for CSV only) | `200 {columns:[{name, preview_values}], rows:[[...]], truncated:true, encoding_used, delimiter_used}` | 404, 422 (`sheet_not_found`, `invalid_encoding`) |
| `POST /files/{file_id}/import` | Validate sheet selection and enqueue sheet import (async, isolated parse) | `{sheets:[{name, has_header?:true, header_row?:1, dataset_name?}], parse_options?}` | `202 {job_id, file_id}`; the `import_file` job creates each `Dataset` + `pending_validation`/v1 `DatasetVersion` in one transaction and records an ingestion event; poll `GET /jobs/{job_id}` then `GET /datasets/{id}` | 404, 409 `resource.conflict` (sheet already imported for this file unless `reimport=true`), 422 `validation.failed` |
| `DELETE /files/{file_id}` | Delete unusable file | — | `204` | 404, 409 `file.in_use` (has imported datasets) |

**Upload handling rules:** stream to temp with hard size cap; validate extension + magic bytes (`%PDF` etc. rejected; `.xlsx` must be a ZIP with `[Content_Types].xml` and `xl/workbook.xml`, no VBA project part); reject `.xlsm`, `.xlsb`, `.xls` (MVP) with `upload.unsupported_type` and explanatory message. CSV/TSV detection order: BOM/UTF-8-sig/UTF-16LE/BE → charset-normalizer → UTF-8 → CP1252, validated by decoding before any binary/NUL rejection, so UTF-16 files with NUL bytes are decoded rather than rejected. Excel ingestion stores deterministic raw underlying values (never display-formatted strings, never evaluates formulas) and records observed number-format metadata; cached formula values are used, uncached formulas become empty with a warning count. Decompression/row/column/sheet limits enforced during the isolated probe; parent-enforced 120 s parse timeout kills the probe child. Validation errors are per-file; partial success allowed.

---

## 6. Datasets and versions

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `GET /projects/{project_id}/datasets` | List datasets | `?kind=&include_archived=` | `200 {items:[Dataset],...}` | 404 |
| `GET /datasets/{dataset_id}` | Dataset detail incl. current version summary | — | `200 DatasetDetail {…Dataset, current_version: DatasetVersion, quality_snapshot: QualitySnapshot|null}` | 404 |
| `PATCH /datasets/{dataset_id}` | Rename / describe / archive | `{name?, description?, archived?}` | `200 Dataset` | 404, 422, 409 |
| `GET /datasets/{dataset_id}/versions` | Version history | — | `200 {items:[DatasetVersion],...}` | 404 |
| `GET /datasets/{dataset_id}/versions/{version_id}` | Version metadata | — | `200 DatasetVersion` | 404 |
| `GET /datasets/{dataset_id}/versions/{version_id}/preview` | Paginated data preview | `?limit=50&offset=0&columns=` | `200 {columns:[{name, logical_type, semantic_type}], rows:[{__row_id, values:{...}}], total_rows, truncated_values}` | 404, 422 |
| `GET /datasets/{dataset_id}/versions/{version_id}/columns` | Column list with stats summary | — | `200 {columns:[ColumnProfileSummary]}` | 404 |
| `GET /datasets/{dataset_id}/versions/{version_id}/profile` | Latest profile JSON | — | `200 Profile` | 404, 409 `profile.not_ready` (job still running → use `/runs/...`) |
| `POST /datasets/{dataset_id}/versions/{version_id}/profile` | Recompute profile | `{force?:false}` | `202 {job_id}` | 404, 409 |
| `POST /datasets/{dataset_id}/rollback` | Make an earlier active version current (rollback) | `{version_id}` | `200 DatasetDetail` | 404, 409 `state.invalid_transition` (version is `rejected_validation` or not active) |

**Notes:** previews read Parquet on demand through DuckDB with `LIMIT/OFFSET` (MVP applies a cap e.g. offset ≤ 10,000 for UI; exports use full data). `values` are display strings; `null` is JSON null. The `__row_id` is the stable row identifier.

---

## 7. Runs, jobs and progress

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `POST /projects/{project_id}/runs` | Start an analysis/cleaning run | `{mode:"clean"|"profile_only", objective?: {measures:[], dimensions:[], filters:[], requested_outputs:[], constraints?:[], template_id?}, objective_text?, input_version_ids:[...], options?:{dataset_roles?:{dataset_id:"source"|"reference"}}}` (clean mode requires a structured objective via form or limited predefined template; free-form LLM parsing is Phase 3; no auto-approval option) | `202 {run_id, status:"created", jobs:[JobRef]}` | 404, 409 `run.in_progress` (optional guard), 422 `validation.failed` (missing/invalid objective, unsupported/ambiguous request must be surfaced, invalid version ids, versions not active, cross-project version) |
| `GET /projects/{project_id}/runs` | List runs | `?status=&limit=&offset` | `200 {items:[RunSummary],...}` | 404 |
| `GET /runs/{run_id}` | Run state + summary | — | `200 Run` | 404 |
| `POST /runs/{run_id}/cancel` | Request cancellation | — | `202 {run_id, status}` (cancels queued jobs, signals running job) | 404, 409 (already completed/failed) |
| `POST /runs/{run_id}/replan` | Rebuild recommendations/draft plan from current issues (e.g., after adding rules) | `{}` (Phase 3 may add `{use_llm?:bool}`) | `202 {job_id}` | 404, 409 `state.invalid_transition` (only in `awaiting_review`/`needs_attention`) |
| `GET /runs/{run_id}/jobs` | Jobs of the run | — | `200 {items:[Job],...}` | 404 |
| `GET /runs/{run_id}/events` | Timeline events | `?after_seq=0&limit=100` | `200 {items:[RunEvent], next_after_seq}` | 404 |
| `GET /runs/{run_id}/stream` | Server-Sent Events for live progress | `Accept: text/event-stream`; optional `Last-Event-ID` | `text/event-stream` events `run.status`, `job.status`, `progress`, `event`, `done` | 404 |
| `GET /jobs/{job_id}` | Job status (canonical fields: status `queued|running|succeeded|failed|cancelled|dead`, `available_at`, `locked_by`, `lease_expires_at`, `heartbeat_at`, `timeout_seconds`, `attempt`, `max_attempts`, `result_json`, `error_json`) | — | `200 Job` | 404 |

**Create-run options:**
- `mode="profile_only"`: enqueues `profile_dataset` for each input version only; run completes when profiles exist (no plan).
- `mode="clean"`: requires a validated structured `objective` (measures, dimensions, filters, requested outputs; from the form or a limited predefined natural-language template) and 1–10 `active` input versions; enqueues `profile_dataset` (if missing/stale) → `detect_issues` → `match_schemas` → `build_plan` (pipeline ordering handled by orchestrator as jobs finish). Unsupported or ambiguous items are stored in `objective_json.unsupported`/`ambiguities` and surfaced to the user rather than guessed. Free-form objective text is not parsed by an LLM in Phase 1.
- `options.dataset_roles` assigns source/reference roles; cross-file execution is Phase 2.
- `options.auto_approve_low_risk` and `options.use_llm` are **not accepted in Phase 1** (auto-approval and real LLM providers are later-phase features; unknown fields rejected 422).

**SSE event format:**
```text
id: 42
event: job.status
data: {"job_id":"...","kind":"detect_issues","status":"running","progress_pct":35}
```

---

## 8. Issues and relationships

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `GET /runs/{run_id}/issues` | List issues with filters | `?dataset_id=&issue_type=&severity=&status=&column=&limit&offset` | `200 {items:[IssueSummary], total, facets:{by_type, by_severity}, limit, offset}` | 404 |
| `GET /issues/{issue_id}` | Issue detail | — | `200 Issue` | 404 |
| `GET /issues/{issue_id}/affected-rows` | Affected row ids/values | `?limit=50&offset=0` | `200 {items:[{row_id, values}], total}` | 404 |
| `PATCH /issues/{issue_id}` | Triage status | `{status:"dismissed"|"unresolved"|"in_review", note?}` | `200 Issue` | 404, 422 |
| `GET /runs/{run_id}/relationships` | Schema mapping candidates (Phase 1: basic matcher candidates) | `?decision=&relation_type=&left_dataset_id=&right_dataset_id=` | `200 {items:[Relationship],...}` | 404 |
| `POST /relationships/{relationship_id}/decision` | Confirm/reject/edit a mapping (relationship-level decision, separate from plan-operation approval; precondition for Phase 2 cross-file operations) | `{decision:"approve"|"reject"|"edit", relation_type?, note?}` (`approve` = confirmed) | `200 Relationship` | 404, 409 `resource.already_decided` (re-decision allowed only via explicit `override=true` with audit) |

*(Phase 1 returns basic name/type/value-overlap candidates from the basic matcher; if not enabled in a cut, list endpoints return an empty list. Full weighted matcher/relationship review UI is Phase 2. Decision endpoints do not approve any plan operation.)*

---

## 9. Recommendations, plan and approvals

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `GET /runs/{run_id}/recommendations` | List recommendations | `?status=&issue_id=&operation_type=&limit&offset` | `200 {items:[Recommendation],...}` | 404 |
| `GET /recommendations/{recommendation_id}` | Detail | — | `200 Recommendation` | 404 |
| `PATCH /recommendations/{recommendation_id}` | Triage recommendation | `{status:"rejected"|"deferred"|"proposed"}` | `200 Recommendation` | 404, 422 |
| `GET /runs/{run_id}/plan` | Latest plan + operations | — | `200 {plan: Plan, operations: [PlanOperation]}` | 404, 409 `plan.not_ready` |
| `GET /plans/{plan_id}` | Plan by id | — | `200 {plan, operations}` | 404 |
| `POST /runs/{run_id}/plan/operations` | Add an operation to the current draft plan (from a recommendation or manual) | `{recommendation_id}` **or** `{operation_type, target, parameters, rationale?}` | `201 PlanOperation` (plan auto-created as new version if absent; selecting an existing recommendation is idempotent) | 404, 409 `plan.locked` (plan executed/superseded), 422 `validation.failed` (unknown op, bad params, column missing), 422 `policy.operation_not_allowed` |
| `PATCH /plan-operations/{op_id}` | Edit params/target/sequence | `{parameters?, target?, sequence?, rationale?}` | `200 PlanOperation` (state resets to `pending`; requires approval again; `approvals` history preserved) | 404, 409 `operation.not_editable` (already executed/plan locked), 422 |
| `DELETE /plan-operations/{op_id}` | Remove pending operation | — | `204` | 404, 409 `operation.not_editable` |
| `POST /plan-operations/{op_id}/preview` | Dry-run preview (no writes) | `{parameters?, target?}` (optional overrides to preview unsaved edits) | `200 {valid:bool, errors:[], warnings:[], estimate:{rows_affected, cells_affected, rows_removed}, samples:[{row_id, column, before, after}], preconditions:[{check, ok, detail}]}` | 404, 409, 422 |
| `POST /plan-operations/{op_id}/decision` | Approve/reject/defer | `{decision:"approve"|"reject"|"defer", comment?}` | `200 PlanOperation` + updated plan status | 404, 409 `state.invalid_transition` (plan no longer editable), 422 |
| `POST /plans/{plan_id}/bulk-decisions` | Bulk approve/reject explicitly selected operations (human review-all; no auto-approval) | `{operation_ids:[...], decision:"approve"|"reject", comment?}` | `200 {updated:[PlanOperation], skipped:[{id, reason}]}` | 404, 409, 422 |
| `POST /runs/{run_id}/execute` | Execute explicitly selected approved operations | `{plan_id, operation_ids:[...]}` (**explicit operation_ids required**; server verifies all selected are `approved`, plan has ≥1 approved and no `pending` ops; rejected/deferred ops excluded and recorded) | `202 {execution_id, job_id}` | 404, 409 `plan.no_approved_operations`, 409 `plan.pending_approvals`, 409 `plan.operation_not_approved`, 409 `state.invalid_transition`, 422 |

**Plan status computation (server-side):**
- `draft`: no operations.
- `awaiting_approval`: no operation approved and at least one operation still `pending`.
- `partially_approved`: at least one operation approved and at least one still `pending` (other operations may be rejected/deferred/approved).
- `approved`: at least one operation approved and **no operation `pending`** (rejected/deferred operations remain recorded and are excluded from execution).
- `rejected`: no operation approved and no operation pending (all rejected/deferred; not executable).
- `superseded`: replaced by a replan/revision.
- `executed`: after a successful execution.

**Semantics of operation states:** `pending` = awaits a human decision; `approved` = approved for possible execution (still requires selection in the execute request); `rejected` = excluded and recorded; `deferred` = excluded from current execution and recorded, may be revisited for a later plan revision; `superseded` = replaced. Editing parameters/target/sequence resets that operation to `pending` and recomputes plan status. Execution is allowed only when the plan has ≥1 approved operation, no `pending` operations, and every id in the request's `operation_ids` is `approved`; the server re-checks at request time and inside the executor.

**Editing rules:** a parameter edit always resets `approval_state` to `pending` (a modified operation is a new operation for approval purposes, even though the plan keeps the same row id and the `approvals` table keeps history). There is **no auto-approval in Phase 1**; `auto_approve`/`auto_approved` are reserved later-phase values never produced or accepted by the server. Every approval is an explicit human decision recorded in `approvals` with a non-null reviewer.

---

## 10. Executions, validation and comparison

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `GET /runs/{run_id}/executions` | Execution list | — | `200 {items:[Execution],...}` | 404 |
| `GET /executions/{execution_id}` | Execution detail | — | `200 Execution` | 404 |
| `GET /executions/{execution_id}/operations` | Per-operation logs | — | `200 {items:[TransformationLog],...}` | 404 |
| `GET /executions/{execution_id}/changes` | Cell/row change viewer | `?operation_id=&dataset_id=&limit=50&offset=0` | `200 {items:[{row_id, column, before, after, change_type, operation_id}], total, sampled:bool}` | 404 |
| `GET /runs/{run_id}/validation` | Latest validation report (+checks) | `?include_checks=true` | `200 ValidationReport` | 404, 409 `validation.not_ready` |
| `GET /validation-reports/{report_id}` | Specific report | `?include_checks=true` | `200 ValidationReport` | 404 |
| `GET /runs/{run_id}/comparison` | Before/after quality and diff summary | `?dataset_id=` | `200 {before: QualitySnapshot, after: QualitySnapshot, deltas:{...}, rows_added, rows_removed, cells_changed, unresolved_issues:[IssueSummary], per_operation:[{operation_id, operation_type, rows_affected, cells_changed}]}` | 404, 409 |
| `POST /datasets/{dataset_id}/rollback` | Restore earlier active version as current | `{version_id}` | `200 DatasetDetail` | 404, 409 |

**Execution rules enforced server-side:** plan must belong to the run and not be locked; plan has ≥1 approved operation and no `pending` operations; every id in the explicit `operation_ids` selection is `approved` (relation decisions are separate and only checked for Phase 2 cross-file preconditions); no `auto_approved` state is accepted or produced in Phase 1; input version ids are snapshotted at execution start; only one active execution per run at a time (409 otherwise); rejected/deferred operations are excluded and recorded. Execution writes candidate version(s) as `pending_validation`; an independent validation job must pass before the atomic activation switch; `execute_plan` jobs have `max_attempts=1` and are never auto-retried.

---

## 11. Reports, artifacts and downloads

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `POST /runs/{run_id}/reports` | Generate report/export artifacts | `{formats:["html","json"], exports:["csv","xlsx","recipe_json","recipe_python"], dataset_ids?:[...]}` | `202 {job_id}` | 404, 409 `state.invalid_transition` (run not completed/needs_attention) , 409 `export.blocked_by_validation` (for cleaned-data exports when latest validation has blocking failures), 422 |
| `GET /runs/{run_id}/artifacts` | List run artifacts | `?kind=` | `200 {items:[Artifact],...}` | 404 |
| `GET /projects/{project_id}/artifacts` | List project artifacts | `?kind=&dataset_id=&limit&offset` | `200 {items:[Artifact],...}` | 404 |
| `GET /artifacts/{artifact_id}` | Artifact metadata | — | `200 Artifact` | 404 |
| `GET /artifacts/{artifact_id}/download` | Stream/download file | — | `200`/`206` stream, `Content-Disposition: attachment; filename="..."`, `X-Content-SHA256`, `Content-Length`, `ETag` | 404, 409 `export.blocked_by_validation` (re-checked at download time for cleaned-data kinds), 410 `artifact.expired` |
| `GET /runs/{run_id}/reports/latest` | Convenience view of latest report JSON | — | `200 ReportJSON` (or 404) | 404 |

**Download rules:** cleaned-data/recipe exports are generated and downloadable **only when their backing dataset version is `active`** (i.e., candidate moved `pending_validation → active` only after independent validation passed; previous active becomes `superseded`; `pending_validation`/`rejected_validation`/`failed` versions are never exportable). Reports/validation JSON are downloadable for inspection; audit-bundle contains JSON logs, report, and checksums (no raw cell values beyond what the report already shows).

---

## 12. Structured rules (data dictionary / business rules)

| Method & route | Purpose | Request | Response | Key errors |
|---|---|---|---|---|
| `GET /projects/{project_id}/rules` | List rules | `?rule_type=&is_active=` | `200 {items:[Rule],...}` | 404 |
| `POST /projects/{project_id}/rules` | Create rule | `{name, rule_type, description?, definition, applies_to?, source_citation?}` | `201 Rule` | 404, 422 `validation.failed` (definition shape per rule_type) |
| `GET /rules/{rule_id}` | Get rule | — | `200 Rule` | 404 |
| `PATCH /rules/{rule_id}` | New version of a rule | `{name?, description?, definition?, applies_to?, source_citation?}` | `200 Rule` (new row, old `is_active=false`) | 404, 422 |
| `DELETE /rules/{rule_id}` | Deactivate rule | — | `204` | 404 |

Rule `definition` shapes (validated per `rule_type`):
- `value_dictionary`: `{values:[{canonical:"Completed", aliases:["complete","comp"]}], case_sensitive:false}`
- `range_constraint`: `{column_selector?, min?, max?, min_exclusive?, max_exclusive?, allow_null:true}`
- `business_rule`: `{kind:"unit_conversion"|"derived_metric"|"cross_field", ...params}` (executable only through registered operations/checks)
- `quality_policy`: `{require_unique?:bool, not_null?:[columns], severity_on_violation?}`
- `column_definition`: `{column, description, expected_type?, semantic_type?, unit?}`

---

## 13. Phase 2/3 endpoints (reserved, contract sketched)

| Method & route | Purpose | Phase |
|---|---|---|
| `GET/POST /projects/{project_id}/recipes` · `GET /recipes/{id}` · `POST /recipes/{id}/apply {run_id, version_bindings}` | Reusable approved plans | 2 |
| `GET /runs/{run_id}/entity-clusters` · `POST /entity-clusters/{id}/decision {approve|reject, canonical_row?}` | Entity resolution review | 2 |
| `GET /projects/{project_id}/members` · `POST /projects/{project_id}/members` · `DELETE /projects/{project_id}/members/{user_id}` | Sharing | 2 |
| `POST /projects/{project_id}/knowledge/documents` (multipart) · `GET` · `DELETE /knowledge/documents/{id}` | RAG corpus | 3 |
| `POST /runs/{run_id}/knowledge/search {query}` | Retrieval debug + citation preview | 3 |
| `GET/POST /projects/{project_id}/connectors` | MCP connector registry | 4 |

## 14. Endpoint → permission matrix (MVP)

| Resource | Owner (single-user MVP) | Member editor (Phase 2) | Member viewer (Phase 2) | Unauthenticated |
|---|---|---|---|---|
| Projects CRUD | ✅ | ✅ except delete/purge | read | ❌ |
| Files upload/import/delete | ✅ | ✅ | ❌ | ❌ |
| Datasets read/preview/profile | ✅ | ✅ | ✅ | ❌ |
| Create run/plan edits/decisions/execute | ✅ | ✅ | ❌ | ❌ |
| Approvals | ✅ | ✅ | ❌ | ❌ |
| Artifacts download | ✅ | ✅ | ✅ | ❌ |
| Rules manage | ✅ | ✅ | read | ❌ |
| Audit logs | ✅ | read | ❌ | ❌ |

## 15. OpenAPI and client-generation notes

- FastAPI routers group tags (`auth`, `projects`, `files`, `datasets`, `runs`, `issues`, `planning`, `execution`, `validation`, `reports`, `rules`, `system`).
- `openapi-typescript` generates `frontend/src/types/api.d.ts` in CI; a contract test fails if the generated file differs from the committed one.
- Every mutating endpoint requires an audit-log entry (service-level decorator/helper) and returns `request_id` in error bodies for support.
- SSE keeps `GET /runs/{run_id}` polling fully supported (graceful fallback behind proxies).
