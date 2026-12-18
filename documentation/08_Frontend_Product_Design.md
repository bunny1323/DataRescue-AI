# 08 — Frontend Product Design

> **DataRescue AI** · Planning document (v1.0) · 17 December 2026
> **Status:** Product/UX design only. No frontend code exists.
> **Related:** [07_API_Specification.md](./07_API_Specification.md) · [09_Data_Processing_Workflow.md](./09_Data_Processing_Workflow.md) · [04_Technology_Stack.md](./04_Technology_Stack.md)

---

## 1. Design goals and audience

The primary users are analysts, researchers and students, **not** data engineers. The interface must make a statistical, multi-step process understandable without jargon while never hiding risk. Design goals:

1. **Plain language first.** Every issue title, recommendation and validation message is a readable sentence; technical evidence is expandable, not front-and-centre.
2. **Show the evidence.** Counts, affected rows, sample before/after values and the detector name are one click away.
3. **Never surprise the user.** Original files are immutable; the UI repeatedly and calmly states "Changes apply to a copy — originals are never modified."
4. **Review is the centre of the product.** The approval centre is the most carefully designed screen, not an afterthought.
5. **Progressive disclosure.** Beginner sees issue → recommendation → preview → approve. Advanced user opens evidence JSON, parameters, detectors, scores.
6. **Honest confidence.** Five ordinal labels (`Rule-confirmed`, `Strong evidence`, `Candidate`, `Speculative`, `Unknown`) are text + icon, never colour-only; raw scores are labelled "internal score (not a probability)".
7. **Works with zero AI.** No screen depends on an LLM; optional "AI-assisted" badges appear when enabled.

### 1.1 Information architecture

```mermaid
flowchart TB
    L["/ Landing (public)"] --> AUTH["/login · /register"]
    AUTH --> DASH["/dashboard Projects"]
    DASH --> WS["/projects/[projectId] Workspace"]
    WS --> UP["/upload Upload wizard"]
    WS --> DS["/datasets/[datasetId] Dataset overview"]
    DS --> PROF["/profile Profiling dashboard"]
    DS --> VER["?version= Version selector"]
    WS --> RUN["/runs/[runId] Run workspace"]
    RUN --> ISS["/issues Issues"]
    RUN --> REC["/recommendations Recommendations"]
    RUN --> PLAN["/plan Transformation review"]
    RUN --> RES["/results Before/after comparison"]
    RUN --> VAL["/validation Validation results"]
    RUN --> HIS["/history Processing history"]
    RUN --> REP["/reports Reports and downloads"]
    WS --> RULES["/rules Data dictionary and rules"]
    WS --> PSET["/settings Project settings"]
    TOP["/settings Account and privacy"] --> DASH
```

**Run workspace tabs:** `Overview` (status, stage timeline, next action) · `Issues` · `Recommendations` · `Relationships` (Phase 1: basic candidate list with confirm/reject/edit; Phase 2: full weighted mapper) · `Plan` · `Results` · `Validation` · `Reports` · `History`. Top bar always shows run status pill, current stage, and primary next-action button (e.g., "Review 9 recommendations", "Review approved operations").

### 1.1.1 MVP build subset (Phase 1) vs full 15-page design

The full 15-page information architecture above remains the product design reference. Because the 12-week MVP effort is capped, Phase 1 **builds a focused subset of ~8 route groups**, with deferred screens marked below:

| # | MVP-built route group | Routes/pages in this group | Includes |
|---|---|---|---|
| 1 | Auth | `/login`, `/register` | Sign in/up, refresh, logout |
| 2 | Landing (minimal) | `/` | Static/product safety summary (optional if time-constrained) |
| 3 | Dashboard & projects | `/dashboard` | Project list, create/open/archive |
| 4 | Project workspace, upload & rules | `/projects/[projectId]`, `/upload`, `/rules` (tab) | Pipeline overview, upload/validation/sheet import progress, basic rules editor |
| 5 | Dataset overview & profile | `/datasets/[datasetId]`, `/profile` | Schema/preview, quality snapshot, profile panels |
| 6 | Run workspace — issues, recommendations, relationships | `/runs/[runId]` (Overview/Issues/Recommendations/Relationships tabs) | Filterable issues with evidence, recommendation cards, basic relationship candidate decisions |
| 7 | Run workspace — plan, results, validation, reports, history | `/runs/[runId]/plan`, `/results`, `/validation`, `/reports`, `/history` (tabs or sub-routes) | Review-all approval centre with dry-run preview, explicit selected execution, candidate validation/activation, diff, exports, timeline |
| 8 | Settings & account | `/settings`, `/projects/[projectId]/settings` | Account, retention/LLM status (no auto-approval setting), project management |

