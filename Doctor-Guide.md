# Doctor Guide

`tas doctor` checks your Termux App Store setup, explains problems in plain words and can repair many of them.

```bash
tas doctor
```

---

## Options

| Command | What it does |
|---|---|
| `tas doctor` | Full environment diagnosis. Changes nothing |
| `tas doctor --fix` | Diagnose, then apply the automatic fixes |
| `tas doctor --brief` | One line per check |
| `tas doctor --json` | JSON output for scripts and CI |
| `tas doctor --pkg <name>` | Deep check of one package's `build.sh` |
| `tas doctor --pkg <name> --fix` | Same, and fix what can be fixed |
| `tas doctor --modules` | Find missing Python or Node modules in installed packages |
| `tas doctor --modules <name>` | Same, for one package |
| `tas doctor --help` | Show the help |

> [!TIP]
> Run plain `tas doctor` first and read the result. Use `--fix` afterwards.

---

## What the full diagnosis checks

| Section | Checks |
|---|---|
| **System** | You are in Termux, CPU architecture, free storage |
| **Python** | Python version, pip, Textual, import path |
| **Tools** | `curl`, `git`, `dpkg`, `pkg`, `sha256sum` |
| **TAS Installation** | The `termux-app-store` binary and wrapper, the version, whether it can start, `tasctl` |
| **Repository** | `sources.list.d/tas.list`, the signing key, freshness of the APT lists |
| **Project** | `packages/`, `build-package.sh`, `termux-build`, a scan of all `build.sh` files (when you run it inside a clone) |
| **Build** | Incomplete builds, leftover `.deb` in `output/`, installed packages, missing modules |
| **Network** | Reaching the repository URL and the GitHub API |

Each result is marked OK, a warning or a failure, with the command to fix it.

---

## `--fix`: what it repairs

Fixes run only for checks that warn or fail and have a known remedy. Typical ones:

- `pkg install python`, `curl`, `git`, `dpkg` or `coreutils` when missing
- `pip install --upgrade textual` (or `pip install termux-app-store`) when broken
- `chmod +x` on the launcher or `build-package.sh`
- `pkg update` when APT lists are stale
- Repair of the APT repository file
- `pkg reinstall` for a package with missing Python modules, or `npm install --omit=dev` for Node ones
- Removing stale `.deb` files in `output/`

If there is no automatic fix, the doctor prints the manual steps. It does not remove your installed packages.

---

## `--pkg <name>`: diagnose one `build.sh`

Useful for contributors. It checks:

1. The file exists and is not empty
2. Bash syntax (`bash -n`)
3. All 7 required `TERMUX_PKG_*` fields
4. `VERSION` starts with a digit
5. `SHA256` is 64 hex characters (or `SKIP`)
6. Forbidden patterns (`sudo`, `apt-get`, hard-coded paths and similar)
7. `termux_step_make_install()` is present
8. `TERMUX_PKG_BUILD_IN_SRC` is consistent
9. Dependencies exist (`pkg info`)
10. `SRCURL` answers over HTTP

```bash
tas doctor --pkg mytool
tas doctor --pkg mytool --fix
```

## `--modules`: "it installs but crashes on start"

Scans the launcher scripts of installed Python and Node packages, finds imports that are missing, and suggests (or applies, with `--fix`) the repair.

```bash
tas doctor --modules
tas doctor --modules holehe --fix
```

---

## Which doctor do I use?

| Command | For |
|---|---|
| `tas doctor` | **Users:** your installation and installed packages |
| `tasctl doctor` | The controller's install, see [tasctl Reference](tasctl-Reference) |
| `termux-build doctor` | **Contributors:** do you have the tools to build packages? See [termux-build Tool](termux-build-Tool) |

## Sharing the result

When opening an issue, paste `tas doctor --brief`. See [Getting Help](Getting-Help).

Related: [Troubleshooting](Troubleshooting) · [CLI Reference](CLI-Reference)
