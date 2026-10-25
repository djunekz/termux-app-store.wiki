# Architecture Overview

How Termux App Store is put together, from the packages in the repository to the binary on your device. For the full design notes see [ARCHITECTURE.md](https://github.com/djunekz/termux-app-store/blob/master/ARCHITECTURE.md) in the repository.

---

## Design Goals

| Goal | What it means |
|---|---|
| Portable | Runs from any folder and finds its own files |
| Self-healing | Survives a moved or renamed installation folder |
| Transparent | Every package is a readable `build.sh` recipe |
| Safe by default | Refuses downloads without a trusted checksum |
| Shared logic | One implementation used by the TUI, the CLI and the fast installer |

---

## The Big Picture

```text
 packages/<name>/build.sh          (community recipes, reviewed in pull requests)
            |
            v
      tools/build.py               builds index.json, including recipe_sha256
            |
            v
   GitHub Actions workflows        build .deb files, add sha256_by_arch, sign the APT repository
            |
            v
   gh-pages branch                 index.json + pool of .deb files
            |
   +--------+----------+
   |        |          |
 Cloudflare  GitHub    jsDelivr    mirror pool
   Pages     Pages
            |
            v
   termux-app-store on your device  (TUI / CLI)
```

---

## On the Device

| Component | File | Role |
|---|---|---|
| Entry point | `termux_app_store/main.py` | Chooses TUI or CLI |
| TUI | `termux_app_store/termux_app_store.py` | The interactive Textual interface |
| CLI | `termux_app_store/termux_app_store_cli.py` | All commands |
| Shared logic | `termux_app_store/store_common.py` | Version comparison, name validation, app root, index cache, mirror list, recipe download |
| Fast install | `termux_app_store/fast_install.py` | Cache, mirror download, SHA256 check, `dpkg` |
| Binary cache and mirrors | `termux_app_store/core/` | `BinaryCache`, `MirrorManager`, package model, validator |
| Source build | `build-package.sh` | Builds a package from its `build.sh` (a copy ships inside the pip package) |

The TUI, the CLI and the fast installer all use `store_common.py`, so rules such as package-name validation exist in one place only.

---

## Install Data Flow

```text
install <package>
    |
    +-- validate name, version and architecture
    +-- load the index (network, or the cached copy)
    +-- cached .deb with a valid checksum?  --> dpkg
    +-- otherwise download from the best mirror
    +-- require a trusted SHA256  --> refuse if there is none
    +-- dpkg -i  (retry after apt-get install -f)
    |
    +-- on failure: suggest fix-install --> build-package.sh
```

See [Package Management](Package-Management) and [SHA256 Verification](SHA256-Verification).

---

## Repository Tooling

| Path | Purpose |
|---|---|
| `tasctl` | Installs, updates and removes the app and the APT repository |
| `termux-build` and `tools/termux-build-*.sh` | Create, lint and review packages |
| `tools/build.py` | Generates `index.json` |
| `tools/mirrors.json` | Mirror registry |
| `doctor.py` | Diagnoses the environment |
| `install-repo.py` | Adds the signed APT repository |
| `ci/` | Release signing, index generation and maintenance scripts |

---

## Automation

| Workflow | Purpose |
|---|---|
| `ci.yml`, `cli-ci.yml` | Ruff, Mypy, tests and CLI checks |
| `coverage.yml` | Test coverage report |
| `codeql.yml` | Code scanning |
| `update_index.yml` | Rebuilds the index when recipes change |
| `build-packages-debs.yml` | Builds pre-built `.deb` packages and publishes them |
| `build-termux-repo.yml` | Builds and signs the APT repository |
| `pr-checker.yml`, `lint-checker.yml` | Review helpers for package pull requests |
| `renovate.yml` | Dependency updates |
| `auto-release.yml`, `publish.yml` | Release and publish |

Workflows use minimal permissions, and untrusted values are passed through `env:` instead of being placed directly into shell commands.

---

## Non-Goals

- It does not replace the official Termux repositories.
- It does not review code for you. Reviewing a `build.sh` is your responsibility, with help from the community.
- It does not provide publisher signatures for individual packages. See [Security Policy](Security-Policy).

---

Related: [Build System](Build-System) · [Binary Release](Binary-Release) · [tasctl Reference](tasctl-Reference)