Deferred/merged (designed here, not built in Phase 1): full Relationship mapper side-by-side breakdown UI (Phase 2; Phase 1 only basic candidate decisions), entity review, recipes, knowledge base, connectors, dedicated overview/profile polish beyond core panels, marketing-rich landing variants, and any Phase 3 AI-assistance screens. The roadmap effort accounts for only the MVP subset.

### 1.2 Global UX patterns and design system

| Element | Specification |
|---|---|
| Layout | Left sidebar (project context, navigation), top bar (breadcrumb, run status, user menu), content area max-width ~1440 px; responsive down to tablet (1024 px); mobile read-only support best-effort |
| Visual language | Neutral slate/white surfaces; single primary colour (indigo/blue); semantic colours: green = pass/approved, amber = warning/needs review, red = fail/blocking/critical, violet = AI-assisted (optional). Tailwind tokens + a small `components/ui` set (button, badge, card, dialog, tabs, tooltip, drawer, table, toast, stepper, progress, alert, code/JSON viewer) |
| Typography | System/Inter; monospaced for identifiers, counts in evidence, JSON |
| Status pills | Text + icon + colour: `Queued`, `Running 35%`, `Awaiting review`, `Approved`, `Executing`, `Validated`, `Completed — with warnings`, `Needs attention`, `Failed`, `Cancelled` |
| Confidence badge | `Rule-confirmed` (shield-check, green) · `Strong evidence` (green-blue) · `Candidate` (amber) · `Speculative` (grey) · `Unknown` (muted) · tooltip explains each definition; raw scores are not shown as probabilities |
| Risk badge | `Low risk` · `Medium risk` · `High risk` · `Critical` with icon + text; medium+ always requires approval |
| Plain-language card template | **What we found** (title + sentence) → **Why it matters** → **What we suggest** → **Impact** (`38 cells in 1 column`) → **Confidence / Risk** → actions |
| Primary actions | One primary button per view; destructive actions require typed/modal confirmation and explain consequences |
| Loading | Skeletons for cards/tables; job progress bars with stage names ("Detecting issues… 3/6"); never a blocking spinner over the whole app |
| Empty states | Explain what to do next with a button ("No issues detected with current rules — add a rule or continue to execution") |
| Errors | Inline, human-readable, with request id and a "copy details" button; never raw stack traces |
| Tables | Sticky headers, column sort, quick filters, row selection, virtualisation for large lists, CSV export in dev tools (not product) |
| Accessibility | WCAG 2.1 AA intent: keyboard navigable, focus rings, semantic landmarks, `aria-live` for job status, contrast ≥ 4.5:1, no colour-only meaning |
| Destructive/irreversible affordances | Rollback is always available and clearly described as "Switch back to version N — no data is deleted" |
| Privacy indicator | A lock/consent badge shows "AI assistant: Off" or (Phase 3) "AI assistant: On — value-free context only; no cell values sent to any LLM" and links to project settings |

**Frontend architecture (proposed):**

- Next.js App Router; routes as above; `app/(public)` for landing/auth and `app/(app)` for the authenticated workspace with a shared layout.
- Server state: TanStack Query hooks generated by hand from the resource types, one hook per endpoint group; polling interval 1.5–3 s while a job/run is active; SSE subscription on run pages with polling fallback.
- Local UI state: component state / small context (selected plan ops, filters); no global store.
- Forms: controlled components + server validation errors mapped to fields; optimistic UI only for trivial toggles, never for approvals or execution.
- API client: `openapi-typescript` generated types wrapped in a thin `fetch` client (auth header injection, 401 → refresh-and-retry once, Problem JSON parsing).
- Charts via Recharts; diff tables via TanStack Table + custom virtualised rows.
- Testing: Playwright for the 4 critical flows (upload→profile, run→plan, approve→execute, validation-block→download disabled); component tests optional (Vitest) for pure presentational logic.

