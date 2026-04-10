# Installation

Complete installation guide for Termux App Store on Android with Termux.

---

## Requirements

| Requirement | Minimum Version | How to Check |
|---|---|---|
| Termux | Latest (F-Droid) | `termux-info` |
| Python | 3.8+ | `python --version` |
| curl | Any | `curl --version` |
| git | Any | `git --version` |

Use Termux from **F-Droid**, not from the Google Play Store. The Play Store version is no longer maintained.

---

## Method 1 — pip (Recommended)

The simplest and most reliable method:

```bash
pkg install python
pip install termux-app-store
```

After installation, run:

```bash
termux-app-store        # Open TUI
termux-app-store -h     # Show CLI help
```

---

## Method 2 — Automatic Installer Script

```bash
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash
```

The script automatically:
1. Checks dependencies
2. Downloads Termux App Store
3. Sets up PATH
4. Verifies the installation

---

## Method 3 — Manual via Git

Suitable if you want full control or plan to contribute:

```bash
git clone https://github.com/djunekz/termux-app-store
cd termux-app-store
./tasctl install
```

Or run directly from source:

```bash
git clone https://github.com/djunekz/termux-app-store
cd termux-app-store
pip install textual
python termux-app-store.py
```

---

## Method 4 — Binary Release

Download a precompiled binary that does not require Python:

```bash
ARCH=$(uname -m)
curl -L "https://github.com/djunekz/termux-app-store/releases/latest/download/termux-app-store-${ARCH}" \
  -o termux-app-store
chmod +x termux-app-store
mv termux-app-store $PREFIX/bin/
termux-app-store
```

Not sure of your architecture? Run `uname -m` to check.

---

## File Locations After Install

| Path | Description |
|---|---|
| `$PREFIX/bin/termux-app-store` | Main executable symlink |
| `$PREFIX/lib/.tas/` | Installation directory |
| `$PREFIX/lib/.tas/packages/` | Package definitions |
| `$PREFIX/lib/.tas/build-package.sh` | Build engine |
| `$PREFIX/lib/.tas/tools/` | Helper tools including termux-build |

---

## Verify the Installation

```bash
termux-app-store version
termux-app-store help
termux-app-store list
```

---

## Verify SHA256 (Binary Only)

Always verify the checksum before running a downloaded binary:

```bash
curl -L https://github.com/djunekz/termux-app-store/releases/latest/download/SHA256SUMS -o SHA256SUMS
sha256sum -c SHA256SUMS
```

An `OK` result means the binary has not been tampered with.

---

## Install Troubleshooting

| Error | Fix |
|---|---|
| `command not found: termux-app-store` | Restart Termux or run `hash -r` |
| `Permission denied` | `chmod +x $PREFIX/bin/termux-app-store` |
| `ModuleNotFoundError: textual` | `pip install textual` |
| `Unsupported architecture` | Check with `uname -m` |

---

## After Installation

- Run `termux-app-store` to open the TUI
- Read [Quick Start](Quick-Start) for first steps
- See [CLI Reference](CLI-Reference) for all commands
- Use `tasctl doctor` to verify the environment

---

## See Also

- [Quick Start](Quick-Start)
- [Uninstallation](Uninstallation)
- [tasctl Reference](tasctl-Reference)
- [Troubleshooting](Troubleshooting)
