# Changelog

Highlights of recent releases. The full list is on the [Releases page](https://github.com/djunekz/termux-app-store/releases), and every change is recorded in [CHANGELOG.md](https://github.com/djunekz/termux-app-store/blob/master/CHANGELOG.md).

---

## v0.9.1 (20 October 2026)

**Signed APT repository**

- The APT repository is now signed (`InRelease` and `Release.gpg`) and clients verify it with `signed-by`.
- The signing key fingerprint is pinned in `install-repo.py`, `tasctl` and `doctor.py`. A key that does not match is rejected.
- `trusted=yes` is gone. Old entries are detected and migrated, and `doctor.py --fix` can do the migration.
- The installed key is stored with mode `0600`.
- The CI workflow fails instead of publishing an unsigned repository, and the package publish job re-signs after every build.

**Fixes and cleanup**

- Removed a cyclic import between the TUI, the CLI and the fast installer.
- `install-repo.py` and `tasctl` now report a failed `pkg update` instead of announcing success.
- Fixed a missing import in `guidebook.py`.
- Resolved a batch of CodeQL findings (unused imports and variables, empty `except` blocks, a bare `except:`).
- `import termux_app_store` no longer loads the TUI and `textual` up front.

---

## v0.8.5 (20 October 2026)

**Security hardening of fast install**

- A cached `.deb` is no longer accepted without a verified checksum.
- A trusted checksum is fetched from the `gh-pages` branch when the index has none. Without one, the binary is refused.
- Every index entry carries `recipe_sha256`, and recipes are downloaded only if they match it.
- A downloaded `build-package.sh` is refused unless pinned. `build-package.sh` now ships inside the pip package.
- Names, versions and architectures are validated before they are used in paths and URLs.

**Project changes**

- One shared module (`store_common.py`) replaced logic that was copied into the CLI, the TUI and the fast installer.
- Workflows were hardened: minimal permissions, values passed through `env:`, actions pinned to commit SHAs.
- Packages with offensive-only purposes were removed from the catalog.
- Documentation wording was aligned with real behavior, and SHA256 is described as an integrity check.
- `doctor.py` checks now run correctly, and `--fix` re-checks after applying a fix.

---

## v0.4.5 (30 July 2026)

- `bash -n` syntax checks and optional SHA256 pinning before running a downloaded `build-package.sh`.
- Package name validation to close a path traversal.
- A SHA256 is now required for every `.deb` download and cache hit.
- Safer shell handling in `doctor.py` and `guidebook.py`.

## v0.4.1 (15 May 2026)

- Fixed the TUI install path, progress that moved backwards, and a blocking call in the event loop.
- New progress bar with a working `MM:SS` countdown.
- The package list no longer flickers when nothing changed.

## v0.4.0 (12 May 2026)

- **Fast install engine:** pre-built `.deb` packages from a mirror pool, a 7-day local cache and per-architecture SHA256.
- New commands: `search`, `fix-install`, multi-package `install` and `uninstall`, `mirrors`, `cache info`, `cache clear`.
- The `tas` shorthand.
- The official-source check in `install.sh` and `tasctl`.

## v0.3.0 (8 May 2026)

See the [changelog entry](https://github.com/djunekz/termux-app-store/blob/v0.3.0/CHANGELOG.md).

## v0.2.6 (23 April 2026)

- New `termux-build init` command.
- Textual updated to 8.2.3.
- Many new packages.

## v0.2.4 (6 April 2026)

- Fixes for the installer, the launcher and version fetching.
- `termux-app-store update` can update the core from source.

## v0.2.3 (5 April 2026)

- Install with `pip install termux-app-store`.
- Illegal packages removed.

## v0.1.7 (1 March 2026)

- Early release with the TUI, the CLI, an uninstall button and architecture detection.

---

Related: [Installation](Installation) · [Security Policy](Security-Policy)
