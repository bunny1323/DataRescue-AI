# 09 — Data Processing Workflow

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Specification of algorithms, policies and end-to-end workflow. No code exists.
> **Covers:** Core capabilities A–J and the full user journey (§12).
> **Related:** [03_System_Architecture.md](./03_System_Architecture.md) · [05_AI_and_Agent_Architecture.md](./05_AI_and_Agent_Architecture.md) · [06_Database_Design.md](./06_Database_Design.md) · [11_Datasets_and_Evaluation.md](./11_Datasets_and_Evaluation.md)

---

## 1. Pipeline overview and shared contracts

```mermaid
flowchart LR
    ING["A. Ingestion: raw-first snapshot v1 with __row_id"] --> PROF["B. Profiling: profile JSON + quality snapshot"]
    PROF --> DET["C. Detection: issues with evidence"]
    PROF --> MATCH["D. Schema matching: candidate relationships (Phase 1 basic / Phase 2 full)"]
    DET --> REC["F. Recommendation engine: recommendations"]
    MATCH --> REC
    RULES["Structured rules (data dictionary, policies)"] --> REC
    REC --> HITL["G. Human-in-the-loop: review, preview, approve, edit, reject, defer"]
    HITL --> EXEC["H. Execution: approved typed ops on working copy to new version"]
    EXEC --> VALID["I. Validation: independent checks + regression guards + task checks"]
    VALID --> REP["J. Reporting: report, comparison, exports, recipe, log"]
    VALID -->|"blocking failure"| HITL
```

**Shared contracts used throughout:**

| Contract | Rule |
|---|---|
| Row identity | Every data row carries `__row_id` (stable integer per dataset; assigned at ingestion 1..N) and `__source_row` (original file/sheet row number incl. header). All evidence and changes reference `__row_id`. |
| Raw-first storage | v1 dataset versions store every column as UTF-8 string (`null` for empty), regardless of inferred type. Type inference is *reported*, never silently applied. Typed values exist only after an approved `cast_type`/`standardize_date` operation in a derived version. |
| Version immutability | Every version is a new Parquet blob; parent pointer recorded; originals never modified. |
| Evidence IDs | Issues, recommendations, plan operations, rules, relationships are UUIDs; LLM or human plans reference IDs only, never free-text targets. |
| Determinism | Given the same input version, operation, parameters, and seed, output bytes are identical. Any stochastic routine uses a recorded seed. |
| Metadata versions | Detector IDs, profile schema version, quality formula version, prompt versions and operation registry version are persisted with results. |

---

## 2. Capability A — Data Ingestion

### 2.1 Accepted formats and limits (MVP)

| Item | MVP rule |
|---|---|
| Formats | `.csv`, `.tsv` (delimiter sniffed), `.xlsx` (Office Open XML). `.xls`, `.xlsm`, `.xlsb`, `.xls` or password-protected files are rejected with an actionable message |
| File size | ≤ `MAX_UPLOAD_MB` (default 50 MB) per file; ≤ 10 files per request |
| Sheet limits | ≤ 250,000 rows (data rows), ≤ 50 columns, ≤ 20 sheets; parse timeout 120 s; reject when exceeded (`upload.limit_exceeded`) |
| Compression guard (xlsx) | Total uncompressed size ≤ 200 MB; compression ratio ≤ 100:1; zip entry count ≤ 2,000; reject otherwise (zip-bomb defence) |
| Macro/formula safety | Reject any workbook containing `xl/vbaProject.bin`; open with `keep_links=False`; formulas are read as cached values only; cells whose formula has no cached value import as `null` with a validation warning |
| Storage names | Server-generated blob keys; original filename stored as metadata only (sanitised for display/download) |

### 2.2 Validation and probe pipeline (per uploaded file)

```mermaid
flowchart TB
    U["Stream upload to tmp with hard byte cap"] --> EXT["Extension vs allowlist"]
    EXT --> MAGIC["Magic-byte / container check"]
    MAGIC --> GUARD["Archive guards: ratio, entries, uncompressed size (xlsx)"]
    GUARD --> PARSE["Parse probe: sheets or CSV sample"]
    PARSE --> ENC["Encoding + delimiter detection (CSV)"]
    ENC --> LIM["Limit checks: rows, columns, sheets"]
    LIM --> HASH["SHA-256 of complete bytes"]
    HASH --> STORE["Atomic move to immutable source blob"]
    STORE --> ROW["source_files row: validated or rejected + reasons"]
```

1. **Extension allowlist** (`.csv`, `.tsv`, `.xlsx`) — never trusted alone.
2. **Magic bytes/container:** `.xlsx` must be a ZIP containing `[Content_Types].xml`, `xl/workbook.xml`, at least one worksheet; presence of `xl/vbaProject.bin` → reject `upload.macro_enabled`. CSV/TSV must decode as text (no NUL bytes in sample); if it looks like a zip/PDF/office binary → `upload.unsupported_type`.
3. **Archive guards:** iterate zip entries before parsing: total uncompressed size, ratio, entry count, reject encrypted zips (password-protected).
4. **Probe:** for `.xlsx`, enumerate sheets with openpyxl read-only (`name`, `index`, `visible`, `max_row`, `max_column`; note openpyxl dimensions may be over-estimated by formatting — treat as estimate, enforce true limits during import). For CSV, sample first 50 rows; count rows during import.
5. **Encoding detection (CSV/TSV):** `charset-normalizer` on the sample (up to 256 KB). Acceptance: decode succeeds; if `utf-8-sig` BOM → use it and strip BOM. Fallback chain: detected → `utf-8-sig` → `utf-8` → `cp1252` → `latin-1`, each validated by decoding sample; record chosen encoding and confidence. Undecodable → reject with hint.
6. **Delimiter detection:** candidates `, ; \t |`; score = (median field count on non-empty sample lines > 1) × consistency (share of lines with modal field count) × small bonus for quote awareness; TSV defaults to `\t`; fallback `,` with warning "Could not detect a delimiter reliably".
7. **Header:** default first non-empty row is the header. Header normalisation: strip whitespace; empty/duplicate names renamed deterministically (`unnamed_2`, `column_2_dup`) with an ingestion note; original header strings preserved in `datasets.settings_json` for traceability. "No header" option generates `column_1..column_n`.
8. **Sheet selection:** user selects sheets + header row (0 = auto/first row) and dataset names (default slug of sheet/file name).
9. **Hash and store:** SHA-256 computed while streaming; blob written via temp-then-atomic-`os.replace`; original never modified.

### 2.3 Raw snapshot creation (import)

- Read the selected sheet/CSV **with every cell as text** (`all_varchar`-equivalent; for Excel, convert typed cell values deterministically: datetime → ISO-8601 string, date → `YYYY-MM-DD`, integer/floating → shortest round-trip decimal string, boolean → `true`/`false`, formula cached value → its value, error cells (`#N/A`, `#DIV/0!`) → preserved literal string with a warning).
- Prefix reserved metadata columns: `__row_id` (int64, 1..N), `__source_row` (int64, original row number). Data columns keep original (normalised) names.
- Write Parquet (zstd/snappy) to `staging`, checksum, insert `dataset_versions` row (`origin='ingest'`, `version_number=1`), set `datasets.current_version_id`, update `source_files.sheets_json[imported=true]`.
- Record ingestion metadata: `{"encoding_used": "...", "delimiter_used": ",", "header_row": 1, "column_renames": [...], "formula_empty_cells": 3, "row_count": N}`.
- Enqueue `profile_dataset` job (unless the caller is creating a profile-only run immediately).

### 2.4 Large-file handling and later formats

- MVP limit is 250k rows; within that DuckDB streams CSV→Parquet and pandas operates per column. For CSV parse errors on individual rows (e.g., ragged rows): record row number and reject file with details (strict mode) — silent dropping is forbidden.
- **Future formats (priority order):**
  1. **Parquet/JSONL** (Phase 2) — zero-loss inputs for pipelines; Parquet read/write already in stack.
  2. **Legacy `.xls`** (Phase 3) — needs a dedicated parser or documented conversion; DuckDB excel extension does not support `.xls`.
  3. **ODS** (Phase 3) — low demand; verify parser licence/maintenance.
  4. **Google Sheets / SQL databases / object storage** (Phase 4) — via MCP connectors, read-only with sampling limits, not direct uploads.