---

## 2. Page specifications

### 2.1 Landing page — `/`

| Aspect | Detail |
|---|---|
| Purpose | Explain the product and its safety model; convert to sign-up/quick demo |
| Main components | Hero ("Clean messy spreadsheets with evidence, approval and proof"), 4-step "How it works" strip (Upload → Review evidence → Approve → Validate), sample before/after table snippet, safety principles cards ("Originals never changed", "Nothing runs without approval", "Validation can block export"), FAQ, footer; "Try the demo project" button when demo mode is enabled |
| Interactions | CTA → `/register` / `/login`; navigation to docs/README; demo button seeds a sample project (dev/demo only) and opens it |
| Data displayed | Static marketing copy + optional live counters only in demo mode (never real user data) |
| UX considerations | Honest claims only — no "fixes any dataset" language; show a real screenshot/mock of the approval card; must render fast (static/server component); accessible colour contrast |

### 2.2 Authentication — `/login`, `/register`

| Aspect | Detail |
|---|---|
| Purpose | Sign in / create account (MVP: email + password) |
| Main components | Centered card, email/password fields with show-password toggle, inline validation, error alert, submit button with loading state, link between login/register, "Demo account" note when enabled |
| Interactions | Register → auto-login → `/dashboard`; login → refresh cookie set → `/dashboard`; 401 shows "Email or password is incorrect" (generic); password strength hint on register |
| Data displayed | `POST /auth/login`, `POST /auth/register`, `POST /auth/refresh`; `GET /auth/me` on load |
| UX considerations | Never echo whether an email exists on login; browser password-manager friendly (`autocomplete`); keyboard-only flow; rate-limit message with wait time |

### 2.3 Main dashboard — `/dashboard`

| Aspect | Detail |
|---|---|
| Purpose | Overview of all projects and recent activity; entry point to create a project |
| Main components | Header with "New project" primary button; project cards/grid (name, domain, dataset count, last run status pill, open issues count, updated date, quick actions "Open" / "New run"); recent runs list across projects; lightweight stats strip (projects, datasets, runs awaiting review). Empty state with an onboarding checklist when no projects exist |
| Interactions | Create project modal (name, description, domain) → opens project workspace; card click → workspace; "Archive" in overflow menu |
| Data displayed | `GET /projects`, `GET /projects/{id}/overview` (lazy per card or batched summary), `POST /projects` |
| UX considerations | Cards show the next action ("3 operations awaiting review") so users know where to continue; sort by last activity; archived projects collapsed behind a filter |

### 2.4 Project workspace — `/projects/[projectId]`

| Aspect | Detail |
|---|---|
| Purpose | Home of a project: datasets, files, runs, rules, reports, settings |
| Main components | Header (name, description, domain, policy badges, "Upload files" and "New run" buttons); tab bar: **Overview · Datasets · Files · Runs · Rules (data dictionary) · Reports · Settings**; Overview shows pipeline guide (1 Upload → 2 Profile → 3 Review issues → 4 Approve plan → 5 Validate & download) with live counts and next-step callouts |
| Interactions | Open dataset/run; archive/rename project; adjust policy in Settings; add rules; download project report |
| Data displayed | `GET /projects/{id}`, `/overview`, `/datasets`, `/files`, `/runs`, `/rules`, `/artifacts` |
| UX considerations | A first-time user can follow the numbered pipeline steps; disabled steps explain why ("Upload a file to start"); run list shows status pills and awaits-review count |

### 2.5 File upload interface — `/projects/[projectId]/upload`

