# Engineering Assessment: Financial Metrics Dashboard

**Author role:** Senior software engineer (review)  
**Repository:** Financial Metrics Dashboard — React + TypeScript frontend, FastAPI backend  
**Assessment date:** 2026-08-28  
**Scope:** Read-only inspection of the repository; no application code was modified for this report.

---

## Executive Summary

This repository is a **small, teaching-oriented full-stack demo** for a financial metrics dashboard. It ships a polished React UI, a capable FastAPI API with OpenAPI documentation, Docker Compose for local development, and unit tests on both sides. There is **no database or external data source**; all metrics are generated in memory from a deterministic mock generator (`seed=42`).

The system works for its intended purpose, but the **primary architectural issue is duplication between frontend and backend**: the backend already exposes aggregated endpoints (`/summary`, `/facets`, `/comparison`, etc.), while the frontend downloads all raw movement records and recomputes KPIs and monthly charts client-side. Resolving this mismatch—by consuming existing API endpoints and removing dead or redundant code—is the highest-impact, simplify-first improvement path.

Secondary gaps include missing CI/CD, unpinned Python dependencies, dev-only tooling in the default backend container startup, and agent/documentation scaffolding described in the README but not yet present in the repo.

---

## Current Architecture & Data Flow

### Verified stack

| Layer | Location | Technology |
|-------|----------|------------|
| Frontend | `frontend/` | React 19, TypeScript, Vite 8, Tailwind CSS 4, Recharts, shadcn/ui |
| Backend | `backend/app/` | FastAPI, Pydantic, Uvicorn |
| Orchestration | `docker-compose.yml` | Two services: `frontend` (:5173), `backend` (:8000) |
| Data | `backend/app/routes.py` | In-memory mock generation; no persistence layer |

### End-to-end flow (as implemented today)

```
Browser (App.tsx)
  └─ useEffect → fetch(`${API_BASE_URL}/api/metrics`)
       └─ Vite dev proxy (/api → http://backend:8000)   [vite.config.ts]
            └─ FastAPI GET /api/metrics                   [routes.py]
                 └─ generate_mock_movements(seed=42)
                 └─ filter_movements(...) [optional query params; unused by UI]
                 └─ returns list[FinancialMovement] (~360 records)
  └─ computeKPIs(movements)        [frontend/src/lib/financial-utils.ts]
  └─ computeMonthlyData(movements) [frontend/src/lib/financial-utils.ts]
  └─ KPIRow + IncomeOutcomeChart + ProfitPercentChart
```

**Fact:** The frontend makes a single API call and performs all dashboard aggregation in the browser.  
**Fact:** The backend exposes eight additional metric endpoints that the frontend does not call.

### API surface (verified in `backend/app/routes.py`)

| Endpoint | Purpose |
|----------|---------|
| `GET /health` | Liveness check |
| `GET /api/metrics` | Raw movements with optional filters |
| `GET /api/metrics/facets` | Filter options and date range |
| `GET /api/metrics/summary` | Aggregated income/outcome/net by day/week/month |
| `GET /api/metrics/categories/top` | Top categories by operation type |
| `GET /api/metrics/comparison` | Period-over-period net comparison |
| `GET /api/metrics/alerts` | Outcome spike detection |
| `GET /api/metrics/b2b` | Raw movements filtered to B2B |
| `GET /api/metrics/b2c` | Raw movements filtered to B2C |

OpenAPI docs are available at `http://localhost:8000/docs` per `README.md`.

---

## Strengths

1. **Clear frontend structure.** UI (`frontend/src/components/dashboard/`), types (`financial-types.ts`), and pure functions (`financial-utils.ts`) are separated. Components include loading skeletons, empty states, and `aria-label` attributes.

2. **Thoughtful backend modeling.** Pydantic models, typed query parameters (`Category`, `OperationType`, `BusinessType`, `GroupBy`), and filter helpers (`filter_movements`, `summarize_movements`) are co-located and tested.

3. **Deterministic mock data.** `generate_mock_movements(seed=42)` produces reproducible output; backend tests assert 360 sorted records for that seed.

