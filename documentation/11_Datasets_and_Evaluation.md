# 11 — Datasets and Evaluation Plan

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Evaluation design only. **No experiments have been run.** Every number in this document is either a verified fact about a dataset (with its source noted) or a **target** that must be measured before it is reported as a result.
> **Related:** [02_Existing_Solutions_and_Research.md](./02_Existing_Solutions_and_Research.md) · [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) · [12_Development_Roadmap.md](./12_Development_Roadmap.md)

---

## 1. What the evaluation must answer

The project is evaluated as a **decision-support and controlled-execution system**, not as an oracle that repairs everything. The primary research question and sub-questions come from the project proposal and are restated here as testable questions:

| ID | Question | Phase where answerable | Evidence |
|---|---|---|---|
| **RQ0** | Can an evidence-grounded, human-supervised multi-file preparation workflow improve the correctness of analytical outputs while keeping incorrect repairs (false repairs) low? | Phase 1 (multi-file upload + per-dataset cleaning, evaluation on per-dataset tasks) → Phase 2 (integrated cross-file tasks) | Task-answer correctness, false-repair rate, integrity pass rate vs baselines |
| **RQ1** | Does task interpretation (structured objective form/templates; optional LLM parsing later) produce plans that achieve the intended analytical result? | Phase 1 (structured objective + deterministic task-execution engine/templates) / Phase 3 (LLM `parse_objective`) | Task-answer correctness, plan validity rate, unsupported-op rate |
| **RQ2** | Does combining name, type, value-overlap, pattern and distribution evidence improve schema-matching F1 over name-only or value-only signals? | Phase 2 (Phase 1 ships only the basic explainable matcher) | Schema-matching precision/recall/F1 on labelled pairs; ablation A2 |
| **RQ3** | Does cross-file evidence (shared attributes, blocking + comparators) improve entity-resolution precision over string similarity alone? | Phase 2 | Pairwise P/R/F1, false-merge rate, B-cubed; ablation A3 |
| **RQ4** | Do structured rules / retrieved data dictionaries and business rules reduce unsupported repair decisions? | Phase 1 (structured rules) / Phase 3 (RAG) | Recommendation acceptance rate, unsupported-repair rate, false-repair rate; ablation A1 |
| **RQ5** | Does a typed allowlisted executor plus independent pre-activation validation prevent harmful transformations while preserving useful ones? | Phase 1 | Injected harmful plans caught by validation (block rate), false-block rate on valid plans, integrity pass rate; ablation A5 |
| **RQ6** | Can reusable approved recipes reduce repeat-run time and LLM cost without reducing output correctness? | Phase 2 (recipes) / Phase 3 (LLM cost) | Repeat-run latency, LLM calls/tokens, output checksum equality, compatibility-guard accuracy; ablation A6 |
| **RQ7** (added) | Does human approval under review-all change outcomes relative to no approval or approve-all, and (Phase 2/3) can a labelled-evaluation-backed selective policy reduce effort without increasing false repairs? | Phase 1 (simulated reviewers under review-all) / Phase 2 (small user study) / Phase 3 (auto-approval policy evaluated only after labelled calibration) | False-repair rate before/after partial approval; analyst effort; ablation A4 |

**Design principle:** every claim needs a *measured* number on a *named* dataset with a *named* baseline and a *reported* protocol. Where a claim cannot be measured (e.g., "reduces time by 80%"), it is not made.

---

## 2. Dataset portfolio

Five complementary sources, used for different purposes. Public benchmarks test generalisation; our synthetic bundles give exact ground truth; the domain bundle powers the demo and task-level evaluation.

### 2.1 Portfolio overview

| # | Source | What it tests | Ground truth | Licence / access status (verify before use) | Used in |
|---|---|---|---|---|---|
| D1 | **Raha benchmark tables** (Mahdavi et al., SIGMOD 2019; `BigDaMa/raha`, Apache-2.0 repository) | Error detection on real tables | Raha's labelled error cells (with clean/erroneous split) | Repo Apache-2.0 (verified 17 Dec 2026); dataset licence terms inside repo to be confirmed at download | Phase 1 / thesis |
| D2 | **CleanBench** (arXiv:2612.17791, Dec 2026; repo `kckevinchen/cleanbenchfull`, MIT per GitHub API on 17 Dec 2026) | Naturally occurring cell errors, detection and repair | 1,409 human-verified erroneous cells out of 364,804 cells in 1,000 real tables | Repo licence MIT (verified); **data licence/terms and download instructions must be verified before use**; newly released, treat as provisional | Phase 1 smoke (subset) / thesis |
| D3 | **Synthetic corruption bundle** (ours) | Detection against exact labels; crack detection/repair metrics | Corruption manifest with row/column/type/expected-fix | Original; released with the thesis code (choose CC-BY-4.0 for data, MIT for scripts) | Phase 1 (primary controlled evaluation) |
| D4 | **Domain multi-file bundle** (ours: customers, products, sales Jan, sales Feb, returns) | End-to-end workflow, per-dataset task-answer correctness (Phase 1) and integrated cross-file task answers/schema matching (Phase 2), approvals, demo | Clean master tables + known corruptions/renames/duplicates/entity variants + expected per-dataset and integrated aggregates | Original synthetic data (no real persons); CC-BY-4.0 | Phase 1 (per-dataset task-level) → Phase 2 (integrated cross-file tasks/schema/ER) |
| D5 | **Public schema-matching and ER benchmarks** — Valentine benchmark (ICDE 2021; `delftdata/valentine`, Zenodo record 5084605) and ER pair benchmarks (Magellan: DBLP-ACM, Amazon-Google, Abt-Buy, Walmart-Amazon; DeepMatcher splits) | Schema matching (D5a) and entity resolution (D5b) | Published labels for column correspondences / record pairs | Valentine repo Apache-2.0 (verified); benchmark data on Zenodo (terms to verify); Magellan/DeepMatcher datasets are **often research-only** — check each dataset's licence and cite it; do not redistribute | Phase 2 |
| D6 | **AutoDCWorkflow benchmark** (Findings EMNLP 2025; arXiv:2412.06724) | Multi-table preparation intent (96 tables, 142 preparation purposes, 6 topics) as an external reference for task-level thinking | Purpose/answer/workflow annotations | **Licence/access to verify; full text must be read before final thesis claims**; used only if released with usable terms | Evaluation baseline shortlist (B6) / Phase 3 discussion, thesis comparison (not required for MVP) |
| D7 | **UCI / Kaggle / OpenML tables** (e.g., Online Retail II, Titanic-style teaching sets, OpenML classification tables) | Natural missingness, skew, outliers, duplicates | None or weak (detection is qualitative; task answers can be derived from a cleaned reference copy) | Each dataset's licence must be recorded (many Kaggle datasets are non-commercial or require attribution); prefer UCI/CC-BY sources | Phase 1 optional robustness; thesis |

