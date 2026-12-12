# CLAUDE.md

SQLTrans — SQL dialect transpiler, NL→SQL (Anthropic API), read-only query runner,
schema explorer and web GUI (FastAPI + Uvicorn). Python package in `src/sqltrans/`,
CLI entry point `sqltrans` (`sqltrans.__main__:main`). User docs: `README.md`, `docs/`.

## Commands

```bash
pip install -e ".[dev]"                       # install with dev deps
pytest                                        # all tests (tests/unit, integration, e2e)
pytest tests/unit/test_transpiler.py -k name  # one test
black src/sqltrans tests                      # format (line-length 100)
ruff check src/sqltrans tests                 # lint
mypy src/sqltrans                             # strict type check
sqltrans gui                                  # run the web GUI
```

Before committing: `pytest`, `mypy`, `black`, `ruff` all pass. Details: `docs/development.md`.

## Spec-driven workflow (`.spec-workflow/`)

- Steering docs: `.spec-workflow/steering/{product,tech,structure}.md` — read before
  any feature work; designs must align with `tech.md` / `structure.md`.
- Each feature lives in `.spec-workflow/specs/<feature>/` as `requirements.md`
  (`WHEN … THEN … SHALL …`) → `design.md` → `tasks.md`. Implement `tasks.md`
  sequentially; every change must trace back to a requirement.
- Existing specs: `phase1-query-builder`, `phase2-web-gui`, `phase3-web-enhancements-and-testing`.
- Config: copy `config.example.toml` → `config.toml` (use `\\` in Windows paths).
  Custom templates go in `user-templates/` (overrides `templates/`).

## Conventions

- One responsibility per file; separate data access / logic / presentation; reuse
  existing utilities before adding new ones.
- New behavior ships with tests.
- When a feature changes significantly, move its old spec to `.spec-workflow/archive/`
  (create the folder if missing) instead of editing history away.
