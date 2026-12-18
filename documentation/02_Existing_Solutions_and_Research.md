# 02 — Existing Solutions and Research

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Research analysis. Claims below were checked against primary sources on 17 Dec 2026 where indicated; see §10 for verification status. **Full texts of 2025–2026 papers (including AutoDCWorkflow, TR-Agent and both UniClean references) were not read during planning** — read full texts before citing specific methods/numbers or final thesis claims. AutoDCWorkflow benchmark access, CleanBench data terms, Magellan/DeepMatcher pair licences and Valentine Zenodo terms remain to be verified before use.

---

## 1. How the landscape is organised

Data cleaning is an established field with many overlapping layers. To avoid the common student-project mistake of claiming novelty for something that already exists, we classify the ecosystem:

| Layer | Examples | What DataRescue AI takes from it |
|---|---|---|
| Interactive cleaning tools | OpenRefine, Microsoft Data Wrangler, spreadsheet tools | Usability patterns (facets, clustering previews, reversible steps) |
| Dataframe / query engines | pandas, Polars, DuckDB, PyArrow | Execution and profiling substrate |
| Profiling libraries | ydata-profiling | Profile metrics and report structure |
| Data validation frameworks | Pandera, Great Expectations, Deequ | Post-condition/constraint checking, schema validation |
| ML data-quality libraries | Cleanlab | Confident-learning ideas for label/outlier/anomaly screening |
| AutoML / automated preparation | auto-sklearn and successors | Automated selection of preprocessing steps against a downstream objective |
| Classical cleaning research | ActiveClean, HoloClean, BoostClean, Raha, Baran | Evidence combination, error detection/correction separation, semi-supervised detection |
| LLM-assisted cleaning research | LLMClean, CleanAgent, RetClean, Cocoon, AutoDCWorkflow, TR-Agent, UniClean, TabClean, CleanBench, others (§4) | Bounded typed APIs, workflow decomposition, retrieval context, reusable guarded programs, reference-free concerns |
| Entity resolution / record linkage | Fellegi–Sunter, blocking, Magellan, DeepMatcher, Splink, dedupe | Blocking + probabilistic scoring + clustering, evaluation datasets |
| Schema matching | Valentine benchmark, embedding/LLM matchers | Multi-signal matching features and evaluation methodology |
| Agent orchestration | LangGraph, MCP | Optional stateful workflow hosting and external connectors |
| Enterprise data quality / observability | Bigeye, Monte Carlo-style observability platforms, Trifacta/Dataprep-style preparation tools | Feature expectations; not our MVP competitor set horizontally |

---

## 2. Products and libraries (deep analysis)

For each: **problem solved → how it works → strengths → limitations → what remains manual → opportunity for DataRescue AI.**

### 2.1 OpenRefine

- **Problem solved.** Interactive exploration and transformation of messy tabular data without programming; includes clustering and reconciliation.
- **How it works.** Local Java web application; project data loaded into an in-memory model with an operation history; facets/filters; GREL expression language; built-in clustering methods (key collision, n-gram, phonetic) for value variants; reconciliation services (e.g., Wikidata) for entity linking; export in several formats. Operations are expressed as reusable recipes.
- **Strengths.** Mature, free (BSD-3-Clause, actively maintained — GitHub verified Dec 2026), excellent for manual exploration, undo history, strong clustering UX, community extensions.
- **Limitations.** Desktop-interactive by default; user must know which transformations to apply; schema matching / record linkage across many files is manual; no built-in statistical quality assessment weighted by risk, no typed server-side execution/validation pipeline, no first-class human-approval audit trail across multi-file runs; automation requires the user (or an external tool such as AutoDCWorkflow) to generate operations.
- **What remains manual.** Deciding what to clean, mapping columns across files, judging whether a proposed fix is safe, validating that downstream analysis still holds.
- **Opportunity for DataRescue AI.** Use OpenRefine as a *baseline comparator* for interactive cleaning, and borrow its clustering-preview idea for categorical corrections. Differentiate via task-driven, multi-file, validation-first orchestration.

### 2.2 pandas / NumPy

