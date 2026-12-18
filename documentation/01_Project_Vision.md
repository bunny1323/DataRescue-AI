# 01 — Project Vision

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Planning only. No application code exists. This document describes what will be built and why.
> **Related:** [MASTER_PROJECT_BLUEPRINT.md](./MASTER_PROJECT_BLUEPRINT.md) · [02_Existing_Solutions_and_Research.md](./02_Existing_Solutions_and_Research.md) · [14_Technical_Decisions.md](./14_Technical_Decisions.md)

---

## 1. Executive summary

DataRescue AI is a full-stack, human-supervised **data preparation and repair platform** for messy, heterogeneous tabular files (CSV and Excel). A user creates a project, uploads several related files, builds a structured analysis objective (with optional limited predefined natural-language templates in Phase 1), and receives:

1. an understandable **profile** of every dataset,
2. a register of **detected data-quality issues** with evidence,
3. **candidate links** between files (Phase 1: basic column-mapping/join-key candidates with human confirmation; Phase 2: full schema-matching scorer and cross-file execution),
4. **recommended repairs** with reasons, evidence labels and risk levels,
5. an explicit **approval step** where the user approves, rejects, edits, defers or previews operations (review-all in Phase 1; no operation executes without approval),
6. **safe execution** of only the approved, typed transformations on a working copy (Phase 1 applies single-dataset operations per file; full cross-file `align_and_concat`/`join_lookup` integration is Phase 2),
7. **independent validation** of a candidate version before it becomes active (including runtime regression guards that detect cleaning that made the data worse), with blocking failures preventing publication/exports,
8. downloadable **cleaned datasets, reports, transformation log and reproducible recipe** from the active, validated version.

The product is deliberately **not** a chatbot that writes Python. The optional language model (Phase 3, disabled by default) assists only with bounded semantic interpretation and explanation; **no raw cell values or sample rows are ever sent to any external or local LLM**. Profiling, detection, execution and validation are deterministic code. The original uploaded file is never modified.

This document defines the vision, users, scope, principles, requirements and success criteria. It is the layering root for every other document.

---

## 2. Problem statement

Organisations receive tabular data from multiple departments, vendors, exports and operational systems. Those files are rarely consistent with each other:

| Real-world symptom | Why it is hard to fix by hand |
|---|---|
| Missing values, sentinel tokens (`NA`, `?`, `-999`), blank strings | Imputation can invent facts; identifiers must never be imputed |
| Exact and near-duplicate rows / entities | A repeated name is not necessarily the same person; refunds and reversals are legitimate "negative" rows |
| Inconsistent column names and schemas across files (`customer_id` vs `client_code`) | Name similarity is not semantic proof; homonyms and unit differences exist |
| Mixed date formats (`03/04/2026` is ambiguous), currencies, units | Wrong normalisation silently changes totals and analysis |
| Type inconsistencies (`"1,200"`, `"12%"`, `"$4.50"` in "numeric" columns) | Blind coercion loses data; errors must be preserved and flagged |
| Outliers and anomalies | Unusual values may be genuine; flagging is not the same as repairing |
| Invalid categories / typos (`Bangalore`, `bengaluru`, `BLR`) | Canonical domains are domain knowledge not present in the file |
| Conflicting records across sources | Resolution needs a policy and an audit trail |
| Referential integrity violations between files | Joining after "cleanup" can silently drop or duplicate rows |

Traditional workflows — manual spreadsheet inspection, ad-hoc Pandas scripts, or hand-written rules in a validation library — require repeated expert effort, are hard to reproduce, and give weak protection against **harmful cleaning** (modifying valid values, losing rows, changing analytical results).

**The core problem:** analysts need an accessible system that understands heterogeneous related datasets, recommends repairs with evidence, executes only what the user approves, and proves that the output is at least as trustworthy as the input for the intended analysis.

---

## 3. Product vision and mission

**Vision.** Make reliable, auditable data preparation accessible to analysts and students without requiring them to write or debug cleaning scripts.

