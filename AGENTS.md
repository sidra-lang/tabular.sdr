# AGENTS.md — Maintenance & PR Rules (`tabular.sdr`)

Polars-style unified tabular data toolkit for Sidra (`concept Frame`, `LazyFrame`, `DataFrame`, `Series`, `Expr`), powered by `duckdb.sdr`.

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)`.

1. **Never edit or commit directly on `main` in `~/code/tabular.sdr`**:
   - Keep `~/code/tabular.sdr` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/tabular.sdr worktree add -b <type>/<topic> <workspace>/tabular-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after `Test (linux-x86_64)` passes.
   - Do not self-merge breaking public API changes without user review.

## Engineering Rules & Verification

- Keep `concept Frame` verbs uniform across `LazyFrame` (DuckDB query pushdown) and `DataFrame` (eager in-memory columnar execution).
- Keep `sidra.lock` committed and up to date with `sidra-lang/duckdb.sdr` releases (`sidra update`).
- Verify locally before opening a PR:
  ```sh
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
  MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
  ```
