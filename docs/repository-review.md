# Technical Improvement Assessment

**Project:** Financial Metrics Dashboard  
**Stack:** React 19 + TypeScript + Vite (frontend) · FastAPI + Pydantic (backend) · Docker Compose  
**Assessment date:** 2026-08-28  
**Scope:** Read-only repository inspection. This report proposes improvements only; **no application code was modified**.

---

## Guiding Principle

> **Simplify first:** Remove duplication and unnecessary complexity before adding new abstractions, dependencies, infrastructure, or features.

---

## Executive Summary

**FACT:** This repository is a small, teaching-oriented full-stack demo. It includes a polished dashboard UI, a FastAPI backend with nine metric-related HTTP endpoints, Docker Compose for local development, and unit tests on both sides. All financial data is generated in memory (`generate_mock_movements(seed=42)`); there is no database or external data source.

**FACT:** The most significant issue is a **frontend/backend contract mismatch**: the backend already exposes aggregated endpoints (`/api/metrics/summary`, `/api/metrics/facets`, etc.), but the frontend fetches all raw movements from `/api/metrics` and recomputes KPIs and monthly chart data in the browser.

**RECOMMENDATION:** Prioritize consolidating aggregation on the backend (using endpoints that already exist), deleting verified dead code, and aligning the UI with actual data ranges—before adding filters, new features, or infrastructure.

---

## Current Architecture & Data Flow

### Verified stack

| Layer | Location | Technology |
|-------|----------|------------|
| Frontend | `frontend/` | React 19, TypeScript, Vite 8, Tailwind CSS 4, Recharts, shadcn/ui |
| Backend | `backend/app/` | FastAPI, Pydantic, Uvicorn |
| Orchestration | `docker-compose.yml` | `frontend` (:5173), `backend` (:8000, :5678) |
| Data | `backend/app/routes.py` | In-memory mock generation; no persistence |

### End-to-end flow (as implemented)

```
App.tsx
  └─ fetch GET /api/metrics                    [frontend/src/App.tsx]
       └─ Vite proxy /api → backend:8000       [frontend/vite.config.ts]
            └─ generate_mock_movements(seed=42) [backend/app/routes.py]
            └─ returns ~360 FinancialMovement records
  └─ computeKPIs() + computeMonthlyData()      [frontend/src/lib/financial-utils.ts]
  └─ KPIRow, IncomeOutcomeChart, ProfitPercentChart
```

### API surface (**FACT:** verified in `backend/app/routes.py`)

| Endpoint | Used by frontend |
|----------|------------------|
| `GET /health` | No |
| `GET /api/metrics` | **Yes** (only endpoint called) |
| `GET /api/metrics/facets` | No |
| `GET /api/metrics/summary` | No |
| `GET /api/metrics/categories/top` | No |
| `GET /api/metrics/comparison` | No |
| `GET /api/metrics/alerts` | No |
| `GET /api/metrics/b2b` | No |
| `GET /api/metrics/b2c` | No |

OpenAPI documentation is available at `/docs` per `README.md`.

---

## Strengths (**FACT**)

| Area | Evidence |
|------|----------|
| Clear frontend layering | UI in `components/dashboard/`, types in `financial-types.ts`, logic in `financial-utils.ts` |
| Capable backend API | Typed Pydantic models, query filters, aggregation, comparison, and alert logic in `routes.py` |
| Deterministic mock data | Fixed seed produces 360 records; backend test asserts count and sort order |
| Tests present | 15 backend tests (`test_routes.py`); 5 frontend test cases (`financial-utils.test.ts`) |
| Low-friction dev setup | `docker compose up --build`; Vite proxy avoids mandatory env vars |
| UI polish baseline | Loading skeletons, chart empty states, section `aria-label`s, dark theme |

---

## Significant Findings

Each finding follows: Problem → Impact → Recommendation → Proposed Code Change → Priority.  
Labels **FACT** and **RECOMMENDATION** mark statement type where relevant.

