# Template 1 — Day 75 Hardening Build Submission Summary

**Project Name:** ProcureSphere 360 — Enterprise Procurement, Vendor & Contract Management ERP  
**Project Code:** HPE-PRD-2026-PROC01 (VER-1.0-DRAFT)  
**Review Gate:** Day 75 — Hardening Build Submission  
**Development Partner:** VPD Technologies Pvt. Ltd.  
**Issuing Authority:** HPE Team  
**Submission Date:** 2026-12-06  
**Overall Status:** **HARDENING BUILD SUBMITTED**

---

## 1. Executive Summary

This Day 75 Hardening Build consolidates security hardening, RBAC enforcement, multi-tenant isolation, workflow defect remediation, query/N+1 optimizations, database migration integrity checks, and regression validation completed during Days 61–75 across the integrated `staging` branch (`VPDTechnologies/ProcureSphere_360`).

All Day 60 staging hotfixes (`8870915`, `44f0ff6`, `2ec6b69`, `3008322`, `ebd509d`) were preserved during integration, Ruff/Black code formatting and Django migration checks pass with zero errors, and all 7 end-to-end acceptance workflows (`test_demo_1` through `test_demo_7`) pass 100% on the merged `57cdc6e` build.

---

## 2. Release & Staging Identification

| Parameter | Submission Value | Verification Method |
|:---|:---|:---|
| **Canonical Repository URL** | `https://github.com/VPDTechnologies/ProcureSphere_360` | Remote `external` URL |
| **Active Staging Branch** | `staging` | `git branch` / PR target |
| **Hardening Code Merge Commit (PR #45)** | `57cdc6e25bbaf62fd2f721ee2adf5587ecf54734` (short: `57cdc6e`) | `git rev-parse external/staging` |
| **Release Tag (Target)** | `v0.5.0-hardening-day75` | Tagged after PR #46 merge |
| **Live Staging URL** | `https://procuresphere-360-external-1.onrender.com/` | External Render service |
| **Interactive OpenAPI Docs** | `https://procuresphere-360-external-1.onrender.com/api/docs` | `drf-spectacular` Swagger UI |
| **OpenAPI Schema** | `https://procuresphere-360-external-1.onrender.com/api/schema/` | OpenAPI 3.0.3 JSON |

> **Staging Database Note:** During the 2026-12-06 Render redeploy of `57cdc6e`, the external Supabase PostgreSQL pooler (`aws-0-ap-south-1.pooler.supabase.com`, tenant `postgres.lputgxvyzkbzqvoegtsx`) returned `FATAL: (ENOTFOUND) tenant/user ... not found` (free-tier auto-pause / DB credential rotation). Restoring the Supabase project or updating `DATABASE_URL` in Render Environment restores live staging connectivity with zero code changes.

---

## 3. Day 60–75 Pull Requests Summary

| PR # | Branch | Scope | Status |
|:---:|:---|:---|:---:|
| **PR #45** | `feature/day75-hardening-and-workflow-fixes` | Security/XSS hardening, RBAC & tenant isolation fixes, fail-closed budget enforcement, approvals/sourcing/PO/GRN/invoice/contract/vendor portal fixes, `notifications/0006` + `vendors/0016` migrations, Ruff/Black compliance, and 40 regression test files (`178` files, commit `57cdc6e`). | **Merged** |
| **PR #46** | `feature/day75-checkpoint-evidence-and-docs` | API performance benchmark workbook & scripts, Dashboard UAT reports (`v1`/`v2`), QA remediation matrix & regression reports, SonarCloud quality gate report, updated `docs/` (`security_checklist.md`, `rbac_matrix.md`, `README.md`), and `ck75/` package. | **Ready for Merge** |

---

## 4. Day 61–75 Completed Hardening & Feature Changelog

1. **Security & Access Control Hardening:**
   - Preserved `Content-Security-Policy` removal of `'unsafe-eval'`, `X-Content-Type-Options: nosniff`, and CWE-209 sanitized 500 error responses (`src/apps/core/middleware.py`, `src/apps/core/exceptions.py`).
   - Restored `_clean_safe_api_text` XSS protection on `VendorSerializer.validate_legal_name` (`src/apps/vendors/api_urls.py`).
   - Enforced `403 Forbidden` for `STORES_RECEIVER` and `LEGAL_MGR` on `/api/v1/requisitions/` (`DEF-RBAC-011`) and hardened cross-tenant scoping in `scope_vendors_queryset` (`src/apps/vendors/selectors.py`) and `PurchaseRequisitionViewSet` (`src/apps/requisitions/api_urls.py`).
   - Enforced IFSC/SWIFT routing validation on Vendor Profile (`src/apps/vendors/forms.py`) and fail-closed budget rejection on over-budget PR submissions (`src/apps/requisitions/services.py`, `src/apps/budgets/services.py`).
2. **Performance & Query Optimizations:**
   - Added `django.middleware.gzip.GZipMiddleware` and `django.contrib.humanize` in `src/config/settings/base.py`.
   - Eliminated N+1 queries in approval policy routing (`src/apps/approvals/services.py` using prefetched relations), approver inbox (`src/apps/approvals/views.py`), and vendor governance (`src/apps/vendors/api_urls.py`).
   - Standardized pagination with `StandardResultsSetPagination` (`max_page_size=1000`, dropdown bypass support in `src/apps/core/pagination.py`).
3. **Workflow & Vendor Self-Service Portal Enhancements:**
   - Added dedicated Vendor Portal views/templates: `contract_detail.html`, `onboarding.html`, `payments.html`, and `support.html`.
   - Added `purge_qa_data` management command (`src/apps/core/management/commands/purge_qa_data.py`) and preserved `seed_demo_data` staging pending-PR seeding.
   - Standardized currency symbol formatting (`notifications/0006_replace_dollar_with_rupee.py`) and deterministic vendor ordering (`vendors/0016_alter_vendor_options_and_more.py`).

---

## 5. Checkpoint 75 Evidence Package Index

| File | Coverage |
|:---|:---|
| [01_Day75_Submission_Summary.md](01_Day75_Submission_Summary.md) | Repository lineage, PR #45/#46 summary, Day 60–75 changelog, staging status |
| [02_Performance_and_Security_Hardening.md](02_Performance_and_Security_Hardening.md) | Security hardening, OWASP verification, API benchmark & load test evidence |
| [03_Regression_and_CI_Evidence.md](03_Regression_and_CI_Evidence.md) | Day 75 regression & acceptance runs, coverage, CI workflow verification |
| [04_Database_Migration_Integrity.md](04_Database_Migration_Integrity.md) | `showmigrations`, `makemigrations --check`, schema/data change details |
| [05_Deployment_and_Documentation_Updates.md](05_Deployment_and_Documentation_Updates.md) | Deployment files, `collectstatic` verification, Render notes, docs updates |
| [06_Defect_Status_and_Risks.md](06_Defect_Status_and_Risks.md) | Defect closure status, open risks/backlog, Day 90 readiness notes |
