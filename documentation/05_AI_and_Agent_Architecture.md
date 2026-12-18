# 05 — AI and Agent Architecture

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Planning only. Defines where AI/LLM is used, where it is forbidden, and why.
> **Related:** [03_System_Architecture.md](./03_System_Architecture.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) · [10_Security_and_Reliability.md](./10_Security_and_Reliability.md) · [14_Technical_Decisions.md](./14_Technical_Decisions.md)

---

## 1. The question: is an agent architecture genuinely beneficial?

A multi-agent LLM architecture is beneficial when a task has **open-ended, branching decisions** that need semantic judgement and tool use across unknown steps. DataRescue AI's core work has the opposite character: profiling, constraint checking, statistics, deterministic transformations and validation are **closed, mathematical operations** where LLMs are slower, costlier, non-deterministic and error-prone. The only genuinely semantic subtasks are:

1. interpreting an objective into a structured goal (Phase 1 uses a structured objective form plus limited predefined natural-language templates; free-form LLM parsing is Phase 3);
2. proposing semantic matches (column meanings, category aliases, rules) when deterministic evidence is ambiguous;
3. explaining findings in natural language.

Using an LLM for anything else would reduce reliability and make the safety story harder. Therefore the architecture is **hybrid**: a deterministic orchestrator with deterministic workers, and a small number of bounded, optional LLM tasks (five in Phase 3) that produce typed proposals which are validated and never executed directly. **No raw cell values, sample rows or free-text cell content are ever sent to any external or local LLM.**

## 2. Three candidate architectures compared

| Criterion | A. Modular Python pipeline (no LLM) | B. LLM-powered multi-agent system | C. Hybrid: deterministic core + bounded LLM roles (**recommended**) |
|---|---|---|---|
| Reliability | High; deterministic | Low–medium; LLM variability, tool-loop failures | High: LLM failures degrade to deterministic fallback |
| Explainability | High (rules) | Variable; LLM rationales may be post-hoc | High: evidence from code; LLM only narrates/structures |
| Safety | Strong (no generation) | Weak: prompt injection, code/SQL generation, tool misuse | Strong: typed outputs, registry execution, validation |
| Performance | Fast | Slow (multiple calls per run) | Fast by default; LLM calls only when enabled |
| Cost | Zero | High and variable (per-run, per-retry) | Zero by default; budgeted optional calls |
| Task interpretation quality | Limited: structured form + keyword/predefined templates; user selects options | Good | Good: Phase 1 structured form + limited predefined templates; optional Phase 3 LLM objective parser with schema validation |
| Semantic matching (odd column/category names) | Weak | Good | Good with LLM/embeddings as *signals* (Phase 3) |
| Maintainability | High | Low–medium: prompts, graphs, versions | High: small LLM surface (five bounded tasks across 3 areas) |
| Testability | Easy | Hard (non-deterministic paths) | Easy with `MockProvider` and golden tests |
| Fits 12-week B.Tech MVP | Yes | No | Yes (`Disabled`/`Mock` LLM adapter only in MVP; real providers in Phase 3) |

**Recommendation: C.** It satisfies the product objectives (AI-assisted understanding where it matters) while keeping the trust properties (determinism, validation, no arbitrary execution). Architecture A alone would under-deliver on objective "intelligent/context-aware"; B alone is infeasible and unsafe for this team and scope.

## 3. Evaluation of the nine proposed "agents"

Legend: **LLM necessity** = None / Optional / Useful-optional / Not sufficient alone. "Implementation form" is how it will actually exist in the codebase.

### 3.1 Data Profiling Agent → **Profiler (deterministic service)**

| Aspect | Specification |
|---|---|
| Responsibility | Compute a structured profile for a dataset version: shape, inferred types, semantic type hints, missingness, cardinality, distributions, date ranges/formats, duplicate rows, candidate keys, correlations |
| Input | Dataset version Parquet, ingestion metadata (source row mapping), limits/config |
| Output | `profiles` row: `summary_json`, `columns_json`, `correlations_json`, `candidate_keys_json`, profile schema version |
| Internal processing | DuckDB SQL for counts/nulls/distinct/quantiles/top-k; pandas/NumPy for numeric stats and correlations on a sample; regex/parse probes for type/semantic hints |
| Algorithms/models | Deterministic statistics only (no ML) |
| LLM necessary? | **No.** Summarising profiles into prose is a reporting task, not profiling |
| Deterministic preferred? | **Yes, mandatory** |
| Tools | DuckDB, pandas, PyArrow; read-only access to the version Parquet |
| Failure scenarios | Unreadable version blob; single-row/empty column; numeric overflow; DuckDB timeout; non-UTF8 strings |
| Validation requirements | Profile schema validation; row/column counts must equal Parquet metadata; null counts ≤ row count; all sample row ids exist; deterministic snapshot test on fixtures |

