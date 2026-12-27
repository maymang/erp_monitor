# ERP Monitor

Centralized error monitoring and health checks for multiple **Frappe / ERPNext** sites from a single dashboard.

> **Status:** Early development (pre-alpha). The repository currently contains the base Frappe app scaffold.

---

## Why ERP Monitor?

Managing multiple Frappe/ERPNext sites makes it hard to spot failures before users report them. **ERP Monitor** aims to provide a lightweight, self-hosted monitoring app built specifically for the Frappe ecosystem.

---

## Planned Features

- **Centralized Error Tracking:** Capture and group recurring errors across multiple sites using fingerprinting.
- **Automated Health Checks:** Monitor Redis, Scheduler, Workers, disk space, email queue, and stuck background jobs.
- **Multi-Channel Alerts:** Send notifications via Email, Telegram, or Webhooks with configurable severity filters.
- **Sanitized Payloads:** Strip sensitive fields and credentials on the client side before sending any event.
- **Guided Diagnostics:** Suggest actionable fixes for common Frappe/ERPNext issues.

---

## Architecture

ERP Monitor follows a simple **Client → Central Server** model:

- **Client (monitored sites):** Captures sanitized error events and runs periodic health checks.
- **Central Server:** Receives, groups, and displays events and site health in a single dashboard.

---

## Installation

> **Note:** Core DocTypes and APIs are not implemented yet. Once the MVP is ready, install it like any standard Frappe app:

```bash
bench get-app https://github.com/maymang/erp_monitor
bench --site <your-site> install-app erp_monitor
```

---

## Roadmap

- [x] Repository setup, `AGPL-3.0` license, CI linting, and issue templates
- [x] Base Frappe app scaffold (`pyproject.toml`, `hooks.py`, `modules.txt`)
- [ ] **MVP:** `Monitored Site`, `Error Event`, ingestion API, and error capture hook
- [ ] **Health Checks:** Periodic checks for core Frappe services
- [ ] **Alerting:** Email, Telegram, and Webhook notifiers
- [ ] **Grouping & Diagnostics:** Error fingerprinting and suggested fixes

---

## Contributing & Security

- Contributions are welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a Pull Request.
- To report a security vulnerability privately, see [SECURITY.md](./SECURITY.md).

---

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for details.
