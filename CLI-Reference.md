# CLI Reference

Every command of `termux-app-store` (short: `tas`). Run `tas help` for a quick summary, or `tas guide` for the built-in manual.

```text
termux-app-store <command> [options]
```

With no command, the [TUI](TUI-Guide) opens.

---

## Quick table

| Command | Aliases | What it does |
|---|---|---|
| `list` | `-l`, `-L` | List packages and their status |
| `search <word>` | `find`, `-f`, `-s` | Search names and descriptions |
| `show <pkg>` | | Show package details |
| `install <pkg...>` | `i`, `-i` | Install one or more packages |
| `uninstall <pkg...>` | `remove`, `un` | Remove packages |
| `update` | | Refresh the index and check for updates |
| `upgrade [pkg]` | | Upgrade outdated packages (or one package) |
| `fix-install <pkg>` | `-fi`, `--fix-install` | Install by building from source |
| `cache <sub>` | `-c` | Manage the `.deb` cache |
| `mirrors` | `-m` | Test mirror speed |
| `doctor` | | Diagnose and repair |
| `guide` | `guidebook` | Built-in manual |
| `install-repo` | | Add the signed APT repository |
| `uninstall-repo` | | Remove it |
| `version` | `-v` | Show versions |
| `help` | `-h`, `--help` | Help |

Short forms work for the filters too: `tas --installed` and `tas --outdated` are the same as `tas list --installed` and `tas list --outdated`.

---

## Commands in detail

### `list`

```bash
tas list                 # all packages
tas list --installed     # only installed ones
tas list --outdated      # only installed ones with a newer version
```

Status values: `not installed`, `up-to-date`, `update available`.

### `search`

```bash
tas search python
```

Matches the package name and description, case-insensitive.

### `show`

```bash
tas show aichat
```

Prints the description, version, maintainer, license, homepage and dependencies, plus the install status.

### `install`

```bash
tas install tdoc
tas install tdoc ttyper aichat
```

Fast install first (pre-built `.deb`, SHA256-checked, `dpkg -i`). If no verified binary exists, the package is built from source. Installed packages are put on `apt-mark hold`, so `pkg upgrade` will not replace them behind your back. Use `tas upgrade` instead.

### `uninstall`

```bash
tas uninstall tdoc
```

Removes the package and its hold.

### `update`

```bash
tas update
```

Refreshes the index from the best mirror, removes local package folders that are no longer in the index, checks for a new app version and prints which installed packages are outdated.

### `upgrade`

```bash
tas upgrade              # everything outdated
tas upgrade tdoc         # just one package
```

### `fix-install`

```bash
tas fix-install tdoc
```

Skips the pre-built `.deb` and runs the source build. Use it when a fast install fails or the binary does not suit your device.

### `cache`

```bash
tas cache info           # how many .deb files and how much space
tas cache clear          # delete cached .deb files
```

Cached `.deb` files are reused for 7 days.

### `mirrors`

```bash
tas mirrors
```

Tests the mirrors (Cloudflare, GitHub Pages, jsDelivr) and shows which one is reachable and will be used. The fastest one is remembered for 24 hours.

### `doctor`

```bash
tas doctor
tas doctor --fix
tas doctor --pkg tdoc
```

Full options are in the [Doctor Guide](Doctor-Guide).

### `guide`

```bash
tas guide
tas guide --lang id      # Indonesian
```

See [Guidebook](Guidebook).

### `install-repo` / `uninstall-repo`

```bash
tas install-repo
tas uninstall-repo
```

Add or remove the signed APT repository, then run `pkg update` to apply. `uninstall-repo` also stops the automatic re-adding. See [APT Repository](APT-Repository).

### `version`

```bash
tas version
```

Shows the installed version and the latest available one.

---

## Exit codes and scripting

Commands exit with `0` on success and a non-zero code on failure, so they work in scripts:

```bash
tas update && tas upgrade
```

`tas doctor --json` prints machine-readable output.

---

## Related tools

| Tool | For |
|---|---|
| [`tasctl`](tasctl-Reference) | Installing and updating the app itself |
| [`termux-build`](termux-build-Tool) | Creating and checking packages |
| [`pkg-scaffold.py`](Package-Scaffold-Wizard) | Writing a `build.sh` interactively |
| [`build-tester.py`](Build-Tester) | Dry-run checks of a package |

Related: [Package Management](Package-Management) · [Environment Variables](Environment-Variables)