Implementation form: job `profile_dataset`. It is not an "agent" and has no LLM dependency.

### 3.2 Data Quality Detection Agent → **Detector Registry (deterministic + statistical; ML optional)**

| Aspect | Specification |
|---|---|
| Responsibility | Run the detector suite over profiles/versions and emit issue records with evidence and affected-row references/samples. Phase 1 implements 8 core detectors of the 15-type taxonomy; Phase 2 adds the remaining 7 |
| Input | Dataset version(s), profile, project rules (`rules` table), parameters |
| Output | `issues` rows (`issue_type`, severity, `detector_id`, `evidence_json`, `affected_count`, sample row ids) |
| Internal processing | One module per issue family; parameterized detectors registered in a registry; results fingerprinted for idempotent re-runs |
| Algorithms/models | Deterministic rules (missing/sentinel, exact dup hash, regex/parse checks, range/domain, FD candidates, referential integrity, conflicts), robust stats (IQR, MAD z-score), scikit-learn Isolation Forest for multivariate outliers (Phase 2), RapidFuzz against canonical category sets |
| LLM necessary? | **No.** An LLM may *suggest candidate rules/aliases* (e.g., "BLR likely means Bengaluru") as a recommendation input in Phase 3, but never flags cells directly |
| Deterministic preferred? | **Yes** for all detectors; statistical/ML detectors are also code-deterministic given a fixed seed |
| Tools | DuckDB SQL, pandas, NumPy, scikit-learn, RapidFuzz; read-only data access; rules store |
| Failure scenarios | False positives on legitimate rare values; sentinel tokens misclassified as null; timeouts on wide tables; candidate FD mining produces spurious dependencies |
| Validation requirements | Golden fixtures per issue type with expected counts; unit tests on thresholds; every issue must carry evidence and sample row ids that exist; detector versions recorded |

### 3.3 Schema Matching Agent → **Matching Service (Phase 1: basic explainable matcher; Phase 2: full weighted scorer; optional Phase 3 embeddings/LLM signals)**

| Aspect | Specification |
|---|---|
| Responsibility | For columns across datasets, produce candidate correspondences and join relationships with evidence and a confidence label |
| Input | Dataset profiles and schemas, basic value-overlap/containment sketches computed locally (Phase 1: normalised names, type compatibility, overlap/containment on key-like columns; Phase 2 adds pattern/distribution features), domain dictionary/rules |
| Output | `relationships` rows: left/right column, relation type (`same_concept`, `join_key`, `alias`), numeric score, `confidence_label` (one of five ordinal labels), `evidence_json` (per-feature values), and a separate relationship `decision` (`candidate`/`approved`/`rejected`/`edited`) |
| Internal processing | Phase 1 basic matcher: label normalisation → type compatibility gate → name similarity → value-overlap/containment heuristic (key-like columns) → threshold bands. Phase 2 full scorer: adds pattern classes, distribution distance and a weighted multi-signal model with evaluation-tuned thresholds; human confirmation required either way |
| Algorithms/models | String similarity (normalised names, token overlap), value-overlap (Jaccard/containment) computed locally; Phase 2 adds TF-IDF n-gram cosine, RapidFuzz token-set, pattern classes, distribution distance (KS/Wasserstein); optional sentence embeddings / LLM semantic suggestion only Phase 3 (feature only, value-free inputs) |
| LLM necessary? | **No** for the core; **useful-optional** in Phase 3 for opaque names/codes where deterministic evidence is weak |
| Deterministic preferred? | **Yes** — explainable features; LLM/embeddings only add a bounded score component |
| Tools | DuckDB (value sketches, joins), pandas; Phase 2 scikit-learn, RapidFuzz; embeddings service (Phase 3) |
| Failure scenarios | Homonyms (two `date` columns); disjoint value domains; key with different formatting/prefixes; false confidence from identical names |
| Validation requirements | Phase 1 unit tests on basic matcher name/type/overlap cases; Phase 2 evaluation on labelled pairs (Valentine subsets + project bundle) for precision/recall; every candidate has evidence breakdown; accepted/rejected mappings recorded as relationship decisions; human confirmation UI; opaque "scores" never displayed as probabilities |

### 3.4 Entity Resolution Agent → **Entity Resolution Service (deterministic/statistical, Phase 2)**