- **Problem solved.** General tabular data manipulation in Python.
- **How it works.** In-memory labelled arrays; vectorised operations; I/O readers for CSV/Excel/Parquet.
- **Strengths.** Ubiquitous; huge ecosystem (scikit-learn, pandera, Cleanlab); fastest path for student teams; expressive for row-wise cleaning.
- **Limitations.** Memory-bound (whole frame in RAM); Excel parsing via openpyxl can be slow for large workbooks; type inference is lenient and can silently coerce (`"NA"` → NaN, mixed columns → object) — a correctness hazard we must control by reading raw strings first; weak built-in auditability.
- **What remains manual.** Designing transformations, handling mixed types safely, tracking provenance.
- **Opportunity.** Use pandas as the *execution* engine inside a typed registry that reads raw values deterministically and records every change; use DuckDB for heavy profiling/SQL to offset pandas' scan cost.

### 2.3 Polars and DuckDB (considered alternatives/companions)

- **Polars.** Rust/Arrow dataframe with lazy query engine; MIT; very active (verified). Strengths: speed, memory efficiency, expression API, streaming. Limitations for us: smaller ecosystem around validation/ML libraries than pandas; some cleaning libraries (e.g., parts of the sklearn/pandera/Cleanlab ecosystem) are pandas-first. *Decision:* keep pandas as primary; revisit Polars only if profiling benchmarks on our limit sizes (250k rows) fail targets.
- **DuckDB.** Embedded OLAP database (MIT, very active). Reads CSV/Parquet/JSON natively and reads/writes `.xlsx` via the `excel` extension (`.xls` is **not** supported — verified in official docs). Strengths: fast SQL aggregation for profiling, joins, window functions, out-of-core spilling, diff queries between Parquet versions, Python API without a server. Limitations: limited procedural/row-wise logic vs pandas; extension auto-loading may require network on first use in restricted environments (pre-install the extension in the container).
- **Opportunity.** DuckDB for profiling metrics, value overlap, candidate-key checks, diffing versions; pandas for typed per-cell transformations. This hybrid is a core architecture decision (ADR-006).

### 2.4 Great Expectations

- **Problem solved.** Declarative data validation ("expectations") over batches with suites, checkpoints and generated data docs.
- **How it works.** Python framework: define expectations (`expect_column_values_to_not_be_null`, etc.), validate against data, store results; Apache-2.0; actively maintained (verified Dec 2026).
- **Strengths.** Rich expectation library; strong reporting ("Data Docs"); good for production data pipelines.
- **Limitations.** Larger conceptual surface and configuration overhead; GX's API has changed across major versions (verify the current API before adoption); suite-oriented workflow is heavier than a student MVP needs; not ideal to express *transformation postconditions against a specific plan* such as "parse rate ≥ 0.99 and row loss equals approved dedup count" without custom wrappers.
- **What remains manual.** Authoring expectations, interpreting failures, linking them to approved operations.
- **Opportunity.** Keep GX out of the MVP. Re-evaluate in Phase 3 if users want user-authored expectation suites. Use **Pandera** for in-process typed schemas (MIT, pandas-native — verified) and write custom invariant checks for transformation-specific postconditions.

### 2.5 Pandera

- **Problem solved.** DataFrame schema and data validation in Python (pandas/polars/pyspark backends).
- **How it works.** Typed `DataFrameSchema`/`SeriesSchema` classes or object schemas with checks, coercion and error reporting; MIT; active (verified).
- **Strengths.** Pythonic, fast to integrate, excellent for "output version must match expected columns/types/nullability/uniqueness"; works inside pytest.
- **Limitations.** Column-level schema focus; cross-column business rules need custom checks; not a workflow or reporting engine.
- **Opportunity.** Use Pandera for **structural schema checks on output versions** and for the expected schema derived from a plan; everything semantic (distribution drift, row-loss bounds, aggregate consistency) is custom code in the validation engine.

### 2.6 Deequ