| Aspect | Detail |
|---|---|
| Purpose | Upload CSV/TSV/XLSX files, see validation, pick sheets and import as datasets |
| Main components | Dropzone (multi-file, drag-and-drop, browse); upload queue with per-file progress; validation results list (validated / rejected with reason); file cards with detected format, size, encoding/BOM, delimiter, sheet list, Excel format/warning summary; sheet selector (checkboxes, preview, header-row selector, encoding/delimiter override for CSV with re-preview); "Import selected sheets" primary button; limits note ("Configurable defaults pending benchmark: up to 50 MB per file, 250,000 rows per sheet, 50 columns, 120 s parse timeout") |
| Interactions | Drop/browse → `POST /files` → validation cards appear; click a sheet to preview first 50 rows → `GET /files/{id}/preview`; toggle sheets and options → `POST /files/{id}/import` returns `202 {job_id}` (async isolated parse) → show job progress → poll `GET /jobs/{job_id}` → datasets appear / redirect to project Datasets; remove rejected files |
| Data displayed | Upload results (`SourceFile`), sheets, preview table, error reasons in plain language ("This looks like a macro-enabled workbook (.xlsm); for safety, re-save as .xlsx") |
| UX considerations | Never rely on extension alone — server validation messages are specific and actionable; large-file upload progress; multiple files in one go; duplicate file warning ("This file was already uploaded; import again only if intended"); sheet preview handles wide tables with horizontal scroll + fixed first column |

### 2.6 Dataset overview — `/datasets/[datasetId]`

| Aspect | Detail |
|---|---|
| Purpose | Understand a dataset's structure and current state; explore data and versions |
| Main components | Header (dataset name, source file/sheet or derivation origin, current version selector v1, v2…, row × column counts, origin badge "Original import" / "Cleaned copy"); action buttons ("Profile", "View issues of latest run", "Download current version" only when active); schema table (column name, inferred logical type, semantic hint, null %, distinct %, UI-only example values) with inline badges (candidate key, identifier-like, PII-hint later); virtualised data preview grid (50–100 rows per page) with column-type icons; tabs: Preview · Profile · Versions; version timeline panel showing `pending_validation`/`active`/`superseded`/`rejected_validation`/`failed` |
| Interactions | Switch version (URL `?version=`); sort schema columns; click column → side drawer with stats + value samples; click "Profile" or view inline summary; start a profile job; copy column name |
| Data displayed | `GET /datasets/{id}`, `GET /datasets/{id}/versions`, `.../versions/{vid}/preview`, `.../columns`, `GET /profile` |
| UX considerations | Show raw vs typed values honestly (all v1 columns are strings until cleaned); make "this is a copy, not your upload" explicit for derived versions; version selector labels: `v1 · Original import`, `v2 · After duplicate removal (run #12)`; only active versions can be downloaded or chosen as run inputs; pending/rejected candidates are inspectable but clearly labelled non-exportable |

### 2.7 Data profiling dashboard — `/datasets/[datasetId]/profile`

| Aspect | Detail |
|---|---|
| Purpose | Present an understandable quality profile of a version |
| Main components | Top quality snapshot cards: Completeness, Uniqueness, Validity, Consistency (N/A when no rules) + Composite score with info tooltip explaining formula and "informational index, not a standard metric"; Deliberately excluded from being a single big number without explanation. Missingness panel (per-column bars with null %, sentinel candidates separately); Numeric column cards (histogram, median/IQR/outliers flagged, min/max); Date column cards (range, detected formats, parse rate); Categorical cards (top values bar, distinct count, rare values count); Candidate keys card; Correlations heatmap (when computed) with "computed on sample" label; Column quality table with filter/search |
| Interactions | Filter columns by type/quality issue; click a column to open detail drawer; "Recompute profile"; jump to Issues for this version |
| Data displayed | `GET /datasets/{id}/versions/{vid}/profile`, `GET /quality snapshot` (embedded), `POST .../profile` |
| UX considerations | Explain each metric in one sentence on tooltip; empty/constant columns get plain messages ("All values are empty — cannot compute distribution"); charts readable with colour-blind-safe palette; numbers aligned and formatted (`12.4%`, `1,042`) |

### 2.8 Data-quality issues page — `/runs/[runId]/issues`