**Mission.** Given uploaded CSV/XLSX files and a plain-language objective, DataRescue AI profiles, detects, explains and proposes; the human decides; the engine executes allowlisted transformations on a copy; an independent validator proves what changed and blocks unsafe exports.

**Positioning statement (defensible).**

> DataRescue AI is a human-supervised data preparation workspace that integrates cross-file schema alignment, conservative evidence-graded repair recommendations, risk-based approval, typed deterministic execution and validation (including regression guards and task-level correctness checks) for CSV/Excel workflows. Its contribution is the designed, evaluated *interaction* between these controls — not the invention of any single cleaning technique.

We explicitly do **not** claim that automated or LLM-assisted cleaning is new (see [02_Existing_Solutions_and_Research.md](./02_Existing_Solutions_and_Research.md) for verified prior work such as CleanAgent, RetClean, Cocoon, AutoDCWorkflow, TR-Agent, UniClean, TabClean, OpenRefine and enterprise data-observability platforms).

---

## 4. Non-negotiable product principles

| # | Principle | Operational meaning |
|---|---|---|
| P1 | **Originals are immutable** | Uploaded files are stored content-addressed, never rewritten. Every output is a new dataset version with a parent pointer and checksum. |
| P2 | **Detection ≠ repair** | The system may detect an issue without being authorised to change it. Detection and repair are separate stages with separate records. |
| P3 | **Evidence before action** | Every recommendation records detector, evidence values, scope (rows/cells), rationale and a confidence *label*. |
| P4 | **Human authority** | No destructive or ambiguous change runs without explicit approval. The Phase 1 policy is **review-all**: every plan operation requires a human decision. Auto-approval is not honored or exposed in Phase 1; it is reserved for a later phase only after labelled/calibration evaluation shows it is safe. |
| P5 | **Determinism first, LLM selectively** | Profiling, detection, execution and validation never depend on an LLM. The product works fully with no LLM configured; Phase 1 objective capture uses a structured form plus limited predefined templates. |
| P6 | **No arbitrary code execution** | Plans are typed JSON over a fixed operation registry. LLM output can never contain executable code, SQL, shell or file paths that get executed. |
| P7 | **Validation is independent** | The validator re-checks the candidate output version against invariants and the user's task, not just "did the ops run". Only a version that passes validation becomes active; critical failures reject the candidate and block publication/exports. |
| P8 | **Explainable confidence** | We publish five ordinal *evidence labels* (`rule_confirmed`, `strong_evidence`, `candidate`, `speculative`, `unknown`) and, where applicable, raw internal scores. We do not present uncalibrated scores as probabilities. |
| P9 | **Reversible by version** | Rollback switches the project to a previously stored version; we never try to invert a lossy transformation. |
| P10 | **No silent loss** | Removed rows, merged records, capped values and unresolved conflicts remain visible in logs, change sets and reports. |
| P11 | **Value-free AI by construction** | No raw cell values, sample rows or free-text cell content are sent to any LLM (external or local). Context cards contain only schema/aliases, inferred types, aggregate statistics, parse/format patterns, issue counts, relationship evidence and approved structured rules; user-authored objective/rule text is shown in the payload inspector and flagged as possible PII. There is no opt-in raw-value exception in the product. |

*Contradiction resolved:* the project title uses "Autonomous", while P4 and the proposal demand human approval. **Resolution:** autonomy is *bounded* — the system autonomously performs analysis and proposes plans, while **every data mutation in Phase 1 requires explicit human approval (review-all)**. Auto-approval is **not offered in Phase 1** and is reserved for a later phase only after labelled/calibration evaluation; even then it can never apply to deletes, merges, identifier/date imputation, unit conversion or ambiguous-date resolution. See [14_Technical_Decisions.md](./14_Technical_Decisions.md) (ADR-015).

---

## 5. Target users and personas

