# Quick Start

A fast introduction to get productive with Termux App Store immediately.

---

## Step 1 — Install

The recommended method is via pip:

```bash
pkg install python
pip install termux-app-store
```

Alternatively, install via script:

```bash
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash
```

Or clone manually:

```bash
git clone https://github.com/djunekz/termux-app-store
cd termux-app-store
./tasctl install
```

---

## Step 2 — Open the TUI

```bash
termux-app-store
```

The TUI shows a package list on the left and a detail panel on the right. Navigate with arrow keys or touch. Status badges indicate the state of each package:

- `NEW` — recently added (under 7 days)
- `UPDATE` — a newer version is available
- `INSTALLED` — installed and up to date
- `UNSUPPORTED` — a dependency is not available in Termux

---

## Step 3 — Browse Packages

Inside the TUI, type any keyword to filter the list in real time.

Via CLI:

```bash
termux-app-store list
termux-app-store show baxter
```

---

## Step 4 — Install a Package

```bash
termux-app-store install baxter
# Short form:
termux-app-store i baxter
```

---

## Step 5 — Update Packages

```bash
# Update all installed packages
termux-app-store upgrade

# Update one specific package
termux-app-store upgrade baxter
```

---

## Common Commands

| Command | Function |
|---|---|
| `termux-app-store` | Open TUI |
| `termux-app-store list` | List all packages |
| `termux-app-store show <pkg>` | Show package details |
| `termux-app-store install <pkg>` | Install a package |
| `termux-app-store upgrade` | Upgrade all packages |
| `termux-app-store version` | Check TAS version |
| `termux-app-store help` | Show all commands |

---

## Manage TAS Itself

Use `tasctl` to install, update, or remove Termux App Store as an application:

```bash
tasctl install      # Install TAS
tasctl update       # Update TAS to latest
tasctl uninstall    # Remove TAS
tasctl doctor       # Diagnose environment
```

---

## Add a Package from a GitHub Repo

The `termux-build init` command auto-detects a GitHub repository and generates a complete `build.sh`:

```bash
./termux-build init https://github.com/user/repo
```

It detects the build method, scans dependencies, computes SHA256, and optionally runs a test build.

---

## Read the Guidebook

An interactive terminal guidebook is included:

```bash
python3 guidebook.py
```

It covers installation, all tools, contributing, and more — in English or Indonesian.

---

## Next Steps

- [TUI Guide](TUI-Guide) — full TUI feature reference
- [CLI Reference](CLI-Reference) — all CLI commands
- [How to Upload a Package](How-to-Upload-a-Package) — share your tool
- [tasctl Reference](tasctl-Reference) — manage TAS itself
- [termux-build Tool](termux-build-Tool) — validate and create packages
