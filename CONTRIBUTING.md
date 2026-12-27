# Contributing to ERP Monitor

Thank you for your interest in contributing to **ERP Monitor**!

## License Notice
By contributing to this repository, you agree that your contributions will be licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](./LICENSE) for details.

## How to Contribute
1. **Check existing issues** before opening a new one.
2. **Fork the repository** and create a new branch from `main` (e.g., `feat/error-capture` or `fix/sanitizer-regex`).
3. **Keep commits focused** using clear messages (e.g., `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`).
4. **Never commit secrets** such as API keys, site passwords, tokens, or real production tracebacks.
5. **Run linting** locally (`ruff check .`) before opening a Pull Request.

## Development Setup
```bash
bench get-app https://github.com/maymang/erp_monitor
bench --site <your-site> install-app erp_monitor
```