---

## 3. Capability B — Data Profiling

Runs as a job per dataset version; output is a versioned JSON profile + quality snapshot. All computations read Parquet via DuckDB; pandas is used for small per-column computations.

### 3.1 Column type and semantic hints

Each column receives a **logical type hint** and optional **semantic type hint** with supporting parse rates. Hints never change data.

| Hint | Detection signal (on non-null values) |
|---|---|
| `boolean_like` | ≥ 98% values in `{true,false,yes,no,y,n,t,f,0,1}` (case-insensitive) |
| `integer_like` | ≥ 98% parse as integer (optional thousands separators) |
| `float_like` / `currency_like` / `percentage_like` | ≥ 98% parse as number; currency symbols/codes or `%` present → currency/percentage hint |
| `date_like` / `datetime_like` | ≥ 95% parse with one or more explicit `strptime` formats (formats listed with counts) |
| `email_like`, `phone_like`, `url_like` | Regex match ≥ 90% of non-null sample |
| `identifier_like` | High uniqueness (distinct/non-null ≥ 0.99) and name/code pattern |
| `category_like` | Distinct count ≤ 50 or distinct ratio ≤ 0.05, with repeated values |
| `text_like` | Otherwise |
| `empty` | All values null |

Name-based boosts: `id`, `_id`, `code`, `number`, `email`, `phone`, `date`, `time`, `amount`, `price`, `total`, `qty` — only as hints in evidence.

### 3.2 Metrics computed

| Metric group | Contents |
|---|---|
| Dataset-level | row count, column count, exact duplicate row count (full-row hash), completely empty rows/columns, memory size of Parquet |
| Per column | null count/rate (empty or whitespace-only), distinct count (exact; approximate flag if over 100k distinct), distinct ratio, top-10 values with counts/share, single-value/constant flag, min/max/avg string length, leading/trailing whitespace count, case-variant count (e.g., `Delhi` vs `delhi`), zero-width/control char count |
| Missingness extras | **Sentinel candidates:** non-null tokens matching `["", "na", "n/a", "nan", "null", "none", "nil", "?", "-", "--", ".", "#n/a", "unknown"]` (case-insensitive) with counts; reported separately from nulls — never auto-replaced |
| Numeric-like | parse rate, min, max, mean, median, std, q1, q3, IQR, MAD, skewness, outlier counts under IQR fences (1.5×IQR) and modified z-score (> 3.5) |
| Date-like | formats detected with counts, min, max, span, parse failure count, granularity (date vs datetime), future-dated count (per hint) |
| Duplicates | exact full-row duplicate groups (hash → row ids, counts); per-column duplicate count for high-cardinality columns |
| Candidate keys | single columns with distinct non-null = non-null count, null count = 0, and (rare) combinations of up to 2 columns (Phase 2), with name/type hints |
| Correlations | Pearson and Spearman for numeric-like columns with ≥ 80% parse rate and non-zero variance, on a deterministic reservoir sample (≤ 50,000 rows, seed fixed), listed when `abs(r) ≥ 0.5` |
| Representation | detected date format list, whitespace/case variants, currency symbols present, mixed numeric separators |

### 3.3 Profile JSON (outline; stored in `profiles.columns_json` etc.)

```json
{
  "profile_schema_version": "1.0",
  "dataset_version_id": "0192...",
  "summary": {"rows": 1042, "columns": 7, "exact_duplicate_rows": 14, "empty_rows": 0},
  "columns": [
    {"name": "Order_Date", "position": 1, "logical_hint": "date_like", "semantic_hint": "date",
     "null_count": 0, "null_rate": 0.0, "distinct_count": 1021, "distinct_ratio": 0.98,
     "formats": [{"format": "%d-%m-%Y", "count": 1004}, {"format": "%Y/%m/%d", "count": 38}],
     "parse_failure_count": 0, "min": "2025-01-01", "max": "2025-02-28",
     "sentinel_candidates": {"na": 2}, "whitespace_issues": {"leading": 3, "trailing": 5},
     "top_values": [{"value": "2025-01-15", "count": 9}],
     "examples": ["01-02-2026", "2026/02/03"],
     "candidate_key": false}
  ],
  "candidate_keys": [{"columns": ["Order_ID"], "uniqueness": 1.0, "null_count": 0}],
  "correlations": [{"left": "Amount", "right": "Tax", "pearson": 0.94, "spearman": 0.91, "sample_size": 50000}],
  "computed": {"engine": "duckdb+pandas", "profile_version": "1.0", "duration_ms": 1830}
}
```

Sample rows stored separately (capped 50 rows × 20 columns, display-truncated).

### 3.4 Quality snapshot (informational index)

Stored per dataset version in `quality_snapshots`; used only for before/after comparison, never as proof of correctness.

| Dimension | Formula |
|---|---|
| completeness | `1 − (null cells / total cells)` across all rows × columns |
| uniqueness | `max(0, 1 − (rows − distinct_rows) / rows)`; `1.0` if rows ≤ 1 |
| validity | `1 − (cells flagged by type_inconsistency, invalid_format, invalid_range, invalid_category, unit_inconsistency) / non-null cells in columns that had at least one applicable validity check`; `null` if no checks applied |
| consistency | `1 − (violations from referential_integrity, record_conflict, functional_dependency_violation, representation_inconsistency, ambiguous_date among non-null cells in applicable columns) / applicable non-null cells`; `null` if none applicable |
| composite | Weighted mean over available dimensions: completeness 0.30, uniqueness 0.20, validity 0.30, consistency 0.20 (weights renormalised when a dimension is null) |

Display rules: show each dimension separately with its numerator/denominator; tooltip: "Informational index computed by `dqsnapshot@1` — not a standard benchmark metric. Always read component values and validation results."

---

## 4. Capability C — Data Quality Detection

### 4.1 Method classes

| Class | Examples | Properties |
|---|---|---|
| Deterministic rules | missing tokens, full-row hash duplicates, regex format checks, type parse checks, range/domain rules, referential joins, FD conflicts | Reproducible, explainable, precise when rule is right; recall limited to known rules |
| Statistical | IQR fences, modified z-score, isolation forest (Phase 2), distribution drift (validation) | Flags unusual values; cannot prove an error; threshold/locale-sensitive |
| Machine learning | Isolation Forest (multivariate, Phase 2), ML pair scoring for entity resolution, Cleanlab (optional labels) | Needs tuning; explainable via feature contributions; can encode bias |
| LLM-assisted | rule suggestions, category alias suggestions, ambiguous column meaning (Phase 3) | Never marks individual cells; proposals only, evidence-cited, user-confirmed |

### 4.2 Issue taxonomy, techniques and limitations