| Persona | Context | Primary needs | Success looks like |
|---|---|---|---|
| **Analyst "Priya"** (primary) | Receives monthly sales, customer, product and returns exports from different teams | Combine files, fix formats, remove true duplicates, keep conflicts visible, get monthly revenue | Approves a small, understandable plan; gets validated cleaned files and a report in minutes |
| **Researcher / student "Arjun"** (primary) | Public datasets with messy formats, needs reproducible prep for a paper | Document what was changed and why; export a recipe | Report + transformation log + recipe can be attached to a thesis appendix |
| **Ops / small-business owner** (secondary) | Spreadsheets from vendors/clients | Plain-language descriptions, no code | Understands every proposed change without data-engineering knowledge |
| **Instructor / reviewer** (indirect) | Evaluates student work or verifies cleaning | Audit trail, provenance, metrics | Can trace every cell change to an operation and an approval |
| **Platform engineer** (non-target for MVP) | Wants to integrate cleaning into pipelines | APIs, scheduling, monitoring | Deferred to major project (MCP, recipes, monitoring) |

**Not target users for MVP:** enterprise data-platform teams needing streaming, petabyte scale, multi-tenant RBAC, or write-back into production warehouses.

---

## 6. Product objectives

| # | Objective | How the product delivers it | Where specified |
|---|---|---|---|
| O1 | Intelligent dataset understanding | Profiler with inferred logical/semantic types, distributions, patterns, candidate keys, candidate FDs | [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) §3 |
| O2 | Automated data-quality assessment | Detector suite producing an issue register plus a transparent quality snapshot | 09 §3, §6 |
| O3 | Multi-file and multi-schema understanding | Multiple files/sheets per project; per-file profiles; basic cross-file candidates in Phase 1; full alignment/integration in Phase 2 | 09 §2–5 |
| O4 | Relationship discovery | Phase 1: basic column-name normalisation, type compatibility and value-overlap/containment heuristic with human confirmation; Phase 2: full weighted feature scorer + relationship review UI | 09 §5 |
| O5 | Automated inconsistency detection | Phase 1: 8 deterministic/statistical core detectors; Phase 2: remaining 7 taxonomy detectors incl. cross-file checks; ML screening only where evaluated | 09 §3–4 |
| O6 | Context-aware recommendations | Deterministic recommendation engine mapping issues + evidence + structured rules to candidate operations with risk and rationale; all operations require approval in Phase 1 | 09 §6, [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md) |
| O7 | Human-in-the-loop approval | Review-all in Phase 1: approve, reject, edit, defer, preview, bulk decisions; server-side enforcement | 07, 08, 09 §7 |
| O8 | Safe, traceable execution | Typed operation registry, allowlist, per-dataset working copies, candidate versions, change sets, logs; cross-file execution Phase 2 | 09 §8, 10 |
| O9 | Post-cleaning validation | Independent runtime checks (schema, integrity, postconditions, operation-scope/regression guards, deterministic task-execution checks), candidate validation before activation, export gating; offline evaluation metrics computed separately from ground truth | 09 §9, 11 |
| O10 | Explainable results & downloads | HTML/JSON reports, before/after comparisons, CSV/XLSX exports, recipe from the active validated version | 09 §10, 08 |

---

## 7. Capability map (A–J)

Detailed design of each capability lives in **09_Data_Processing_Workflow.md** (processing) and the linked documents.