- **Problem solved.** Large-scale data quality verification on Spark ("unit tests for data") with constraint suggestion and metrics.
- **How it works.** Scala library on Apache Spark (PyDeequ Python wrapper); computes profiles/constraints (completeness, uniqueness, domain, dependencies) and runs verification suites; Apache-2.0, active (verified).
- **Strengths.** Scales on Spark; automated constraint suggestion from profiling; proven in industry.
- **Limitations.** Requires JVM/Spark — disproportionate operational weight for a laptop-first student application; suggestion quality depends on data; not built for interactive approval/recommendation UX.
- **Opportunity.** Its constraint-suggestion and metric-repository ideas inform our candidate-key/rule suggestion design; do not adopt the dependency in MVP.

### 2.7 Cleanlab

- **Problem solved.** Data-centric ML quality: detecting label errors, outliers, near-duplicates and other issues in ML datasets.
- **How it works.** Confident learning estimates label noise from model prediction probabilities; additional modules cover outliers, near-duplicates, token issues, etc.; Apache-2.0, active (verified).
- **Strengths.** Strong research foundation; useful when labels/models exist; tabular support.
- **Limitations.** Requires a labelled prediction setting or model; not a general rule-based spreadsheet cleaner; not designed for business-rule validation or human-approved transformation plans.
- **Opportunity.** Optional Phase 2/3 detector for ML datasets (e.g., a labelled "churn" dataset) to flag suspicious labels as *issues only*. For general tabular cleaning, robust statistics + Isolation Forest cover outlier screening.

### 2.8 Microsoft Data Wrangler

- **Problem solved.** Visual, example-driven data preparation with generated transformation steps (Microsoft Research project; a Data Wrangler extension for VS Code is publicly available).
- **How it works.** Suggest transformations from user examples; show previews; produce code/steps.
- **Strengths.** Excellent UX for "show me, don't code"; transparency of step previews; inspiration for dry-run previews and operation cards.
- **Limitations.** Editor/workbench-bound; not a multi-user platform with dataset versioning, validation gating, multi-file schema/entity reasoning or audit reports; current product status and exact capabilities should be verified before comparison.
- **Opportunity.** Borrow the example-driven preview and "proposed step" interaction patterns for our approval centre.

### 2.9 ydata-profiling

- **Problem solved.** One-call exploratory data profiling report for pandas/polars DataFrames.
- **How it works.** Computes dataset/column statistics, missingness, correlations, duplicate rows, samples, alerts; renders an HTML report; MIT, active (verified).
- **Strengths.** Comprehensive profile metrics; good alert taxonomy ("zeros, missing, skewness, cardinality…"); fast to demo.
- **Limitations.** HTML/notebook oriented, not an API-first product data model; performance on wide/large data (can be slow); alerts are heuristic, not an issue register with affected rows/evidence; report style not designed for approval workflows.
- **Opportunity.** Use its metric catalogue as a checklist for our profiler; we keep our own versioned profile JSON tuned to limits and UI needs rather than embedding the report.

### 2.10 Automated preparation research (auto-sklearn and successors)

- **Problem solved.** AutoML systems automate the choice of preprocessing and model pipelines (imputation, encoding, scaling, model selection) using meta-learning and ensembling (Feurer et al., auto-sklearn, NeurIPS 2015; Auto-sklearn 2.0, 2022).
- **Relevance.** Shows a powerful pattern: treat preparation as *selection among candidate operations evaluated against an objective*. But AutoML optimises predictive performance on a holdout; it does not produce explainable, approved, auditable repairs for a single table, and it happily imputes/modifies values silently.
- **Opportunity for DataRescue AI.** Adopt the "candidate generator + evaluator + selector" mindset for *recommendation ranking* (e.g., choosing an imputation strategy), while keeping all changes evidence-graded and human-approved.

---

## 3. Classical data-cleaning research

