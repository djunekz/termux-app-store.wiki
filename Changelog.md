# Changelog

Version history for Termux App Store.

For the full and up-to-date changelog, see [CHANGELOG.md](https://github.com/djunekz/termux-app-store/blob/master/CHANGELOG.md) in the repository.

---

## Unreleased

### Added
- `termux-build init` — auto-detect a GitHub repo and generate a complete `build.sh` with dependency scanning, build method detection, SHA256 computation, and optional test build
- Auto-generate `__init__.py` in Python package subdirectories to fix `ModuleNotFoundError`
- Installer script detection: `install_Termux.sh`, `install.sh`, etc. are run automatically post-copy
- Shell dependency scanning: detect binary requirements from `.sh` files, flag X11-only tools as incompatible
- Description fallback: repos without a GitHub description default to `package-name — auto-packaged by termux-build-init`
- `guidebook.py` — interactive bilingual terminal guidebook (English and Indonesian)
- pip install support: `pip install termux-app-store`

---

## v0.2.4 — April 7, 2026

### Changed
- Log message format in CLI updated
- `build-package` repackaged for installer
- Fixed `build-package` not found before install
- Fixed installer bugs in TUI and CLI
- Fixed version fetch
- `termux-app-store update` now auto-updates core to source
- Documentation formatting updated
- Source version synced to `__init__.py` and `pyproject.toml`
- Manual (git clone) and auto (pip install) installer support

---

## v0.2.3 — April 6, 2026

### Added
- `pip install termux-app-store` support
- Package `basic` v1.0.0 — Terminal learning simulator for beginners
- Package `cybertuz` v1.0.1 — Educational learning platform for Termux

### Changed
- `termux-app-store update` refreshes core from source
- Package `tdoc` v1.0.5 -> v1.0.6
- Package `basic` v1.0.0 -> v1.0.2
- All policy-violating packages removed

---

## v0.1.7 — March 2, 2026

### Added
- Uninstall button in TUI
- 15+ new packages including `bashxt`, `aura`, `tx`, `ani-cli`, `fd`, `lux`, `bower`, `infoooze`, `pnpm`, `sigit`, `tuifimanager`, `uv`, `zorabuilder`, and others

---

## v0.1.6 — February 18, 2026

### Added
- `index.json` for index-based package discovery
- `update_index` workflow
- `package_manager` for index management

### Changed
- New CLI interface for `termux-app-store`
- Index-based package system
- `update` and `upgrade` system
- Auto install / update / uninstall via `tasctl`
- CI/CD workflows: PR checker, lint checker, update log

---

## v0.1.4 — February 13, 2026

### Added
- `termux-build create <package>` — easy package creation
- `termux-build lint <package>` — validation checker
- `termux-build doctor` — environment check
- New TUI and CLI interface
- Short CLI commands: `-h`, `-v`, `-i`, `-l`

---

## v0.1.2 — February 10, 2026

### Added
- Binary releases for aarch64, arm, x86_64, i686, universal
- SHA256SUMS for all binary releases
- `tasctl` — CLI controller for managing TAS itself
- `termux-build` validation tool
- Package browser with search and live preview
- Status badges: INSTALLED, NEW, UPDATE, UNSUPPORTED
- Self-healing path resolver
- Progress bar and live build log panel
- `uninstall.sh`

---

## v0.1.0 — February 2, 2026

### Added
- First TUI using Textual
- Package browser with search and live preview
- Install and update workflow using `build-package.sh`
- Auto-detection of system architecture
- Portable path resolver
- Inline CSS (no external CSS dependency)
- Community files: CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, PRIVACY

---

## v0.0.1 — January 2026

### Initial
- Internal prototype, local-only execution

---

## Changelog Format

Follows [Keep a Changelog](https://keepachangelog.com/):

- `Added` — new features
- `Changed` — changes to existing features
- `Deprecated` — features to be removed
- `Removed` — removed features
- `Fixed` — bug fixes
- `Security` — security fixes

---

## See Also

- [CHANGELOG.md](https://github.com/djunekz/termux-app-store/blob/master/CHANGELOG.md) — full version
- [Releases](https://github.com/djunekz/termux-app-store/releases)