| Aspect | Specification |
|---|---|
| Responsibility | Propose candidate record clusters representing the same real-world entity across/within files |
| Input | Normalised rows, blocking config, attributes (name, email, phone, address, IDs, dates), optional labelled pairs |
| Output | Candidate pair scores + `entity_clusters`/`entity_cluster_members` with status `candidate` |
| Internal processing | Normalisation → blocking (keys/LSH) → pairwise comparators → scoring → zone assignment (no-link / review / strong) → conservative clustering → review queue |
| Algorithms/models | Exact & token blocking; field comparators (exact, Jaro-Winkler, token-set, initial+surname rule, date proximity, phone/email normalised equality); weighted score or Fellegi–Sunter EM (Splink, optional Phase 2); supervised logistic/GBM only if labels exist |
| LLM necessary? | **No.** Optional Phase 3 LLM adjudication for a tiny number of reviewed hard pairs, with evidence shown |
| Deterministic preferred? | **Yes** for scoring; human review for merges |
| Tools | pandas, RapidFuzz, optional Splink on DuckDB; blocking statistics |
| Failure scenarios | Shared family/company phone or email; common names; transitive closure producing wrong clusters; unbalanced data without labels |
| Validation requirements | Pair-level precision/recall on labelled test set; false-merge rate tracked; invariant: no merge on a single weak attribute; conflict rules (e.g., differing DOB blocks) tested; merges never execute without approval |

### 3.5 Cleaning Recommendation Agent → **Recommendation Engine (rules) + optional LLM Planner**

| Aspect | Specification |
|---|---|
| Responsibility | Turn issues + evidence + objective + rules into ranked recommendations; assemble a draft typed plan |
| Input | Issues, relationships, profiles, structured rules, objective record, policy settings |
| Output | `recommendations` rows (operation type, target, params, rationale, confidence label, risk, expected impact); draft `plan` + `plan_operations` |
| Internal processing | (1) Deterministic template recommender maps issue type + parameters → candidate operations + rationale; (2) optional LLM planner receives a **context card** and proposes operation selection/ordering/parameters from the registry only; (3) plan validator checks schema, parameter ranges, column existence, policy rules; (4) merge & dedupe with template proposals |
| Algorithms/models | Deterministic rules/policy; LLM structured generation (Phase 3, optional) |
| LLM necessary? | **Optional.** The MVP ships a complete deterministic recommender; the LLM adds natural-language objective interpretation and non-obvious combinations |
| Deterministic preferred? | **Yes by default**, LLM as a bounded assistant |
| Tools (LLM) | No raw data access; receives context card only; output constrained by JSON schema of registry operations |
| Failure scenarios | LLM invents operation types/columns (blocked by schema + ID validation); proposes risky ops without evidence (blocked by evidence requirement); misreads objective (user still reviews everything); over-long plans (cap ops per plan) |
| Validation requirements | Every LLM proposal validated against Pydantic discriminated union + DB id existence + evidence reference; invalid plan discarded with fallback to template plan; `llm_calls` audit; unit tests with MockProvider adversarial outputs |

Implementation form: job `build_plan` (deterministic rule engine); `ai/planner.py` optional call inside it.

### 3.6 Data Cleaning Agent → **Execution Engine (deterministic, never an LLM)**

| Aspect | Specification |
|---|---|
| Responsibility | Apply approved plan operations to a working copy and produce a new immutable version + change sets |
| Input | Approved `plan_operations`, input `dataset_versions` |
| Output | New `dataset_versions`, `transformation_logs`, change-set artifacts, `executions` row |
| Internal processing | Load Parquet to staging → dispatch each operation to its implementation → validate params/preconditions → apply vectorised pandas op → capture change set → write temp Parquet → atomic publish on full success |
| Algorithms/models | Deterministic pandas/NumPy operations; fixed seeds where any model is involved |
| LLM necessary? | **Never.** Must not import `ai` package |
| Deterministic preferred? | **Mandatory** |
| Tools | Operation registry, pandas, PyArrow, BlobStore; no network; no shell; no dynamic code eval |
| Failure scenarios | Missing column; dtype mismatch; precondition violation mid-plan; memory error; partial write |
| Validation requirements | All-or-nothing publish; per-op tests with before/after fixtures; original checksum unchanged assertion; idempotency test; change-set totals equal operation report |

### 3.7 Validation Agent → **Validation Engine (deterministic, independent)**