| Work | Contribution | What we take / how we differ |
|---|---|---|
| Chu, Ilyas, Krishnan, Wang — *Data Cleaning: Overview and Emerging Challenges* (SIGMOD 2016 tutorial) | Taxonomy: qualitative vs quantitative cleaning, constraints, statistical cleaning, open challenges | Terminology and taxonomy foundation |
| Abedjan et al. — *Detecting Data Errors: Where Are We and What Needs to Be Done?* (PVLDB 2016) | Survey of error detection; identifies gaps in coverage, robustness and workflow integration | Issue taxonomy and detector inventory |
| Krishnan et al. — *ActiveClean* (SIGMOD 2016) | Iterative cleaning integrated with ML model training; prioritises which data to clean for model utility | Motivation for task/utility-aware prioritisation |
| Rekatsinas et al. — *HoloClean* (PVLDB 2017) | Probabilistic holistic repair combining integrity constraints, matching dependencies and statistical signals | Evidence combination idea; we do **not** implement probabilistic inference in MVP |
| Krishnan et al. — *BoostClean* (arXiv 2017) | Boosting over candidate error detectors/repairs for ML pipelines | Detector ensembling ideas for future anomaly detection |
| Mahdavi et al. — *Raha* (SIGMOD 2019) | Configuration-free error detection: generates detector configurations, builds feature vectors per cell, ensembles with a small number of user labels (≤20 comparable in experiments) | Evidence-grade concept, per-cell detector features; also the standard benchmark datasets (§11 doc) |
| Mahdavi & Abedjan — *Baran* (PVLDB 2020) | Context-aware error correction: unified value/tuple/attribute context and transfer learning to rank correction candidates | Candidate generation/ranking mindset for recommendations |

**Key takeaway:** the research community has established detection-vs-correction separation, constraint-based and statistical evidence, and semi-supervised labelling. DataRescue AI does not try to re-implement HoloClean; it wraps simple, explainable detectors in a product workflow.

---

## 4. LLM-assisted and agentic data-cleaning research (verified 2025–2026)

> Verification note: venues/IDs below were confirmed by web search on 17 Dec 2026 (arXiv pages, ACL Anthology, PVLDB, VLDB workshop PDFs, IOS Press). 2026 items are very recent; some are preprints or workshop papers. Treat all as *related work to compare against*, not as proven limitations of those systems.