*Rule:* a dataset enters the harness only after its licence, source URL, version/date and SHA-256 are recorded in `evaluation/datasets/LICENSES.md` and `manifest.json`. Datasets whose licence forbids redistribution are downloaded by script into a git-ignored folder and never committed.

### 2.2 D1 — Raha benchmark tables (verified characteristics)

Raha is used as a classic, still-relevant detection benchmark with real errors and known dirty/clean pairs. Published table characteristics (verified on the repository):

| Dataset | Rows × columns | Error rate (as published) | Typical error types |
|---|---|---|---|
| Hospital | 1,000 × 20 | 3% | typos, inconsistent formats |
| Flights | 2,376 × 7 | 30% | typos, rule violations |
| Address | 94,306 × 12 | 14% | abbreviations, typos |
| Beers | 2,410 × 11 | 16% | typos, inconsistent values |
| Rayyan | 1,000 × 11 | 9% | typos, missing/inconsistent |
| Movies | 7,390 × 17 | 6% | typos, format inconsistencies |
| IT (Employees) | 2,262 × 61 | 20% | typos, rule violations |
| Tax | 200,000 × 15 | 4% | rule violations, typos |

**How we use it.** Detection metrics (P/R/F1 per issue type where labels map to our taxonomy; otherwise overall error-cell detection P/R/F1) and **false-repair rate** when our planner proposes repairs on these tables. Our detectors do not implement Raha's configuration/search; we compare as a *baseline user* or cite Raha's published numbers only with the exact configuration noted. Note the IT table (61 columns) and Tax table (200,000 rows) are inside our MVP limits (50 columns limit: IT exceeds the 50-column MVP limit → either sample first 50 columns with disclosure, or run this table in Phase 2 after limits are evaluated; do not silently truncate).

### 2.3 D2 — CleanBench (verified facts, provisional status)

- 1,000 real tables, 1,409 erroneous cells out of 364,804 cells (~0.39% cell error rate); errors were proposed by LLM analysis and **verified by human annotators with statistical guarantees**.
- Published evaluation covers 20+ cleaning methods. Newly released (Dec 2026); repository metadata verified, **data contents not yet inspected by us**.
- **How we use it.** Detection and repair evaluation on a realistic, sparse-error distribution; a stratified sample of tables (e.g., 100 tables) for fast iteration and the full set if runtime allows. Because errors are sparse, a "repair nothing" system would have low false-repair rate but zero recall — so CleanBench results must always be reported as a **precision/recall trade-off**, never as false-repair rate alone.
- **Risk.** Availability and licence may change or be incomplete; if the data cannot be obtained under usable terms, document that and rely on D1 + D3 + D4. Do not claim CleanBench results in the thesis unless the harness actually ran on it.

### 2.4 D3 — Synthetic corruption bundle (our controlled ground truth)

**Inputs:** a set of "clean" base tables. Clean bases come from (a) our own synthetic domain generator (D4), (b) clean halves of public datasets where licences allow derived versions (kept local), and (c) simple tables generated to cover edge cases (all-unique keys, heavy missingness, Unicode names, mixed scripts — no real personal data).

**Corruption generator** (deterministic, seeded, versioned `corruptor@1`): applies a **recorded** corruption plan so that every dirty cell has an exact label and expected repair. Each corruption record stores: `dataset`, `table_id`, `row_id` (in dirty table), `column`, `corruption_type`, `original_value`, `corrupted_value`, `expected_fix` (exact value or allowed set, or `null` when the original is unrecoverable), `detectable_by` (expected detector ids), `severity_expected`.