| Aspect | Specification |
|---|---|
| Responsibility | Independently verify the candidate output version before activation: schema, invariants, runtime operation-scope/regression guards, per-operation acceptance criteria and task-expectation checks; gate activation and exports. Offline evaluation metrics (false-repair rate, repair precision/recall) are computed separately against corruption manifests/ground truth, not by this runtime engine |
| Input | Candidate output version, input version, plan acceptance criteria (not the LLM), objective/task expectation, rules |
| Output | `validation_reports` + `validation_results` rows with pass/warn/fail, blocking flag, observed/expected values |
| Internal processing | Check registry executed in groups: structural (Pandera), integrity (keys/nulls/row-loss/duplicate reintroduction), per-operation postconditions, operation-scope and cross-version regression guards, deterministic task-expectation aggregates |
| Algorithms/models | Deterministic checks, DuckDB comparisons, distribution tests (KS), aggregate tolerance checks, deterministic task-execution engine comparisons |
| LLM necessary? | **No.** Optional narration of validation summary in the report (numbers computed, not generated) |
| Deterministic preferred? | **Mandatory** |
| Tools | DuckDB, pandas, Pandera, rules store (read-only) |
| Failure scenarios | Over-strict checks blocking good exports; tolerance misconfiguration; false alarm on legitimate distribution shift; missing baseline |
| Validation requirements | Self-tests on known-good and known-bad transformations (including "cleaning made data worse" cases); tolerances configurable and recorded in plan; blocking failures cannot be overridden in MVP |

### 3.8 Report Generation Agent → **Reporting Service (templates + optional LLM narrative)**

| Aspect | Specification |
|---|---|
| Responsibility | Build the data-quality report, before/after comparison, operation history, validation summary and exports |
| Input | Run, profile snapshots, issues, decisions, plan, execution logs, validation report, quality snapshots |
| Output | HTML + JSON report artifacts, cleaned CSV/XLSX, recipe JSON/Python, audit bundle |
| Internal processing | Jinja2 templates over computed data; charts as inline SVG/data; export writers with sanitisation |
| LLM necessary? | **Optional** (plain-language executive summary in Phase 3, strictly prompted to restate provided figures; template fallback always exists) |
| Deterministic preferred? | **Yes** for all numbers, tables, charts, conclusions |
| Failure scenarios | Template rendering errors on missing fields; unescaped HTML from cell values (XSS) — must escape everywhere; formula injection in exports |
| Validation requirements | Golden snapshot tests of report JSON; XSS/fixture tests with malicious cell strings; all LLM-mentioned numbers cross-checked or disallowed |

### 3.9 Workflow Orchestrator → **Run State Machine (deterministic)**

| Aspect | Specification |
|---|---|
| Responsibility | Move runs through stages, enqueue jobs, enforce guards (e.g., cannot execute with pending approvals), handle retries/cancel, persist events |
| Input | Run state, job outcomes, user actions |
| Output | State transitions, queued jobs, `run_events` |
| LLM necessary? | **No** |
| Design | Explicit transition function (table-driven) + DB transactions; no framework required in MVP |
| Failure scenarios | Double-execution, stuck jobs, stale lease, out-of-order completion |
| Validation requirements | State-machine unit tests (every legal/illegal transition), concurrency tests on job claim |

**Summary:** of 9 proposed agents, **0 are LLM-only**; **3 have an optional LLM role** (planner objective interpretation in Phase 3, semantic signals for matching/rules in Phase 3, narrative summarisation in reports); **6 are deterministic services**. This is deliberate.

## 4. Recommended agentic architecture (Phase 3 target state, MVP subset in brackets)

```mermaid
flowchart TB
    subgraph DET["Deterministic core (always on)"]
        ORCH2["Orchestrator / run state machine"] --> PROF2["Profiler job"]
        ORCH2 --> DET2["Detector registry job"]
        ORCH2 --> MATCH2["Schema matching job (deterministic features)"]
        ORCH2 --> PLAN2["Planning job: template recommender + plan validator"]
        ORCH2 --> EXEC2["Execution engine job"]
        ORCH2 --> VAL2["Validation engine job"]
        ORCH2 --> REP2["Report templates job"]
    end
    subgraph AI["Optional bounded AI (flag-gated)"]
        TASK["Task Interpreter: objective text to typed Objective (Phase 3)"]
        PLANAI["LLM Plan Assistant: proposes ops from registry (Phase 3)"]
        SEM["Semantic Signal Provider: embeddings or LLM scores for columns/aliases (Phase 3)"]
        NARR["Narrative Explainer: summaries of computed facts (Phase 3)"]
    end
    PLAN2 -.->|"if LLM enabled"| TASK
    PLAN2 -.->|"if LLM enabled"| PLANAI
    MATCH2 -.->|"score component only"| SEM
    REP2 -.->|"template fallback"| NARR
    TASK -->|"validated Objective JSON"| PLAN2
    PLANAI -->|"validated op proposals"| PLAN2
    SEM -->|"feature values"| MATCH2
    NARR -->|"text section"| REP2
```