| Issue type | What it captures | Detection technique (MVP unless marked) | Class | Key parameters | Limitations / false positives |
|---|---|---|---|---|---|
| `missing_values` | Null/empty/whitespace values; sentinel token candidates | Per-column null count; sentinel list matched as candidate evidence (separate issue subtype in evidence) | Deterministic | sentinel list, min count | Sentinel tokens may be legitimate (`NA` = North America); empty may be intentional; presence alone is not an error |
| `duplicate_rows` | Exact duplicate full rows | SHA-256 row hash over non-metadata columns | Deterministic | subset columns (optional) | Exact duplicates may be legitimate repeated events if no timestamp/ID exists |
| `duplicate_entities` | Same real-world entity under variation (Phase 2) | Entity resolution (§6) → candidate clusters/issues | Deterministic + statistical | blocking config, thresholds | Shared names/phones; see §6 false-match prevention |
| `invalid_format` | Values not matching an expected format (email, phone, date, URL, ID pattern) | Regex/dictionary-validated per rule or semantic hint | Deterministic | pattern/rule, max failure share | Locale/format diversity; international phone formats; IDs vary |
| `type_inconsistency` | Column mixes types ("10", "ten", "1,200") | Parse rate under best-fit type: column ≥ 95% parse as type X but k values do not | Deterministic | threshold 0.95, min failures 1 | Legitimate mixed columns (e.g., "10 units", "N/A (pending)"); parse rules for separators |
| `outlier` | Statistically extreme numeric values | IQR fences (1.5×IQR), modified z-score (MAD, > 3.5); Isolation Forest on numeric-like columns (Phase 2) | Statistical / ML | fence multipliers, columns | Skewed/heavy-tailed data, subgroups, legitimate large transactions; flags are not errors |
| `invalid_category` | Category values outside accepted set / likely typos | Dictionary/rule membership; RapidFuzz closeness to canonical values; rare-value detection | Deterministic (+ fuzzy suggestion) | canonical set, fuzzy threshold (e.g., ≥ 85) | New legitimate categories; fuzzy matches can be wrong; requires domain set |
| `unit_inconsistency` | Mixed units in a numeric column (kg/lb, ₹/$ markers, magnitude shifts) | Unit token parsing with rule-provided unit set; magnitude cluster inspection (e.g., bimodal values ratio ≈ conversion factor; Phase 2) | Deterministic / statistical | unit definitions from rules | Without unit metadata almost indistinguishable from natural variation — never auto-converted |
| `invalid_range` | Values outside logical/rule range (negative age, future birth date, >100% percentage) | Rule-defined bounds per column; heuristic domain hints | Deterministic | rule bounds, allow_null | Domain-specific; hints need user confirmation |
| `schema_violation` | Structural problems: duplicate/empty headers, unexpected/missing required columns, wrong type after cleaning, column order mismatch (Phase 2) | Header analysis at ingestion; expected schema from rules or target plan | Deterministic | required-column rules | Header conventions vary; "unexpected column" may be legitimate |
| `referential_integrity` | Child keys not present in parent key set (orphans); cross-file duplicate keys in parent (Phase 2) | Anti-join between value sets (DuckDB) on approved/tested join relationship | Deterministic | pair of columns, normalization | Formatting/prefix differences; partial keys; wrong assumed relationship |
| `record_conflict` | Same entity/key has conflicting attribute values across rows/files (Phase 2) | Group by key, count distinct normalised values per attribute; conflict examples with source rows | Deterministic | key columns, compared attributes, normalisation | Could be legitimate history (address changed over time) — evidence shows timestamps if present |
| `ambiguous_date` | Values matching multiple date formats (e.g., `03/04/2026`) | Per-value parse against ≥ 2 plausible formats in different orders yielding different dates | Deterministic | locale hints (only if provided) | Without locale/source evidence, ambiguity is unresolvable → preserve and flag |
| `representation_inconsistency` | Mixed formats: multiple date patterns, case/whitespace variants of categories, currency symbol/number separators | Pattern clustering (formats, masks), normalised-variant comparison | Deterministic | equivalence classes | Variants may be meaningful (e.g., case-sensitive codes) |
| `functional_dependency_violation` | Candidate FD X→Y violated (e.g., ZIP→City) | Mine plausible FDs among low-cardinality column pairs on a sample; check violations (Phase 2) | Statistical (candidate) + deterministic (check) | support/confidence thresholds | Spurious correlations; legitimate many-to-one changes over time |

### 4.3 Detector design

- **Registry:** every detector has `detector_id@version`, input contract (`profile` and/or `parquet`), parameters with defaults, output schema, severity rule and tests. Parameters are stored in `issues.evidence_json.params`.
- **Findings → issues:** one issue row per (dataset version, detector, column, issue key) with `affected_count`, `affected_ratio`, evidence (thresholds, summaries, value samples), `sample_row_ids` (up to 50; full list artifact when larger) and a stable `fingerprint` for dedupe on re-run.
- **Severity heuristics (defaults, stored in detector version):**

| Issue type | Default severity rule |
|---|---|
| `missing_values` | `critical` if a required/key column has nulls per a rule; `high` if null rate > 30% or candidate-key column has any nulls; `medium` if 5–30%; `low` if < 5%; `info` if evidence-only sentinel candidate |
| `duplicate_rows` | `high` (rows are removed or double-counted); `medium` if < 0.5% and no measure columns |
| `type_inconsistency` | `high` if ≥ 5% fail or a numeric/date column does not fully parse; else `medium` |
| `representation_inconsistency` | `medium` (high if > 50% differ from majority) |
| `ambiguous_date` | `high` for affected rows; `medium` overall |
| `outlier` | `info`/`low` (flag only); `medium` if extreme (> 2× upper fence distance) |
| `invalid_format` / `invalid_category` / `invalid_range` | `high` if a confirmed rule is violated on a key/measure column; else `medium` |
| `unit_inconsistency`, `record_conflict`, `referential_integrity` | `high` (Phase 2) |
| `schema_violation` | `high` for missing required columns; `low` for header cosmetics |
| `functional_dependency_violation` | `medium` |

- **Deterministic vs LLM boundary:** per §4.1; LLM never creates issue rows directly — Phase 3 `suggest_rules` produces *rule proposals* that a user confirms into `rules`, which then feed deterministic detectors.

---

## 5. Capability D — Schema Matching

Goal: for columns in different datasets (and dataset pairs), produce **candidate correspondences** with explainable evidence. Used for: union alignment (same concept), join keys (FK→PK), identifier aliases, and reference enrichment. Human confirmation is stored on the relationship row and reused in planning.

### 5.1 Signals (features)

| Feature | Computation | Notes |
|---|---|---|
| `name_token_overlap` | Normalise labels (lowercase, split camelCase/snake_case, strip punctuation, expand common abbreviations like `cust→customer`, `amt→amount`, `qty→quantity`, `dt→date`, `no→number` via a built-in dictionary); Jaccard + order-aware token ratio | Deterministic; dictionary editable |
| `name_string_sim` | RapidFuzz `token_set_ratio` / Jaro-Winkler on normalised names | Deterministic |
| `name_ngram_tfidf` | Character n-gram (3–5) TF-IDF cosine across all column labels in the run | Deterministic |
| `type_compat` | Compatibility of logical hints (exact = 1, numeric family = 0.7, string/number = 0.3, incompatible = 0 → hard gate at < 0.2) | Deterministic |
| `value_overlap` | Jaccard of sampled normalised value sets (non-null, sampled ≤ 5,000 distinct) | Deterministic; strong for codes/IDs |
| `value_containment` | `|A∩B| / |smaller set|` — key relationship evidence | Deterministic; join key requires containment ≥ 0.95 on the child side and uniqueness ≥ 0.99 on the parent side |
| `pattern_similarity` | Cosine over value-character-class masks (`A` alpha, `9` digit, `X` other) of top masks | Deterministic |
| `distribution_distance` | Numeric: Kolmogorov–Smirnov / Wasserstein on normalised samples; categorical: total variation distance | Deterministic |
| `cardinality_ratio` | Similarity of distinct ratios | Deterministic |
| `semantic_embedding` | Cosine of sentence embeddings of `name + type + 5 sample values` | Phase 3 (optional) |
| `llm_semantic` | LLM judgement for low-evidence pairs | Phase 3 (optional, bounded as one feature) |

### 5.2 Scoring and relationship classification

1. Candidate generation: all column pairs across dataset pairs; prefilter by name similarity ≥ 0.25 OR value overlap > 0 OR embedding score > 0.6 (Phase 3).
2. Weighted score in [0,1] for MVP: weighted sum of normalised features (initial weights: value_overlap 0.30, name_token 0.20, name_string 0.10, name_tfidf 0.10, type_compat 0.15, pattern 0.10, cardinality 0.05). Weights are configuration, versioned as `matcher@1`.
3. Type gate: incompatible types cannot exceed `weak` and cannot become `same_concept`.
4. `join_key` classification requires containment ≥ 0.95 (child→parent) AND parent uniqueness ≥ 0.99 AND type compatibility — otherwise `same_concept` candidate at best.
5. Confidence bands (labels, not probabilities):
   - `strong_evidence`: score ≥ 0.80 and type-compatible and (value overlap > 0 or exact name match) and no conflict signal.
   - `candidate`: 0.55–0.80.
   - `weak`: < 0.55 (hidden by default in UI, shown on request).