| Capability | Summary | Detailed in |
|---|---|---|
| **A. Data ingestion** | CSV/TSV/XLSX upload, signature validation, encoding/delimiter detection, sheet selection, immutable storage, limits | 09 §2 |
| **B. Data profiling** | Shape, types, missingness, cardinality, distributions, patterns, candidate keys, correlations, quality snapshot | 09 §3 |
| **C. Data quality detection** | 15-type issue taxonomy: Phase 1 implements 8 well-tested core detectors; Phase 2 adds the remaining 7. LLM-assisted rules are suggestions only (Phase 3) | 09 §3–4 |
| **D. Schema matching** | Phase 1: basic explainable candidates (name normalisation, type compatibility, value overlap/containment on key-like columns) with human confirmation. Phase 2: full weighted feature scorer + review UI | 09 §4 |
| **E. Entity resolution** | Phase 2 only: normalisation, blocking, pairwise comparison, scoring, clustering, false-match prevention | 09 §5 |
| **F. Cleaning recommendations** | Decision policy (leave / flag / replace / ask / reject), operation registry, risk & evidence grading; deterministic in Phase 1 | 09 §6 |
| **G. Human-in-the-loop** | Phase 1 review-all: review, preview (dry-run), approve/reject/defer/edit, bulk decisions, rollback-by-version; no auto-approval | 05, 07, 08, 09 §7 |
| **H. Cleaning execution** | Allowlisted single-dataset operations on working copies, staged candidate version, validation-before-publication, change-set capture; cross-file execution Phase 2 | 09 §8 |
| **I. Validation** | Runtime checks: schema, integrity, transformation postconditions, operation-scope/regression guards, deterministic task-execution checks, provenance. Validation passes before candidate→active switch | 09 §9, 11 |
| **J. Reporting** | Quality report, before/after comparison, operation history, validation results, cleaned data, recipe export (active versions only) | 09 §10, 08 |

---

## 8. Scope

### 8.1 In scope — MVP (mini project, Phase 1)

- Single-user local-first deployment (multi-user accounts with email/password and project ownership enforced; single-tenant demo mode optional).
- Project CRUD; multi-file upload (1–10 files per request); **CSV/TSV and XLSX**; sheet selection and import; BOM/UTF-16LE/BE/UTF-8-sig detection before NUL/binary rejection; CP1252 fallback; deterministic Excel underlying-value conversion with number-format metadata and honest uncached-formula/limitation reporting.
- Profiling for every imported dataset version; profile dashboard; quality snapshot as an informational index.
- Issue detection: **8 core detectors** — `missing_values`, `duplicate_rows`, `type_inconsistency`, `invalid_format`, `ambiguous_date`, `representation_inconsistency`, `outlier` (flag-level statistical/rule screening), `invalid_category` against confirmed structured rules. Remaining 7 taxonomy types are Phase 2.
- Basic schema candidates across files (Phase 1: column-name normalisation, type compatibility, value overlap/containment on key-like columns) with human confirm/reject decisions; full matcher and cross-file execution are Phase 2.
- Structured objective capture (measures, dimensions, filters, requested outputs) via form plus a small set of predefined natural-language templates; validated `Objective` with explicit unsupported/ambiguous handling. Free-form LLM objective parsing is Phase 3.
- Deterministic recommendation engine and decision policy for Phase 1 operations; structured rules store (value dictionaries, range constraints, quality policies, column definitions) cited as evidence.
- **Review-all approval centre** (no auto-approval): previews, approve/reject/defer/edit, bulk decisions, server-side enforcement, plan status and per-operation approvals.
- Phase 1 operations on individual datasets: `rename_column`, `normalize_text`, `normalize_missing_tokens`, `standardize_date`, `cast_type`, `map_category`, `fill_missing` (only `constant`/`dictionary` from confirmed rules; never identifiers/dates), `add_flag_column`, `deduplicate_exact`, `handle_outlier` (flag-only default), `replace_values`. Cross-file operations (`align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`) are Phase 2.
- Execution on working copies writing a **candidate** `pending_validation` version; independent runtime validation passes before the atomic DB switch to `active` (previous active → `superseded`, `datasets.current_version_id` updated). Failed validation marks the candidate `rejected_validation` (infrastructure errors → `failed`), leaves the previous current version untouched, and sets the run `needs_attention`; exports only ever use `active` versions.
- Validation engine with schema, integrity, postconditions, operation-scope/regression guards and deterministic task-expectation checks; blocking failures reject the candidate and block publication/exports. Offline evaluation metrics (false-repair rate, repair precision/recall) are computed separately from ground-truth manifests.
- Reports/exports: HTML + JSON quality report, cleaned CSV/XLSX, change log, validation JSON, recipe JSON + Python text, audit bundle; exports from active versions only.
- Fixed reviewed regex patterns only (no arbitrary user-supplied regex), isolated-subprocess parser/probe timeout (120 s parent-enforced kill), configurable limits pending benchmark validation including worst-case memory.
- **MVP UI subset (~8 route groups):** auth; dashboard/projects; project workspace + upload; dataset overview/profile; run workspace tabs (issues, recommendations, plan approvals, results/validation, history/reports); settings/rules. Other designed screens are deferred (full 15-page design remains a product design reference, not the MVP build target).
- Test suite and evaluation harness on synthetic corruption benchmark D3 and domain bundle D4 using per-dataset tasks executable with Phase 1 operations; optional Raha subset if licence permits.
- LLM adapter interface with `Disabled` and `Mock` providers only; no real provider integration in Phase 1. Product remains fully functional without it.