---

### Finding 1 — Duplicate aggregation logic (frontend vs. backend)

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `App.tsx` calls `GET /api/metrics`, then `computeKPIs()` and `computeMonthlyData()` in `financial-utils.ts` aggregate income, outcome, profit, and monthly series client-side. **FACT:** The backend implements parallel logic in `summarize_movements()` and exposes it via `GET /api/metrics/summary?group_by=month` (also day/week). Two codepaths compute the same dashboard metrics. |
| 🟡 **Impact** | **Maintainability:** Logic drift risk—KPI/chart values can diverge if either side changes rounding, grouping, or edge-case handling. **Performance:** ~360 raw records transferred and processed in the browser when a small aggregated payload would suffice. **Scalability:** Client-side aggregation does not scale with record volume. **Reliability:** Frontend tests and backend tests validate different implementations of the same rules. |
| 🟢 **Recommendation** | Make the backend the single source of truth for dashboard aggregation. Consume existing summary and facets endpoints; remove or shrink client-side aggregation functions once the UI no longer depends on them. Keep presentation helpers (`formatCurrency`, `formatPercent`) in the frontend. |
| 🔵 **Proposed Code Change** | **Modify:** `frontend/src/App.tsx` — fetch from `/api/metrics/summary` and `/api/metrics/facets` instead of raw `/api/metrics`; map `MetricsSummaryItem` to chart/KPI props. **Modify:** `frontend/src/lib/financial-types.ts` — add types for summary/facets responses (or derive from OpenAPI). **Remove/shrink:** `computeKPIs`, `computeMonthlyData` in `frontend/src/lib/financial-utils.ts`. **Update:** `frontend/src/lib/financial-utils.test.ts` — remove or replace tests for deleted aggregation. **No new infrastructure required.** |
| **Priority** | **P0 — Must fix** |

---

### Finding 2 — Unused backend API surface (six endpoints)

| | |
|---|---|
| 🔴 **Problem** | **FACT:** Six backend endpoints (`/facets`, `/summary`, `/categories/top`, `/comparison`, `/alerts`, `/b2b`, `/b2c`) are implemented and covered by tests but never called from the frontend. The API has outpaced UI integration. |
| 🟡 **Impact** | **Maintainability:** Dead API surface increases test and documentation burden without user value. **UX:** Comparison, alerts, category breakdowns, and B2B/B2C segmentation exist server-side but are invisible to users. **API consistency:** Consumers cannot tell which endpoints are canonical for the dashboard. |
| 🟢 **Recommendation** | Wire the dashboard to the endpoints it needs (`/summary`, `/facets` as minimum). Either integrate or remove endpoints that remain unused after UI scope is defined—do not accumulate both unused routes and duplicate client logic. |
| 🔵 **Proposed Code Change** | **Modify:** `frontend/src/App.tsx` and dashboard components — consume `/api/metrics/summary`, `/api/metrics/facets`. **Defer UI for:** `/comparison`, `/alerts`, `/categories/top` until aggregation path is unified (see Roadmap). **Remove (with Finding 3):** `/api/metrics/b2b`, `/api/metrics/b2c` if consolidated into a query parameter. |
| **Priority** | **P0 — Must fix** (for `/summary`, `/facets`); **P2** (for comparison/alerts/category UI) |

---

### Finding 3 — Dead frontend mock data file

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `frontend/src/lib/mock-data.ts` exports 73 hardcoded `mockMovements` records (fixed 2024 dates). Repository search shows this export is not imported anywhere else in the codebase. |
| 🟡 **Impact** | **Maintainability:** Orphan file confuses contributors about the data source (static vs. API). **Reliability:** Static data does not match backend mock generation logic or date ranges. |
| 🟢 **Recommendation** | Delete the unused file. Do not maintain two independent mock datasets. |
| 🔵 **Proposed Code Change** | **Remove:** `frontend/src/lib/mock-data.ts`. |
| **Priority** | **P1 — High value** |