| Work (verified) | What it does | Design implication for DataRescue AI |
|---|---|---|
| **LLMClean** (Biester, Abdelaal, Del Gaudio — arXiv:2404.18681, 2024) | Uses LLMs to generate ontological functional dependencies (OFDs) as context models for cleaning | LLM as *rule/context generator*, not cell-level corrector — matches our optional rule-suggestion role |
| **CleanAgent** (Qi, Miao, Wang — DATAI Workshop @ VLDB 2025; arXiv:2403.08291) | Combines declarative type-specific APIs (Dataprep.Clean) with LLM agents that annotate column types, generate short API calls and execute them; includes a web UI | Close system-level comparator: proves "bounded declarative APIs + LLM agents + web app" is established. Our differentiation cannot be "LLM agent + web app" |
| **RetClean** (Naeem et al. — PVLDB 17(12):4421–4424, 2024) | Retrieval-based cleaning: indexes a user data lake, retrieves top-k tuples for a dirty tuple and asks an LLM to infer the value; supports public/local LLMs and GUI | RAG-for-cleaning already exists. Any RAG we add must be about **business rules/data dictionaries with citations and controls**, not claim novelty of retrieval for cleaning |
| **Cocoon** (Zhang, Huang, Wu — arXiv:2410.15547, 2024) | Decomposes LLM data cleaning into a multi-component workflow combining semantic understanding and statistical error detection | Workflow decomposition is established; we can cite it and focus on evaluation of conservative approval+validation |
| **AutoDCWorkflow** (Li, Fang, Ludäscher, Torvik — Findings of EMNLP 2025, pp. 7766–7780; arXiv:2412.06724) | Generates OpenRefine cleaning workflows from a raw table + analysis purpose; benchmark of **96 tables / 142 purposes** across six topics; metrics for purpose-answer, column-value and workflow-operation quality | Direct comparator and reusable **benchmark**. Its task-utility metric ("purpose answer correctness") inspires our task-level validation metric |
| **TR-Agent** (Fan, Liu et al. — DOI 10.3233/FAIA251753, 2026) | Task-driven, LLM-based interpretable cleaning for multi-source heterogeneous tables: knowledge extraction, error detection, error repair, structured cleaning report; reports improvements over baselines on Titanic/Breast Cancer datasets in its abstract | **Closest recent research competitor** for task-driven multi-table cleaning + reporting. We must differentiate on cross-file schema/entity alignment + risk-gated approval + validation/regression guards, and state this honestly in the synopsis |
| **UniClean** (Ding et al. — PVLDB 18(11):4117–4130, 2025) | Scalable cleaning of mixed errors with unified cleaners and optimised workflow | Scalability + mixed-error orchestration is studied; our scope is small/medium files, not scale claims. **Do not conflate with any separate ICDE 2025 paper also titled "UniClean"; verify each reference's authors, venue and contribution from full text before citing** |
| **TabClean** (Wang et al. — arXiv:2606.25388, June 2026) | Compiles LLM reasoning into reusable guarded cleaning programs validated on a small annotated dev set and reused on schema-compatible batches; reduces recurring LLM cost | Validates our direction: **plans as reusable typed artifacts**, not repeated cell-level inference. Our "recipe" concept must cite TabClean as prior art |
| **Agentic Data Cleaning Without a Clean Reference** (Fadlallah — arXiv:2608.14765, Aug 2026) | Experimental study of reference-free agentic cleaning: profiling, evidence retrieval, conservative repair, reversible scripts, provenance trade-offs | Evidence grounding + rollback alone is **not** a novel claim; we cite this study as motivation for our safety policy and trade-off experiments |
| **Cleaning or Recalling?** (Yang et al. — arXiv:2611.08106, Nov 2026) | Studies how LLMs rely on memorised entity knowledge vs table evidence in cleaning; proposes the CoRE evaluation protocol | Supports requirement that repairs be grounded in *provided table/reference evidence*, not model memory; include entity-knowledge tests in evaluation |
| **CleanBench** (Chen, He, Kariv, Ariav, Helman, Chaudhuri — arXiv:2612.17791, Dec 2026) | Benchmark of naturally occurring errors: **1,000 real-world tables, 1,409 labelled erroneous cells out of 364,804 cells**, built with LLM-proposed candidates + human verification; evaluates 20+ methods | Primary source for evaluation beyond synthetic corruption; released very recently (repo `kckevinchen/cleanbenchfull`, MIT per GitHub API) — verify data access & licence before use |
| **DataVinci** (Le, Negreanu, Verbruggen — Microsoft Research, arXiv:2308.10922, 2023) | Unsupervised pattern-based syntactic/semantic string error detection and repair, plus execution-guided repair | Useful baseline concept for string-pattern errors |
| **IterClean** (Tang et al. — ACM, 2024, DOI 10.1145/3674399.3674436) | Iterative LLM cleaning loop with detection-verification-repair rounds; compared on Hospital/Flights/Beers/Billionaire | Shows iteration improves recall but precision stays a challenge — reinforces our conservative, evidence-graded approach |

### 4.1 Explicit comparison with AutoDCWorkflow, TR-Agent and UniClean

*Scope of comparison:* the table below compares only what is stated in verified titles/venues/abstracts and the AutoDCWorkflow benchmark metadata; full texts have not yet been read, so method details and reported numbers must be re-checked before any thesis claim.