6. Top-k (k = 5) per column; mutual best matches highlighted.
7. Every relationship stores the full per-feature breakdown in `evidence_json`.
8. **Human confirmation:** approve/reject/edit in UI; approved relationships feed `align_and_concat`/`join_lookup` (Phase 2) and conflict checks; overriding an existing decision is audited.

### 5.3 Known limitations

- Semantically equivalent columns with disjoint value inventories and dissimilar names score low without embeddings/LLM.
- Columns named identically but meaning different things (homonyms) can score high on name-only; value overlap and human review are the guard.
- Identifiers with different formats (`CUST-001` vs `001`) need normalisation rules; raw value overlap will miss them.

---

## 6. Capability E — Entity Resolution (Phase 2)

Goal: propose rows that represent the same real-world entity (within a dataset or across datasets). Output is *candidate clusters*; merging is an approved operation.

### 6.1 Pipeline

```mermaid
flowchart LR
    A["Normalise attributes"] --> B["Blocking: cheap candidate pairs"]
    B --> C["Pair budget enforcement"]
    C --> D["Field comparators"]
    D --> E["Pair scoring"]
    E --> F["Threshold zones"]
    F --> G["Conservative clustering"]
    G --> H["Review queue: approve / reject / edit"]
    H --> I["apply_entity_merge operation"]
```

### 6.2 Normalisation

| Attribute | Normalisation |
|---|---|
| Name | Unicode NFKC, casefold, strip accents/punctuation, collapse spaces; token sort; keep initials and full tokens; title-cased display string |
| Email | lowercase, trim, split local/domain; detect role accounts (`info@`, `sales@`) |
| Phone | digits only, strip leading country code with region hint, last 10 digits key, E.164 if region known |
| Address | lowercase, standard abbreviation substitutions (st→street), zip/pin extraction |
| Dates (DOB, order date) | canonical ISO; numeric proximity in days |
| IDs | trim, uppercase, strip prefixes where rule allows |

### 6.3 Blocking

| Blocking key | Use |
|---|---|
| Exact normalised email / phone / national ID | High-precision blocks |
| Sorted-neighbour on normalised name (first 2 letters, or first token) | Name variants / reorderings (`Kenche Srikar` ↔ `Srikar Kenche`) |
| Token blocking: any shared rare token of name | Initial-based matching (`S. Kenche` shares `kenche`) |
| Phonetic key (Soundex/Metaphone dual) on surname | Spelling variations |
| MinHash/LSH bands on character n-grams of name | Optional phase 2.5 when pair budget exceeded |

Blocking statistics recorded: number of blocks, candidate pairs, reduction ratio, pair completeness estimated on sample (evaluation harness also measures true recall of blocking on labelled pairs).

### 6.4 Comparators and scoring

| Comparator | Example features |
|---|---|
| Name | exact normalised; token-set ratio (RapidFuzz); Jaro-Winkler; token-sorted equality; initials rule (`S.` ↔ `Srikar`) + surname equality ≥ 0.9; first/last swapped detection |
| Email | exact; same local/domain; local-part fuzzy ≥ 0.9 |
| Phone | exact last-10; fuzzy last-7 |
| Address/ZIP | exact zip; token overlap |
| Date | exact; within ±N days (DOB conflicts are strong-negative evidence) |
| ID/other | exact; prefix-insensitive exact |

**Scoring options:** (a) MVP Phase 2 default: explainable linear weighted score with per-comparator weights and hard negative rules (e.g., differing DOB → cap below review threshold); (b) Splink Fellegi–Sunter with EM on DuckDB when labels are absent and volume justifies; (c) logistic/GBM supervised scorer when labelled pairs exist (evaluation datasets). Scores are never displayed as probabilities unless calibrated; thresholds are **tuned on validation data** and stored in `entity_resolution` config version.

**Zones:** `no_match` (< lower threshold), `review` (between thresholds, queued with score breakdown), `strong_candidate` (≥ upper threshold, still queued for approval). No zone produces an automatic merge.

### 6.5 Clustering and false-match prevention

- Cluster candidate links with union-find **only** after zone classification; for `review` links, cluster only the `strong_candidate` subgraph and attach review pairs separately (prevents transitive closure of weak links chaining two people through a shared phone).
- Cluster-level checks: size cap (e.g., > 5 members → flag for manual review); attribute conflict check (e.g., two different DOBs, different national IDs → split/flag).
- **Never match on a single weak attribute.** A strong match requires at least two independent agreeing comparators, or one exact unique identifier (email/phone/ID) plus a non-conflicting name.
- Shared/role emails and phones are excluded as sole evidence (domain-level heuristic: same phone on > K records → phone is shared, down-weight).
- Output: `entity_clusters` (`candidate`) + members + evidence; review UI shows rows side by side; reject deletes the candidate link (audited); approve makes the cluster eligible for `apply_entity_merge` (explicit approved operation).
- **Merge semantics:** strategy `canonical_record` keeps one row and marks others as merged in provenance; `golden_record` selects per-attribute values by source priority, recording which source each value came from. Both emit `row_merged` change-set entries; source rows remain visible in the input version and in the merged-record log.

### 6.6 Evaluation metrics

Pairwise precision/recall/F1 on labelled pairs; false-merge rate (pairs/clusters merged that ground truth says are different); cluster-level B-cubed precision/recall (optional); blocking pair-completeness and reduction ratio. Datasets: Magellan-style labelled pairs + synthetic FEBRL-style generator + our corruption bundle.

---

## 7. Capability F — Intelligent Cleaning Recommendations

### 7.1 The decision policy: leave, flag, replace, ask, reject

```mermaid
flowchart TB
    I["Issue detected"] --> E{"Is there a known rule / explicit source evidence for a safe repair?"}
    E -->|"No"| F["FLAG ONLY: keep value, add flag/issue, recommend no mutation (or leave unchanged)"]
    E -->|"Yes, but ambiguity or conflict exists"| A["ASK / REQUIRE APPROVAL: recommendation marked 'Needs review' with evidence, alternatives, ambiguous rows preserved"]
    E -->|"Yes, deterministic & lossless"| R{"Risk level and policy"}
    R -->|"Medium / High / Critical"| A
    R -->|"Low and rule-confirmed"| P{"Project policy: auto-approve low-risk enabled?"}
    P -->|"No (default)"| A
    P -->|"Yes"| AUTO["Auto-approved within policy; logged; user can still reject before execution"]
    E -->|"Operation would require guessing facts (impute identifier, choose ambiguous date, invent value, arbitrary rule)"| X["REJECT automated transformation: not added to plan; shown as unresolved / needs user rule"]
```

Rules:
1. **Missing data is not automatically a defect to fix.** Default recommendation is "leave + document"; imputation is offered only as an explicitly labelled high-risk option with an indicator column, and is **never** allowed for identifiers, keys, dates, or unique codes.
2. **Outliers are flagged, not modified.** `handle_outlier` default strategy `flag_only` (adds a boolean column). Clipping/winsorising is opt-in with approval.
3. **Duplicates:** exact duplicates may be recommended for removal (high risk, approval); near-duplicates/entities require the Phase 2 review flow.
4. **Ambiguous dates are never converted.** Preserved and flagged; the user may supply a locale/format rule and re-plan.
5. **Unit conversions** happen only with an explicit, cited conversion rule (Phase 2/3).
6. **Any operation not in the registry is rejected.** No ad-hoc SQL/Python.

### 7.2 Confidence labels (evidence grading)

