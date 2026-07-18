# AGENTS.md

## Cursor Cloud specific instructions

This repository (`gitskil`) is a minimal Git-practice repo. As of setup it contains only
`test.py`, which is a comment-only Python file with no executable logic.

- Runtime: Python 3 is preinstalled (`python3 --version` → 3.12.x). No virtualenv needed.
- Dependencies: none. There is no `requirements.txt`, `pyproject.toml`, `package.json`,
  `Makefile`, Docker config, or CI. The update script installs `requirements.txt` only if
  one is added later, so it is a safe no-op today.
- Run: `python3 test.py` (exits 0, produces no output).
- Lint/test/build: no tooling is configured. There is nothing to lint, no tests to run,
  and nothing to build. Add tooling before assuming any of these commands exist.
- There are no services to start and no databases or external dependencies.

If you expected a full application here, confirm you are on the intended repo/branch — this
one has no product surface beyond `test.py`.