Rules of the AI boundary:
1. **No AI code path writes data.** AI outputs are inputs to deterministic validators/builders.
2. **Every AI call has a fallback.** If it fails, times out, exceeds budget or returns invalid output, the deterministic path continues.
3. **Every AI call is logged** in `llm_calls` (prompt version, context hash, tokens, latency, validation outcome).
4. **Prompts are versioned code** (`prompt_id`, `prompt_version`).

## 5. LLM interaction design

### 5.1 Task catalogue

Phase 1 ships **no real LLM provider**: objective capture uses a structured form (measures, dimensions, filters, requested outputs) plus limited predefined natural-language templates parsed deterministically; recommendations are deterministic. The optional LLM layer (Phase 3) has exactly **five bounded tasks across three areas** — objective/plan interpretation, semantic suggestions, and explanation — all receiving only value-free inputs:

| Task ID | Area | Purpose | Enabled | Input | Output schema | Validation | Fallback |
|---|---|---|---|---|---|---|---|
| `parse_objective` | Objective interpretation | Convert user-authored objective text into a typed `Objective` (measures, dimensions, filters, requested outputs, constraints, ambiguities[]) | Phase 3 (MVP: structured form + limited predefined templates) | Objective text (user-authored; shown in payload inspector and flagged possible PII) + value-free dataset schema summary + candidate measures/dimensions derivable from schema | `Objective` Pydantic model | Schema; IDs/names must exist in schema or be marked `unmatched`; no invented numeric facts; unsupported/ambiguous requests must be surfaced | Structured form / template parser; unresolved items shown to user |
| `suggest_plan` | Objective/plan interpretation | Propose operations from registry addressing issues | Phase 3 | Value-free context card (see 5.2) | `PlanProposal {items: [RegistryOp], rationale, evidence_refs[]}` | Discriminated union; op type enum; params validated; referenced column/issue/rule IDs exist; max N ops; every item needs ≥1 evidence ref; risk policy re-check | Template recommendations only |
| `semantic_column_match` | Semantic suggestions | Explain/score ambiguous column pairs as a bounded feature | Phase 3 (feature only) | Column names, inferred types, format/pattern summaries, value-overlap/containment and other aggregate evidence scores — **no sample values** | `MatchSuggestion {score, relation, reason}` | Score bounded 0–1; combined with deterministic features; never auto-accepted; requires human relationship decision | Basic/Phase 2 deterministic feature score |
| `suggest_rules` | Semantic suggestions | Propose candidate value dictionaries, category aliases or ranges from value-free summaries | Phase 3 (proposals only) | Column schema/type, format-pattern summaries, distinct/issue counts, existing approved rules — **no raw cell values or value lists from user data** | `RuleProposal[]` referencing value-free evidence (pattern/format summaries, issue/aggregate counts) | Must cite value-free evidence; proposals only; user confirms and supplies/validates actual dictionary entries in the structured rule editor before any rule is stored | No suggestions |
| `explain_summary` | Explanation | Draft readable summary for report | Phase 3 | Pre-computed report JSON (numbers, lists, value-free summaries) | Short JSON `{sections: [{title, text}]}` | Numbers in text checked against report JSON (or prompt forbids digits) | Template prose |

All five tasks are bounded (schema-constrained, capped plan size, timeouts, budget caps). No task receives raw cell values, sample rows, free-text cell content, or `get_sample_values`. User-authored objective/rule text is the only free-text channel; it appears in the payload inspector and is labelled as possible PII because the user may have typed sensitive information.

### 5.2 Context card (the only dataset-derived payload an LLM sees)

```json
{
  "context_card_version": "1.0",
  "project_domain": "sales",
  "objective_text": "user's text",
  "datasets": [
    {
      "dataset_id": "ds_...",
      "name": "sales_february",
      "role": "source",
      "row_count_bucket": "10k-100k",
      "columns": [
        {"column_id": "col_...", "name": "date", "inferred_type": "string",
         "semantic_hint": "date_like", "null_rate_bucket": "0-5%",
         "value_patterns": ["dd-mm-yyyy", "yyyy/mm/dd"],
         "distinct_count_bucket": "1k-10k"}
      ]
    }
  ],
  "issues_summary": [
    {"issue_id": "iss_...", "type": "representation_inconsistency", "column_id": "col_...",
     "affected_count_bucket": "100-1k", "evidence_digest": {"formats": ["dd-mm-yyyy","yyyy/mm/dd"]}}
  ],
  "candidate_relationships": [
    {"relationship_id": "rel_...", "left_column_id": "col_a", "right_column_id": "col_b",
     "confidence_label": "candidate", "top_features": {"name_score": 0.71, "value_overlap": 0.0}}
  ],
  "applicable_rules": [
    {"rule_id": "rule_...", "name": "Order status values", "type": "value_dictionary", "summary": "categorical: ..."}
  ],
  "allowed_operations": ["standardize_date", "map_category", "normalize_text", "..."],
  "policy": {"max_operations": 25, "raw_values_permitted": false}
}
```

