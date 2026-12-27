# Security Policy

**ERP Monitor** collects error logs, tracebacks, and health check metrics from Frappe/ERPNext sites. Security and data privacy are core priorities.

## Reporting a Vulnerability
If you discover a security vulnerability, **please do not open a public GitHub issue**.

Instead, report it privately via **GitHub Security Advisories**:
https://github.com/maymang/erp_monitor/security/advisories/new

Please include:
- A clear description of the vulnerability and its impact.
- Steps to reproduce or a proof of concept.
- Affected version/commit (if known).

## Data Handling Guidelines
- Never include real passwords, session cookies, API keys, or personal user data in issues or pull requests.
- Client-side sanitization (`sanitizer`) must strip sensitive fields before any payload is sent to the central server.