| Dimension | AutoDCWorkflow (Findings of EMNLP 2025) | TR-Agent (2026, FAIA/DOI 10.3233/FAIA251753) | UniClean (Ding et al., PVLDB 2025) | DataRescue AI (planned) |
|---|---|---|---|---|
| Input / scope | Raw table + analysis purpose; generates OpenRefine cleaning workflows | Multi-source heterogeneous tables; task-driven LLM cleaning with knowledge extraction, error detection, repair and structured report | Scalable mixed-error cleaning with unified cleaners and optimised workflow | Multi-file CSV/TSV/XLSX for business/analyst cleaning; Phase 1 profiles, detects 8 core types, suggests basic links and cleans each dataset individually; Phase 2 integrates cross-file ops |
| Role of LLM | Workflow-generation method | Core LLM-based cleaning and reporting | Not an LLM-agent proposal as far as verified metadata indicates (confirm from full text) | Deterministic core; LLM optional in Phase 3 for bounded tasks (objective parsing, suggestions, narrative) over value-free context cards; product works with LLM off |
| Output / validation | Cleaning workflow + benchmark metrics for purpose-answer, column-value and workflow-operation quality | Cleaned tables + structured report; abstract reports gains on Titanic/Breast Cancer | Optimised cleaning workflow for mixed errors | Typed plan → human approval → candidate version → independent runtime validation before activation → active export/report/audit; offline false-repair/task-answer evaluation separate |
| Human control / safety | Workflow generation is evaluated on benchmark tasks; no evidence-graded review-all per-operation approval or pre-activation regression-guard gate identified in verified metadata | Reports task-driven cleaning and reporting; no evidence-graded review-all approval gate or typed closed-registry enforcement identified in verified metadata | Scalability-oriented; no approval/validation-first product workflow identified in verified metadata | Closed typed registry, no arbitrary code/SQL; review-all approval in Phase 1; runtime operation-scope/regression guards; exports only from validated `active` versions; originals immutable; raw cell values never sent to an LLM |
| What we borrow / use | Task/purpose-level utility framing; **evaluation baseline candidate B6** on its released benchmark if access/licence permit (not an MVP requirement) | Prompt to define task-driven multi-table positioning; task-level report framing; cite as closest recent research on task-driven LLM cleaning | Mixed-error cleaning perspective; cite for scalability context only (out of our scope) | — |
| What we do **not** claim | Not claiming first benchmark for task/purpose cleaning; not reproducing AutoDCWorkflow without its code/data | Not claiming first task-driven cleaning or first multi-table LLM cleaning system | Not claiming state-of-the-art scalability or mixed-error optimisation | Differentiation is the integrated multi-file workflow combining approval enforcement, independent validation/export gating, frozen immutable versions and measured false-repair/task-answer outcomes |

*UniClean clarification:* the PVLDB 2025 reference (Ding et al., PVLDB 18(11):4117–4130) and any separate ICDE 2025 paper bearing the title "UniClean" are **different candidate references** and must not be merged or cited interchangeably. Verify both from full texts, including author lists and venues, before citing either.

**What this body of work establishes (so we do not overclaim):**

1. LLM agents that generate and execute bounded declarative cleaning APIs exist (CleanAgent).
2. Retrieval-augmented cleaning with data lakes exists (RetClean).
3. Task-driven workflow generation with benchmarks exists (AutoDCWorkflow, TR-Agent).
4. Reusable guarded cleaning programs generated by LLMs exist (TabClean).
5. Conservative, evidence-grounded, reversible multi-step agents have been studied (Fadlallah).
6. Real-error benchmarks with human-verified labels exist (CleanBench).

**Remaining genuinely open / useful directions:**

- End-to-end **multi-file** preparation (schema alignment + entity linkage + cleaning) evaluated jointly on **task-level analytical correctness** and **false-repair rate**.
- **Validation-first** execution: independent regression guards that detect when an approved plan degrades the data, and blocking exports accordingly.
- **Approval-policy research** (Phase 2/3 only): how review-all human approval with visible evidence/risk labels affects false repairs, task correctness and analyst effort, and whether any selective policy can be justified only after labelled calibration (measurement of human-in-the-loop behaviour, not just accuracy; no auto-approval in the MVP).
- **Calibration** of matching scores into evidence labels for schema/entity candidates.
- Reusable **recipes** with schema-compatibility guards and re-run safety (related to TabClean).

---

## 5. Entity resolution and record linkage

- **Classical theory.** Fellegi–Sunter (1969) probabilistic record linkage: m/u probabilities, agreement/disagreement weights, thresholding. Surveys: Elmagarmid, Ipeirotis, Verykios (IEEE TKDE 2007).
- **Practical blocking.** Exact-key blocking on normalised fields, sorted-neighbourhood, token blocking, phonetic keys, canopy/LSH; blocking trades recall (pair completeness) for tractability.
- **Benchmarks and systems.** Magellan (Das et al., PVLDB 2017) — end-to-end EM workflows and benchmark datasets (e.g., DBLP-ACM, Amazon-Google, Abt-Buy) with labelled pairs; DeepMatcher (Mudgal et al., SIGMOD 2018) — deep learning for EM; Splink (UK Ministry of Justice, MIT, active — verified) — Fellegi–Sunter with EM training on DuckDB/Spark backends and interactive diagnostics; dedupe (active learning clustering); Python Record Linkage Toolkit.
- **What remains hard.** Transitive closure errors in clustering; shared attributes (family phone, company email); name order and initials across scripts; lack of labels for threshold calibration; measuring cluster quality.
- **Our stance.** Deterministic normalisation + blocking + field comparators (RapidFuzz) + explainable pair scoring; optional Splink in Phase 2; human-reviewed clusters before any merge; never merge on a single attribute.