Properties: **no raw cell values, sample rows or free-text cell content** — the context card contains schema/aliases, inferred types, aggregate statistics, null percentages, parse/format pattern summaries, issue counts, relationship evidence and approved structured rules only. Counts are bucketed or exact aggregates; strings are limited to schema identifiers, pattern summaries and user-authored objective/rule text (flagged possible PII). There is **no opt-in raw-value policy** in the product. Hard token cap (e.g., 6k tokens) with truncation rules (issues first, then relationships, then columns). The allowlist serializer is the only path that builds provider payloads; canary tests assert no cell-value canary can appear.

### 5.3 Structured outputs and validation pipeline

1. Request JSON Schema (provider-supported structured output) or strict JSON mode.
2. Parse and validate with Pydantic into the **discriminated union** of registry operations.
3. Validate semantic constraints against DB: dataset/version/column/issue/rule IDs exist in this project; parameter ranges; column dtypes compatible; operation allowed by policy; evidence references non-empty.
4. If invalid: up to 2 repair retries sending validation errors (no new data); then discard.
5. Persist every call in `llm_calls` and rejected output summary for debugging.
6. Never store LLM output as executable text. There is no `eval`, `exec`, SQL string interpolation or shell invocation anywhere in the execution path.

### 5.4 Tool calling policy

MVP/Phase 3 default is **single-shot structured generation** — the context card contains everything needed. Optional Phase 3 tool loop (max 3 steps) may expose read-only, project-scoped functions only:
`get_column_profile(column_id)`, `get_value_overlap(relationship_id)`, `get_issue_evidence(issue_id)`, `list_rules(column_id)` — all return only value-free aggregates/evidence (counts, pattern summaries, scores, rule IDs/summaries). There is no `get_sample_values` tool, no SQL tool, no filesystem tool and no network tool available to the model. Every tool returns value-free data and logs to `llm_calls`.

## 6. LangGraph evaluation

| Question | Answer |
|---|---|
| Would LangGraph add value in MVP? | No. The workflow is a linear job sequence with one post-planning pause stored in the DB. Branching = validation pass/fail and user cancel. A table-driven state machine (~100 lines) is simpler to test. |
| What does LangGraph offer that we might want later? | Checkpointed graphs, conditional edges, `interrupt` for human approval, replay/time-travel, streaming, multi-agent message passing. |
| Revisit trigger (Phase 3) | Workflow gains multi-step LLM tool loops, more than ~3 conditional branches, or the team wants graph visualisation/replay for research demos. |
| Integration approach if adopted | Keep services/jobs as pure functions; wrap them as LangGraph nodes; checkpointer backed by our DB/Postgres; the API still enqueues jobs and enforces approvals server-side. |
| Risks of premature adoption | Framework lock-in, hidden state outside DB, harder debugging for students, version churn. |
| **Decision** | **ADR-003: No LangGraph in MVP; explicit DB state machine; re-evaluate in Phase 3 against the triggers above.** |

## 7. RAG evaluation

### 7.1 Is RAG meaningful here?

| Potential use | MVP verdict | Why |
|---|---|---|
| Data dictionary / allowed values | **Structured store (relational `rules`) in MVP** | Values, mappings, ranges, nullability are structured records — exact lookup beats fuzzy retrieval and is citable by `rule_id` |
| Business rules / quality policies | **Structured store in MVP** | Policies are mostly flags/constraints; UI editor; exact applicability by column/tag |
| Domain guidance documents (SOPs, PDFs, glossaries) | **Phase 3 RAG** | Genuinely unstructured; retrieval helps interpretation but is not needed to prove the core workflow |
| Historical cleaning decisions / approved recipes | **Structured recipes (Phase 2)**; retrieval later | Recipes are typed plans with schema signatures; match structurally, not by vector similarity |
| Dataset documentation uploaded by user | Phase 3 RAG | Useful for column meaning when names are opaque |

**Conclusion:** a vector database is **not required** for the MVP and not even required for Phase 3 at this corpus size. Phase 1–2 use a relational knowledge store. RAG is a Phase 3 enhancement for unstructured documents, implemented with hybrid retrieval over SQLite FTS5 + embeddings stored in the existing DB.