### 8.2 Deferred — Phase 2 (advanced data intelligence)

Full schema-matching scorer with review UI, relationship decisions feeding cross-file execution; entity resolution with blocking/scoring/clusters and merge plans; cross-file operations (`align_and_concat`, `join_lookup`, `deduplicate_by_key`, `apply_entity_merge`, `convert_unit`, `drop_columns`); remaining 7 detectors (`duplicate_entities`, `unit_inconsistency`, `invalid_range`, `schema_violation`, `referential_integrity`, `record_conflict`, `functional_dependency_violation`); recipes reuse/apply with compatibility checks; richer rules/reports; project roles; calibration/user-study evaluation.

### 8.3 Deferred — Phase 3 onward (AI/agentic, RAG, MCP)

Bounded LLM tasks (objective parsing, plan suggestions, semantic matching signals, rule suggestions, narrative), optional local/hosted provider adapters, RAG over project knowledge with citations, `impute_model`, possible auto-approval policy only after labelled/calibration evaluation, agentic orchestration (only if justified). Phase 4: MCP connectors (read-only sources, controlled export to new destinations), production deployment (PostgreSQL, object storage, Redis queue, multi-worker), monitoring and governance.

### 8.4 Explicit non-goals

- Executing user-uploaded macros, scripts or arbitrary SQL/Python from users or LLMs.
- Sending raw cell values, sample rows or free-text cells to any LLM (external or local), under any opt-in setting.
- Auto-approving operations in Phase 1; auto-approval is reserved and not honored until enabled in a later phase after evidence.
- Full cross-file analytical integration in Phase 1 (Phase 2); claiming multi-file task-answer correctness from Phase 1 per-dataset evaluations.
- Streaming / enterprise-scale (100M+ rows) processing; real-time ingestion.
- Writing back to source systems in the MVP.
- Automatic correction of unknown domain facts; automatic deletion of suspicious rows.
- Being a general BI tool or a notebook environment.
- Claiming regulatory compliance (GDPR/HIPAA) — the system provides mechanisms (isolation, deletion, audit); compliance is a deployment property.

---

## 9. Requirements

### 9.1 Functional requirements