## 6. Schema matching

- **Classical taxonomy.** Rahm & Bernstein (2001) — element-level vs structure-level, linguistic vs constraint-based matching.
- **Benchmark.** **Valentine** (Koutras et al., ICDE 2021; open library + benchmark datasets on Zenodo) — evaluates matchers on joinability and unionability scenarios with fabricated dataset pairs; shows heuristic baselines degrade on semantically complex cases.
- **Modern signals.** Embeddings of column names/values, value-overlap, distribution similarity, LLM semantic candidates.
- **What remains hard.** Homonyms (two unrelated `date` columns), disjoint value sets, opaque codes (`CUST_NO_01`), domain-specific synonyms and unit differences.
- **Our stance.** Phase 1 uses a basic explainable candidate matcher (name normalisation, type compatibility, value-overlap/containment) with human confirmation; Phase 2 adds the full weighted multi-signal scorer (token/name similarity, type compatibility, value overlap, pattern similarity, distribution distance); optional embeddings/LLM signals only in Phase 3; evaluate against Valentine subsets (licence terms to verify) and our multi-file bundle.

## 7. Agent frameworks, RAG and MCP

- **LangGraph** (MIT, very active — verified). Provides stateful graph orchestration, checkpointers and human-in-the-loop interrupts. Useful if the workflow has many conditional branches and long-lived paused states. For our MVP the workflow is a short, well-defined sequence with one human pause; a DB-backed explicit state machine is easier to test and debug. *Decision:* no LangGraph dependency in MVP; revisit in Phase 3 (ADR-003).
- **RAG** (Lewis et al., NeurIPS 2020). Worth it when answers require external, evolving, unstructured knowledge. Our cleaning domain knowledge is mostly **structured** (allowed value lists, ranges, mappings, policy flags) and small; a relational knowledge store with deterministic lookup beats vector retrieval for MVP. Unstructured sources (data dictionaries, SOPs) arrive in Phase 3, where hybrid retrieval (SQLite FTS5 + small embedding index) is sufficient — no standalone vector database server (ADR-008).
- **MCP (Model Context Protocol).** Open standard (JSON-RPC; tools/resources/prompts; stdio and Streamable HTTP transports; OAuth 2.1 for protected remote servers). Current spec revision observed in secondary sources is 2026-07-28 (verify against `spec.modelcontextprotocol.io`). Useful in Phase 4 for read-only external sources and export destinations; **not** needed for internal tool calls (in-process typed functions are simpler and safer) (ADR-009).

## 8. Enterprise and commercial landscape (stated carefully)

- **Bigeye** (data observability) and similar platforms advertise anomaly detection, monitoring, lineage and remediation guidance. We do not claim these capabilities are absent from commercial tools; our MVP targets *operational repair of uploaded files* for individual analysts, not warehouse observability.
- **Interactive prep tools** (Trifacta/Google Cloud Dataprep lineage, Excel/Power Query) provide transformation UIs; verify current product names/features before any comparison table in a thesis.
- **Rule of honesty:** any statement of the form "X cannot do Y" must be backed by a dated citation to X's documentation.

## 9. Verified activity and licence snapshot (GitHub API, 17 Dec 2026)