### 7.2 Phase 3 RAG design (when implemented)

- **Sources:** project knowledge documents (Markdown/TXT/PDF text; CSV/XLSX data dictionaries converted to row entries), business rules, approved recipes, validation outcomes.
- **Ingestion pipeline:** upload → text extraction → normalise → chunk → metadata attach → store → index (FTS5 now; embeddings batched).
- **Chunking:** heading-aware splitting for documents: 200–500 tokens per chunk with 10–15% overlap; one chunk per data-dictionary row group; keep table headers with row chunks; store `document_id`, `chunk_index`, `section_path`, `source_version`, `effective_date`, `project_id`.
- **Embeddings:** local sentence-transformers (MiniLM/BGE-small class — verify licence/size) or hosted (opt-in); stored as BLOB/vector column. Dimensions fixed per index.
- **Retrieval:** query built from `(issue_type, column name + type + pattern summary, dataset domain, objective terms)` → hybrid: BM25 (FTS5) top-k + dense top-k → reciprocal-rank fusion → metadata filter (`project_id`, active version) → top 5–8 chunks.
- **Citation strategy:** every retrieved chunk has a stable `chunk_id` and `document_id`; planner/explainer outputs must reference `rule_id` or `chunk_id`; the UI shows the quoted snippet; validation rejects citations that don't exist in retrieved set; report lists citations with document title, version and date.
- **Safety:** retrieved text is **data, not instructions**. It is delivered in a delimited, labelled section; the system prompt states that rules cannot override the schema or policy; chunk content is never executed; malicious document content can at most influence proposal content which is schema-validated and human-approved.
- **Vector DB requirement:** none in Phase 3 for < ~50k chunks: brute-force cosine over a few thousand vectors is milliseconds in NumPy; SQLite FTS5 handles lexical. Re-evaluate pgvector when on PostgreSQL and corpus > ~50k chunks; Chroma is acceptable for experiments only.
- **Evaluation:** small curated retrieval set per domain (question → expected document/rule IDs): recall@k, MRR, citation accuracy; downstream ablation A1 (with/without retrieved context).
- **Decision:** ADR-008.

## 8. MCP evaluation

**What MCP is.** An open protocol (JSON-RPC; host/client/server; server primitives `tools`, `resources`, `prompts`; transports stdio for local servers and Streamable HTTP for remote; OAuth 2.1 for protected HTTP servers; spec revisions observed in secondary sources include 2026-07-28 — verify at `spec.modelcontextprotocol.io` before implementing). It standardises connecting models/applications to external tools and data.

| Integration | Realistic value | Read/Write policy | Phase |
|---|---|---|---|
| Google Sheets (read selected spreadsheet/range/schema) | Medium: common source format | Read-only by default; write only to a new copy after approval | Phase 4 |
| PostgreSQL/MySQL source DB (read schema, samples, selected rows) | High for data engineers | Strictly read-only role; row/cost limits; no DDL/DML | Phase 4 |
| Local/S3 storage listing & reading authorised objects | Medium | Read authorised prefixes only; write derived output to new path | Phase 4 |
| Export to external destination (new sheet/table) | Medium | Explicit destination + approval + audit | Phase 4 |
| Document knowledge (Drive/Notion) for RAG | Medium | Read-only, whitelisted spaces | Phase 4+ |
| Internal agent tool calls (profiler, detector, validator) via MCP | **Unnecessary** | In-process typed function calls are faster, simpler, safer | Never |
| Exposing DataRescue as an MCP server for other tools | Low priority | Separate product question | Out of scope |
| MCP for LLM provider access | **Unnecessary** | Provider APIs are direct | Never |

**Security requirements if MCP is added:** connector registry with explicit enablement per project; tool allowlist + schema pinning; treat tool descriptions and outputs as untrusted (prompt-injection and tool-poisoning defence); no raw SQL tool exposed to the model; per-connector credentials in secret storage; OAuth for remote servers; rate limits, timeouts, row caps; every connector call logged in audit logs; human approval for any write; connector runs in its own process with least privilege.

**Decision:** MCP is a **Phase 4 integration layer**, not a prerequisite (ADR-009).

## 9. LLM integration principles

### 9.1 Local vs hosted

| Dimension | Local (Ollama / llama.cpp / Transformers) | Hosted API (OpenAI-compatible etc.) |
|---|---|---|
| Privacy | Data never leaves the machine; still **no raw cell values/sample rows are sent to the model** | Payload leaves the server (value-free context card only); requires explicit project opt-in + provider data-policy review; no raw-value option exists |
| Quality (structured outputs) | Small models are weaker at strict JSON/schema adherence; improving | Strong structured-output / JSON-schema support |
| Cost | Hardware/CPU time only | Per-token cost (tracked) |
| Latency | Depends on hardware (seconds–tens of seconds on CPU) | Network latency, usually faster for big models |
| Availability | Offline; no API keys | Requires key + internet |
| Ops | Model download, memory, versioning | API key management, rate limits |

