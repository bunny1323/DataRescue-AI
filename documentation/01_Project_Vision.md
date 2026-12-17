# 01 — Project Vision

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Planning only. No application code exists. This document describes what will be built and why.
> **Related:** [MASTER_PROJECT_BLUEPRINT.md](./MASTER_PROJECT_BLUEPRINT.md) · [02_Existing_Solutions_and_Research.md](./02_Existing_Solutions_and_Research.md) · [14_Technical_Decisions.md](./14_Technical_Decisions.md)

---

## 1. Executive summary

DataRescue AI is a full-stack, human-supervised **data preparation and repair platform** for messy, heterogeneous tabular files (CSV and Excel). A user creates a project, uploads several related files, states what they are trying to achieve in plain language, and receives:

1. an understandable **profile** of every dataset,
2. a register of **detected data-quality issues** with evidence,
3. **candidate links** between files (column mapping candidates and join keys),
4. **recommended repairs** with reasons, evidence labels and risk levels,
5. an explicit **approval step** where the user can approve, reject, edit, defer or preview operations,
6. **safe execution** of only the approved, typed transformations on a working copy,
7. **independent validation** (including regression guards that detect cleaning that made the data worse),
8. downloadable **cleaned datasets, reports, transformation log and reproducible recipe**.

The product is deliberately **not** a chatbot that writes Python. The language model (optional, disabled by default) assists only with semantic interpretation and explanation. Profiling, detection, execution and validation are deterministic code. The original uploaded file is never modified.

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
| P4 | **Human authority** | No destructive or ambiguous change runs without explicit approval. The default policy is "review every operation". Low-risk auto-approval is opt-in only. |
| P5 | **Determinism first, LLM selectively** | Profiling, detection, execution and validation never depend on an LLM. The product works fully with no LLM configured. |
| P6 | **No arbitrary code execution** | Plans are typed JSON over a fixed operation registry. LLM output can never contain executable code, SQL, shell or file paths that get executed. |
| P7 | **Validation is independent** | The validator re-checks the output version against invariants and the user's task, not just "did the ops run". Critical failures block export. |
| P8 | **Explainable confidence** | We publish *evidence labels* (`rule_confirmed`, `strong_evidence`, `candidate`, `speculative`) and raw scores. We do not present uncalibrated scores as probabilities. |
| P9 | **Reversible by version** | Rollback switches the project to a previously stored version; we never try to invert a lossy transformation. |
| P10 | **No silent loss** | Removed rows, merged records, capped values and unresolved conflicts remain visible in logs, change sets and reports. |

*Contradiction resolved:* the project title uses "Autonomous", while P4 and the proposal demand human approval. **Resolution:** autonomy is *bounded* — the system autonomously performs analysis, proposes plans and (only under explicit opt-in policy) executes low-risk, reversible rule-confirmed operations. It never autonomously deletes, merges entities, imputes identifiers or resolves ambiguity. See [14_Technical_Decisions.md](./14_Technical_Decisions.md) (ADR-015).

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
| O3 | Multi-file and multi-schema understanding | Multiple files/sheets per project; per-file profiles; schema summaries | 09 §2–3 |
| O4 | Relationship discovery | Schema-matching scorer (names, types, values, patterns, statistics, optional embeddings/LLM) producing candidate mappings and join keys | 09 §4 |
| O5 | Automated inconsistency detection | Deterministic rules, statistics, ML outlier screening, cross-file checks | 09 §3 |
| O6 | Context-aware recommendations | Recommendation engine mapping issues + evidence + rules to candidate operations with risk and rationale | 09 §6, [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md) |
| O7 | Human-in-the-loop approval | Approval centre, previews, edit/defer/reject, bulk decisions | 07, 08, 09 §7 |
| O8 | Safe, traceable execution | Typed operation registry, allowlist, versioned outputs, change sets, logs | 09 §8, 10 |
| O9 | Post-cleaning validation | Independent invariant checks, regression guards, task-level checks, export gating | 09 §9 |
| O10 | Explainable results & downloads | HTML/JSON reports, before/after comparisons, CSV/XLSX exports, recipe | 09 §10, 08 |

