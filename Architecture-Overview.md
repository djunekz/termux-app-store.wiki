# Architecture Overview

A map of the pieces and how they fit together.

## The big picture

```text
                 GitHub repository (master)
   packages/*/build.sh   tools/index.json   build-package.sh
            |                  |                   |
            |        GitHub Actions (build, index, release)
            |                  |
            v                  v
       gh-pages site  <-- .deb files, Packages, signed Release
            |
   CDN mirrors (Cloudflare, jsDelivr)
            |
            v
   Your phone:  termux-app-store (TUI + CLI)  ->  dpkg
```

## Components

| Component | File(s) | Role |
|---|---|---|
| **Entry point** | `termux_app_store/main.py` | No arguments opens the TUI; otherwise runs the CLI |
| **TUI** | `termux_app_store.py` | Textual interface |
| **CLI** | `termux_app_store_cli.py` | All commands and aliases |
| **Fast install** | `fast_install.py` | Mirrors, download, SHA256 check, cache, `dpkg -i` |
| **Shared logic** | `store_common.py` | Index loading, mirrors, recipe and script verification, settings, history |
| **Repository setup** | `repo_setup.py` | Adds or removes the signed APT repository |
| **Doctor** | `doctor.py` | `tas doctor` diagnostics |
| **Guidebook** | `guidebook.py` | `tas guide` |
| **Build script** | `build-package.sh` | Builds a recipe into a `.deb` (a copy ships in the pip package) |
| **Controller** | `tasctl` | Installs and updates the app itself |
| **Contributor tools** | `termux-build`, `pkg-scaffold.py`, `build-tester.py` | Create and check packages |
| **Index** | `tools/index.json` (built by `tools/build.py`) | Catalog of every package |

## An install, step by step

1. You run `tas install <pkg>`. The CLI loads the index (live from the best mirror, cached copy as a fallback).
2. Fast install looks up your CPU, the version and the expected SHA256.
3. If a fresh cached `.deb` exists it is verified and used. Otherwise the fastest mirror is chosen and the file is downloaded.
4. The SHA256 is compared with trusted data. On a match, `dpkg -i` installs it and the package is held.
5. If there is no verified binary, the recipe (`build.sh`) is fetched and checked against the checksum in the index, and `build-package.sh` builds and installs from source.

## Design choices

- **Local first:** nothing runs on a server; your device does the work.
- **Readable recipes:** a package is a short bash file anyone can audit.
- **Verified by default:** binaries, recipes and the build script are all checked against checksums.
- **Graceful fallbacks:** mirror down, try the next; no binary, build from source; offline, use the cached index.

Related: [Package Management](Package-Management) · [Build System](Build-System) · [Binary Release](Binary-Release) · [SHA256 Verification](SHA256-Verification)
