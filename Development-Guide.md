# Development Guide

How to work on the Termux App Store code itself.

## Setup

Python 3.10 or newer.

```bash
git clone --depth 1 --single-branch --branch master https://github.com/<you>/termux-app-store.git
cd termux-app-store
python3 -m venv .venv && source .venv/bin/activate
make install                  # pip install -e ".[dev]"
# or: uv sync --extra dev
cp .env.example .env          # only if you need to override settings
```

Run from source:

```bash
python termux_app_store/main.py            # TUI
python termux_app_store/main.py list       # CLI
```

## Everyday commands

| Command | Does |
|---|---|
| `make test` | Run pytest |
| `make coverage` | Tests with coverage for `tools` and `termux_app_store` |
| `make lint` | Ruff check and format check |
| `make format` | Apply Ruff fixes and formatting |
| `make typecheck` | mypy |
| `make check` | lint + typecheck + test (what CI runs) |
| `make sync-build-script` | Copy `build-package.sh` into `termux_app_store/data/` |
| `make clean` | Remove caches |

Run a single test: `python3 -m pytest tests/test_package.py -k version`.

## Code style

- Ruff for lint and format, mypy for types (config in `pyproject.toml` and `ruff.toml`)
- Maximum line length 120, double quotes, sorted imports
- Shell scripts must pass `bash -n` and `./termux-build lint`
- New features and bug fixes need tests in `tests/`

## Project map

| Path | Content |
|---|---|
| `termux_app_store/` | The Python package (TUI, CLI, fast install, doctor, guide, repo setup) |
| `termux_app_store/data/` | Files shipped in the wheel: `build-package.sh` and a copy of `index.json` |
| `packages/` | Package recipes |
| `tools/` | Index builder, `termux-build-*` scripts, mirrors |
| `ci/` | Helper scripts used by workflows (publishing, signing, auto-update) |
| `tests/` | The pytest suite |
| `.github/workflows/` | CI. See [CI and Automation](CI-and-Automation) |

## Rules that bite

- `build-package.sh` in the root is the source of truth. After editing it, run `make sync-build-script`. A test fails if the copies differ.
- Shared logic (mirrors, versions, verification) lives in `store_common.py`. Do not copy it into the CLI, TUI or `fast_install.py`. Tests check this.
- Do not weaken a verification step to make something work.
- Commit messages: `<type>: <description>` with types `pkg`, `fix`, `ci`, `docs`, `refactor`, `chore`.

## Releasing (maintainers)

Versions are kept in `termux_app_store/__init__.py`, `pyproject.toml`, `uv.lock` and `CITATION.cff`. A version bump on `master` triggers **Auto Release**, and a published release triggers **Publish to PyPI**. Update `CHANGELOG.md` for every change.

Related: [Contributing Guide](Contributing-Guide) · [Architecture Overview](Architecture-Overview) · [CI and Automation](CI-and-Automation)
