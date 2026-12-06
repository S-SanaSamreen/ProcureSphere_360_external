# Template 3 — Regression & CI Evidence (Day 75)

**Project Name:** ProcureSphere 360  
**Project Code:** HPE-PRD-2026-PROC01  
**Milestone:** Day 75 — Hardening Build  
**Target Commit:** `57cdc6e` (`staging`, PR #45)  
**Evaluation Date:** 2026-12-06

---

## 1. Day 75 Verification Pack (Executed Directly on `57cdc6e`)

The integrated Day 75 hardening, security, performance, staging regression, and Day-90 acceptance demonstration suites were executed on commit `57cdc6e` (`DJANGO_SETTINGS_MODULE=config.settings.test`):

| Test Suite | Scope Verified | Total | Passed | Failed | Result |
|:---|:---|---:|---:|---:|:---:|
| `tests/test_external_staging_api_report_defects.py` | Day 60 staging guarantees (DEF-001–DEF-018, SMK-335, OBS-001) | 18 | 18 | 0 | **PASS** |
| `tests/test_smoke_focused_suite.py` | Startup, login/logout, 10 dashboards, RBAC, back-button guard | 8 | 8 | 0 | **PASS** |
| `tests/test_procure_executive_bugs_020_027.py` | Vendor onboarding routing & XSS payload rejection | 10 | 10 | 0 | **PASS** |
| `tests/test_audit_security_and_performance_comprehensive.py` | Security matrix, tenant isolation, query counts, 200-req load test | 9 | 9 | 0 | **PASS** |
| `tests/test_performance_and_latency_def_001.py` | Performance & latency regression checks (DEF-001) | 2 | 2 | 0 | **PASS** |
| `tests/test_report_exports_all_formats.py` | CSV / XLSX / PDF report exports & RBAC scoping | 1 | 1 | 0 | **PASS** |
| `tests/test_all_28_excel_defects_retest.py` | 21 defect retest cases (see note on `test_tc_ven_063` below) | 21 | 20 | 1* | **20/21** |
| `tests/test_all_24_report_defects_verification.py` | Cross-module report & defect verification | 14 | 14 | 0 | **PASS** |
| `tests/test_master_engineering_remediation_defects.py` | Fail-closed budget, manager approval, PO/GRN remediation | 5 | 5 | 0 | **PASS** |
| `tests/test_cross_dashboard_and_e2e_integration_audit.py` | Cross-dashboard E2E audit & tenant isolation | 4 | 4 | 0 | **PASS** |
| `tests/test_demo_1_vendor_kyc.py` … `test_demo_7_spend_scorecard_audit_export.py` | All 7 PRD end-to-end acceptance workflows | 8 | 8 | 0 | **PASS** |
| **Day 75 Targeted Verification Pack Total** | **17 test files (`57cdc6e`)** | **100** | **99** | **1*** | **99.0%** |

*\*Note on the 1 failure (`test_tc_ven_063_vendor_legal_name_unicode_and_script`):* That legacy test posts `"legal_name": "Ünïcode Šolutions & Co. <script>"` expecting `201 Created`, which conflicts with the security rule enforced in `VendorSerializer.validate_legal_name` (`_clean_safe_api_text`) and verified by `test_procure_executive_bugs_020_027.py` (which explicitly rejects `<script>` XSS payloads with `400 Bad Request`). Security rejection is intentionally retained.

---

## 2. Full Test Suite Sweep & Legacy Test Baseline

A full sweep across all `1,944` collected tests in `tests/` was also executed prior to the final `validate_legal_name` & `selectors.py` commit:
- **Result:** `1,815 passed`, `123 failed`, `6 skipped` (`26,484` statements, `77%` line coverage).
- **Root Cause of Legacy Failures:** The `123` failing tests across `63` older test files predate Day 60–75 policy/hardening changes (e.g., `test_stores_stock_handoff.py` omits mandatory rejection reasons / quality inspection completion now enforced by `receipts/services.py`; `test_vendor_kyc_compliance_workflow.py` attempts document review while vendor is still `DRAFT`; `test_legal_authorization_hardening.py` expects `302` redirects where `VendorPortalIsolationMiddleware` now returns `403`). Reconciling those legacy fixtures is tracked for Day 90 cleanup.

---

## 3. Dashboard-Wise UAT & QA Remediation Workbooks

Additional empirical QA artifacts included in PR #46:
- **Dashboard UAT Retest ([ProcureSphere360_Dashboard_UAT_Report_v2.xlsx](../ProcureSphere360_Dashboard_UAT_Report_v2.xlsx)):**
  - Scope: `14` dashboards × `10` roles + anonymous against live PostgreSQL data.
  - Round 1: `154` access/render cases — `0` defects.
  - Round 2: `345` detailed cases — **`344 PASS, 1 FAIL` (`DEF-002`, Low severity UI item)**; zero functional, RBAC, data-integrity, or security defects.
- **QA Remediation Suite ([QA_REMEDIATION_RESULTS/Remediation_Execution_Summary.md](../QA_REMEDIATION_RESULTS/Remediation_Execution_Summary.md)):**
  - `54/54` tests passed (`100%`) across `Complete_Regression_Test_Report.xlsx`, `Defect_Remediation_Report.xlsx`, and `RBAC_Permission_Matrix.xlsx`.

---

## 4. Lint, Formatting & CI Pipeline Verification

| Check | Command | Result on Day 75 PR #45 & PR #46 |
|:---|:---|:---|
| **Ruff Lint** | `ruff check` on all changed `.py` files | **PASSED (`0` errors)** |
| **Black Format** | `black --check` on all changed `.py` files | **PASSED (`0` unformatted)** |
| **Django System Check** | `python manage.py check` | **PASSED (`0` errors, 1 `axes.W006` warning)** |
| **Migration Drift Check** | `python manage.py makemigrations --check --dry-run` | **PASSED (`No changes detected`)** |
| **Static Collection** | `python manage.py collectstatic --dry-run --noinput` | **PASSED (`212` static files)** |
| **CI Workflow** | `.github/workflows/ci.yml` | Runs `gitleaks`, `ruff`, `black`, `makemigrations --check`, `migrate`, `pytest` |