4. **Tests exist on both sides.**
   - Backend: `backend/tests/test_routes.py` — 15 test functions covering health, filters, facets, summary, comparison, alerts, and B2B/B2C endpoints.
   - Frontend: `frontend/src/lib/financial-utils.test.ts` — unit tests for `computeKPIs`, `computeMonthlyData`, and formatters.

5. **Low-friction local development.** `docker compose up --build` is documented; Vite proxies `/api` to the backend so no frontend env vars are required in the default setup.

6. **Modern toolchain.** ESLint flat config, TypeScript project references, path aliases (`@/`), and current dependency versions in `frontend/package.json`.

---

## Technical Findings (Prioritized by Impact)

### P0 — Frontend/backend aggregation duplication

**Current fact:** `frontend/src/App.tsx` fetches `GET /api/metrics` and passes the full movement list to:

- `computeKPIs()` — sums income/outcome and derives profit and profit margin.
- `computeMonthlyData()` — groups movements by year-month and computes chart series.

**Current fact:** The backend already implements equivalent aggregation in `summarize_movements()` and exposes it via `GET /api/metrics/summary?group_by=month` (plus day/week grouping and shared filters).

**Impact:** Two implementations of the same business logic will drift over time. The frontend also downloads ~360 raw records when a small aggregated payload would suffice for the current dashboard.

**Evidence:**

```15:21:frontend/src/App.tsx
async function fetchFinancialData(): Promise<FinancialMovement[]> {
  const response = await fetch(`${API_BASE_URL}/api/metrics`);
  ...
}
```

```268:284:backend/app/routes.py
@router.get("/api/metrics/summary", response_model=list[MetricsSummaryItem])
def get_metrics_summary(...):
    ...
    return summarize_movements(filtered, group_by)
```

---

### P1 — Dead code and redundant API endpoints

**Dead frontend mock data.** `frontend/src/lib/mock-data.ts` exports `mockMovements` (73 hardcoded 2024 records). Repository search shows this symbol is defined only in that file and is not imported elsewhere.

**Redundant B2B/B2C routes.** `/api/metrics/b2b` and `/api/metrics/b2c` duplicate `/api/metrics` with a hardcoded `business_type` filter. The summary, top-categories, comparison, and alerts endpoints already accept an optional `business_type` query parameter.

**Repeated mock generation.** `generate_mock_movements(seed=42)` is invoked independently in eight route handlers within `routes.py` (verified by search). Each request regenerates the same dataset instead of reusing a module-level cache.

---

### P1 — UI label vs. backend date logic mismatch

**Current fact:** `App.tsx` passes a hardcoded period string to the header:

```49:49:frontend/src/App.tsx
<DashboardHeader period="2024 - Full Year" />
```

**Current fact:** Backend movement dates are derived from `date.today()` via `_year_for_month()` in `routes.py`, producing a rolling 12-month window—not a fixed 2024 calendar year.

**Impact:** The displayed period can misrepresent the data shown on the dashboard.

---

### P2 — Monolithic backend module

**Current fact:** `backend/app/routes.py` (~390 lines) contains Pydantic schemas, mock generation, filtering, aggregation, alert detection, and all route handlers in one file.

**Impact:** Acceptable at current size, but increases merge conflict risk and makes it harder to test pure functions in isolation as the API grows.

---

### P2 — Dev tooling as default runtime

**Current fact:** `backend/Dockerfile` starts the server with debugpy and hot reload:

```12:12:backend/Dockerfile
CMD ["python", "-m", "debugpy", "--listen", "0.0.0.0:5678", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

**Current fact:** `docker-compose.yml` exposes port `5678` on the backend service.

**Impact:** Appropriate for classroom/local development; inappropriate as a default for any shared or production-like deployment without a separate profile.

---

### P3 — Minor consistency and quality items

| Finding | Evidence |
|---------|----------|
| Error message language mismatch | `App.tsx` error string is Spanish; UI labels are English |
| `float` for monetary amounts | `FinancialMovement.amount: float` in backend and frontend types |
| Duplicated chart tooltip components | Separate `CustomTooltip` in `income-outcome-chart.tsx` and `profit-percent-chart.tsx` |
| shadcn config vs. CSS | `components.json` sets `"cssVariables": false`; `index.css` defines extensive CSS custom properties |
| Unpinned Python dependencies | `backend/requirements.txt` lists package names only (no version pins) |
| CORS configuration | `main.py` sets `allow_origins=["*"]` with `allow_credentials=True` |

---

## Risks and Technical Debt

| Risk | Severity | Basis |
|------|----------|-------|
| **Logic drift** between client and server aggregation | High | Parallel KPI/monthly logic in `financial-utils.ts` and `routes.py` |
| **Growing payload / client work** | Medium | Dashboard scales with raw record count; aggregation runs in the browser |
| **No automated quality gate** | Medium | No `.github/workflows` or equivalent CI configuration in the repository |
| **Dependency reproducibility** | Low–Medium | Unpinned Python packages in `requirements.txt` |
| **Dev defaults in shared environments** | Low | debugpy + reload exposed via Docker Compose |
| **Permissive CORS** | Low (demo) | Wildcard origins if deployed beyond local dev |
| **No authentication** | Low (demo) | All endpoints are public—expected for a template, not for real financial data |

**Accumulated debt:** The backend API has outpaced the frontend integration. Six endpoints are implemented and tested but unused by the UI, while the frontend maintains its own copy of core aggregation logic and an unused static mock dataset.

---

## Missing or Underdeveloped Areas

Verified gaps relative to what the codebase and README describe:

| Area | Status in repository |
|------|---------------------|
| **Persistence / data layer** | Not present; all data is generated in memory |
| **CI/CD pipeline** | No GitHub Actions or other CI config found |
| **Integration / E2E tests** | No test connects frontend fetch logic to backend responses |
| **Component-level frontend tests** | No tests for `App.tsx` or dashboard components |
| **Shared API contract** | TypeScript types in `financial-types.ts` are maintained manually; no OpenAPI codegen |
| **Filter UI** | Backend supports date, category, operation, and business-type filters; frontend has no controls |
| **Agent scaffolding** | README documents `./.agents/rules` and `./.agents/skills`; directories do not exist |
| **Memory bank** | Referenced in `AGENTS.md`; `memory-bank/` directory does not exist |
| **Production Docker profile** | Single dev-oriented Compose file; no healthchecks or prod CMD |

**Note on test execution:** Test files are present and structured correctly. This assessment did not execute test suites (runtime dependencies were not installed outside Docker in the review environment). Findings about test *existence* are verified; pass/fail status is not claimed here.

---

## Simplify-First Recommendations

These recommendations prioritize **removing duplication and unused surface area** over adding new abstractions.

### 1. Make the backend the single source of truth for aggregation

**Recommendation:** Change `App.tsx` to consume existing endpoints:

- Charts → `GET /api/metrics/summary?group_by=month`
- Period label → `GET /api/metrics/facets` (`min_date`, `max_date`)
- KPIs → derive from summary totals, or add one minimal endpoint if a single round-trip is preferred

**Then remove or shrink** `computeKPIs` and `computeMonthlyData` in `financial-utils.ts` once the UI no longer needs them. Keep formatters (`formatCurrency`, `formatPercent`) in the frontend.

**Why simplify-first:** Uses code that already exists and is tested; avoids introducing repositories, service meshes, or code generators at this stage.

### 2. Delete verified dead code

**Recommendation:**

- Remove `frontend/src/lib/mock-data.ts` (unused; 73 static records duplicating backend mock generation conceptually).
- Deprecate and remove `/api/metrics/b2b` and `/api/metrics/b2c`; document `?business_type=B2B|B2C` on `/api/metrics` instead. Update the two backend tests that target the dedicated routes.

### 3. Cache mock data once per process

**Recommendation:** Initialize movements at module load:

```python
_MOVEMENTS: list[FinancialMovement] = generate_mock_movements(seed=42)
```

All handlers read from `_MOVEMENTS` instead of calling `generate_mock_movements` on every request.

**Why:** Eight identical regenerations per request window is unnecessary work with no behavioral benefit given a fixed seed.

### 4. Align the period label with actual data

**Recommendation:** Replace the hardcoded `"2024 - Full Year"` string with dates from `/api/metrics/facets` or from summary period keys.

### 5. Light backend module split (when touching routes anyway)

**Recommendation:** If refactoring `routes.py`, split into three files without introducing new patterns:

- `schemas.py` — Pydantic models
- `services.py` — mock generation, filtering, aggregation, alerts
- `routes.py` — thin route handlers

No repository or ORM layer until a real database exists.

### 6. Add minimal CI

**Recommendation:** One workflow running `pytest` (backend), `vitest run` + `eslint` (frontend), and optionally `docker compose build`. This enforces the tests that already exist.

### 7. Separate dev and default runtime

**Recommendation:** Move debugpy/reload to a Compose override or dev profile; use plain Uvicorn in the default `Dockerfile` CMD.

---

## Recommended Implementation Priorities

| Priority | Item | Effort | Outcome |
|----------|------|--------|---------|
| **1** | Wire frontend to `/api/metrics/summary` and `/api/metrics/facets` | Small | Eliminates P0 duplication; smaller payloads |
| **2** | Remove `mock-data.ts` and redundant B2B/B2C routes | Small | Less code to maintain; clearer API |
| **3** | Module-level mock cache in backend | Trivial | Removes repeated generation per request |
| **4** | Dynamic period label from facets | Trivial | Fixes UI/data mismatch |
| **5** | Add CI workflow | Small | Regressions caught automatically |
| **6** | Pin Python dependencies | Trivial | Reproducible builds |
| **7** | Dev/prod Docker CMD split | Small | Safer defaults for non-local use |
| **8** | Split `routes.py` into schemas/services/routes | Medium | Easier navigation as API grows |

Priorities 1–4 deliver the most value with the least structural change and align with the simplify-first principle.

---

## Deferred Improvements and Why They Should Be Deferred

| Improvement | Defer until | Reason |
|-------------|-------------|--------|
| **Database + ingestion pipeline** | Real data source is defined | Mock generation is intentional for the current template; adding ORM/migrations now adds complexity without a data requirement |
| **OpenAPI → TypeScript codegen** | API stabilizes after deduplication | Codegen is valuable at scale; premature setup adds tooling before the contract stops changing |
| **Authentication and authorization** | Deployment target requires it | No sensitive data or multi-tenant scope in the demo |
| **`Decimal` for currency** | Real financial transactions | Mock floats are sufficient for dashboard visualization; Decimal adds serialization and UX considerations |
| **Comparison / alerts UI** | Core dashboard deduplication is done | Backend endpoints exist (`/comparison`, `/alerts`) but the current UI scope is KPIs + two charts; building UI before consolidating data flow would add more unused surface |
| **Filter controls in the UI** | Aggregation path is unified | Filters are more valuable once the frontend reads from the same filtered summary endpoints the backend already supports |
| **E2E test suite (Playwright/Cypress)** | CI unit tests are in place | Unit and route tests cover current logic; E2E is higher cost and lower priority than fixing the architecture mismatch |
| **Agent rules / memory bank** | Team workflow is defined | README describes these as a student exercise; they are documentation/process assets, not blockers for code quality |

---

## Appendix: Repository Facts vs. Recommendations

| Statement type | Examples |
|----------------|----------|
| **Verified fact** | Frontend calls only `/api/metrics`; backend has 9 metric-related routes; `mock-data.ts` is unused; no CI config; no database |
| **Recommendation** | Consume `/summary` and `/facets`; delete dead code; cache mock data; add CI; split routes lightly |
| **Not claimed** | Test pass/fail in CI; production deployment status; performance benchmarks; security audit results |

---

*This document reflects a read-only review of the repository as of the assessment date. Application source code was not modified to produce this report.*