| Label | Meaning | Typical origin |
|---|---|---|
| `rule_confirmed` | The action follows directly from an explicit, deterministic rule (e.g., 100% of non-null values in a column parse with explicit formats, or a user-confirmed value dictionary) | Detector evidence + rule |
| `strong_evidence` | Multiple independent signals agree; no conflicts found (e.g., mapping ≥ 2 categories with matching patterns, clear majority pattern) | Statistical/matching evidence |
| `candidate` | Plausible, but some evidence missing or ambiguous | Suggestion (e.g., fuzzy category mapping, schema mapping) |
| `speculative` | Weak signal only — shown for information, never auto-approvable | Optional LLM/embedding suggestion |
| `unknown` | Not applicable | — |

These are labels. If a numeric score accompanies them (entity/schema matching), it is shown as "internal score 0.78 (not a probability)".

### 7.3 Risk model (operation defaults; can be raised, not lowered, by context)

| Risk | Definition | Approval | Examples |
|---|---|---|---|
| `low` | Additive or lossless cosmetic change; trivially reversible by a new version; cannot change analytical results materially | Required in review-all mode; eligible for opt-in auto-approval only when `rule_confirmed` | `rename_column`, `normalize_text`, `add_flag_column`, unambiguous round-trip-verified `standardize_date` |
| `medium` | Changes values or types; results can change if the rule is wrong | Always required | `cast_type`, `map_category`, `normalize_missing_tokens`, `standardize_date` with any unparseable/ambiguous value, `align_and_concat` |
| `high` | Removes rows, changes totals, creates synthetic values | Always required, emphasised UI | `deduplicate_exact`, `fill_missing`, `handle_outlier` (clip), `replace_values`, `deduplicate_by_key` |
| `critical` | Entity merges, unit conversion, filter-based row removal, column drops | Always required + typed confirmation; not offered in MVP auto path | `apply_entity_merge`, `convert_unit`, (Phase 3 `filter_rows`) |

Risk can be **raised** by context: e.g., `cast_type` on a measure column → high; `map_category` merging > 2 categories into one → high; operation touches > 25% of rows → one level up. Risk lower than the default is impossible.

### 7.4 Recommendation mapping (issue type → candidate operations → defaults)

| Issue | Default recommendation | Alternatives offered (require approval) | Never recommended automatically |
|---|---|---|---|
| `representation_inconsistency` (whitespace/case) | `normalize_text` | — | — |
| `representation_inconsistency` (date formats) | `standardize_date` with explicit detected formats | — | Guessing formats for ambiguous values |
| `ambiguous_date` | `add_flag_column` (ambiguous marker) + leave values | user-supplied format rule → `standardize_date` | Converting ambiguous dates |
| `missing_values` | Leave unchanged + documented issue (no operation) / `add_flag_column` | `fill_missing` with `constant`/`median`/`mean`/`mode` + mandatory indicator column | Imputing keys/IDs/dates; model imputation (Phase 3 only) |
| `missing_values` (sentinel tokens) | `normalize_missing_tokens` (tokens listed) | — | Including tokens without evidence |
| `type_inconsistency` | `cast_type` to inferred target with `on_error=preserve_and_flag` | `normalize_text` + `cast_type` sequence | Forcing cast with errors dropped |
| `invalid_format` | `add_flag_column` for invalid values; format-specific normalization if rule exists (phone/email normalisation Phase 2) | `replace_values` from reference | Auto-correcting emails/phones by guessing |
| `invalid_category` | `map_category` with candidate aliases (fuzzy ≥ threshold) and `unmapped=keep_and_flag` | `normalize_text` (case) first; `replace_values` from reference | Merging rare/new categories silently |
| `outlier` | `add_flag_column` (`is_outlier_<column>`) | `handle_outlier` with `clip_winsorize` / `set_null` (high risk) | Removing rows automatically |
| `duplicate_rows` | `deduplicate_exact` (keep first, report removed count) | keep last / subset columns | Subset dedup without key evidence |
| `duplicate_entities` (Phase 2) | No automatic repair; review clusters | `apply_entity_merge` after cluster approval | Matching/merging without review |
| `invalid_range` / `schema_violation` | Flag (`add_flag_column`) or leave; rule fix guidance | `replace_values` with explicit mapping | Setting out-of-range values to null automatically |
| `referential_integrity` (Phase 2) | Flag orphan rows (`add_flag_column`) | `join_lookup` to enrich; manual mapping | Deleting orphans automatically |
| `record_conflict` (Phase 2) | Flag + evidence table; no change | `replace_values` via explicit source-priority policy | Silent last-write-wins |
| `unit_inconsistency` (Phase 2) | Flag + issue | `convert_unit` with stated conversion rule | Assuming a unit |
| `functional_dependency_violation` (Phase 2) | Flag + evidence | targeted `replace_values` from majority value (high risk) | Auto-fixing mismatches |

**Expected impact estimation:** each template computes `rows_affected_estimate`, `cells_affected_estimate`, `rows_removed_estimate` from the issue evidence (or a dry-run when parameters change). Displayed before approval; the executor recomputes exact counts.

### 7.5 Operation registry (typed; closed set)

Every operation is a Pydantic discriminated union member with: `operation_type`, `target` (`dataset_id`, optional `column`/`columns`, optional `row_selector`), `parameters` (typed), `preconditions`, default `acceptance` checks, default risk, auto-eligible flag, phase. Row selectors use a **structured predicate DSL** (`eq, neq, in, not_in, lt, lte, gt, gte, between, is_null, not_null, regex` combined with `and/or/not`) — no SQL strings. Example:

```json
{
  "operation_type": "standardize_date",
  "target": {"dataset_id": "ds_...", "column": "Order_Date"},
  "parameters": {"source_formats": ["%d-%m-%Y", "%Y/%m/%d"], "target_format": "%Y-%m-%d",
                 "ambiguous_values": "preserve_and_flag", "add_flag_column": "date_ambiguous"},
  "preconditions": [{"check": "column_exists"}, {"check": "non_null_parse_rate_with_formats", "params": {"min": 0.99}}],
  "acceptance": [{"check_id": "parse_rate_min", "params": {"column": "Order_Date", "min_rate": 0.99}, "blocking": true},
                 {"check_id": "unparseable_preserved", "params": {"column": "Order_Date"}, "blocking": true}]
}
```

