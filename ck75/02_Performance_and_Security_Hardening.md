# Template 2 — Performance & Security Hardening Evidence (Day 75)

**Project Name:** ProcureSphere 360  
**Project Code:** HPE-PRD-2026-PROC01  
**Milestone:** Day 75 — Hardening Build  
**Baseline Commit:** `57cdc6e` (`staging`)  
**Evaluation Date:** 2026-12-06

---

## 1. Security Hardening Fixes (Day 61–75)

| Security Control / Area | Implementation & Hardening Update | File(s) | Verification |
|:---|:---|:---|:---|
| **CSP & Security Headers** | Enforced strict `Content-Security-Policy` without `'unsafe-eval'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, `Permissions-Policy`, and `no-store` `Cache-Control` on authenticated routes. | `src/apps/core/middleware.py` | `test_def_006_content_security_policy_removes_unsafe_eval` (**PASS**) |
| **CWE-209 Error Sanitization** | `custom_exception_handler` masks raw exception details when `DEBUG=False` and attaches `request_id` to structured error payloads. | `src/apps/core/exceptions.py` | `test_def_003_exception_details_sanitized_in_production` (**PASS**) |
| **Stored XSS Protection** | Restored `_clean_safe_api_text` (`validate_no_html_or_script`) on `VendorSerializer.validate_legal_name` alongside `trade_name`, `address`, `bank_name`, and requisition `title`/`justification`. | `src/apps/vendors/api_urls.py`, `src/apps/core/validators.py`, `src/apps/requisitions/api_urls.py` | `test_procure_executive_bugs_020_027.py` (**10/10 PASS**) |
| **Multi-Tenant & IDOR Isolation** | Hardened `scope_vendors_queryset` (strict `organization` isolation for external tenants while preserving `HPE-GLOBAL` unassigned fallback), `PurchaseRequisitionViewSet` (`403` within same org vs `404` across orgs), and `CanManagePurchaseOrder` object scoping. | `src/apps/vendors/selectors.py`, `src/apps/requisitions/api_urls.py`, `src/apps/orders/api_urls.py` | `test_audit_security_and_performance_comprehensive.py` (**9/9 PASS**) |
| **RBAC Enforcement** | Denied `STORES_RECEIVER` and `LEGAL_MGR` access to `/api/v1/requisitions/` (`403`); restricted match exception resolution and invoice payment actions to `FINANCE_AP`/`SUPER_ADMIN`. | `src/apps/requisitions/api_urls.py`, `src/apps/invoices/api_urls.py` | `test_external_staging_api_report_defects.py` (**18/18 PASS**) |
| **Financial & Banking Input Hardening** | Enforced fail-closed budget overrun rejection on PR submit (`ValidationError` / HTTP `400`), `unit_price > 0` across PO/invoice lines, and IFSC/SWIFT regex validation on `VendorProfileUpdateForm.clean_bank_routing_code`. | `src/apps/requisitions/services.py`, `src/apps/invoices/api_urls.py`, `src/apps/vendors/forms.py` | `test_master_engineering_remediation_defects.py` (**5/5 PASS**) |
| **Brute-Force Protection** | `django-axes` (`AxesMiddleware`, `AXES_FAILURE_LIMIT = 5`, `AXES_HTTP_RESPONSE_CODE = 429`). Note: `manage.py check` flags `axes.W006` because `AXES_LOCKOUT_PARAMETERS = ["username"]` intentionally enforces per-username lockout per `test_phase1_verification.py`. | `src/config/settings/base.py` | `test_verify_excel_report_defects.py` |

---

## 2. Performance Optimization Evidence

### 2.1 Code & Middleware Optimizations
1. **Response Compression:** Enabled `django.middleware.gzip.GZipMiddleware` in `src/config/settings/base.py`.
2. **N+1 Query Elimination:**
   - `src/apps/approvals/services.py`: Replaced `.exists()` calls inside policy priority loops with in-memory checks on prefetched `departments` and `cost_centers`.
   - `src/apps/approvals/views.py`: Ensured all `_get_approval_querysets()` return paths apply `.select_related("department", "cost_center", "requester", "department__organization")`.
   - `src/apps/vendors/api_urls.py`: Added `Prefetch("scorecards", ...)` and `Prefetch("purchase_orders", ...)` with `.only(...)` field projections in `VendorViewSet`.
   - `src/apps/sourcing/api_urls.py` & `src/apps/core/manager_api_views.py`: Retained Day 60 `select_related`/`prefetch_related` and grouped SQL aggregation optimizations.
3. **Pagination Tuning:** `StandardResultsSetPagination` (`src/apps/core/pagination.py`) supports `?page_size=` (default `25`, max `1000`) and `?dropdown=true` / `?paginate=false` bypasses for selector controls.

### 2.2 API Performance Benchmark (`Localhost vs Render`)
Full automated benchmark workbook committed at [ProcureSphere360_API_Performance_Benchmark_Localhost_vs_Render.xlsx](../ProcureSphere360_API_Performance_Benchmark_Localhost_vs_Render.xlsx) (reproducible via [scripts/api_performance_benchmark/main.py](../scripts/api_performance_benchmark/main.py)):

| Metric (`2026-11-13 05:17:03 UTC`) | Value |
|:---|:---|
| Total Discovered API Endpoints | `298` |
| Total Endpoint-Method Combinations | `504` (`391` tested, `210` successful, `181` failed/validation, `70` blocked, `43` skipped) |
| Localhost Average / P95 / P99 Latency | `62.96 ms` / `119.13 ms` / `181.00 ms` |
| Render Average / P95 / P99 Latency | `329.63 ms` / `970.98 ms` / `4689.80 ms` |
| Render Cold-Start Initial Request | `581.97 ms` (`HTTP 200`) |
| Fastest Endpoint (Render) | `GET /api/v1/auth/roles/{pk}/` (`77.47 ms`) |

### 2.3 Security, Query-Count & Concurrent Load Verification (`57cdc6e`)
Executed `tests/test_audit_security_and_performance_comprehensive.py` (**9/9 PASS**) and `tests/test_performance_and_latency_def_001.py` (**2/2 PASS**) on `57cdc6e`:
- Verified auth/session controls, RBAC cross-dashboard matrix, cross-vendor & bid confidentiality, cross-tenant organization isolation, XSS/SQLi resilience, and dashboard/API latency & query budgets.
- Concurrent load test (`25` concurrent threads × `8` requests = `200` requests): **0 errors (`0.0%` error rate)** on `config.settings.test`.
