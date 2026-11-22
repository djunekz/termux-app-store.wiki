# Changelog

A readable summary of what changed. The complete, detailed history is in [CHANGELOG.md](https://github.com/djunekz/termux-app-store/blob/master/CHANGELOG.md) and on the [Releases page](https://github.com/djunekz/termux-app-store/releases).

---

## Unreleased (after v0.12.6)

**For users**
- New package: `leaf` v1.29.3 (terminal Markdown previewer)
- Removed packages: `cloudflair`, `clickjacking-tester`, `myserver`
- `tas doctor --modules [package]` finds installed packages that crash because of missing Python or Node modules, and `--fix` repairs them
- `tas doctor` has a new *Package runtime* check
- Fixes for packages that failed at run time with `No module named ...` or `Cannot find module ...`: dependencies now reach the `.deb`, and the `.deb` gets a proper `Depends:` line
- Updated packages: `termux-sync` 1.3.9, `tdoc` 2.3.1

**For contributors**
- `build-tester.py` got a *Runtime* check and a deeper `--deep` that compares upstream dependency files with what `build.sh` installs
- `pkg-scaffold.py` templates improved (pip installs project dependencies, npm uses `--install-links`, safer `make` and `python-script` handling, more module-to-pip-name aliases)
- `build-package.sh` prints the failing line and command instead of exiting silently

**For the project**
- `.deb` builds now also start on every push to `master` that changes `packages/*/build.sh`
- Publishing to `gh-pages` goes through `ci/publish_gh_pages.sh` (one commit, safe push)

---

## v0.12.6 (2026-11-18)

- **Security hardening:** safe quoting in `pkg-scaffold.py`, command-injection fix in `doctor.py`, validation of package name, version and architecture, HTTPS-only mirrors, 512 MiB download cap, homepage opens only `http(s)` links, stricter workflows
- Updated packages: `brutespray`, `uv`, `zorabuilder`, `termux-sync`, `baxter`, `pnpm`
- Fixes: `pkg-scaffold.py` no longer overwrites an existing `build.sh` without asking; `build-tester.py --json` is valid again; source builds work after `pip install`
- All README translations follow the current README

## v0.11.5 (2026-11-12)

- `doctor` and `guidebook` now ship inside the pip package
- `doctor` and `guide` no longer trigger the automatic repository setup
- Auto-update PRs go to one rolling `auto-update/packages` pull request
- New package: `miflasher`. Updates: `pnpm`, `fd`, `dalfox`

## v0.10.3 (2026-11-06)

- **New commands:** `list --installed`, `list --outdated`, `doctor`, `guide`, `install-repo`, `uninstall-repo`
- **Signed APT repository is added automatically** on first run (opt out with `TAS_NO_AUTO_REPO=1` or `uninstall-repo`)
- `tasctl install-repo --no-update`
- Release automation commits through the GitHub API and signs commits

## v0.10.2 (2026-11-04)

- **TUI:** status-aware main button (Install, Update, Open), **Open** dialog with arguments and a **Shortcut** button for Termux:Widget, update banner with **Upgrade all**, **Cancel** (`Ctrl+X`), activity history (`F4`), **Report an issue** (`F5`), completion notifications, license and size in the details, real ETA from measured speed
- **Auto Update Packages** workflow checks upstream every 12 hours
- Accessibility statement, `Makefile`, `ruff`, `mypy`, tests, `uv.lock`, Dockerfile
- Fixes: failed dependency installs now stop the build; 29 recipes no longer list a non-existent `python-setuptools`

## v0.9.1 (2026-10-21)

- **Signed APT repository** (`InRelease`, `Release.gpg`) with a pinned key fingerprint. `[trusted=yes]` removed
- Key stored with safe permissions, downloaded over HTTPS, size-limited and validated
- CodeQL alerts fixed

## v0.8.5 (2026-10-20)

- **Security release:** checksum-gated cache and installs, recipe SHA256 (`recipe_sha256`) in the index, `build-package.sh` bundled in the pip package, shared `store_common.py`
- Wording corrected: SHA256 is an integrity check, not a signature
- Many recipe and workflow fixes

---

## Earlier releases

| Version | Date |
|---|---|
| v0.4.5 | 2026-07-30 |
| v0.4.1 | 2026-05-16 |
| v0.4.0 | 2026-05-12 |
| v0.3.0 | 2026-05-08 |
| v0.2.6 | 2026-04-23 |
| v0.2.4 | 2026-04-07 |
| v0.2.3 | 2026-04-06 |
| v0.1.7 | 2026-03-02 |
| v0.1.6 | 2026-02-18 |
| v0.1.4 | 2026-02-13 |
| v0.1.2 | 2026-02-10 |
| v0.1.0 | 2026-02-02 |

Details for these are in the full [CHANGELOG.md](https://github.com/djunekz/termux-app-store/blob/master/CHANGELOG.md).

Related: [Installation](Installation) · [Package Catalog](Package-Catalog)