| Operation | Phase | Parameters (key ones) | Preconditions | Default acceptance checks | Risk | Auto-eligible |
|---|---|---|---|---|---|---|
| `rename_column` | 1 | `new_name` | column exists; valid identifier; name unique | column renamed; row count unchanged | low | yes (rule_confirmed) |
| `normalize_text` | 1 | `trim`, `collapse_whitespace`, `case` (`none/lower/upper/title`), `unicode_nfkc`, `strip_zero_width` | column exists | null count unchanged; non-null row count unchanged; only whitespace/case/unicode changed | low | yes |
| `normalize_missing_tokens` | 1 | `tokens:[...]` | tokens non-empty; tokens observed in column | affected cells = matched tokens; no other values changed | medium | no |
| `standardize_date` | 1 | `source_formats:[strptime...]`, `target_format`, `ambiguous_values` (`preserve_and_flag` only in MVP), `add_flag_column?` | explicit formats; non-null parse rate with formats ≥ 0.99 | `parse_rate_min`; `unparseable_preserved`; round-trip check | medium (low if 100% parse, zero ambiguous, round-trip verified) | conditional (opt-in) |
| `cast_type` | 1 | `target_type` (`integer/float/boolean/category/string`), `on_error` (`preserve_and_flag` default), `thousands_sep?`, `decimal_sep?`, `currency_symbols?`, `true_values/false_values?` | column exists; target type compatible | error count = flagged count; no lossy truncation test | medium (high on measure columns) | no |
| `map_category` | 1 | `mapping:{from:to}`, `case_sensitive:false`, `unmapped` (`keep_and_flag`), `add_flag_column?` | mapping values observed or rule-cited; unmapped preserved | mapped count matches estimate; unmapped unchanged & flagged | medium (high if collapsing > 2→1) | no |
| `fill_missing` | 1 | `strategy` (`constant/median/mean/mode`), `value?`, `add_indicator_column` (default true) | column not identifier/key/date unless `constant`; missing rate ≤ 0.4 configurable | non-null count = expected; indicator column present; original missing count recorded | high | no |
| `add_flag_column` | 1 | `flag_column_name`, `condition` (predicate DSL over column(s)), `flag_value?` | target column(s) exist; name unique | new boolean column present; original columns unchanged; flagged count = estimate | low | yes |
| `deduplicate_exact` | 1 | `subset_columns` (default all data columns), `keep` (`first/last`) | duplicates exist | removed rows = exact duplicate count of chosen subset; removed `__row_id`s logged | high | no |
| `handle_outlier` | 1 | `strategy` (`flag_only/clip_winsorize`), `lower_pct?`, `upper_pct?`, `issue_ids` (evidence link) | numeric-like column; evidence present | for `flag_only`: no values changed; for clip: clipped count = estimate; min/max bounds recorded | low (flag) / high (clip) | flag_only yes; clip no |
| `replace_values` | 1 | `replacements:[{from,to}]`, `match_mode` (`exact/normalized`) | every `from` observed or rule-cited | changed cells = expected; no other cells changed | high | no |
| `align_and_concat` | 2 | `target_dataset_name`, `column_mapping:[{source_dataset, source_column, target_column}]`, `add_provenance_columns:true` | approved relationships; compatible types per mapped column | target rows = sum inputs; provenance columns present; unmapped=0 | medium | no |
| `join_lookup` | 2 | `left`, `right`, `key_pairs`, `columns_to_add`, `unmatched` (`flag_only`) | approved join_key relationship; uniqueness on right keys | row count unchanged; match rate = estimate; unmatched flagged | medium | no |
| `deduplicate_by_key` | 2 | `key_columns`, `keep`, `order_by?` | approved key evidence | removed rows = key duplicates; removed ids logged | high | no |
| `apply_entity_merge` | 2 | `cluster_ids:[...]`, `strategy` (`canonical_record/golden_record`), `attribute_priority?` | clusters status `approved` | merged cluster count; provenance recorded; source rows retained | critical | no |
| `convert_unit` | 2/3 | `from_unit`, `to_unit`, `factor_or_rule_id` | explicit rule with citation | factor applied exactly; values = expected rounding rule | critical | no |
| `drop_columns` | 2 | `columns:[...]` | column exists; not required by task | listed columns absent; row count unchanged | medium | no |
| `impute_model` | 3 | `model` (`linear/forest`), `features`, `indicator_column:true`, `seed` | explicit user request; non-key column | model metrics recorded; indicator column present; seed recorded | high | no |
| `filter_rows` | 3 (not MVP/Phase 2) | predicate DSL | — | — | critical | no |

**Not offered:** operations that execute arbitrary code/SQL, modify the source file, or write to external systems.

### 7.6 How the recommendation engine runs (`build_plan` job)

1. Load issues (open) + approved/candidate relationships + applicable rules (by column/dataset/domain selector).
2. For each issue apply the template mapping (§7.4): build `Recommendation` rows with parameters, rationale text from templates, evidence refs, confidence label, risk, expected impact. Deduplicate overlapping recommendations (e.g., multiple whitespace issues on one column → single `normalize_text`).
3. Ordering heuristic for a draft plan: structural renames → missing-token normalization → text normalization → date standardization → type casts → category mapping → fill/flag → dedupe → merge/join/align (dependencies respected; the plan validator rejects ops whose column no longer exists in working order).
4. Optional Phase 3 LLM planner (`suggest_plan`) runs after templates; its valid items are merged (deduplicated by operation+target+params; template items take precedence).
5. Plan validator: registry membership, schema, parameter ranges, ID existence, policy, evidence presence, max operations per plan (default 25), dependency ordering check.
6. Persist draft `plan` (version = previous+1) + `plan_operations` with `approval_state='pending'` (or `auto_approved` only if policy enables it AND op is auto-eligible AND confidence is `rule_confirmed`). Run → `awaiting_review`.

---

## 8. Capability G — Human-in-the-Loop (behavioural contract)

- **Reviewable objects:** issues, relationships (Phase 2), recommendations, plan operations, entity clusters (Phase 2), rules.
- **Decisions:** `approve`, `reject`, `defer`, `request_edit` — recorded in `approvals` (append-only), mirrored to `plan_operations.approval_state` and audited.
- **Edit semantics:** editing parameters/target/order resets that operation to `pending` (must be approved again); edits never mutate an approved op silently.
- **Dry-run previews:** computed on the current input version without persisting; returns validity, errors/warnings, preconditions result, estimated counts and up to N before→after samples — the same code path as execution (shared implementation guarantees preview truthfulness).
- **Bulk operations:** bulk approve is allowed only for operations the user explicitly selects; auto-approval is server-side policy only.
- **Execution gate:** server re-checks plan state and approval states at execution request and inside the executor (defence in depth).
- **Rollback:** "Restore version" switches `datasets.current_version_id` to an earlier active version; no reverse transformations; earlier versions remain listed; event audited.
- **Non-bypassable:** blocking validation failures cannot be overridden in MVP.

Details of screens: [08_Frontend_Product_Design.md](./08_Frontend_Product_Design.md) §2.10; endpoints: [07_API_Specification.md](./07_API_Specification.md) §9.

---

## 9. Capability H — Cleaning Execution

### 9.1 Execution semantics

- Trigger: `POST /runs/{run_id}/execute` → `execute_plan` job. Preconditions checked at request time and again at job start: plan belongs to run; run in `approved_for_execution`; every selected operation `approved`/`auto_approved`; no other running execution for the run; input versions snapshotted.
- **Working copy:** for each target dataset, load its input version Parquet from the blob store into a staging dir (`staging/{execution_id}/`) via pandas (metadata columns `__row_id`, `__source_row` preserved). Multi-dataset operations (Phase 2) load all involved datasets.
- **Per operation:** look up implementation in the registry → validate parameters → evaluate preconditions (fail → abort execution) → apply vectorised implementation → compute change set (`__row_id`, column or row event, old, new, change_type ∈ `cell_changed | cell_flagged | row_removed | row_merged | row_added | column_added | column_renamed`) → append `transformation_logs` data in memory → continue.
- **Row removals:** `deduplicate_exact` drops rows from the output working copy; change set records `row_removed` with the removed `__row_id`s and their display values; the input version remains intact. Removed rows are summarised by count and available in `change_set_parquet`.
- **Atomic publish:** after all operations succeed, write final Parquet(s) to temp keys, compute checksums, then in one DB transaction: insert `dataset_versions` (origin `execution`, parent = input version, status `active`), update `datasets.current_version_id`, insert `executions` result + `transformation_logs`, set old versions `superseded` (status only), write `audit_logs`, enqueue `validate_version` → move temp files to final keys (ordered before DB commit; orphan cleanup on crash via staging sweeper). If **any** operation fails: no version is created, staging discarded, execution `failed`, run `failed` (or returns to `awaiting_review` with an error note if configured), `run_events` + audit record the failing operation.
- **Determinism:** operations sort any internal iteration deterministically (by `__row_id`); any model/randomness uses a seed stored in params/`transformation_logs.params_snapshot_json`; Parquet writing uses fixed writer settings (compression, row-group size, column order) so identical inputs yield identical checksums.
- **Idempotency:** execution is guarded by the job idempotency key and run state; re-running an execution request after completion returns 409.
- **Resource limits:** per-job wall clock (default 300 s), memory budget documented (worker as separate process; future container memory limit), max operations per plan (25), max rows in working copy (limits from ingestion).
- **Change-set storage:** Parquet artifact per operation when cells changed > 0; capped full storage (configurable, e.g., store full change set up to 200k changed cells, else store sampled 5,000 + exact counts) — sampling flag recorded and surfaced in UI.

### 9.2 Failure semantics (summary)

| Failure point | Result | State |
|---|---|---|
| Precondition fails | Execution aborted before modifying published state | execution `failed`; run `failed`; no new version |
| Operation raises (unexpected) | Abort | same |
| Memory/timeout kill | Lease expiry → job marked failed (not retried for executions by default, `max_attempts=1`) | staging swept; no version |
| Failure during publish (disk error) | Temp files removed/swept; DB transaction rolled back | as above |
| Validation blocking failure after publish | Version created with status `superseded`? **No** — status set to `rejected_validation` after validation; run `needs_attention`; exports locked | output inspectable, not exportable; rollback available |