---

### Finding 4 — Redundant B2B/B2C API routes

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `/api/metrics/b2b` and `/api/metrics/b2c` return filtered subsets of the same data as `/api/metrics`. **FACT:** `business_type` is already an optional query parameter on `/summary`, `/categories/top`, `/comparison`, and `/alerts`, but not on `/api/metrics`. Three route handlers repeat the same filter-and-return pattern. |
| 🟡 **Impact** | **API consistency:** Two patterns for the same filter (dedicated routes vs. query param). **Maintainability:** Each new filter dimension risks more route duplication. |
| 🟢 **Recommendation** | Consolidate to one raw-movements endpoint with an optional `business_type` query parameter; remove dedicated B2B/B2C routes. Update backend tests accordingly. |
| 🔵 **Proposed Code Change** | **Modify:** `backend/app/routes.py` — add `business_type` to `get_metrics`; remove `get_b2b_metrics`, `get_b2c_metrics`. **Modify:** `backend/tests/test_routes.py` — replace B2B/B2C route tests with query-param tests on `/api/metrics`. **Modify:** `README.md` — document unified filter. |
| **Priority** | **P1 — High value** |

---

### Finding 5 — Repeated mock data generation per request

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `generate_mock_movements(seed=42)` is called independently in eight route handlers within `routes.py`. Every request regenerates an identical 360-record dataset. |
| 🟡 **Impact** | **Performance:** Unnecessary CPU work on every API call (small at demo scale, pointless given fixed seed). **Maintainability:** Scattered initialization makes it harder to swap mock data for a real data source later. |
| 🟢 **Recommendation** | Cache movements once at module load; all handlers read from the shared list. |
| 🔵 **Proposed Code Change** | **Modify:** `backend/app/routes.py` — introduce module-level `_MOVEMENTS = generate_mock_movements(seed=42)`; replace per-handler calls. |
| **Priority** | **P1 — High value** |

---

### Finding 6 — Hardcoded period label contradicts backend dates

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `App.tsx` passes `period="2024 - Full Year"` to `DashboardHeader`. **FACT:** Backend dates are computed from `date.today()` via `_year_for_month()` in `routes.py`, producing a rolling 12-month window—not a fixed 2024 calendar year. |
| 🟡 **Impact** | **UX:** Users see a label that may not match the data on screen—a confusing, hardcoded UI element. **Trust:** Executive dashboards require accurate period context. |
| 🟢 **Recommendation** | Derive the displayed period from `/api/metrics/facets` (`min_date`, `max_date`) or from summary period keys. |
| 🔵 **Proposed Code Change** | **Modify:** `frontend/src/App.tsx` — remove hardcoded period string; pass dynamic range to `DashboardHeader`. **Modify:** `frontend/src/components/dashboard/dashboard-header.tsx` — accept and format date range props (if not already flexible enough). |
| **Priority** | **P1 — High value** |

---

### Finding 7 — Missing filter and segmentation UI

| | |
|---|---|
| 🔴 **Problem** | **FACT:** Backend supports filters (`start_date`, `end_date`, `category`, `operation_type`, `business_type` on summary endpoints) but the frontend has no date pickers, category selectors, or B2B/B2C toggle. **FACT:** Backend features for comparison, alerts, and top categories have no UI. |
| 🟡 **Impact** | **UX:** Dashboard is read-only with no interactivity—less useful than the API allows. **Missing functionality:** Users cannot explore segments, time ranges, or anomalies the backend already computes. |
| 🟢 **Recommendation** | After P0 aggregation consolidation, add minimal filter controls that pass query parameters to `/api/metrics/summary` and `/api/metrics/facets`. Expose comparison/alerts/category views only when wired to existing endpoints—avoid building UI on top of duplicated client logic. |
| 🔵 **Proposed Code Change** | **Modify:** `frontend/src/App.tsx` — filter state and parameterized fetches. **Introduce:** filter UI components under `frontend/src/components/dashboard/` (e.g., date range, business type). **Modify:** chart/KPI components to react to filter changes. **No new backend endpoints required** for basic filters. |
| **Priority** | **P2 — Nice improvement** (after P0) |

