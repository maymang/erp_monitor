# Pre-Build Stage — ERP Monitor

> **Status:** Planning & Validation (Pre-Build) — core feature implementation has not started yet.

---

## 1. Completed So Far
- [x] Created public GitHub repository: `maymang/erp_monitor`
- [x] Added and pushed `AGPL-3.0` license (`LICENSE`)
- [x] Set English repository description and topics
- [x] Scaffolded base Frappe app structure (`pyproject.toml`, `.gitignore`, `erp_monitor/`)

---

## 2. Decisions Required Before Building (Pre-Build Decisions)

| Item | Decision Needed | Status |
|---|---|---|
| Primary Persona | DevOps / Frappe Developer / IT Manager | `TBD` |
| Target Frappe Versions | v14 / v15 / Both | `TBD` |
| Deployment Model | Single app (Client or Server mode) / Two separate apps | `TBD` |
| Sensitive Data Policy | Fields and patterns to sanitize before sending | `TBD` |
| Error Retention Period | 30 / 60 / 90 days | `TBD` |
| First MVP Alert Channel | Email / Telegram / Webhook | `TBD` |

---

## 3. Idea Validation
- [ ] Identify 5–10 Frappe/ERPNext sites or teams willing to try the beta.
- [ ] Document the top 5 recurring Frappe errors that need faster detection and diagnostics.
- [ ] Define the clear gap compared to existing tools.

### Competitor Comparison (to be completed before implementation)

| Tool | Key Features | Cost | Gap We Fill |
|---|---|---|---|
| Sentry | Advanced error tracking | `TBD` | `TBD` |
| GlitchTip | Lightweight open-source alternative | `TBD` | `TBD` |
| Frappe Cloud | Built-in monitoring for hosted sites | `TBD` | `TBD` |
| Grafana / Loki | Flexible full-stack observability | `TBD` | `TBD` |

---

## 4. Success Metrics
- **Mean Time to Detect (MTTD):** Detect errors before users report them.
- **Resolution Rate:** Number of errors resolved using suggested diagnostics.
- **Retention:** Percentage of sites still running the app after 30 days.

---

## 5. Definition of Ready for MVP Implementation
Start writing MVP code once:
- [ ] Decisions in Section (2) are finalized.
- [ ] Minimal MVP scope is confirmed (`Monitored Site` + `Error Event` + `ingest.py` + `error_capture.py`).
- [ ] Detailed tasks are moved to GitHub Issues.

---

## 6. Next Steps
1. Build core DocTypes: `Monitored Site` and `Error Event`.
2. Add ingestion endpoint (`api/ingest.py`) and error capture hook (`client/error_capture.py`).
3. Verify end-to-end delivery of the first error from a test site to the central server.
