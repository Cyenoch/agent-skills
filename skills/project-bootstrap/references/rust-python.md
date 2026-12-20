# Rust / Python Bootstrap Reference (On-Demand)

Load this file **only** when bootstrapping, modernizing, or configuring a Rust or Python project.

---

## Rust

- **Toolchain & Layout**: Use `cargo` workspaces for multi-crate repositories; pin toolchain via `rust-toolchain.toml` when reproducibility matters.
- **Day-0 Quality Gate (`make check` / `just check`)**:
  - `cargo fmt --all -- --check`
  - `cargo clippy --all-targets --all-features -- -D warnings`
  - `cargo test --workspace`
  - Security & license CI gate: `cargo audit` / `cargo deny check`
- **Dependency Hygiene**: Commit `Cargo.lock` for binaries/applications (follow ecosystem convention for pure libraries); trim transitive bloat with `default-features = false`; verify crate publish timestamp >= 24h and changelog on crates.io before adding/upgrading.

---

## Python

- **Toolchain & Layout**: Prefer `uv` (`pyproject.toml` + `uv.lock`) over legacy `pip` / `poetry` / manual `venv` setups; use `src/` layout for installable packages; default to `ruff` (lint + format), `pyright` or `ty` (typecheck), and `pytest`.
- **Day-0 Quality Gate**:
  - `uv run ruff format --check .`
  - `uv run ruff check .`
  - `uv run pyright` (or configured typechecker)
  - `uv run pytest`
  - Security CI gate: `uv run pip-audit`
- **Dependency Hygiene**: Enforce release cooldown (`exclude-newer` in `uv` where appropriate) or verify PyPI publish timestamps >= 24h for new/upgraded third-party versions; commit `uv.lock` cleanly.