---

### Finding 8 — Inconsistent error messaging and partial error UX

| | |
|---|---|
| 🔴 **Problem** | **FACT:** API failure message in `App.tsx` is Spanish: *"No se pudo cargar la informacion financiera..."* while all KPI labels, chart titles, and helper text are English. **FACT:** On error, KPI and chart sections still render in loading=false state with empty/placeholder values rather than a unified error layout. **FACT:** No retry or refresh affordance exists. |
| 🟡 **Impact** | **UX:** Language inconsistency reduces polish and confuses international users. **Reliability perception:** Transient failures leave users without recovery options. |
| 🟢 **Recommendation** | Unify language (English throughout, or i18n if scope warrants). Show a single dashboard-level error state; offer retry. Do not render KPI/chart sections with misleading empty values after a failed fetch. |
| 🔵 **Proposed Code Change** | **Modify:** `frontend/src/App.tsx` — English error copy (or i18n layer); conditional render of KPI/chart sections; retry handler. |
| **Priority** | **P2 — Nice improvement** |

---

### Finding 9 — Monolithic backend module

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `backend/app/routes.py` (~390 lines) combines Pydantic schemas, mock generation, filtering, aggregation, alert detection, and all route handlers in one file. |
| 🟡 **Impact** | **Maintainability:** Growing file increases merge conflicts and cognitive load. **Testing:** Pure functions are testable but buried alongside HTTP handlers. |
| 🟢 **Recommendation** | When next touching backend code, split into three files without introducing repository/ORM patterns. Keep handlers thin. |
| 🔵 **Proposed Code Change** | **Introduce:** `backend/app/schemas.py`, `backend/app/services.py`. **Shrink:** `backend/app/routes.py` to route definitions only. |
| **Priority** | **P2 — Nice improvement** |

---

### Finding 10 — No CI/CD pipeline

| | |
|---|---|
| 🔴 **Problem** | **FACT:** No `.github/workflows` or equivalent CI configuration exists. Tests and lint are defined in `package.json` and `requirements.txt` but not enforced on push/PR. |
| 🟡 **Impact** | **Reliability:** Regressions can merge undetected. **Developer experience:** Contributors lack automated feedback. **Note:** Test pass/fail was not verified in this assessment environment. |
| 🟢 **Recommendation** | Add one minimal CI workflow: backend `pytest`, frontend `vitest run` + `eslint`, optional `docker compose build`. |
| 🔵 **Proposed Code Change** | **Introduce:** `.github/workflows/ci.yml` (or equivalent). **No application code changes.** |
| **Priority** | **P1 — High value** |

---

### Finding 11 — Dev-only runtime as default container entrypoint

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `backend/Dockerfile` CMD starts debugpy on `0.0.0.0:5678` with Uvicorn `--reload`. **FACT:** `docker-compose.yml` publishes port 5678. |
| 🟡 **Impact** | **Production readiness:** Debug listener and auto-reload are inappropriate defaults outside local development. **Security:** Extra exposed port in shared environments. |
| 🟢 **Recommendation** | Default Dockerfile CMD should run plain Uvicorn. Move debugpy/reload to a Compose override or dev profile. |
| 🔵 **Proposed Code Change** | **Modify:** `backend/Dockerfile` — production-oriented CMD. **Introduce:** `docker-compose.override.yml` (optional) — debugpy, reload, port 5678. **Modify:** `docker-compose.yml` — remove 5678 from base file or gate behind profile. |
| **Priority** | **P2 — Nice improvement** |

---