---

## 10. Capability I — Validation

Validation is **independent**: it takes the output version(s), input version(s), the plan's recorded `acceptance` criteria, rules, and the objective/task definition. It does not call the planner or LLM.

### 10.1 Check catalogue

**Schema / structural (`schema`)**

| Check | Pass condition | Blocking default |
|---|---|---|
| `output_readable` | Parquet opens; row/col counts match metadata | yes |
| `schema_expected` | Columns and logical types match plan-declared output schema (Pandera schema built from the plan) | yes |
| `metadata_columns_intact` | `__row_id` unique, non-null, monotonic order preserved or documented | yes |
| `no_unexpected_columns` | No column added/removed outside the plan | yes |

**Integrity (`integrity`)**

| Check | Pass condition | Blocking |
|---|---|---|
| `row_loss_bound` | Rows removed ≤ sum of approved `rows_removed_estimate` (with tolerance) and only by operations allowed to remove rows | yes |
| `no_unplanned_row_loss` | If removed rows > 0 and no removal operation exists → fail | yes |
| `key_uniqueness` | Columns declared as keys remain unique & non-null | yes |
| `required_columns_not_null` | Rules' required columns non-null (as applicable) | yes |
| `referential_integrity` (Phase 2) | Approved relationships hold (no new orphans) | yes |
| `row_count_sanity` | Output rows > 0 unless input was 0 | yes |

**Operation postconditions (`operation_postcondition`)** — per plan operation `acceptance`, e.g.: `parse_rate_min`, `unparseable_preserved`, `mapped_count_matches_estimate`, `no_values_lost` (distinct non-null count not decreased unexpectedly), `indicator_columns_present`, `removed_rows_are_exact_duplicates` (re-hash of removed rows equals kept rows), `expected_columns_renamed`, `clip_bounds_respected`.

**Regression guards (`regression_guard`) — "did cleaning make it worse?"**

| Check | Detects | Default blocking |
|---|---|---|
| `quality_delta_guard` | Composite score decreased or a non-null dimension dropped beyond tolerance (e.g., −0.02) | yes |
| `valid_cell_modification_guard` | Cells changed that were not covered by the approved operation's target scope/evidence (count vs. estimate tolerance) | yes |
| `null_increase_guard` | Null count increased in columns not targeted by a missing-token/nulling operation | yes |
| `distribution_shift_guard` | Untouched numeric column distribution shifted (KS statistic > threshold) or categorical proportions shifted beyond tolerance — would indicate accidental join/misalignment/duplication | yes |
| `aggregate_drift_guard` | Task-relevant aggregates (e.g., total net revenue, row counts by month) changed outside the explained tolerance; requires either match with expectation or an explicit explanation recorded | yes (configurable tolerance per objective; if no objective, key measures auto-suggested from numeric columns) |
| `duplicate_reintroduction_guard` | Exact duplicate count increased | yes |
| `negative_value_guard` | Sign changes introduced in measure columns by non-approved operations | warning |
| `untouched_rows_identity_guard` | Sampled rows not targeted by any operation are byte-identical in output | yes |

**Task-level checks (`task`)** — derived from the parsed objective (or user-provided expected values):

| Check | Example | Blocking |
|---|---|---|
| `task_aggregate_computable` | Requested metric (e.g., monthly net revenue) can be computed from output with required columns present | yes |
| `task_aggregate_before_after` | Aggregate computed before (on raw, best-effort) and after; difference explained by executed operations' expected effects (e.g., duplicate removal) and within tolerance | yes if unexplained beyond tolerance |
| `task_row_accounting` | Every input row is either kept, explicitly removed, or merged — total accounted for (provenance) | yes |

**Provenance (`provenance`)**

| Check | Pass condition | Blocking |
|---|---|---|
| `provenance_complete` | Every executed operation has a transformation_log entry, approval record, and change-set reference; hashes recorded | yes |
| `originals_unmodified` | Source file checksums unchanged and input version blob checksum matches record | yes (critical) |

### 10.2 Tolerances and verdict

- Each check returns `pass | warn | fail | skipped | error`, with `expected_json`, `observed_json`, plain `message`.
- Blocking failures → `validation_reports.overall_status='blocked'`, `blocking_failure_count>0`, run `needs_attention`; cleaned-data and recipe exports are locked (`export.blocked_by_validation`), reports/validation JSON remain available.
- Warnings do not block; they are surfaced prominently in the report and the Results page.
- Tolerances (e.g., aggregate drift 2%, quality delta −0.02) have defaults stored with `check_version` and can be overridden per run by the user before execution; overrides are recorded in the plan and visible in validation.

---

## 11. Capability J — Reporting

### 11.1 Report contents (HTML + JSON; same underlying `ReportJSON`)

1. **Header:** project, run, objective text, timestamp, tool/detector/operation-registry/profile versions, LLM metadata (provider/model/prompt versions or "disabled").
2. **Executive summary:** dataset versions in/out, operations executed, rows in/out, cells changed, rows removed, before/after quality snapshot, validation verdict, unresolved issues count — all computed, templated text (optional Phase 3 LLM narration constrained to these facts).
3. **Datasets & profiles:** schema tables, key profile metrics, version lineage diagram (Mermaid or table).
4. **Issue register:** every issue with type, severity, status, affected count, evidence summary, and what was done about it (resolved/dismissed/unresolved).
5. **Recommendations and decisions:** each recommendation and its outcome (selected/rejected/deferred), each plan operation with rationale, evidence refs, risk, confidence, approver, timestamp, comment.
6. **Execution log:** ordered transformation logs: operation, params, rows scanned/affected, cells changed, rows removed, duration, status; sampled before/after changes; pointer to full change sets in the audit bundle.
7. **Validation report:** all checks grouped, pass/warn/fail, expected vs observed, blocking flags, quality comparison.
8. **Before/after comparison:** quality dimensions, metrics, task aggregates, unresolved issues.
9. **Provenance & reproducibility:** input/output checksums, artifact checksums, recipe reference, seeds, versions.
10. **Appendix:** glossary (confidence labels, risk levels, quality snapshot formula).

### 11.2 Exports

| Artifact | Format | Notes |
|---|---|---|
| Quality/before-after report | HTML (self-contained, escaped) + JSON (`report_schema_version`) | All user-derived strings HTML-escaped; CSP-friendly; printable to PDF |
| Cleaned dataset | CSV (UTF-8) and XLSX | Only after no blocking validation. CSV: text cells starting with `= + - @`, tab or CR are prefixed with `'`; numeric negatives remain numeric. XLSX: openpyxl writer with real types for casts/date columns, text cells sanitised, frozen header, `_provenance` sheet listing run id, operation count, checksums |
| Profile report | HTML (optional standalone) | From profile + issues |
| Transformation log | JSON | From transformation_logs + approvals |
| Recipe | JSON (canonical) + template-rendered Python (optional, deterministic translation of registry ops, no LLM text) | Includes schema signature, parameters, acceptance criteria, registry version; re-run on compatible schema (Phase 2) |
| Audit bundle | ZIP | report JSON/HTML, transformation logs, approvals, validation JSON, checksums manifest, recipe; excludes full raw data |

Artifacts are immutable blobs with `sha256` in `artifacts`; downloads re-check export gating at request time.

---

## 12. End-to-end user workflow