| ID | Requirement | Verification |
|---|---|---|
| FR-01 | Create/rename/archive projects; list project resources | API + E2E test |
| FR-02 | Upload multiple CSV/XLSX files; validate type, size, structure; list sheets; import selected sheets | Integration tests with fixtures + malformed files |
| FR-03 | Profile rows/columns, types, nulls, cardinality, distributions, patterns, candidate keys, duplicates | Golden-file profile tests |
| FR-04 | Detect issues in the 15-type taxonomy with evidence and affected-row references; Phase 1 implements 8 core detectors, Phase 2 the remaining 7 | Golden fixtures per issue type; D3 manifest scoring |
| FR-05 | Suggest basic candidate column mappings and join-key relationships across files with evidence (name normalisation, type compatibility, overlap/containment); allow confirm/reject. Full weighted matcher is Phase 2 | Unit tests on basic matcher; D4 mapping fixtures (Phase 1 candidates only) |
| FR-06 | Capture a structured objective (measures, dimensions, filters, requested outputs) through a form and limited predefined natural-language templates; validate into a typed `Objective`; explicitly surface unsupported/ambiguous requests. Free-form LLM parsing is Phase 3 | Schema + objective validation tests; unsupported-text handling; no-LLM fallback test |
| FR-07 | Support structured business rules/data dictionary entries and cite them in recommendations (MVP: structured store, not RAG) | Tests that evidence IDs appear on plan ops |
| FR-08 | Present proposed operations with scope, evidence, rationale, confidence label, risk, expected row/cell impact, dry-run preview | API + UI tests |
| FR-09 | Allow approve, reject, edit parameters, defer; enforce approvals server-side; review-all in Phase 1 (no auto-approval) | Auth/state tests: unapproved ops cannot execute |
| FR-10 | Execute only allowlisted single-dataset operations in Phase 1 against working copies; write candidate version(s) `pending_validation`; pass validation before atomic activation | Executor tests; original checksum unchanged; candidate-activation tests |
| FR-11 | Run independent runtime checks before activation; blocking failures mark candidate `rejected_validation`, leave prior current version unchanged and block cleaned-data export | Validation tests incl. regression-guard cases and export lock |
| FR-12 | Export cleaned dataset, report (HTML/JSON), transformation log, validation JSON and recipe from `active` versions only | Export tests; CSV formula-injection tests; active-only gate tests |
| FR-13 | Maintain dataset versions; activate validated candidates; restore earlier active version | Version lifecycle/rollback tests; crash-reconciliation tests |
| FR-14 | Record run status, timestamps, decisions, detector/operation/LLM versions, artifact links | Audit-log tests |

### 9.2 Non-functional requirements (measurable targets)

| Area | Requirement | MVP target |
|---|---|---|
| Safety | Original upload checksum unchanged after any run | 100% (enforced by design + test) |
| Safety | Zero execution of non-registry operations or generated code | 100% (architecture guarantee + test) |
| Safety | Only `active` validated versions are exportable | Enforced by DB/service checks + tests (candidate `pending_validation` → `active` only on independent pass) |
| Reliability | Crash or failed job never leaves a partially published version; candidate/orphan reconciliation is tested | Atomic temp staging + DB switch; stale `pending_validation` reconciliation; Windows-safe `os.replace` on one volume |
| Performance | Profile a 100k-row × 30-column CSV | ≤ 30 s on a developer laptop **to be measured**; supported-performance claims require benchmark results including worst-case memory, not targets alone |
| Performance | Dry-run preview of one operation on 100k rows | ≤ 5 s p95 **to be measured** |
| Limits | Upload ≤ 50 MB/file; ≤ 250,000 rows/sheet; ≤ 50 columns; ≤ 20 sheets; parse kills after 120 s in isolated subprocess; job timeout 300 s | Configurable server limits, documented as defaults pending benchmarks; clear 4xx/5xx errors |
| Explainability | 100% of executed operations have evidence + rationale + approval record (5 ordinal labels; no auto-approval in Phase 1) | DB constraint + report check |
| Reproducibility | Same input version + same plan + same params ⇒ identical output checksum | Determinism test (fixed seeds) |
| Privacy | No raw cell values, sample rows or free-text cell content sent to any LLM (external or local); value-free context card only; no raw-value opt-in | Payload inspector + allowlist serializer + canary tests (mock and provider capture) |
| Security | Every resource access scoped to project membership; fixed reviewed regex only; isolated parser subprocess; CSV/Excel formula neutralisation | Negative authorization tests, parser timeout tests, injection tests |
| Usability | Non-expert can explain each proposed change from the UI text alone | Small usability check (n ≥ 5; Phase 2) |
| Cost | Full MVP workflow works with zero LLM cost | CI run with LLM provider disabled |

---

## 10. Success criteria

**Product success (MVP demo).** A user can upload two sales files and a customer master containing renamed columns, mixed date formats, exact duplicate transactions, missing emails, repeated customers and an extreme amount; the system presents understandable issues and basic relationship candidates; the user selects a structured objective and approves a subset of proposed per-dataset operations (review-all; no auto-approval); the system executes only those, writes candidate versions, validates them before activation, activates only passing versions, and provides cleaned files plus a report and log showing exactly what changed — with the originals intact. Full cross-file join/concat integration is demonstrated in Phase 2, not claimed for Phase 1.