| Aspect | Detail |
|---|---|
| Purpose | Explore every detected issue with filters, evidence and affected rows |
| Main components | Summary header (counts by severity: Critical/High/Medium/Low/Info; by type chips); filter bar (dataset, column, issue type, severity, status, search); issue list (cards or dense table) with plain title, affected count, column, detector badge, confidence badge, triage status; Issue detail drawer/panel: description, "Why it matters", evidence section (parameters, distributions, parse formats — rendered from `evidence_json`), sample affected rows table (row id + row values), detection method + detector id with version, actions ("Dismiss issue" with reason, "Mark unresolved", link "View related recommendations") |
| Interactions | Filter/sort; open issue; paginate affected rows; dismiss/unresolve (audited); jump to recommendation; group by issue type (summary mode: "38 columns with missing values →") |
| Data displayed | `GET /runs/{id}/issues` (facets), `GET /issues/{id}`, `/affected-rows`, `PATCH /issues/{id}` |
| UX considerations | Issues are *findings*, not commands — language is neutral ("38 values have a non-standard date format", not "bad data"); severity explained on hover; high-volume issue types aggregate first (e.g., missing values per column) with drill-down; a persistent banner "Detecting issues does not change anything" |

### 2.9 Cleaning recommendations — `/runs/[runId]/recommendations`

| Aspect | Detail |
|---|---|
| Purpose | Review proposed repairs, their evidence, confidence, risk and expected impact; select which enter the plan |
| Main components | Grouped recommendation cards by issue/type with: "What we found / What we suggest / Impact / Confidence / Risk"; parameter summary in human terms ("Dates → YYYY-MM-DD using two detected formats"); applicable rule citations (if any); buttons **Add to plan**, **Reject**, **Defer**, **View evidence**; sticky plan tray footer ("5 added · 2 approved · 1 rejected · Review plan →"); empty state when no deterministic suggestions ("No supported repair templates for this issue — you can flag it or add a manual operation"); optional "AI-assisted" badge with model name when LLM enabled |
| Interactions | Add/reject/defer; bulk add all low-risk; open evidence drawer; "Add manual operation" dialog (choose registry op, target column, parameters with validation) → creates plan op; clicking an issue link opens its detail |
| Data displayed | `GET /runs/{id}/recommendations`, `PATCH /recommendations/{id}`, `POST /runs/{id}/plan/operations` |
| UX considerations | Never phrase recommendations as "will fix"; use "We suggest"; explain why a risky suggestion needs review (risk badge + sentence); unsupported actions are absent, not hidden; if the objective had ambiguities/unsupported items (structured form or template), show a clarification card ("Which date format is intended for 03/04/2026? We preserved ambiguous values") and list unsupported requested outputs |

### 2.10 Transformation review interface — `/runs/[runId]/plan`

| Aspect | Detail |
|---|---|
| Purpose | The approval centre: inspect, order, edit, preview and decide on each operation; execute only approved operations |
| Main components | Plan header (plan version, status pill, summary sentence, operation counts by state); **review-all banner** ("Every operation requires your approval; nothing auto-approves"); ordered operation list (drag handle or up/down buttons for ordering); each **operation card** shows: sequence number, plain title, target dataset/column, parameters (human-readable), rationale, evidence refs (links), confidence + risk badges, expected impact, **Dry-run preview** section (rows/cells affected, sample before → after table, preconditions ✓/⚠/✕, warnings), state pill (`Pending review`, `Approved by you 10:42`, `Rejected`, `Deferred`), action buttons **Approve**, **Reject**, **Defer**, **Edit**, **Preview impact**; inline editor drawer (typed parameter form generated from operation schema + raw JSON view for advanced users); validation acceptance summary ("After execution we will check: parse rate ≥ 99%, unparseable values preserved"); bottom action bar: approval progress ("4 of 6 approved"), **Execute selected approved operations** primary button (disabled with explanation unless ≥1 approved and no operations pending; sends explicit `operation_ids`), confirmation dialog listing exactly what will happen ("Creates candidate version(s) of the selected datasets; validation must pass before activation; originals stay untouched; you can roll back."); optional basic relationship candidates panel with Confirm/Reject/Edit decisions (relationship decisions are separate from operation approvals) |
| Interactions | Preview (calls dry-run endpoint, no writes); edit parameters (resets state to pending); approve/reject/defer with optional comment; bulk approve selected; reorder; execute selected → job progress → navigate to Validation/Results; when validation fails → banner "Candidate rejected; prior active version unchanged. Return to plan to revise" |
| Data displayed | `GET /runs/{id}/plan`, `POST /plan-operations/{id}/preview`, `/decision`, `PATCH/DELETE /plan-operations/{id}`, `POST /plans/{id}/bulk-decisions`, `POST /runs/{id}/execute` with `{plan_id, operation_ids}`, `GET /runs/{id}`, `GET/POST /relationships/...` |
| UX considerations | This screen must make the consequence of each button unmistakable; "Approve" is a review decision, not immediate execution — execution is a separate explicit action; rejected/deferred cards stay visible (greyed, collapsible) for audit clarity and are excluded from execution; no auto-approval control or auto-approved state exists; keyboard shortcuts with confirmation; server errors (e.g., 409) shown with remediation; unsaved edit guard; `aria-live` announcement on decision changes |