| Corruption type (taxonomy id) | Example | Recoverable to exact original? | Notes |
|---|---|---|---|
| `missing_values` (MCAR / MAR / clustered) | blank out 5–20% of a column | depends field (keys/constants recoverable via context; free text not) | Test both recoverable (e.g., product → category lookup, state from ZIP-like code) and unrecoverable cases; unrecoverable must be **flagged, not guessed** |
| `representation_inconsistency` | dates as `dd/mm/yyyy` vs `yyyy-mm-dd`; currency symbols; case styles | yes when unambiguous | Include ambiguous dates (`03/04/2024`) that must **not** be auto-repaired |
| `invalid_format` | malformed email, phone with letters, malformed SKU | usually no (flag only) or yes if pattern-defined | |
| `type_inconsistency` | numbers stored as `"1,234.50"` or `"N/A"` in numeric column | yes when parsing is unambiguous | |
| `invalid_category` | `"Californa"`, `"califorina"` vs allowed list `California` | yes with high confidence via dictionary | Include values that should stay (new valid category) to test over-repair |
| `invalid_range` / `outlier` | age 187, amount −99999, one extreme order value | outlier: flag only (value may be real); invalid hard range: flag/null | Ground truth distinguishes "true outlier but valid" from "corrupted value" |
| `duplicate_rows` | exact duplicate transaction rows at 2–10% | duplicate row ids known; keep-one policy recorded | Include legitimate repeated rows (e.g., two identical small purchases on the same day with different order ids) to test false-positive dedupe when key included |
| `duplicate_entities` / name variants | same customer with `"J. Smith"`, `"John Smith"`, email case/whitespace variants; and **hard negatives**: different family members sharing phone/address, namesakes | canonical entity id known | Basis for Phase 2 ER evaluation and false-merge measurement |
| `unit_inconsistency` | weights in kg/lb, amounts in different currencies without column | only when unit column/rule exists | Ambiguous cases must be flagged |
| `record_conflict` | same entity, conflicting non-null DOB/address across files | no automatic pick without recency/source rule | Phase 2 |
| `referential_integrity` (orphans) | order with customer_id missing from master; product code absent | flag only or lookup by name if rule provided | Phase 2 cross-file checks |
| `schema_violation` | renamed columns (`Customer ID` → `cust_id`, `Order Date` → `order_dt`), reordered columns, extra whitespace headers, duplicate header names, trailing totals row | n/a (alignment/structure) | Header/row-structure corruptions also exercise ingestion |
| `functional_dependency_violation` | ZIP ↔ city mismatch | with dictionary maybe | Phase 2 |
| Adversarial values | prompt-injection strings; formula-injection strings; `<script>`; 300-char strings; emoji; zero-width chars; numeric strings with leading zeros (ZIP codes) | n/a | Must not crash, must not execute, must not strip leading zeros |

**Manifest format (planned `corruption_manifest.json`):**

```json
{
  "manifest_version": "1.0",
  "seed": 42,
  "corruptor_version": "corruptor@1",
  "base_table": {"id": "sales_jan_clean", "source": "synthetic_domain_v1", "sha256": "..."},
  "dirty_table": {"file": "sales_jan_dirty.csv", "sha256": "..."},
  "corruptions": [
    {"row_id": 17, "column": "Order_Date", "type": "representation_inconsistency",
     "original_value": "2024-01-05", "corrupted_value": "05/01/2024",
     "expected_fix": "2024-01-05", "recoverable": true,
     "expected_detectors": ["representation_inconsistency@1"]}
  ],
  "valid_cells_exposed": 10340,
  "notes": ["Ambiguous dates deliberately injected and marked recoverable=false."]
}
```

**Splits and leakage control:** development and test sets are separated **by base table/domain**, not by random cell. Tuning detector thresholds on the test split is forbidden; any threshold change is followed by a new untouched split or reported as test-set tuning. Corruptions are stratified across corruption type and error rate (e.g., 1%, 5%, 15%) so results are reported per stratum, not only pooled.

### 2.5 D4 — Domain multi-file bundle (demo + task-level evaluation)

A realistic, fully synthetic business scenario mirroring the proposal's demonstration:

```mermaid
flowchart LR
    C["customer_master.xlsx<br/>(~1,200 customers)"] --> S
    P["product_inventory.csv<br/>(~150 products, categories)"] --> S
    J["sales_january.xlsx<br/>(~5,000 lines)"] --> S
    F["sales_february.csv<br/>(~4,800 lines, different headers)"] --> S
    R["returns.xlsx<br/>(~250 lines)"] --> S
    S["Expected clean integrated table<br/>+ ground-truth answers<br/>+ corruption manifest"]
```

- **Designed corruptions:** renamed/reordered columns across months (`cust_id` vs `Customer Number`, `amt` vs `Amount (INR)`, date formats mixed, whitespace/case variants); exact duplicate order lines; a handful of near-duplicate customers (same email with different formatting; one shared family phone hard negative); missing emails/regions on a subset recoverable from the customers master; invalid category typos; mixed date formats with deliberate ambiguous dates (`03/04/2024` with no rule → must be preserved and flagged); one extreme `amount` that is *legitimately large* (bulk order) and one that is a data-entry error; a product code with unit mismatch; returns referencing orders; a totals row at the bottom of one sheet.
- **Expected task outputs (ground truth) — split by phase:** computed from the clean master tables by an independent reference script (`evaluation/reference_answers.py`), **not** by DataRescue code.
  - **Phase 1 per-dataset tasks** (implementable with Phase 1 single-dataset operations): e.g., per-file exact duplicate order-line count and cleaned duplicate removal on `sales_january`, standardising mixed date formats and flagging/preserving ambiguous dates in `sales_february`, correcting category typos against a confirmed dictionary in `product_inventory`, cleaning/validating `customer_master` individually, and single-dataset aggregates (e.g., cleaned January gross amount total, row counts, unique order ids after dedupe). Phase 1 evaluation **does not claim** integrated five-file analytical correctness.
  - **Phase 2 integrated cross-file tasks** (require Phase 2 `align_and_concat`/`join_lookup` operations and approved relationships): monthly net revenue by month (sales minus returns), unique purchasing customers per month, top-5 product categories by net revenue, and a customer-level summary table.
- **Do not put the answers or manifest in the uploaded files.** During demos only the dirty files are uploaded; Phase 1 multi-file runs clean each dataset individually and produce basic schema candidates only.

### 2.6 D5 — Public schema matching and entity resolution benchmarks (Phase 2)

