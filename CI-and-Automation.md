# CI and Automation

The project runs on GitHub Actions. Most of the boring work, such as checking pull requests, rebuilding the index and publishing packages, is automatic.

## For contributors: what runs on your pull request

| Workflow | What it does |
|---|---|
| **PR Package Checker & Report** | Validates each changed `packages/*/build.sh` (required fields and format) and posts a report on your PR |
| **Lint PR Checker** and reporter | Lint results with a label and comment |
| **CI**, **CI Build**, **CLI-Validation** | Ruff, mypy, pytest and CLI behavior checks |
| **Coverage** | Enforces coverage for the core tooling |
| **CodeQL** | Security scan (also weekly) |
| **Renovate PR Checker** | Checks dependency update PRs |

A pull request cannot be merged while a required check fails. Run the same checks locally first: `./termux-build check-pr <name>` and `make check`.

## For the project: publishing

| Workflow | Trigger | What it does |
|---|---|---|
| **Update Index** | `build.sh` changes, daily | Regenerates `tools/index.json` |
| **Build Package .deb Files** | `build.sh` changes on `master`, weekly, manual | Builds `.deb` files for all CPUs, writes SHA256, publishes to `gh-pages` |
| **Build Termux Repository** | App changes, manual | Builds the app `.deb` for four CPUs, writes signed repository metadata |
| **Auto Update Packages** | Every 12 hours, manual | Checks upstream for new versions and updates `build.sh` and the changelog (supports a dry run) |
| **Re-pin Floating Sources** | Manual | Re-pins sources that are not tied to a fixed version |
| **Auto Release** | Pushes to `master` | Creates the GitHub release for a new version |
| **Publish to PyPI** | Release published, manual | Uploads the package to PyPI |
| **Auto Update CHANGELOG** | Pushes | Keeps `CHANGELOG.md` current |

## Why this matters to you

- Pre-built packages exist because **Build Package .deb Files** ran.
- A new upstream version can appear without anyone opening a PR, thanks to **Auto Update Packages**.
- `pip install termux-app-store` gets updates when **Publish to PyPI** runs on a release.

Related: [Binary Release](Binary-Release) · [Development Guide](Development-Guide) · [How to Upload a Package](How-to-Upload-a-Package)