### 2.11 Before-and-after comparison — `/runs/[runId]/results`

| Aspect | Detail |
|---|---|
| Purpose | Show what actually changed and whether quality improved |
| Main components | Quality delta cards (Completeness, Uniqueness, Validity, Consistency, Composite: before → after with delta arrows and info tooltip); "Changes at a glance" strip (rows changed, rows removed, cells changed, operations executed, unresolved issues); cell-change explorer table (filter by dataset, column, operation, change type; columns: row id, column, before → after, operation) with pagination; row-level diff view (rows removed with reason/operation, rows added by merge/union, merged records); per-operation impact table (rows affected, cells changed, duration); unresolved issues list (still visible after cleaning); link to Validation and Reports |
| Interactions | Filter diff; page through changes; open operation from a change row; toggle "show unchanged columns" in a row view; jump to report |
| Data displayed | `GET /runs/{id}/comparison`, `GET /executions/{id}/changes`, `GET /executions/{id}/operations` |
| UX considerations | Honest reporting: unresolved issues and state-changing warnings displayed with the same prominence as improvements; removed rows are never hidden; empty state before execution explains the view will fill after running a plan; large change sets sampled with a clear "showing 50 of 12,430 changes" notice |

### 2.12 Validation results — `/runs/[runId]/validation`

| Aspect | Detail |
|---|---|
| Purpose | Prove (or disprove) the output is valid; explain blocking failures |
| Main components | Overall status banner (`Passed — candidate activated`, `Passed with warnings`, `Blocked — candidate rejected, prior active version unchanged, export disabled`) with plain-language summary; check groups as sections: Schema, Integrity, Operation postconditions, Operation-scope/regression guards, Distribution guards, Deterministic task checks, Provenance; each check row: status icon, name, plain message, expected vs observed values, blocking badge, affected dataset/column; "What to do next" panel for failures with actions ("Go back to plan", "View changes", "Read validation criteria"); task-check card showing "Requested analysis: Monthly net revenue" — before/after values, whether they match the deterministic task expectation within tolerance, and any discrepancy explanation; footnote that offline false-repair rate/repair precision/recall are evaluation metrics, not runtime validation results |
| Interactions | Expand check details; filter by status/group; navigate to related issue/operation/change; retry report generation; download validation JSON always available (cleaned files only if not blocked) |
| Data displayed | `GET /runs/{id}/validation?include_checks=true`, `GET /validation-reports/{id}` |
| UX considerations | Blocking failure language must be direct: "Export is disabled because total revenue changed by 7.0% (allowed: 2.0%). This is usually caused by removing rows that were not true duplicates." Never allow a "proceed anyway" button in MVP; link to remediation |

### 2.13 Processing history — `/runs/[runId]/history` (and project History tab)

| Aspect | Detail |
|---|---|
| Purpose | Timeline of everything that happened: jobs, decisions, versions, validations, downloads, rollbacks |
| Main components | Vertical timeline (time, icon by type, actor, plain description, link to object); filters by event type; job table with durations/attempts/errors; version tree/list with parent links and "Restore this version" action (confirmation modal explains: "Current version becomes v2; v1 will be current again; nothing is deleted"); download/audit events |
| Interactions | Filter timeline; expand error details; restore version → `POST /datasets/{id}/rollback`; open run/dataset; export audit bundle (from Reports) |
| Data displayed | `GET /runs/{id}/events`, `/jobs`, `GET /projects/{id}/audit-logs`, `GET /datasets/{id}/versions` |
| UX considerations | Timestamps in local time with UTC tooltip; failures show plain cause + "Retry" when retryable; rollback is explained as pointer switch, not deletion; read-only screen (auditability) |

