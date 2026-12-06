# Template 4 — Database Migration Integrity Evidence (Day 75)

**Project Name:** ProcureSphere 360  
**Project Code:** HPE-PRD-2026-PROC01  
**Milestone:** Day 75 — Hardening Build  
**Target Commit:** `57cdc6e` (`staging`)  
**Evaluation Date:** 2026-12-06

---

## 1. Migration Integrity Verification Commands

Executed on `57cdc6e` (`DJANGO_SETTINGS_MODULE=config.settings.test`):

1. **Pending Model-vs-Migration Drift Check:**
   ```powershell
   python manage.py makemigrations --check --dry-run --settings=config.settings.test
   ```
   **Result:** `No changes detected` (Exit Code `0`).

2. **Migration Graph Resolution (`showmigrations --plan`):**
   - **Total migration nodes in graph (including Django built-ins, `axes`, `django_celery_beat`):** `134`
   - **Total domain app migrations (`src/apps/*/migrations/`):** `85` across all `16` domain apps.
   - **Zero unmerged migration leaf conflicts** across every app.

---

## 2. Schema & Data Changes Added in Day 61–75

Only **2 migrations** were added since Day 60 (`40f3053`), both non-destructive and backward-compatible on existing PostgreSQL databases:

| App | Migration File | Type | Details |
|:---|:---|:---|:---|
| `notifications` | `0006_replace_dollar_with_rupee.py` | Data migration (`RunPython`) | Replaces legacy `$` currency symbols with `₹` in existing `Notification.message` and `Notification.title` records (reversible `noop`). |
| `vendors` | `0016_alter_vendor_options_and_more.py` | Metadata (`AlterModelOptions`) | Updates deterministic default `Meta.ordering` to `["-created_at", "-id"]` on `Vendor`, `VendorCredentialDispatch`, `VendorDocumentReviewHistory`, and `VendorRiskRecord`. Zero table/column DDL changes. |

---

## 3. Complete App Migration Inventory (`85` Domain Migrations)

| App | Migration Count | Latest Migration |
|:---|---:|:---|
| `accounts` | 13 | `0011_merge_accounts_migrations` |
| `approvals` | 7 | `0007_update_pr_step2_to_proc_mgr` |
| `audit` | 3 | `0003_alter_auditlog_action` |
| `budgets` | 1 | `0001_initial` |
| `contracts` | 3 | `0003_alter_contractalert_alert_type` |
| `core` | 1 | `0001_initial` |
| `invoices` | 6 | `0006_supplierinvoice_approved_at_and_more` |
| `notifications` | 6 | `0006_replace_dollar_with_rupee` |
| `orders` | 7 | `0007_alter_purchaseorder_rejection_reason` |
| `organization` | 5 | `0005_organization_compliance_auditor_and_more` |
| `receipts` | 4 | `0004_stock_inventory` |
| `reports` | 2 | `0002_exportjob_file_hash` |
| `requisitions` | 3 | `0003_prattachment_add_uploaded_by_file_size` |
| `scorecards` | 3 | `0003_vendorscorecardslametric_and_more` |
| `sourcing` | 3 | `0003_award_approval_negotiation_weights` |
| `vendors` | 17 | `0016_alter_vendor_options_and_more` |

---

## 4. Fresh-Database Reproducibility

- Fresh schema creation (`migrate` from zero across all `134` graph nodes) executes cleanly during `pytest` test database initialization and via `scripts/entrypoint.sh` (`python manage.py migrate --noinput`) on container startup.
- Deterministic demo dataset seeding (`python manage.py seed_demo_data`) includes the `pr_pending` fixture preserved from Day 60 staging hotfix `8870915` so Approver queues are populated immediately on fresh environments.