**Policy:** default `LLM_ENABLED=false`; real provider adapters are Phase 3 only (Phase 1 ships `Disabled` and `Mock`). In Phase 3, users opt in per project; **the same value-free context card policy applies to local and hosted providers** — raw cell values, sample rows and free-text cells are never sent to any model. A hosted provider requires an explicit consent checkbox showing that the value-free schema/aggregate context card and user-authored objective/rule text (flagged as possible PII) will be sent to `<provider>`; no raw-value opt-in exists. Tests use `MockProvider` plus payload-canary serialization tests only.

### 9.2 Where LLMs should and should not be used

| Use LLM | Do NOT use LLM |
|---|---|
| Parse free-text objective into typed `Objective` (with fallback form) | Detecting missing values, duplicates, types, ranges, outliers |
| Suggest mapping among candidate operations for ambiguous issues | Computing statistics, profiles, scores |
| Suggest category aliases / column meanings as *signals* | Executing transformations or writing SQL/Python that is executed |
| Draft narrative summary of already-computed report facts | Deciding validation pass/fail |
| Explain an issue in simpler language on request (Phase 3) | Auto-deleting rows, merging entities, imputing identifiers |
| Propose candidate business rules for user confirmation | Sending raw full datasets |

### 9.3 Hallucination and misuse controls

- Schema-constrained outputs; enum-only operation types; DB ID existence checks; evidence-reference requirement; max plan size.
- **Abstain** channel: models may return `{"unsupported": true, "reason": ...}`; unsupported items are shown as unresolved questions, never guessed.
- No numeric facts generated in prose (report summaries are template-computed; optional narrative is checked against inputs or restricted to non-numeric claims).
- Prompt-injection defence: system prompt + data delimiters + instruction that cell/document content is data; outputs validated; no dynamic tool creation. See [10 §7](./10_Security_and_Reliability.md).
- Budget caps per run (`LLM_MAX_CALLS_PER_RUN`, `LLM_MAX_TOKENS_PER_RUN`), timeout (e.g., 20 s per call), max 2 repair retries, deterministic temperature 0 where supported, caching by `(prompt_version, context_hash)`.
- All model metadata recorded on runs/artifacts for reproducibility (`provider`, `model`, `prompt_version`, `temperature`, token counts).

## 10. Cost and latency budget (design targets, to be measured)

| Scenario | LLM calls | Target overhead |
|---|---|---|
| MVP (LLM disabled) | 0 | 0 s / ₹0 |
| Phase 3 with LLM tasks enabled (single run, ≤ 10 datasets) | up to 1 `parse_objective` + 1 `suggest_plan` + bounded `semantic_column_match`/`suggest_rules` calls as configured + 1 `explain_summary` (+ ≤ 2 repair retries each) | bounded by per-run caps; context card ≤ 6k tokens; p95 added latency measured, not assumed |
| Phase 3 RAG | + 1 embedding query lookups | Retrieval ≤ 200 ms local |
| Worst-case cap per run | 6 calls (planning) + 2 (report) | Hard-stopped; deterministic fallback afterwards |

## 11. System-level failure scenarios and mitigations

| Scenario | Mitigation |
|---|---|
| LLM returns operation not in registry | Discard proposal item; log; fallback to template plan |
| LLM references non-existent column/issue id | Validation failure → repair retry → discard |
| LLM prompt-injected by malicious cell content | Data delimited as data; schema-validated output; no execution; audit |
| LLM provider down/rate-limited | Timeout; fallback deterministic; run still completes |
| Embedding model unavailable | Matching falls back to deterministic features |
| Retrieval returns wrong document | Citations shown to user; rules-only evidence required for auto-eligible ops; retrieval ablation evaluated |
| MCP connector malicious or compromised | Phase 4: allowlist, read-only, sandbox, human approval, audit, kill switch |

## 12. Decisions originating here

ADR-002 (hybrid deterministic + bounded AI), ADR-003 (no LangGraph in MVP), ADR-008 (no RAG/vector DB in MVP; structured rules first), ADR-009 (MCP Phase 4), ADR-014 (LLM adapter default disabled), ADR-015 (review-all approval policy; auto-approval reserved Phase 3), ADR-022 (no raw cell values to any LLM; value-free context card and tools).