---

## 7. Capability map (A–J)

Detailed design of each capability lives in **09_Data_Processing_Workflow.md** (processing) and the linked documents.

| Capability | Summary | Detailed in |
|---|---|---|
| **A. Data ingestion** | CSV/TSV/XLSX upload, signature validation, encoding/delimiter detection, sheet selection, immutable storage, limits | 09 §2 |
| **B. Data profiling** | Shape, types, missingness, cardinality, distributions, patterns, candidate keys, correlations, quality snapshot | 09 §3 |
| **C. Data quality detection** | 14-type issue taxonomy with deterministic/statistical/ML/LLM-assisted detectors and stated limitations | 09 §3–4 |
| **D. Schema matching** | Feature-based explainable scorer, relationship types, confidence labels, human confirmation | 09 §4 |
| **E. Entity resolution** | Normalisation, blocking, pairwise comparison, scoring options, clustering, false-match prevention | 09 §5 |
| **F. Cleaning recommendations** | Decision policy (leave / flag / replace / ask / reject), operation registry, risk & evidence grading | 09 §6 |
| **G. Human-in-the-loop** | Review, preview (dry-run), approve/reject/defer/edit, bulk decisions, rollback-by-version | 05, 07, 08, 09 §7 |
| **H. Cleaning execution** | Allowlisted operations on working copies, transactional publish, change-set capture | 09 §8 |
| **I. Validation** | Schema, integrity, transformation postconditions, regression guards, task-level aggregate checks | 09 §9 |
| **J. Reporting** | Quality report, before/after comparison, operation history, validation results, cleaned data, recipe export | 09 §10, 08 |

---

## 8. Scope

### 8.1 In scope — MVP (mini project, Phase 1)

- Single-user local-first deployment (multi-user accounts with email/password and project ownership enforced; single-tenant demo mode optional).
- Project CRUD; multi-file upload; **CSV/TSV and XLSX**; sheet selection.
- Profiling for every imported dataset version; profile dashboard.
- Issue detection: missing values, exact duplicate rows, type/format inconsistencies, ambiguous dates, outlier flags, representation inconsistencies, invalid categories against simple rules, schema violations (header irregularities).
- Basic schema candidates across files (MVP: name/type/value-overlap heuristic) with human confirmation (limited).
- Deterministic recommendation engine for the MVP operation set (rename, normalize text, normalize missing tokens, standardize date, cast type, map category, fill missing, flag values, deduplicate exact, handle outlier flag, concat/align schemas).
- Approval centre with previews, approve/reject/defer/edit.
- Execution on working copies creating new versions; rollback by version.
- Validation engine with blocking checks and before/after quality comparison.
- Reports/exports: HTML + JSON report, cleaned CSV/XLSX, change log, recipe JSON.
- Test suite and evaluation harness on a synthetic corruption benchmark bundle.
- Optional LLM adapter (objective → structured plan suggestion) behind a feature flag; product remains fully functional without it.

### 8.2 Deferred — Phase 2 (advanced data intelligence)

Near-duplicate detection, entity resolution with blocking/scoring/clusters and merge plans, full schema-matching scorer with value-overlap and distribution features, multi-file union/join plans, context-aware recommendations using the structured rule store, recipe reuse, richer reporting.

### 8.3 Deferred — Phase 3 onward (AI/agentic, RAG, MCP)

LLM planner over typed operations, semantic schema matching signals, RAG over project knowledge, agentic orchestration (only if justified), MCP connectors (read-only sources, export destinations), production deployment (PostgreSQL, object storage, Redis queue), monitoring.

### 8.4 Explicit non-goals