### Finding 12 — Unpinned Python dependencies

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `backend/requirements.txt` lists package names only (`fastapi`, `uvicorn[standard]`, etc.) with no version pins. Frontend dependencies are pinned via `package-lock.json`. |
| 🟡 **Impact** | **Reliability:** Backend builds may break on upstream releases. **Developer experience:** Inconsistent reproducibility between frontend and backend. |
| 🟢 **Recommendation** | Pin Python dependency versions (or adopt a lock file via `pip-tools`/`uv`). |
| 🔵 **Proposed Code Change** | **Modify:** `backend/requirements.txt` — add version pins. |
| **Priority** | **P2 — Nice improvement** |

---

### Finding 13 — Permissive CORS configuration

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `backend/app/main.py` sets `allow_origins=["*"]` together with `allow_credentials=True`. |
| 🟡 **Impact** | **Security:** Wildcard origins with credentials is an unsafe combination if deployed beyond local demo use. Browsers may reject this pairing in strict scenarios. |
| 🟢 **Recommendation** | Restrict `allow_origins` to known dev/prod frontend URLs; disable `allow_credentials` unless cookies are required. |
| 🔵 **Proposed Code Change** | **Modify:** `backend/app/main.py` — environment-driven CORS settings. |
| **Priority** | **P3 — Defer** (acceptable for local demo; address before public deployment) |

---

### Finding 14 — Duplicated chart tooltip components

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `income-outcome-chart.tsx` and `profit-percent-chart.tsx` each define a separate `CustomTooltip` component with similar structure. |
| 🟡 **Impact** | **Maintainability:** Tooltip styling/behavior changes require two edits. |
| 🟢 **Recommendation** | Extract one shared chart tooltip component—or one shared chart wrapper—only if both charts remain. Avoid premature abstraction elsewhere. |
| 🔵 **Proposed Code Change** | **Introduce:** `frontend/src/components/dashboard/chart-tooltip.tsx` (or similar). **Modify:** both chart components to import it. |
| **Priority** | **P3 — Defer** |

---

### Finding 15 — Float type for monetary amounts

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `FinancialMovement.amount` is `float` in backend Pydantic model and frontend TypeScript interface. |
| 🟡 **Impact** | **Reliability:** Floating-point rounding is inappropriate for real financial ledger data. Acceptable for mock visualization at current scale. |
| 🟢 **Recommendation** | Defer `Decimal`/integer-cents migration until a real data source exists. |
| 🔵 **Proposed Code Change** | **Defer:** `backend/app/routes.py` schemas, `frontend/src/lib/financial-types.ts`. |
| **Priority** | **P3 — Defer** |

---

### Finding 16 — Missing agent and memory-bank scaffolding

| | |
|---|---|
| 🔴 **Problem** | **FACT:** `README.md` documents `./.agents/rules` and `./.agents/skills`; `AGENTS.md` references `./memory-bank`. None of these directories exist in the repository. |
| 🟡 **Impact** | **Developer experience:** Documented workflow steps cannot be followed as written. This is a process/documentation gap, not a runtime defect. |
| 🟢 **Recommendation** | Add agent rules and memory bank as described in README when team workflow is defined—separate from code-quality fixes. |
| 🔵 **Proposed Code Change** | **Introduce:** `.agents/rules/`, `.agents/skills/`, `memory-bank/` per README template. |
| **Priority** | **P3 — Defer** |

---

## Perspective-Based Evaluation

### 1. Architecture

| **FACT** | Single-page dashboard; backend serves JSON API; no persistence; Vite proxies `/api` in dev. |
| **Assessment** | Clean two-tier split, but **aggregation responsibility is split incorrectly**—backend is authoritative yet frontend recomputes. |
| **RECOMMENDATION** | Backend owns business logic; frontend owns presentation. Consolidate before adding layers (BFF, codegen, message queues). |

### 2. Frontend / UI / UX

