# termux-build Tool

Complete guide to `termux-build` — the read-only validation and package creation tool.

---

## What is termux-build?

`termux-build` is a helper tool for contributors, reviewers, maintainers, and CI pipelines. It validates, lints, and helps create packages.

Core principle:

| | |
|---|---|
| Does not modify files | Yes |
| Does not auto-build | Yes |
| Does not upload to GitHub | Yes |
| Reads and validates only | Yes |
| Safe to run at any time | Yes |

---

## Location

```bash
./termux-build       # from the termux-app-store root
termux-build         # if installed in PATH
```

---

## Commands

### `init` — Auto-generate build.sh from a GitHub Repo

The most powerful command. Detects everything about a repository and generates a complete `build.sh`.

```bash
./termux-build init https://github.com/user/repo
```

What it does automatically:
- Fetches GitHub metadata (name, description, license, language)
- Downloads the source archive
- Detects build method: `python-script`, `pip`, `shell`, `cargo`, `go`, `npm`, and more
- Detects the main entrypoint file
- Detects installer scripts (`install_Termux.sh`, `install.sh`, etc.)
- Scans Python imports, `requirements.txt`, and shell dependencies
- Flags incompatible dependencies (e.g. tools requiring X11)
- Computes SHA256 checksum
- Generates a complete `build.sh`
- Optionally runs a test build and installs a `.deb` package

After generating, you can run the test build interactively or skip it.

---

### `create` — Create a New Package Folder

Creates a new package folder with an empty `build.sh`.

```bash
./termux-build create my-tool
# Creates: packages/my-tool/build.sh
```

---

### `lint` — Validate a build.sh

Checks all required fields and their format.

```bash
./termux-build lint packages/baxter
./termux-build lint baxter
```

Checks performed:
- All required fields are present and non-empty
- `TERMUX_PKG_VERSION` starts with a digit
- `TERMUX_PKG_SHA256` is 64 hex characters
- `TERMUX_PKG_SRCURL` is accessible
- `TERMUX_PKG_LICENSE` is a recognized identifier
- `TERMUX_PKG_MAINTAINER` follows the `@username` format

Exit code `0` means all checks passed. Exit code `1` means errors were found.

---

### `check-pr` — Validate Pull Request Readiness

Performs a full set of checks before submitting a PR.

```bash
./termux-build check-pr baxter
./termux-build check-pr packages/baxter
```

Additional checks beyond `lint`:
- SHA256 matches the actual downloaded file
- Package name follows naming rules (lowercase, hyphens)
- No conflicts with existing packages

---

### `doctor` — Check the Build Environment

Verifies that the local environment is ready for development and builds.

```bash
./termux-build doctor
```

Checks: Termux, Python, pip, git, curl, sha256sum, `packages/`, `template/`, `build-package.sh`.

---

### `suggest` — Get Improvement Suggestions

Provides non-blocking suggestions to improve package quality.

```bash
./termux-build suggest baxter
```

Examples: missing `TERMUX_PKG_DEPENDS`, missing `README.md`, `SRCURL` not pointing to a tagged release.

---

### `explain` — Show Package Details

Displays a full summary of a package.

```bash
./termux-build explain baxter
```

---

### `template` — Generate a build.sh Template

```bash
./termux-build template
./termux-build template my-package
```

---

### `guide` — Show the Contribution Guide

```bash
./termux-build guide
```

---

## Recommended Workflow

```bash
# 1. Check the environment
./termux-build doctor

# 2. Auto-generate from GitHub (easiest path)
./termux-build init https://github.com/user/repo

# --- or create manually ---

# 2. Create from template
./termux-build create my-tool

# 3. Edit build.sh
nano packages/my-tool/build.sh

# 4. Lint
./termux-build lint my-tool

# 5. Review suggestions
./termux-build suggest my-tool

# 6. Check PR readiness
./termux-build check-pr my-tool

# 7. Commit, push, open PR
```

---

## CI/CD Usage

```yaml
- name: Validate packages
  run: |
    ./termux-build lint ${{ env.CHANGED_PACKAGE }}
    ./termux-build check-pr ${{ env.CHANGED_PACKAGE }}
```

Exit codes: `0` = pass, `1` = errors found.

---

## See Also

- [Package Structure](Package-Structure)
- [How to Upload a Package](How-to-Upload-a-Package)
- [Build Script Reference](Build-Script-Reference)