- Executing user-uploaded macros, scripts or arbitrary SQL/Python from users or LLMs.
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
| FR-04 | Detect issues in the taxonomy with evidence and affected-row references | Golden fixtures per issue type |
| FR-05 | Suggest candidate column mappings and join relationships across files with evidence | Unit tests on feature scorer; evaluation bundle |
| FR-06 | Accept a plain-language objective; produce a structured task/objective record; optional LLM parsing; deterministic default | Schema validation tests; no-LLM fallback test |
| FR-07 | Support structured business rules/data dictionary entries and cite them in recommendations (MVP: structured store, not RAG) | Tests that evidence IDs appear on plan ops |
| FR-08 | Present proposed operations with scope, evidence, rationale, confidence label, risk, expected row/cell impact, dry-run preview | API + UI tests |
| FR-09 | Allow approve, reject, edit parameters, defer; enforce approval server-side | Auth/state tests: unapproved ops cannot execute |
| FR-10 | Execute only allowlisted operations against a working copy; produce a new dataset version | Executor tests; original checksum unchanged |
| FR-11 | Run independent post-checks; block cleaned-data export on blocking failures | Validation tests incl. regression-guard cases |
| FR-12 | Export cleaned dataset, report (HTML/JSON), transformation log and recipe | Export tests; CSV formula-injection tests |
| FR-13 | Maintain dataset versions; restore earlier version | Version/rollback tests |
| FR-14 | Record run status, timestamps, decisions, detector/operation/LLM versions, artifact links | Audit-log tests |

### 9.2 Non-functional requirements (measurable targets)

| Area | Requirement | MVP target |
|---|---|---|
| Safety | Original upload checksum unchanged after any run | 100% (enforced by design + test) |
| Safety | Zero execution of non-registry operations or generated code | 100% (architecture guarantee + test) |
| Reliability | A failed job never leaves a partially published version | Atomic publish via temp file + rename |
| Performance | Profile a 100k-row × 30-column CSV | ≤ 30 s on a developer laptop (to be measured; tuning allowed) |
| Performance | Dry-run preview of one operation on 100k rows | ≤ 5 s p95 (to be measured) |
| Limits | Upload ≤ 50 MB/file; ≤ 250,000 rows/sheet; ≤ 50 columns; ≤ 20 sheets | Configurable server limits; clear 4xx errors |
| Explainability | 100% of executed operations have evidence + rationale + approval record | DB constraint + report check |
| Reproducibility | Same input version + same plan + same params ⇒ identical output checksum | Determinism test (fixed seeds) |
| Privacy | No raw cell values sent to any external model unless user opts in per project | Payload inspector + tests |
| Security | Every resource access scoped to project membership | Negative authorization tests |
| Usability | Non-expert can explain each proposed change from the UI text alone | Small usability check (n ≥ 5) |
| Cost | Full MVP workflow works with zero LLM cost | CI run with LLM provider disabled |

---

## 10. Success criteria

**Product success (MVP demo).** A user can upload two sales files and a customer master containing renamed columns, mixed date formats, exact duplicate transactions, missing emails, repeated customers and an extreme amount; the system presents understandable issues and recommendations; the user approves a subset; the system executes only those, validates the result, blocks nothing spuriously, and provides cleaned files plus a report and log showing exactly what changed — with the originals intact.

**Research success.** Measured on the evaluation suite defined in [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md):

- detection precision/recall/F1 per issue type against ground truth,
- **false-repair rate** on valid cells (primary safety metric),
- schema-matching and entity-resolution precision/recall/F1 where applicable,
- task-answer correctness of the requested aggregates versus ground truth,
- integrity pass rate and transformation success rate,
- runtime, peak memory, LLM calls/tokens/cost,
- human approval rate and review effort.

No accuracy or time-saving claim may be made until measured.

---

## 11. Glossary

| Term | Meaning in this project |
|---|---|
| **Source file** | Immutable uploaded file (bytes + checksum + metadata). |
| **Dataset** | A logical table: one imported sheet of a source file, or a derived/merged table. Stable identity across versions. |
| **Dataset version** | Immutable snapshot of a dataset's rows and columns (stored as Parquet). Versions form a tree/DAG via `parent_version_id`. |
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
- Papers from 2026 were verified by title/venue/abstract via web search and arXiv/DOI pages on 17 Dec 2026, but full texts were not read during planning. Re-read before citing specific claims in a thesis.
- Library licences and activity were checked via the GitHub API on 17 Dec 2026 (see [02](./02_Existing_Solutions_and_Research.md) §9). Exact version pins must be chosen at implementation start.
- Performance targets are planning targets, not measured results.