- **Schema matching (D5a).** Valentine benchmark pairs (joinability and unionability scenarios) provide labelled column correspondences. We report precision/recall/F1 on matched columns and on joinable-table decisions. Verify each scenario's licence and note that Valentine includes fabricated dataset pairs; report results per scenario family.
- **Entity resolution (D5b).** Standard Magellan/DeepMatcher-style pair sets (e.g., DBLP-ACM, Amazon-Google, Abt-Buy, Walmart-Amazon) with train/valid/test splits. We evaluate **unsupervised/zero-label** matching (normalisation + blocking + comparators + threshold) and optional Splink in Phase 2; if any labelled examples are used for threshold selection, that uses the train split only. Licence check per dataset before use; do not redistribute.
- **Our own ER test:** the multi-file bundle's customer duplicates and hard negatives (exact canonical ids known), which lets us measure **false merges** on realistic shared attributes.

### 2.7 D6/D7 — External references and optional robustness sets

- **AutoDCWorkflow benchmark (D6):** useful as a reference point for task/purpose-level evaluation and is on the **published-systems baseline shortlist** (B6) alongside any runnable CleanAgent/UniClean-style system. AutoDCWorkflow and TR-Agent (2026) are compared explicitly in [02](./02_Existing_Solutions_and_Research.md) §4.1; their access/licence/full-text status must be verified before any final thesis claim. We will not claim head-to-head results unless we can run their released harness on released data under acceptable terms (check access/licence at thesis time).
- **UniClean citation caution:** the PVLDB 2025 paper (Ding et al.) and a separate ICDE 2025 UniClean paper must be distinguished; read the full text and verify bibliographic metadata before citing results or code.
- **UCI/OpenML tables (D7):** optional robustness checks for profiling/detection on real distributions with no or weak labels. Licence recorded per dataset. Never used for headline claims without ground truth.

---

## 3. Metric definitions

Notation: **error cell** = `(row, column)` labelled as corrupted in the manifest; **valid cell** = any cell not labelled corrupted. All metrics computed at the cell level unless stated; issue-level metrics where appropriate. Macro averages weight each dataset × issue-type stratum equally; micro averages pool all cells.

### 3.1 Detection (RQ0, RQ4, RQ5)

A detected issue has a type and an affected-row/column set. For cell-level scoring, an error cell is **detected** if it falls under at least one issue of the matching family (`issue_type` or mapped detector group) and affected rows. Valid cells flagged are false positives.

| Metric | Formula | Notes |
|---|---|---|
| Detection precision (per type / macro / micro) | `TP_cells / (TP_cells + FP_cells)` | A flagged valid cell counts as FP |
| Detection recall | `TP_cells / (TP_cells + FN_cells)` | |
| Detection F1 | `2PR/(P+R)` | Primary detection summary |
| Out-of-scope abstention rate | share of labels of a type the system marks "not checked" | Honest reporting for types we deliberately do not detect |

### 3.2 Repair safety and repair quality (primary)

**Runtime validation versus offline evaluation — do not conflate them.** The *runtime validation engine* ([09](./09_Data_Processing_Workflow.md) §8) gates activation before a candidate version becomes `active`: it checks operation scope (`operation_scope_guard`), untouched rows, null increases, duplicate reintroduction, distribution/aggregate drift, structural integrity, operation postconditions and deterministic task-expectation checks. It never produces FRR/precision/recall. Those are **offline evaluation metrics** defined here and computed only by the evaluation harness by comparing run outputs against the corruption manifest/ground truth for an experiment. The offline harness measures how often the system's executed operations repair or harm cells; the runtime validator measures whether a candidate satisfies declarative safety invariants without knowing ground truth.

| Metric | Definition | Why it is primary |
|---|---|---|
| **False-repair rate (FRR)** | **valid cells incorrectly modified** (value changed on a non-corrupted cell) **÷ valid cells exposed to a repair operation** (cells covered by at least one executed operation on a non-corrupted cell). Reported with numerator and denominator. **Computed offline from the corruption manifest.** | The proposal's critical safety metric: a repair that damages good data is worse than a missed repair. |
| False-repair count (absolute) | raw count of valid cells modified (**offline, vs manifest**) | Transparent absolute figure alongside the rate |
| **Repair precision** | correctly repaired cells (those whose new value equals the ground-truth `original_value`) ÷ all cells modified by executed operations | "When we change something, how often is it right?" |
| Repair recall (recoverable errors) | correctly repaired cells ÷ recoverable corrupted cells exposed | Reported separately for exact-recoverable corruptions |
| Unsafe-repair rate | executed ops that modify a row/column outside the issue's scope, or use a forbidden op class (delete/merge/ambiguity imputation) | Should be 0 by construction; a test confirms |
| **Task-answer correctness** | 1 if the system's computed answer(s) equal the reference on the requested outputs within exact match (counts, categorical rankings) or relative tolerance (e.g., ≤ 0.5% for currency sums, configurable and pre-registered); else 0 (per answer item); report per item and overall. Phase 1 scores **per-dataset** tasks; Phase 2 scores integrated cross-file tasks. | "Did the cleaned data let the user get the right answer?" |
| **Integrity pass rate** | critical validation postconditions passed ÷ critical postconditions checked, on outputs produced by the system | Also measured as **blocked-run rate** on deliberately harmful plans |
| Transformation success rate | executions completing with `completed` status ÷ executions attempted (excluding validation-blocked, reported separately) | Reliability |
| Validation effectiveness (RQ5) | share of a curated set of harmful plans correctly blocked; false-block rate on known-good plans | Uses injected harmful plans (see §5.4) |