**Scenario (the proposal's demo):** sales_january.xlsx, sales_february.csv, customer_master.xlsx, product_inventory.csv, returns.xlsx → objective "Combine the January and February sales files, map equivalent customer and date columns, identify duplicate transactions, standardize dates, flag suspicious amounts, link transactions to the customer master where evidence supports a match, and prepare monthly net revenue. Keep unresolved conflicts visible."

Steps 7 (relationships) and 9b (customer matching) are Phase 2 functionality; everything else runs in MVP. Steps marked **[P2]** are deferred.

| # | User action / UI | API | Internal processing & DB writes | What can go wrong / handling |
|---|---|---|---|---|
| 1 | Create project "Q1 Sales Cleanup" (Dashboard) | `POST /projects` | `projects` row; audit `project.created` | — |
| 2 | Upload 5 files (Upload page) | `POST /projects/{id}/files` | Size/magic/zip checks; probe; encoding/delimiter detection; hash; immutable blob; `source_files` rows (`validated`/`rejected`); audit | Corrupt/macro/oversize → per-file rejection with reason; other files continue |
| 3 | Review file cards; select sheet `Sales` in `sales_january.xlsx`, `customers`, etc.; click Import | `GET /files/{id}/preview`; `POST /files/{id}/import` | Raw snapshot Parquet per dataset v1 (`__row_id`, `__source_row`, strings); `datasets` + `dataset_versions` rows; `profile_dataset` jobs queued; audit `dataset.imported` | Limit exceeded → 422 before any dataset row; formula-empty cells warned |
| 4 | View profile dashboards as jobs finish | `GET /datasets/{id}/versions/{vid}/profile`; `GET /runs/...` not yet | DuckDB/pandas profile; `profiles`, `quality_snapshots`; run_events | Timeout → job failure visible; profile retry |
| 5 | Click "New run"; choose datasets (roles: source/reference), type objective; Create | `POST /projects/{id}/runs` | `runs` row (`created`), objective parsed (MVP: form fields + simple structured parse; Phase 3 optional LLM), jobs queued: `detect_issues`, `match_schemas` | Missing inputs → 422; LLM requested but not configured → 422 |
| 6 | Watch stage progress (Issues tab populates) | `GET /runs/{id}`, SSE `/runs/{id}/stream` | `detect_issues` runs detectors: missing tokens, exact duplicate rows (14 dupes in sales_feb), mixed date formats, type issues, outlier flags, ambiguous dates; `issues` rows with evidence + sample row ids; fingerprints; severity; `run_events` | Detector error → job fails, run `failed`, logs retained |
| 7 | **[P2]** Review relationship candidates (Jan↔Feb↔customers: `Customer_ID↔cust_id↔Client_ID`, `Order_Date↔date`, `Amount↔net_sales`); approve/reject | `GET /runs/{id}/relationships`; `POST /relationships/{id}/decision` | MVP: `match_schemas` produces limited name/type/overlap candidates; Phase 2: full scorer; approved `relationships` rows | MVP without matcher still profiles/detects per file; cross-file steps enabled in Phase 2 |
| 8 | Open Recommendations: review cards (e.g., standardize dates with 2 formats; remove 14 exact duplicates; add outlier flag column; fill missing emails → **not** suggested as a repair, issue left visible) | `GET /runs/{id}/recommendations` | `build_plan` job: template recommender → `recommendations`; draft `plan` + `plan_operations` (`pending`); run → `awaiting_review` | No template for an issue → issue stays open with guidance; unsupported objective → objective.ambiguities shown |
| 9 | Select recommendations into plan, edit parameters (e.g., choose explicit date formats), preview each op, approve/reject/defer | `POST /plan/operations`; `PATCH /plan-operations/{id}`; `POST .../preview`; `POST .../decision`; `POST /plans/{id}/bulk-decisions` | `recommendations.status`; `plan_operations` params/preview result not persisted except audit; `approvals` rows; plan status recalculation; audit | Edit resets to pending; 409 on stale plan; preview errors shown inline |
| 9b | **[P2]** Review entity clusters (customers: `Srikar Kenche` ≈ `Kenche Srikar` ≈ `Srikar K.`); approve/reject; optionally merge | `GET /runs/{id}/entity-clusters`; `POST /entity-clusters/{id}/decision` | Blocking→comparators→score→clusters; merge op added to plan only after approval | Shared phone/family false matches flagged by cluster checks; nothing merged without approval |
| 10 | Click "Execute approved operations" and confirm dialog | `POST /runs/{id}/execute` | Preconditions re-checked; `execution` + `execute_plan` job; run `executing` | No approved ops → 409; concurrent execution → 409 |
| 11 | Watch execution, then Validation tab | `GET /runs/{id}`, SSE; `GET /runs/{id}/validation` | Working copies in staging; ops applied in order; change sets per op; atomic publish of v2 versions; old versions `superseded`; `transformation_logs`; `validate_version` job runs checks; suppose aggregate drift guard fails if 14 "duplicates" were actually distinct refunds → `blocked`; run `needs_attention` | Any op failure → no publish, run `failed`; validation blocking → export locked, banner with cause |
| 12 | Review Validation details; return to plan, adjust (e.g., restrict dedup subset to include Order_ID + Amount + Date, or reject dedupe), re-execute | Plan edits + `execute` again | New plan version/ops; second execution creates v3 from v1 (or v2 if approved on it); validation passes | Previous bad version stays inspectable but not exportable (`rejected_validation`) |
| 13 | View Results (before/after quality: duplicates removed, date validity up, outliers flagged not changed, unresolved missing emails listed), open Reports, generate artifacts, download cleaned files + report + recipe + audit bundle | `GET /runs/{id}/comparison`; `POST /runs/{id}/reports`; `GET /artifacts/{id}/download` | `generate_report` job renders HTML/JSON, CSV/XLSX, recipe; `artifacts` rows with checksums; audit `export.downloaded` | Export blocked → 409 with validation reason; report still downloadable |
| 14 | **[P2/P3]** Save approved plan as recipe; re-run on March files after compatibility check; optional AI assistant used for objective parsing and narrative only | `POST /recipes`; `POST /recipes/{id}/apply` | Schema signature comparison; stale review required for any mismatch | Incompatible schema → binding form + warnings |

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js UI
    participant API as FastAPI
    participant DB as Database
    participant W as Worker
    U->>FE: Upload files and import sheets
    FE->>API: POST /files, POST /files/{id}/import
    API->>DB: source_files, datasets, dataset_versions v1, jobs
    W->>DB: Claim profile_dataset
    W->>DB: profiles, quality_snapshots
    U->>FE: Create run with objective
    FE->>API: POST /runs
    API->>DB: runs(created), jobs(detect_issues, match_schemas)
    W->>DB: issues, relationships
    W->>DB: build_plan job to recommendations, draft plan, awaiting_review
    U->>FE: Preview, edit, approve or reject operations
    FE->>API: preview and decision endpoints
    API->>DB: approvals, plan_operations state
    U->>FE: Execute approved operations
    FE->>API: POST /runs/{id}/execute
    API->>DB: executions, job(execute_plan)
    W->>DB: transformation_logs, new dataset_versions, audit
    W->>DB: validate_version results, validation_report
    alt Validation passed
        W->>DB: generate_report artifacts, run completed
        U->>FE: Download cleaned files and reports
        FE->>API: GET /artifacts/{id}/download
    else Blocking failure
        W->>DB: run needs_attention, exports locked
        U->>FE: Revise plan and re-execute
    end
```

### 12.1 Phase mapping of this workflow

| Capability | Phase 1 (MVP) | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|
| Ingestion CSV/XLSX, sheets, limits | ✅ | — | — | MCP sources |
| Profiling | ✅ | deeper candidate keys/FDs | — | — |
| Detection | Missing, dup rows, types, formats, dates, outliers, representation, schema | Entities, referential, conflicts, units, FD | LLM rule suggestions | — |
| Schema matching | Basic candidates (name/type/overlap) | Full scorer + UI + align/join ops | Embeddings/LLM signal | — |
| Entity resolution | — | Full pipeline + review UI | optional LLM adjudication | — |
| Recommendations | Templates + registry MVP ops | Cross-file ops + full mapping | LLM plan assistant, recipes (Phase 2 start) | — |
| Approval | Full | Entity/cluster review | — | — |
| Execution | MVP ops | align/concat/join/merge/unit | impute_model | — |
| Validation | Full check catalogue | referential checks | — | — |
| Reporting | HTML/JSON/CSV/XLSX/recipe | richer comparison | narrative (optional) | — |
