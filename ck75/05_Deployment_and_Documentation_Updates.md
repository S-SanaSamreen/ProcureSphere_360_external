# Template 5 — Deployment Configuration & Documentation Updates (Day 75)

**Project Name:** ProcureSphere 360  
**Project Code:** HPE-PRD-2026-PROC01  
**Milestone:** Day 75 — Hardening Build  
**Target Commit:** `57cdc6e` (`staging`)  
**Evaluation Date:** 2026-12-06

---

## 1. Deployment Configuration Inventory

All container, reverse-proxy, process-manager, and environment configuration files are verified in place on `staging`:

| File | Purpose | Day 75 Status |
|:---|:---|:---|
| `Dockerfile` | Multi-stage / production Python 3.11+ container image | Verified unchanged vs Day 60 baseline |
| `docker-compose.yml` | Local stack (Django web, PostgreSQL 15, Redis 7, Celery Worker, Celery Beat) | Verified |
| `docker-compose.prod.yml` | Production/staging container orchestration | Verified |
| `scripts/entrypoint.sh` | Runs `python manage.py migrate --noinput` + `collectstatic --noinput` before Gunicorn/runserver | Verified |
| `gunicorn.conf.py` | Gunicorn worker, timeout, and logging configuration | Verified |
| `nginx/nginx.conf` | Nginx TLS/reverse-proxy config, compression, static/media handling | Verified |
| `.env.example` | Complete environment variable template (no secrets in Git) | Verified |
| `requirements.txt` / `pyproject.toml` | Pinned Python dependencies & Ruff/Black/Pytest config | Verified (no new packages added; `humanize` & `GZipMiddleware` are Django built-ins) |
| `.github/workflows/ci.yml` | GitHub Actions: `gitleaks`, `ruff`, `black`, `makemigrations --check`, `migrate`, `pytest` | Verified |

### Startup & Static Asset Verification
- `python manage.py collectstatic --dry-run --noinput`: **212 static files** collected with **0 errors**.
- `python manage.py check`: **0 errors** (`1` informational warning `axes.W006` for per-username `AXES_LOCKOUT_PARAMETERS`).
- **Render Staging Deployment Note:** During the 2026-12-06 Render redeploy of `57cdc6e`, the build step failed solely on PostgreSQL connection (`FATAL: (ENOTFOUND) tenant/user postgres.lputgxvyzkbzqvoegtsx not found` on `aws-0-ap-south-1.pooler.supabase.com:5432`) because the external Supabase instance was paused or its credentials/project ref changed. Restoring the Supabase project or updating `DATABASE_URL` in Render Environment unblocks the live Render URL with no code changes.

---

## 2. Updated Technical Documentation (PR #46)

| Document | Day 75 Updates Applied |
|:---|:---|
| [README.md](../README.md) | Updated Documentation Map to link `ck75/` and `QA_REMEDIATION_RESULTS/`, and documented Day 75 Hardening Build status. |
| [docs/security_checklist.md](../docs/security_checklist.md) | Documented CSP `'unsafe-eval'` removal, CWE-209 production error sanitization, `VendorSerializer.validate_legal_name` XSS guard, `axes` per-username lockout note (`axes.W006`), and Day 75 security verification suites. |
| [docs/rbac_matrix.md](../docs/rbac_matrix.md) | Documented `STORES_RECEIVER` / `LEGAL_MGR` requisition `403` enforcement (`DEF-RBAC-011`), `HPE-GLOBAL` vs strict external tenant vendor scoping, and Finance-only match exception resolution. |
| [QA_REMEDIATION_RESULTS/Remediation_Execution_Summary.md](../QA_REMEDIATION_RESULTS/Remediation_Execution_Summary.md) | Sanitized internal workstation paths and linked the QA remediation workbooks cleanly. |
| `docs/review_evidence/SonarCloud_Quality_Gate_Compliance_Report.docx` | Added static analysis / quality gate compliance report. |
| `ck75/*` (6 files) | Added structured Day 75 Hardening Build evidence package mirroring `ck60/`. |