| Project | Licence (SPDX) | Archived | Note |
|---|---|---|---|
| OpenRefine | BSD-3-Clause | No | Active |
| pandas (via ecosystem) | BSD-3-Clause | — | Not queried via API; standard |
| duckdb/duckdb | MIT | No | Very active |
| pola-rs/polars | MIT | No | Very active |
| great-expectations/great_expectations | Apache-2.0 | No | Active |
| unionai-oss/pandera | MIT | No | Active |
| awslabs/deequ | Apache-2.0 | No | Active |
| cleanlab/cleanlab | Apache-2.0 | No | Active |
| ydataai/ydata-profiling | MIT | No | Active |
| rapidfuzz/RapidFuzz | MIT | No | Active |
| moj-analytical-services/splink | MIT | No | Active |
| langchain-ai/langgraph | MIT | No | Very active |
| BigDaMa/raha | Apache-2.0 | No | Benchmark datasets |
| delftdata/valentine | Apache-2.0 | No | Schema matching benchmark |
| kckevinchen/cleanbenchfull | MIT | No | Newly released (Dec 2026); verify data before use |
| featuretools/featuretools | BSD-3-Clause | **Yes** | Not relevant; example of why activity checks matter |

## 10. Verification status and references

**Verified this session (title/venue/abstract or repo metadata):** CleanAgent; RetClean; Cocoon; AutoDCWorkflow; TR-Agent; UniClean (PVLDB 2025; separate ICDE 2025 paper noted but not resolved); TabClean; Cleaning or Recalling; CleanBench; Fadlallah study; Valentine; DuckDB Excel extension docs (`.xlsx` supported, `.xls` not); Raha benchmark dataset table; MCP spec revision 2026-07-28 via secondary sources only (confirm against `spec.modelcontextprotocol.io` before implementation); GitHub licence/activity snapshot above.

**Known from established literature (not re-fetched this session; cite from original papers before submission):** Chu et al. 2016 (DOI 10.1145/2882903.2912574); Abedjan et al. 2016 (DOI 10.14778/2994509.2994518); ActiveClean (DOI 10.1145/2882903.2899409); HoloClean (DOI 10.14778/3137628.3137631); BoostClean (arXiv:1711.01299); Raha (DOI 10.1145/3299869.3324956); Baran (DOI 10.14778/3407790.3407801); LLMClean (arXiv:2404.18681); Fellegi & Sunter 1969 (JASA); Elmagarmid et al. 2007 (TKDE); Rahm & Bernstein 2001; Magellan (Das et al., PVLDB 2017); DeepMatcher (Mudgal et al., SIGMOD 2018); Lewis et al. 2020 (RAG).

**Items requiring verification before use or thesis citation:**
1. **Full texts** of AutoDCWorkflow, TR-Agent, both candidate UniClean papers (PVLDB 2025 and separate ICDE 2025), CleanAgent, CleanBench, TabClean, Cocoon and other 2025–2026 papers — read before citing specific methods, datasets or numbers.
2. **Data/licence/access:** CleanBench data terms and download instructions (repo is MIT, data terms need checking); AutoDCWorkflow benchmark code/data access and licence; Magellan/DeepMatcher pair-set licences (often research-only); Valentine Zenodo terms; Raha dataset licence details inside the repo. Record in `evaluation/datasets/LICENSES.md`.
3. **MCP specification:** revision, transports/OAuth details and compatibility against `spec.modelcontextprotocol.io` before Phase 4.
4. **Commercial product capabilities/status** named in §8 before any comparison table (dated citations required).

## 11. Differentiation strategy (final)

1. **Focus:** task-driven integration of *several related files* (not single-table cell repair).
2. **Conservative repair as a measurable property:** false-repair rate and integrity pass rate are first-class metrics, reported alongside detection F1.
3. **Evidence-graded review-all human approval** connected to visible confidence and risk labels, with dry-run previews, explicit operation selection and export gating (any selective policy only after labelled calibration).
4. **Validation-first:** independent validation with regression guards and task-level aggregate checks (does the requested answer still hold?).
5. **Typed, reusable plans (recipes)** that execute deterministically without an LLM at run time.
6. **Works without an LLM:** LLM is an optional planner/explainer, never the engine.

**Do-not-claim list:** "first AI data cleaning agent", "first RAG for data cleaning", "first agentic cleaning system", "first reusable cleaning programs", "first to use provenance/rollback", "automatically fixes any dataset".