**Research success (Phase 1 measured per-dataset tasks; Phase 2 cross-file).** Measured on the evaluation suite defined in [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md):

- detection precision/recall/F1 per core issue type against ground truth,
- **offline false-repair rate** on valid cells computed from corruption manifests/ground truth (distinct from runtime regression guards),
- runtime validation harmful-plan block rate and false-block rate,
- deterministic task-answer correctness on Phase 1 per-dataset tasks vs expected aggregates,
- integrity pass rate and transformed-output activation rate,
- runtime, peak memory, job latency; LLM calls/tokens/cost (Phase 3),
- human approval rate and review effort (simulated policy in Phase 1; user study Phase 2).
- schema-matching/ER metrics in Phase 2 only.

No accuracy, supported-performance or time-saving claim may be made until measured by a recorded harness run.

---

## 11. Glossary

| Term | Meaning in this project |
|---|---|
| **Source file** | Immutable uploaded file (bytes + checksum + metadata). |
| **Dataset** | A logical table: one imported sheet of a source file, or a derived/merged table. Stable identity across versions. |
| **Dataset version** | Immutable snapshot of a dataset's rows and columns (stored as Parquet). Versions form a tree/DAG via `parent_version_id`; lifecycle statuses are `pending_validation`, `active`, `superseded`, `rejected_validation`, `failed`. Only `active` versions are exportable. |
| **Run** | One analysis/cleaning session for a project: objective, inputs, issues, plan, execution, validation. |
| **Issue** | A detected data-quality problem with type, severity, evidence and affected-row references. |
| **Recommendation** | A proposed operation addressing one or more issues, with rationale, confidence label and risk. |
| **Plan / Plan operation** | The ordered, user-reviewable set of typed operations to execute; each operation has a state and approval record. |
| **Execution** | One execution of an approved plan creating new dataset version(s). |
| **Change set** | Record of cell/row changes produced by an operation (row id, column, before, after, change type). |
| **Validation report** | The result of independent checks on the output version, including blocking failures and quality comparison. |
| **Recipe** | Reusable record of an approved plan (operation templates + schema signature) for later batches (Phase 2). |
| **Operation registry** | The closed set of typed, parameter-validated transformations the executor understands. |
| **Confidence label** | Evidence grade: `rule_confirmed`, `strong_evidence`, `candidate`, `speculative`, `unknown`. |
| **Risk level** | `low`, `medium`, `high`, `critical` — controls whether approval is mandatory and how it is displayed. |

---

## 12. Assumptions and items to verify

- The repository was empty at planning time; all structure described here is proposed.
- **Relationship confidence and approvals:** relationships have their own decisions (`approve`/confirm, reject, edit) independent of plan-operation approvals. Every plan operation requires human approval in Phase 1.
- Papers from 2026 (and AutoDCWorkflow/TR-Agent/UniClean) were verified by title/venue/abstract via web search and arXiv/DOI pages on 17 Dec 2026, but full texts were not read during planning. Read full texts before citing specific methods/results or making final thesis claims; PVLDB 2025 UniClean and any separate ICDE 2025 UniClean paper must be treated as distinct references until verified, and AutoDCWorkflow benchmark access/licence and Magellan/DeepMatcher pair licences remain unverified.
- Library licences and activity were checked via the GitHub API on 17 Dec 2026 (see [02](./02_Existing_Solutions_and_Research.md) §9). Exact version pins must be chosen at implementation start (Python 3.12+ baseline; application-generated UUIDv4 identifiers).
- Performance and resource limits are planning targets/defaults, not measured results; supported-performance claims require benchmarks including worst-case memory. Windows-specific file handling (`os.replace` same-volume, fsync, closed handles, SQLite WAL/backup, path limits) must be tested on Windows CI before claimed.