| Category | Status |
|----------|--------|
| **Missing functionality** | No date/category/business-type filters; no comparison, alerts, or top-category views despite backend support |
| **Confusing / hardcoded UI** | Period badge `"2024 - Full Year"` does not match backend date logic |
| **Inconsistent states/messages** | Spanish error message vs. English UI copy |
| **Loading states** | **Present** — KPI cards and charts show skeletons while loading |
| **Error states** | **Partial** — banner shown, but KPI/chart sections still render below without retry |
| **Empty states** | **Present** — charts show "No data available to display" when series are zero |
| **Accessibility** | **Partial** — section `aria-label`s exist; charts lack text alternatives for data series; no keyboard-accessible filter controls (none exist) |
| **Usefulness opportunities** | Wire facets/summary; add filters; surface alerts and category breakdowns; dynamic period label |

### 3. Backend / API

| **FACT** | Well-typed REST endpoints, OpenAPI docs, consistent `/api/metrics/*` prefix, shared filter helpers. |
| **Issues** | Unused endpoints; redundant B2B/B2C routes; `business_type` not on raw `/api/metrics`; repeated mock generation. |
| **RECOMMENDATION** | Consolidate routes, cache mock data, align API surface with what the UI consumes. |

### 4. Duplicate and Dead Code

| Type | Location |
|------|----------|
| **Duplicated logic** | `computeKPIs` / `computeMonthlyData` (FE) vs. `summarize_movements` / `calculate_net_value` (BE) |
| **Dead code** | `frontend/src/lib/mock-data.ts` (unused export) |
| **Redundant routes** | `/api/metrics/b2b`, `/api/metrics/b2c` |
| **Duplicated UI** | `CustomTooltip` in two chart files |
| **Unnecessary abstractions** | None identified—project is appropriately flat; risk is adding abstractions too early |
| **Inconsistent patterns** | B2B/B2C as dedicated routes vs. `business_type` query param on other endpoints |

### 5. Data Flow and State Management

| **FACT** | `App.tsx` holds all state (`metrics`, `monthlyData`, `loading`, `error`) via `useState`; single `useEffect` fetch on mount; no React Query/SWR/context; no refetch on filter change. |
| **Assessment** | Adequate for a static demo; insufficient for interactive filtering without rework. |
| **RECOMMENDATION** | After switching to summary/facets endpoints, colocate fetch parameters with filter state; consider a thin fetch helper—avoid global state libraries until needed. |

### 6. Testing

| **FACT** | Backend: 15 route/integration tests. Frontend: unit tests for `financial-utils` only. No tests for `App.tsx`, dashboard components, or frontend↔backend contract. |
| **Gap** | Tests validate parallel aggregation implementations separately; no test asserts FE and BE produce identical dashboard numbers. |
| **RECOMMENDATION** | After deduplication, add contract tests or integration tests against `/summary`; add CI (Finding 10). Defer E2E until unit/contract coverage exists. |

### 7. Performance

| **FACT** | ~360 records per request; mock regenerated up to 8× per handler call; client-side aggregation on every page load. |
| **Assessment** | Acceptable at demo scale; structurally inefficient. |
| **RECOMMENDATION** | Module-level cache (P1); summary endpoint reduces payload (P0). No caching layer or CDN needed now. |

### 8. Security

| **FACT** | No authentication; all endpoints public; CORS wildcard; debug port exposed; no secrets in repo (`.env` gitignored). |
| **Assessment** | Appropriate for a local teaching template; not production-hardened. |
| **RECOMMENDATION** | Tighten CORS and remove debug defaults before any public deployment. Defer auth until real sensitive data exists. |

### 9. Developer Experience

| **Strengths** | Docker Compose one-liner; Vite proxy; OpenAPI docs; ESLint + Vitest + pytest configured. |
| **Gaps** | No CI; unpinned Python deps; README references missing `.agents/` dirs; `components.json` aliases `@/hooks` but no `hooks/` directory exists. |
| **RECOMMENDATION** | CI + pinned deps + align README with repo contents. |

### 10. Production Readiness

