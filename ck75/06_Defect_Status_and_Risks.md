# Template 6 — Defect Status & Risks Register (Day 75)

**Project Name:** ProcureSphere 360  
**Project Code:** HPE-PRD-2026-PROC01  
**Milestone:** Day 75 — Hardening Build  
**Target Commit:** `57cdc6e` (`staging`)  
**Evaluation Date:** 2026-12-06

---

## 1. Active Defect Summary (Exit Gate Check)

| Severity | Open | Closed in Day 61–75 | Status |
|:---|:---:|:---:|:---|
| **Critical** | **0** | Remediated (`DEF-002`/`DEF-022` budget fail-closed, XSS guards, tenant isolation) | **PASS** |
| **High** | **0** | Remediated (`DEF-010` manager approval desk, `DEF-011` RBAC, `DEF-019` GRN/PO checks, `DEF-023` audit/RBAC) | **PASS** |
| **Medium** | **0** | Remediated (CWE-209 error sanitization, N+1 query optimizations, IFSC/SWIFT & UTR validation) | **PASS** |
| **Low** | **1** | `DEF-002` (from Dashboard UAT v2: non-blocking UI polish item) | **Backlog (Day 90)** |

---

## 2. Key Day 61–75 Remediated Defects

| Defect / Item | Module | Severity | Resolution Summary | Verified In |
|:---|:---|:---:|:---|:---|
| **DEF-002 / DEF-022** | `requisitions`, `budgets` | Critical | Enforced fail-closed budget validation on normal PR submit (`allow_budget_exception=False` raises `ValidationError` / HTTP `400`, zero `BudgetReservation` created). | `tests/test_master_engineering_remediation_defects.py` |
| **DEF-010** | `approvals`, `core` | High | Enabled Procurement Manager PR & PO amendment approvals in `ManagerApprovalsAPIView` / `ManagerApprovalActionAPIView` while preserving `403` for unauthorized roles. | `tests/test_master_engineering_remediation_defects.py` |
| **DEF-011 / DEF-RBAC-011** | `requisitions` | High | Blocked `STORES_RECEIVER` and `LEGAL_MGR` from `/api/v1/requisitions/` (`403 Forbidden`). | `tests/test_external_staging_api_report_defects.py` |
| **Vendor Legal Name XSS** | `vendors` | High | Restored `_clean_safe_api_text` (`validate_no_html_or_script`) on `VendorSerializer.validate_legal_name`. | `tests/test_procure_executive_bugs_020_027.py` |
| **Vendor Scoping / `DEF-016`** | `vendors` | High | Reconciled `scope_vendors_queryset` so `HPE-GLOBAL` / `ORG-HPE-01` sees unassigned legacy vendors while strictly isolating external tenant orgs. | `tests/test_external_staging_api_report_defects.py` |
| **Vendor Routing / Banking** | `vendors` | Medium | Enforced IFSC/SWIFT regex validation (`clean_bank_routing_code`) and banking completeness in `VendorProfileUpdateForm`. | `tests/test_vendor_dashboard.py` |
| **DEF-019 / GRN & Invoice Checks** | `receipts`, `invoices` | High | Hardened GRN rejection reason requirements, quality inspection pre-handoff gate, and UTR/invoice validation (`BUG-005`/`BUG-007`). | `tests/test_invoices_bug005_bug007_validation.py`, `tests/test_stores_receiver_seven_bugs_remediation.py` |
| **Vendor Portal Self-Service** | `vendors` | Medium | Added dedicated Vendor Portal pages for contract details, onboarding, payments, and support. | `tests/test_qa_vendor_e2e_verification.py` |

---

## 3. Known Risks & Day 90 Action Items

| ID | Risk / Observation | Impact | Owner | Planned Closure |
|:---|:---|:---|:---|:---|
| **RISK-01** | Render live staging DB (`lputgxvyzkbzqvoegtsx` on Supabase pooler) returned `ENOTFOUND` on `2026-12-06` deploy. | Render build fails during `migrate` until Supabase project is resumed or `DATABASE_URL` updated. | DevOps / Tech Lead | Immediate (pre-review) |
| **RISK-02** | `123` older legacy tests in `tests/` fail against newer Day 60–75 rules (e.g., `test_tc_ven_063` allowing `<script>` in `legal_name`, older GRN/KYC/redirect fixtures). | Causes full-suite `pytest` CI step to report non-zero exit unless legacy fixtures are updated or reconciled. | QA / Backend Team | Day 76–85 (prior to Day 90 UAT) |
| **RISK-03** | `manage.py check` emits `axes.W006` (`AXES_LOCKOUT_PARAMETERS = ["username"]` excludes `ip_address`). | Intentional for per-account lockout tests (`test_phase1_verification.py`); evaluate adding `ip_address` with updated test fixtures before Day 90 UAT. | Security / Backend | Day 85 (Day 90 Hardening) |
| **RISK-04** | `docs/erd.*` graphical ER diagram and full KT / Admin / User manuals required for Day 90 Handover Package (Section 12.3). | Not required for Day 75; mandatory for Day 90 acceptance gate. | Architecture / Docs | Day 80–88 |
