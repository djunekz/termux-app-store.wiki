# Termux App Store — Wiki

Welcome to the official wiki for **Termux App Store** — the offline-first, source-based TUI and CLI package manager built natively for Termux.

---

## Wiki Index

### Getting Started

| Page | Description |
|---|---|
| [Installation](Installation) | How to install Termux App Store |
| [Quick Start](Quick-Start) | First steps and a quick overview |
| [Uninstallation](Uninstallation) | How to cleanly remove TAS |

### Usage

| Page | Description |
|---|---|
| [TUI Guide](TUI-Guide) | Full guide to the TUI interface |
| [CLI Reference](CLI-Reference) | All CLI commands with examples |
| [Package Management](Package-Management) | Browse, install, update, and upgrade packages |

### Packages and Contributing

| Page | Description |
|---|---|
| [Package Structure](Package-Structure) | Required structure for every package |
| [How to Upload a Package](How-to-Upload-a-Package) | Submit your tool to the store |
| [Build Script Reference](Build-Script-Reference) | All `build.sh` variables explained |
| [termux-build Tool](termux-build-Tool) | Validation and lint tool guide |

### Architecture and Technical

| Page | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | How TAS works internally |
| [Build System](Build-System) | How `build-package.sh` works |
| [Binary Release](Binary-Release) | Multi-architecture binary build process |
| [tasctl Reference](tasctl-Reference) | TAS installation manager guide |

### Security and Privacy

| Page | Description |
|---|---|
| [Security Policy](Security-Policy) | Project security policy |
| [Privacy Policy](Privacy-Policy) | Privacy commitment and zero telemetry |
| [SHA256 Verification](SHA256-Verification) | How to verify binary checksums |

### Community

| Page | Description |
|---|---|
| [Contributing Guide](Contributing-Guide) | Full contribution guide |
| [Code of Conduct](Code-of-Conduct) | Community standards |
| [Governance](Governance) | Project decision structure |
| [FAQ](FAQ) | Frequently asked questions |
| [Troubleshooting](Troubleshooting) | Solutions to common problems |
| [Changelog](Changelog) | Version history |

---

## Quick Reference

```bash
# Install via pip (recommended)
pip install termux-app-store

# Install via script
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash

# Open TUI
termux-app-store

# List all packages
termux-app-store list

# Install a package
termux-app-store install <package-name>

# Auto-generate build.sh from a GitHub repo
./termux-build init https://github.com/user/repo

# Manage TAS itself
tasctl install
tasctl update
tasctl doctor

# Open the interactive guidebook
python3 guidebook.py
```

---

## Project Philosophy

> *"Local first. Control over convenience. Transparency over magic."*

- **Offline-first** — manage packages without a network connection
- **Source-based** — you see exactly what runs on your device
- **Privacy-first** — no account, no telemetry, no tracking
- **Community-driven** — built for and by the Termux community

---

## Maintainer

**Djunekz** — [github.com/djunekz](https://github.com/djunekz)

© Termux App Store — MIT License