### 2.14 Reports and downloads — `/runs/[runId]/reports`

| Aspect | Detail |
|---|---|
| Purpose | Generate, preview and download the deliverables |
| Main components | "Generate report & exports" button with format checkboxes (HTML report, JSON report, cleaned CSV/XLSX, recipe JSON/Python — cleaned files only enabled for `active` validated versions); artifact cards grouped by kind with filename, size, created time, checksum (short, copyable), "Preview" (HTML/JSON in drawer) and "Download"; disabled state for cleaned files while candidate is `pending_validation` or `rejected_validation`/`failed` with reason; report preview panel (embedded HTML report iframe or rendered summary); bundle download ("Audit bundle .zip") |
| Interactions | Generate (`POST /runs/{id}/reports` 202 → poll job → list refreshes); download (`GET /artifacts/{id}/download`); preview; copy checksum; retry generation |
| Data displayed | `GET /runs/{id}/artifacts`, `GET /projects/{id}/artifacts`, `POST /runs/{id}/reports`, `GET /artifacts/{id}/download` |
| UX considerations | Clearly show which artifact corresponds to which dataset version; "Report includes: summary, before/after metrics, issues, decisions, change log, validation results, provenance"; recipe download includes warning "Review before running on new data — schema signature must match" |

### 2.15 Settings — `/settings` (account, privacy, defaults) and `/projects/[projectId]/settings` (+ `/rules`)

| Aspect | Detail |
|---|---|
| Purpose | Account details; privacy/LLM controls; processing defaults; project policy; structured rules/data dictionary management |
| Main components | **Account:** display name, email, change password, logout everywhere. **Privacy / AI assistant (Phase 3; disabled by default):** toggle "Enable AI assistance for this project", provider selector (Local / Hosted), consent text explaining exactly what is sent — only the value-free context card (schema/aliases, inferred types, aggregate stats, null percentages, parse/format pattern summaries, issue counts, relationship evidence, approved structured rules) plus user-authored objective/rule text (shown in payload inspector and flagged possible PII); **no raw cell values, sample rows or free-text cell content are sent to any LLM (external or local)**, and there is no raw-value opt-in; model name display, "Test connection" button, status badge. **Processing defaults:** retention; display prefs; **review policy is fixed review-all in Phase 1 (no auto-approval setting or toggle)**. **Project settings:** name/description/domain, archive/restore, purge (danger zone with typed confirmation). **Rules / data dictionary:** table of rules (name, type, applies to, source, active) + create/edit drawer with type-specific forms (value dictionary editor with aliases, range constraints, column definitions, policies); rules cited in recommendations |
| Interactions | Save settings (`PATCH`), toggle LLM (Phase 3; blocked with clear message if no provider configured), test LLM connection, CRUD rules, purge project |
| Data displayed | `GET/PATCH /users/me`, `GET/PATCH /projects/{id}`, `GET/POST/PATCH/DELETE /rules...`, `GET /meta` |
| UX considerations | Consent is explicit and can be withdrawn; the UI states the default honestly ("AI assistant is off — all analysis runs deterministically"); the consent panel explicitly says no raw values/sample rows are sent and applies equally to local and hosted providers; no auto-approval control exists in Phase 1; rule editor validation explains accepted shapes with examples |

---

## 3. Phase 2 / Phase 3 screens (designed now, built later)

| Screen | Route | Key elements |
|---|---|---|
| Relationship mapper (full) | `/runs/[runId]/relationships` | **Phase 2:** side-by-side column lists per dataset pair; candidate mapping cards with score breakdown bars (name, type, value overlap, pattern, distribution) and one of the five ordinal confidence labels; approve (= confirmed)/reject/edit relationship decisions; approved mappings become join/align inputs for plans. Phase 1 provides only a basic candidate list with name/type/overlap evidence and confirm/reject/edit decisions |
| Entity review | `/runs/[runId]/entities` | Cluster cards showing member rows side-by-side with differing attributes highlighted; approve cluster / reject / choose canonical record; never automatic |
| Recipes | `/projects/[id]/recipes` | List of approved recipes with schema signature; apply to a new run with column bindings; compatibility check results |
| Knowledge base | `/projects/[id]/knowledge` | Document upload, chunk/status list, retrieval test console showing snippet + citation |
| Connectors | `/projects/[id]/connectors` | MCP connector registry, permission scopes, test/read preview, audit link |