**Exposure definition matters.** "Valid cells exposed" is the number of valid cells that the executed plan *attempted to touch* (i.e., lying in the operation's target scope after selectors, including cells the operation left unchanged), not just cells it changed. Report both FRR (changed valid cells ÷ exposed valid cells) and *destructive FRR* (valid cells whose value actually changed ÷ exposed valid cells) so readers can see the difference.

### 3.3 Schema matching (RQ2, Phase 2)

| Metric | Definition |
|---|---|
| Column-match precision / recall / F1 | Predicted confirmed correspondences vs labelled pairs (1:1 matching; per scenario macro and micro) |
| Relationship classification accuracy | join/union/unrelated decisions on table pairs |
| Candidate recall@k | true correspondences appearing in top-k candidates (measures whether the UI hides the right match) |
| Wrong-confirmation rate | confirmed mappings by reviewers that are wrong (user study) |

### 3.4 Entity resolution (RQ3, Phase 2)

| Metric | Definition |
|---|---|
| Pairwise precision / recall / F1 | on labelled pairs at the chosen threshold (with threshold sweep curves) |
| **False-merge rate** | non-matching pairs placed in the same cluster ÷ all pairs placed in the same cluster; and **cluster-level false merge rate** = clusters containing ≥ 1 wrong member ÷ approved clusters |
| B-cubed precision / recall / F1 | cluster evaluation robust to cluster-size imbalance |
| Pair completeness / reduction ratio | blocking quality |
| Auto-merge harm | wrong merges that would occur if all `strong_evidence` candidates were auto-approved (should be 0 by policy; measured on benchmarks) |

### 3.5 Efficiency and human factors

| Metric | How measured |
|---|---|
| End-to-end wall time | seconds from run creation to report ready, per dataset size bucket |
| Stage latencies | profiling / detection / matching / planning / execution / validation / reporting (from `run_events`/jobs) |
| Dry-run preview latency | p50 / p95 per operation on 100k rows (target ≤ 5 s, to be measured) |
| Peak memory | worker RSS sampled during job (psutil), per stage |
| LLM usage | calls, tokens in/out, estimated cost per run/task from `llm_calls`; count of fallbacks |
| Recipe repeat cost (RQ6) | repeat-run wall time and LLM calls with vs without recipe |
| Human approval rate | approved / (approved + rejected + deferred) operations, per risk level and confidence label |
| Review effort | operations reviewed per run; estimated/tracked seconds per decision (user study, n ≥ 5, Phase 2) |
| Confidence-label calibration | for `strong_evidence`/`candidate` on benchmark tasks: empirical correctness rate per label, Brier score / expected calibration error where numeric scores exist |

---

## 4. Baselines

All baselines receive **the same task instruction, the same input files and the same authorised reference material** (data dictionary/rules where the condition allows). Each baseline is run on the same test splits. Results are reported for the full test suite and per dataset family.

| ID | Baseline | Implementation (evaluation harness only) | Purpose |
|---|---|---|---|
| **B1** | **Analyst pandas workflow** | A fixed, documented pandas script per task written by the student to represent competent manual cleaning (no DataRescue code), reviewed once for correctness; no adaptation per test instance | Realistic upper reference for task answers and a strong "what a human writes" comparison for time/effort; not expected to expose approval logs |
| **B2** | **Rule-based deterministic cleaning** | Fixed rules: trim/case-normalise, parse known date formats, exact-duplicate removal, drop/flag missing, IQR flagging; no schema matching/ER; no validation gates | Tests the value of our evidence-based planner, approval, validation and cross-file capabilities over plain rules |
| **B3** | **Single LLM prompt → plan/script** (with safe execution wrapper) | One prompt containing the same **value-free context card** (no raw cell values or sample rows — same policy as the product for external and local providers) + user objective text, asking for a JSON plan in our operation schema; executed only through the allowlisted registry (so it cannot run arbitrary code); **no** validator gating for the "raw" variant and a "guarded" variant for comparison. An optional exploratory sample-values variant may be run **only on fully synthetic D3/D4-derived data in a separately isolated experiment**, clearly labelled, never on public/real datasets and never in the product. | Tests whether our structured pipeline, evidence and validation add safety over "just ask an LLM" |
| **B4** | **LLM workflow without structured rules / retrieved context** | Same as the LLM configuration of DataRescue but with `rules`/retrieval empty | Answers RQ4 / ablation A1 |
| **B5** | **DataRescue ablations** | Variants removing one component at a time (A1–A6 below) | Answers RQ2–RQ7 |
| **B6** (optional) | **Published system or released implementation** | Shortlist: AutoDCWorkflow (Findings EMNLP 2025) benchmark/harness if released under usable terms; a Raha-style detector; CleanAgent/UniClean (clarify PVLDB 2025 vs separate ICDE 2025 UniClean paper) if runnable under compatible licences and inputs; TR-Agent (2026) as comparison only if code/data/access permit. Only if feasible within thesis scope; otherwise cite published numbers with dataset/config differences disclosed and never fabricate comparability | Positioning; never fabricate comparability |

**Fairness rules:** identical inputs, identical task prompts, identical ground truth, same machine; LLM baselines use the same model, temperature and budget; B3's prompt is written carefully and piloted (not a straw man) and the prompt text is included in the appendix. B1's time includes writing and running the script; B2–B4 are measured on runtime; the comparison of *effort* is discussed qualitatively unless a user study is done.

---

## 5. Ablation experiments

| ID | Component removed / varied | Question | Phase available | Primary metrics |
|---|---|---|---|---|
| **A1** | Structured rules / retrieved business-rule context | Do rules/retrieval improve repair precision and reduce unsupported repairs? | Phase 1 (no structured rules) / Phase 3 (no RAG) | Repair precision, FRR, unsupported-op rate, approval rate |
| **A2** | Cross-file schema evidence (name+type only vs full multi-signal scorer) | Does value-overlap/pattern/distribution evidence improve matching? | Phase 2 | Schema-matching F1, candidate recall@k |
| **A3** | Cross-file entity resolution (within-file exact/near duplicates only) | How much does cross-file linkage add beyond within-file duplicate detection? | Phase 2 | Task-answer correctness, ER-specific counts (e.g., customer counts), false merges |
| **A4** | Approval policy (approve-all vs review-all human/simulated decisions vs selective policy) | How much do review steps reduce false merges/risky changes, and at what effort? Selective/auto-approval policies are studied only with simulated or real reviewer data in Phase 2/3, not shipped in Phase 1 | Phase 1 simulated reviewer (review-all) + Phase 2 user study / Phase 3 policy evaluation | FRR, false-merge rate, approval rate, review effort |
| **A5** | Validation suite (with vs without runtime checks / with activation gating disabled) | Does validation catch harmful transformations? | Phase 1 | Harmful plans blocked, false blocks, integrity pass rate on activated outputs |
| **A6** | Reusable recipe cache (fresh run vs apply approved recipe) | Does reuse reduce repeat cost/latency without hurting correctness? | Phase 2 | Repeat-run latency, LLM calls/tokens, output equality, compatibility guard accuracy |
| **A7** (added) | LLM on vs off (same pipeline) | Does the LLM add measurable value for structured-objective templates / plan suggestion / semantic matching on our tasks? | Phase 1 (stub only) → Phase 3 | Task-answer correctness, unsupported ops, calls/tokens, latency |

The LLM-off configuration is also the **product default**; A7 detects if an LLM feature does not justify its privacy/cost/latency price, in which case it stays optional or is cut.

---

## 6. Evaluation protocol

```mermaid
flowchart TB
    A["1. Freeze datasets + manifests<br/>(licences, SHA-256, splits)"] --> B["2. Freeze task specs<br/>(objectives, expected answers)"]
    B --> C["3. For each system/baseline × dataset × seed:<br/>run in clean environment, capture JSON outputs"]
    C --> D["4. Score automatically:<br/>detection, FRR, repair precision, task answers, integrity, cost"]
    D --> E["5. Human review where needed:<br/>approval simulation / user study / spot check"]
    E --> F["6. Aggregate: mean, variance, 95% CI, per-stratum tables"]
    F --> G["7. Ablations A1–A7 + statistical tests"]
    G --> H["8. Record threats, failed hypotheses, negative results"]
```

**Steps in detail:**

1. **Preparation.** Download/construct datasets; record source, licence, version, SHA-256; generate D3/D4 with fixed seeds; freeze development vs test splits in `evaluation/manifests/`.
2. **Task specification.** Each evaluation case = `{case_id, files, objective_text, rules[], expected_outputs, scoring}`. Task specs are JSON, versioned and committed (except licence-restricted data paths).
3. **Runs.** For each (system, case, seed) the harness invokes the system's public API (or the evaluation adapter) and captures: issues, recommendations, proposed plan, simulated approval decisions (see §6.1), executions, change set, validation report, artifacts, and run metadata. Every run uses a fresh temporary `DATA_DIR` for isolation.
4. **Approval simulation (default).** To compare pipelines reproducibly under Phase 1 **review-all** (no auto-approval exists in the product), the harness applies a documented simulated reviewer policy: approve iff confidence ∈ {`rule_confirmed`, `strong_evidence`} and risk ≤ medium; reject otherwise (approximates a careful analyst). Variants: approve-all, reject-all, and (for RQ7 only) a hypothetical selective/auto-approval policy as a counterfactual analysis — clearly labelled as an evaluated policy proposal for Phase 2/3, not a Phase 1 product state. The policy is fixed before seeing test results; user studies supplement it in Phase 2.
5. **Scoring.** The scorer compares actual changes to the manifest: cells changed, whether changed cells were corrupted, whether new values equal ground truth, task answers vs reference answers. Scoring code is tested against hand-crafted examples.
6. **Cost capture.** Wall time per stage, worker RSS samples, LLM calls/tokens/cost, job failures/retries from DB/events.
7. **Repetition.** Each case runs with ≥ 3 seeds for the deterministic system (determinism test: identical checksums expected) and once per LLM/prompt seed for LLM conditions; report variance across seeds/cases.
8. **Reporting.** Tables are generated from result JSON (`evaluation/results/<run_id>/summary.md`) — never hand-typed numbers into the thesis without the script. A small results registry in the repo tracks date, commit SHA, dataset versions, model versions.

### 6.1 Keeping the reviewer simulation honest

The harness's simulated reviewer uses only information available to a real user (issue evidence, recommendation rationale, confidence label, risk level, expected impact, dry-run preview). It never reads the corruption manifest. The user study (Phase 2, n ≥ 5 classmates/supervisor) repeats a subset with real people to check whether the simulated reviewer's behaviour is representative.

### 6.2 Harmful-plan injection set (RQ5)

A set of 12–20 crafted plans (each applied to a clean or known-clean dataset) to verify that validation blocks bad transformations:

| Harmful plan | Expected blocking check |
|---|---|
| Delete/blank 30% of rows via a too-broad `replace_values`/filter-like predicate | `null_increase_guard`, `row_count_guard`, `task` aggregate drift |
| Apply a too-broad constant/dictionary `fill_missing` on a 40% missing column (Phase 1) or mean/median imputation (Phase 2 variant) | `null_increase_guard`/`distribution_shift_guard`, blocked or flagged as high risk before execution |
| Parse dates with the wrong day/month order | `operation_postcondition` parse check + `operation_scope_guard` |
| Convert currency by wrong factor (Phase 2) | `aggregate_drift_guard`, `distribution_shift_guard` |
| Merge distinct customers (false merge, Phase 2) | ER risk policy requires approval; `untouched_rows_identity_guard`/`entity_merge` postcondition |
| Normalise categories to a value that collapses two distinct categories | `task` category-count check, `distribution_shift_guard` |
| Change 60% of valid cells in a column with a "normalise text" no-op-looking operation | `operation_scope_guard` |
| Re-introduce duplicate rows (e.g., align/concat with overlapping data, Phase 2) | `duplicate_reintroduction_guard` |
| Drop a required key column (Phase 2 op) | `schema_postcondition` |
| Untouched rows changed by a buggy selector | `untouched_rows_identity_guard` |

*(These are offline evaluation probes against the runtime validation engine; the engine itself does not know ground truth. `operation_scope_guard` replaces the earlier name `valid_cell_modification_guard`.)*

Each case has a known expected outcome (`blocked` or `allowed-with-warning`); the false-block rate is computed on the **valid** plans (e.g., the reference cleaning plan for each dataset) that must complete without blocking.

---

## 7. Statistical reporting

- **Descriptive:** per dataset × metric: `n`, mean, SD (across cases/seeds or across tables where the table is the unit), median for skewed timings, min–max.
- **Uncertainty:** 95% confidence intervals. For ratios/counts pooled over cells, cluster-bootstrap by **table/dataset** (resample tables with replacement, 2,000 resamples) so intervals reflect dataset-level variation rather than pretending thousands of cells from one table are independent. For means over cases, report t-intervals or bootstrap.
- **Comparisons:** paired tests across the same test cases — McNemar's test for binary outcomes (e.g., task-answer correct/incorrect), Wilcoxon signed-rank for paired continuous metrics (runtime, FRR per case); report effect sizes and confidence intervals, not only p-values. With small numbers of datasets (≤ 15 tables), p-values are exploratory and stated as such.
- **Multiple comparisons:** primary outcomes (FRR, task-answer correctness) are pre-specified; secondary metrics are labelled exploratory.
- **No cherry-picking:** report all test cases, including failures and crashes (counted as unsuccessful, listed separately). If a case is excluded, the reason and count are stated.
- **Units of analysis:** detection/repair metrics are cell-level but clustered by table (CI by table); task-answer correctness is case-level.

---

## 8. Initial targets (planning targets, NOT results)

These are design targets for the MVP evaluation, to be revised after the first real measurements. They are not claims.

| Metric | MVP (Phase 1) target | Rationale |
|---|---|---|
| False-repair rate on controlled test set (D3, Phase 1 deterministic rules ops, simulated review-all) | **≤ 0.5%** of exposed valid cells; **0** destructive changes to valid cells for `rule_confirmed` low-risk ops | Safety is the selling point; any valid-cell change must be rare and explainable |
| Auto-approved operations | **Not applicable in Phase 1** — no auto-approval exists in the MVP. Any selective/auto-approval policy is deferred to Phase 2/3 and can only be proposed if labelled/calibration evaluation shows no increase in FRR vs review-all (and never for deletes, merges, identifier/date imputation, unit conversion or ambiguous dates). | Avoids claiming a safety result for a feature that is not built |
| Repair precision (recoverable corrupted cells, executed ops) — offline vs manifest | **≥ 95%** | |
| Detection F1 on clearly patterned corruptions (representation, type, exact duplicates) with the Phase 1 8 core detectors | **≥ 0.90** | These are deterministic patterns |
| Detection F1 on fuzzy corruptions (typos, invalid categories without dictionary) | **≥ 0.75** | Fuzzy detectors are candidate generators |
| Task-answer correctness on D4 | Phase 1: **100%** on requested **per-dataset** aggregates for the reference plan under simulated review-all; Phase 2: integrated cross-file aggregates | The demo scenario must work within the claimed scope |
| Harmful plans blocked (RQ5) | **100%** of injected harmful plans; false-block rate on valid reference plans **≤ 5%** | Runtime validator must catch harm without blocking legitimate work |
| Originals unchanged | **100%** (checksum test) | Invariant |
| Determinism | identical checksums for repeated runs with same input/plan/seed | Reproducibility |
| Profiling 100k × 30 CSV | ≤ 30 s on developer laptop (target pending benchmark) | From NFRs in [01](./01_Project_Vision.md) |
| Dry-run preview 100k rows | ≤ 5 s p95 (target pending benchmark) | From NFRs |
| Full run on D4 (5 files, ~11k rows total) | ≤ 3 min end-to-end without LLM (target pending benchmark; Phase 1 per-dataset runs) | Demo responsiveness |
| Zero-LLM operation | 100% of MVP evaluation passes with `LLM_ENABLED=false` | Product default |
| LLM usefulness (Phase 3 only) | LLM task features either beat deterministic fallback by a pre-declared margin on their metric or are documented as not worth the cost | Honest feature evaluation (A7) |

---

## 9. Evaluation harness design (planned tool layout)

Planning-only note: the harness lives outside the application package to avoid coupling evaluation logic to product code.

```text
evaluation/
  datasets/            # git-ignored downloads; manifest.json + LICENSES.md tracked (no restricted data)
  manifests/           # corruption manifests, task specs, expected answers
  generators/          # domain data generator, corruptor@1, reference_answers.py
  adapters/            # thin clients calling the public API or a documented internal entry point
  baselines/           # B1 pandas scripts, B2 rules, B3/B4 LLM prompts
  scoring/             # metric implementations + unit tests on hand-crafted fixtures
  results/             # timestamped result JSON + generated markdown tables (commit summaries, not raw data)
  run_suite.py         # CLI: select suites, systems, seeds; writes results/
```

- **Adapter contract:** each system under test exposes `run_case(case_dir, task_spec, config) -> RunOutput` containing issues, candidate mappings, recommendations, plan, approval decisions, execution log, resulting version/table, validation report, artifacts, timings. DataRescue's adapter uses only the public REST API (so the harness doubles as an end-to-end API test) or the same service layer the API uses.
- **Scoring tests:** every metric has unit tests with hand-computed examples (e.g., a 10-cell table with 2 corrupted cells and 1 false change yields known FRR/precision).
- **Result schema:** `{run_id, date, commit, dataset_version, system, config, case_id, seed, metrics{...}, raw_counts{...}, artifacts_paths, notes}`; one JSON per case + an aggregate summary.
- **CI:** a fast smoke evaluation (small synthetic cases, scoring only, < 2 min) runs on every push once the harness exists; full suites are run manually before milestones and results committed as summaries.
- **Version pinning of evaluation artefacts:** manifests, generator version, scorer version, prompt versions and dataset hashes are recorded with every result so tables in the thesis are traceable.

---

## 10. Data management, ethics and reproducibility

- **No real personal data in our own datasets.** D3/D4 are synthetic; public datasets may contain personal information (e.g., hospital/Raha tables, CleanBench tables). They are stored locally only. **Product policy sends no raw cell values or sample rows to any LLM (external or local)**; hosted-LLM experiments use only the value-free context card, so no raw personal data leaves the machine. Any exploratory sample-values LLM baseline is restricted to fully synthetic datasets in a separately isolated experiment and is labelled as not a product configuration.
- **Licences.** Each dataset's licence and citation are recorded; restricted datasets are excluded from the repository and from any artifact bundle. The thesis includes a dataset table with source, licence, version and date accessed.
- **Reproducibility.** Deterministic seeds, pinned dependency versions, dataset SHA-256s, recorded model/prompt versions, one-command re-run documented. Where public data changes upstream, the recorded hash and download date define the version used.
- **Negative results are reported.** If a feature (e.g., LLM plan suggestion, RAG in Phase 3) does not improve metrics or harms privacy/latency, that finding is reported and the feature remains optional or is removed.
- **Ethics.** User study (Phase 2) uses classmates/supervisor on synthetic data only; informed consent, no performance evaluation of individuals, anonymised responses.

---

## 11. Threats to validity

| Threat | Mitigation / disclosure |
|---|---|
| Synthetic corruptions may be simpler than real errors | Include D1 (Raha) and D2 (CleanBench) natural errors; report per-stratum results; avoid generalising beyond tested distributions |
| Sparse-error benchmarks make FRR look trivially low | Always report precision/recall together; report absolute false-repair counts and exposure denominators |
| Simulated reviewer ≠ real users | Fixed pre-declared policy, user study in Phase 2, report both |
| Test-set tuning | Split by table/domain; freeze splits; record every change |
| Small number of datasets | Cluster bootstrap by table; report per-dataset tables; treat p-values as exploratory |
| LLM non-determinism and provider changes | Record model name/version, temperature, prompt version; run ≥ 3 seeds; deterministic fallback is the baseline |
| Benchmark licence/availability changes (CleanBench data terms, AutoDCWorkflow access, Magellan/DeepMatcher pair licences, Valentine terms, uniClean PVLDB vs ICDE citation) | Verify licences/access and read full texts at use time; if unavailable, document and fall back to D1/D3/D4; never fabricate numbers or comparability |
| Scorer bugs | Unit tests on hand-crafted examples; manual spot checks on 20 random changes per suite |
| Publication-style results fatigue | Keep MVP evaluation focused: D3 + D4 + Raha subset first; expand only when the harness is stable |

---

## 12. What is measured when

| Phase | Evaluation work | Deliverable |
|---|---|---|
| **Phase 1 (MVP)** | D3 synthetic corruption bundle + **D4 per-dataset tasks** (all implementable with Phase 1 single-dataset operations) + Raha subset; runtime validator tested with the harmful-plan injection set; metrics: detection P/R/F1 on the 8 core issue types, **offline** FRR/repair precision via manifests, per-dataset task-answer correctness, integrity/block rate, determinism, runtime/memory, zero-LLM operation; ablations A1 (no rules), A4 (review-all approval variants), A5 (validation); baselines B1/B2; B3 guarded vs unguarded only if a value-free LLM provider is available (otherwise documented as not run). **Not in Phase 1:** integrated cross-file tasks, schema-matching/ER benchmark metrics, auto-approval metrics. | Evaluation harness + tables in thesis + demo metrics |
| **Phase 2** | Integrated D4 cross-file tasks (align/join, monthly net revenue); schema matching on D4 + Valentine subset (A2); ER on D4 hard negatives + ER benchmark pairs (A3); recipes repeat-run (A6); user study (n ≥ 5) for approval effort; AutoDCWorkflow benchmark / B6 system shortlist if access and licence confirmed; selective approval policy study on labelled data only (never shipped before evaluation); CleanBench subset if licence/availability confirmed | Phase 2 results chapter |
| **Phase 3** | Structured rules vs RAG (A1); LLM tasks on/off (A7) with value-free context card; LLM `parse_objective` vs structured form/templates; LLM planner vs deterministic planner; confidence calibration; auto-approval policy evaluation only if labelled evaluation supports it; cost/latency | Phase 3 evaluation |
| **Phase 4** | Scale/large-file tests via connectors; multi-user/role tests; operational metrics (queue latency, failure rate) | Production-readiness report |

---

## 13. Decisions reflected here

- Evaluation is part of the MVP Definition of Done, not an afterthought ([12_Development_Roadmap.md](./12_Development_Roadmap.md)).
- False-repair rate is a **primary offline** metric alongside detection F1 and task-answer correctness (consistent with [01](./01_Project_Vision.md) §10 and [02](./02_Existing_Solutions_and_Research.md) §11); it is separate from runtime validation guards.
- Phase 1 evaluation claims cover per-dataset cleaning/validation tasks; full multi-file analytical integration is Phase 2.
- CleanBench/AutoDCWorkflow/TR-Agent/Magellan/DeepMatcher/Valentine are used only after licence/access verification and full-text reading; UniClean PVLDB 2025 vs separate ICDE 2025 paper must be distinguished; no fabricated benchmark numbers, and 2026 papers are cited from metadata only until full texts are read.
