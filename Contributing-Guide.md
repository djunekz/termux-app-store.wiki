# Contributing Guide

How to contribute to Termux App Store.

---

## Ways to Contribute

| Type | Who it suits |
|---|---|
| Add a new package | Developers with a Termux tool |
| Report a bug | All users |
| Fix a bug via PR | Developers |
| Improve documentation | Anyone |
| Review other PRs | Contributors familiar with the project |
| Security audit | Security researchers |
| Star and share the repo | Anyone |

---

## Before You Start

1. Read the [Code of Conduct](Code-of-Conduct)
2. Check [existing issues](https://github.com/djunekz/termux-app-store/issues) — it may already be in progress
3. For significant changes, open an issue for discussion before coding

---

## Development Setup

```bash
git clone https://github.com/YOUR-USERNAME/termux-app-store
cd termux-app-store
apt-get install python git curl
pip install textual
python termux-app-store.py
./termux-build doctor
```

---

## Contribution Flow

```
1. Fork the repo
2. git checkout -b type/short-description
3. Make changes
4. Test changes
5. git commit -m "type: description"
6. git push origin your-branch
7. Open a Pull Request
```

---

## Branch Naming

```
feat/feature-name         new feature
fix/bug-name              bug fix
docs/document-name        documentation changes
pkg/package-name          add a new package
update/package-v1.x       update package version
refactor/component-name   code refactor
```

---

## Commit Message Convention

Format: `type: short description`

```
feat: add real-time search to TUI
fix: fix crash when packages/ directory is empty
docs: update README with usage examples
pkg: add baxter v1.2.4
update: baxter v1.2.4 -> v1.3.0
refactor: extract metadata parser into its own module
ci: add SHA256 validation to the workflow
```

---

## Pull Request Checklists

### New Package

- Folder `packages/package-name/` created
- `build.sh` fills in all required fields
- SHA256 verified
- `./termux-build lint` passes
- `./termux-build check-pr` passes
- Tested locally

### Bug Fix

- Clear description of the fix
- Reference to issue if applicable: `Fixes #123`
- Tested
- No breaking changes

### New Feature

- Prior issue or discussion exists
- Documentation updated if needed
- Manually tested

---

## Code Style

### Python (TUI/Core)

- Follow PEP 8
- Use type hints
- Docstrings for public functions
- Descriptive variable names

### Bash (build scripts)

- `set -e` (or `set -uo pipefail`) at the top
- Quote all variables: `"$VAR"` not `$VAR`
- Descriptive function names
- Comments for complex sections
- Use `apt-get` instead of `apt` in scripts

---

## Review Process

1. CI runs automatically within minutes
2. Maintainer reviews within 1 to 3 days
3. Address review comments and push again
4. After approval — merge

To speed up review: keep PRs small and focused, write a clear description, ensure all CI checks are green, and respond to review comments promptly.

---

## See Also

- [How to Upload a Package](How-to-Upload-a-Package)
- [Code of Conduct](Code-of-Conduct)
- [Governance](Governance)