| **FACT** | Dev Dockerfiles use hot reload; frontend CMD is `npm run dev` (not static build + nginx); no healthchecks in Compose; no prod Compose profile. |
| **Assessment** | Repository is a **development template**, not a production deployment artifact. |
| **RECOMMENDATION** | Add prod profile (build frontend, plain Uvicorn backend, healthchecks) only when deployment target is defined. Defer until P0–P1 code-quality items are resolved. |

---

## Prioritized Roadmap

### P0 — Must fix

| # | Item | Rationale |
|---|------|-----------|
| 1 | Consolidate aggregation: frontend consumes `/api/metrics/summary` + `/api/metrics/facets` | Eliminates core duplication and logic drift |
| 2 | Remove client-side `computeKPIs` / `computeMonthlyData` once migrated | Prevents parallel maintenance |

### P1 — High value

| # | Item | Rationale |
|---|------|-----------|
| 3 | Delete `frontend/src/lib/mock-data.ts` | Verified dead code |
| 4 | Cache `generate_mock_movements` at module level | Removes pointless per-request work |
| 5 | Dynamic period label from facets API | Fixes misleading hardcoded UI |
| 6 | Consolidate B2B/B2C into `business_type` query on `/api/metrics` | API consistency |
| 7 | Add minimal CI (pytest, vitest, eslint) | Enforces existing tests |

### P2 — Nice improvement

| # | Item | Rationale |
|---|------|-----------|
| 8 | Filter UI (date range, business type, category) | Unlocks existing backend capability |
| 9 | Unified error state + English copy + retry | Better failure UX |
| 10 | Split `routes.py` into schemas / services / routes | Maintainability at low abstraction cost |
| 11 | Dev/prod Docker CMD separation | Safer defaults |
| 12 | Pin Python dependency versions | Reproducible builds |
| 13 | UI for comparison, alerts, top categories | Uses existing endpoints after P0 |

### P3 — Defer

| # | Item | Defer until |
|---|------|-------------|
| 14 | Database + ingestion pipeline | Real data source is defined |
| 15 | OpenAPI → TypeScript codegen | API contract stabilizes post-deduplication |
| 16 | Authentication / authorization | Deployment requires protecting sensitive data |
| 17 | `Decimal` for currency | Real financial transactions |
| 18 | Shared chart tooltip extraction | Low impact; two files only |
| 19 | CORS hardening | Before public deployment (not needed for local demo) |
| 20 | E2E test suite (Playwright/Cypress) | CI unit/contract tests are in place |
| 21 | Agent rules / memory bank directories | Team workflow is defined |
| 22 | Production Compose profile (static frontend, healthchecks) | Deployment target is defined |

---

## What This Assessment Does Not Claim

| Not claimed | Reason |
|-------------|--------|
| Test suites pass | Tests exist but were not executed in this review environment |
| Any recommendation is implemented | This document is analysis only |
| Performance benchmarks | No load testing was performed |
| Production deployment history | Not evidenced in repository |
| Missing features beyond backend API | Recommendations stay within verified API surface |

---

## Appendix — Fact vs. Recommendation Summary

| **FACT (verified)** | **RECOMMENDATION (proposed)** |
|---------------------|-------------------------------|
| Frontend calls only `GET /api/metrics` | Consume `/summary` and `/facets` |
| ~360 mock records with `seed=42` | Module-level cache |
| `mock-data.ts` unused | Delete file |
| `/b2b`, `/b2c` routes duplicate filtering | Add `business_type` param; remove routes |
| Period hardcoded as 2024 | Derive from facets |
| No CI config | Add workflow |
| debugpy in default Dockerfile CMD | Dev profile separation |
| Loading skeletons and chart empty states exist | Keep; improve error state |
| 15 backend + 5 frontend unit tests exist | Extend after deduplication; add CI |

---

*Read-only assessment. Application source code was not modified. This document is intended for instructor/mentor review as evidence of system understanding and simplify-first engineering judgment.*