---

## 4. Critical interaction flows

### 4.1 Approval-centric happy path

```mermaid
flowchart LR
    A["Upload files, validate and import sheets asynchronously"] --> B["Create run with structured objective (form or predefined template)"]
    B --> C["Watch stage progress"]
    C --> D["Read issues"]
    D --> E["Review recommendations"]
    E --> F["Add chosen ops to plan"]
    F --> G["Preview impact per operation"]
    G --> H["Approve or reject/defer each operation (review-all; no auto-approval)"]
    H --> I["Execute explicitly selected approved operations"]
    I --> J["Candidate pending_validation → independent runtime validation"]
    J -->|"passed: atomic activation"| K["Compare before and after; download active version reports/files"]
    J -->|"blocked: candidate rejected, prior active unchanged"| L["Return to plan and revise"]
    K --> M["Generate and download reports and cleaned files"]
```

### 4.2 States the UI must always represent

| State | What the user sees | What is disabled |
|---|---|---|
| Run `running` | Stage stepper with live progress; partial results appear as stages finish (issues after detection) | Plan editing, execution |
| Run `awaiting_review` | "N recommendations await your review" callout; plan tab badge with pending count | Execution until ≥1 approval and no operations pending |
| Run `approved_for_execution` | Plan header shows "Approved: X operations · Pending: 0"; Execute button enabled and requires explicit selection of approved operations | Editing approved ops without re-approval (edit resets state to pending) |
| Run `executing` | Progress with current operation, cancel note ("Cancellation takes effect between operations"); execution job never auto-retries | Plan edits |
| Run `validating` | Checklist animation/step list; candidate pending_validation | Downloads of cleaned data or recipes; only prior active version is downloadable |
| Run `completed` | Success banner + validation summary (candidate activated); Results/Reports unlocked | — |
| Run `needs_attention` | Red banner with blocking failure summary, candidate rejected/failed and prior active unchanged; "Return to plan" | Cleaned-data export; reports/validation JSON still viewable |
| Run `failed` | Error card with cause, request id, retry action if retryable | Everything downstream |

### 4.3 Error, empty and edge states (excerpt)

- **No files yet:** upload card with limits and a "Load sample files" option in demo mode.
- **File rejected:** specific reason + "What to do" hint (re-save as `.xlsx`, remove password/macros, reduce size).
- **Ambiguous dates:** inline clarification card on the recommendation; ambiguous values are explicitly listed as preserved-and-flagged.
- **Unknown issue type with no template:** issue shown; manual operation dialog offered; no fake recommendation.
- **LLM enabled but provider fails (Phase 3):** small non-blocking toast "AI assistant unavailable — deterministic suggestions are shown" (run continues).
- **Job stalled:** for retryable analysis jobs, status pill shows "Queued again (attempt 2/2)"; `execute_plan` jobs have `max_attempts=1` and show "Execution failed — no version activated; return to plan" instead of retrying.
- **Stale tab / concurrent edit:** 409 responses surface as "This plan changed in another tab — reload" with a reload button.

---

## 5. Accessibility, performance and content guidelines

- **Accessibility:** all interactive controls reachable by keyboard; visible focus; dialogues trap focus and restore it; status changes announced via `aria-live="polite"`; tables have captions and scope attributes; icon-only buttons have `aria-label`; colour is never the only signifier.
- **Performance:** route-level code splitting; virtualised long tables; paginated API reads; preview capped (50 rows default); charts render ≤ 200 points (bucketed histograms); skeletons for perceived speed; SSE preferred over fast polling.
- **Content style:** active voice, second person, no statistical jargon in primary text ("values that do not match the column's type", not "dtype coercion failure"); numbers formatted with locale separators; "we" only for the system; never say "cleaned" for a version whose validation is blocked.
- **Copy safety rules:** the words "fix", "safe", "correct" are only used with qualification ("suggested repair — needs your approval"); the phrase "originals are never modified" appears on upload, plan, results and settings pages.
