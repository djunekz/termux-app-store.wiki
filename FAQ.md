# FAQ — Frequently Asked Questions

---

## General

### What is Termux App Store?

Termux App Store (TAS) is a package manager with a TUI and CLI interface for Termux. It lets you browse, install, and update tools from one place — offline, transparently, and without telemetry.

---

### How is TAS different from `pkg` or `apt`?

| | `pkg` / `apt` | Termux App Store |
|---|---|---|
| Source | Official Termux repos | Community packages |
| Interface | CLI only | TUI + CLI |
| Builds | Pre-compiled binaries | Source-based |
| Privacy | Standard | Zero telemetry |
| Offline | Requires index update | Offline-first |

TAS does not replace `pkg` — both can be used at the same time.

---

### Is TAS free?

Yes. 100% free and open source under the MIT license.

---

### Does it require an internet connection?

- Browsing the package list: No
- Installing a package: Yes, to download the source
- Updating the index: Yes

---

### Do I need a GitHub account to use TAS?

No. You can install and use TAS without any account.

---

## Installation

### Which Termux version is supported?

Use Termux from **F-Droid**. The Google Play Store version is no longer maintained.

---

### How do I install TAS?

```bash
# Recommended
pip install termux-app-store

# Via script
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash
```

---

### How do I update TAS itself?

```bash
tasctl update
```

---

### How do I uninstall TAS?

```bash
pip uninstall termux-app-store
# or
./tasctl uninstall
```

---

## Packages

### How do I install a package?

```bash
termux-app-store install package-name
termux-app-store i package-name
```

---

### Why does a package show UNSUPPORTED?

The `UNSUPPORTED` badge appears when a required dependency is not available in your Termux repository. Common reasons: architecture not supported, or the dependency is desktop-only (e.g. GTK, systemd, X11 tools like zenity).

---

### Is it safe to install packages from TAS?

All packages in TAS:
- Are built from public source code
- Must pass a PR review before being added
- Must have a valid SHA256 checksum
- Are automatically validated by CI on every PR

Reading `build.sh` before installing is always an option.

---

### How do I submit my own tool?

See [How to Upload a Package](How-to-Upload-a-Package) for the full guide.

---

### How long does PR review take?

Typically 1 to 3 business days depending on the queue and complexity.

---

## Technical

### What is `guidebook.py`?

`guidebook.py` is an interactive terminal guide included with TAS. Run it with:

```bash
python3 guidebook.py
```

It covers installation, all tools, contributing steps, and more — in English or Indonesian, with a pager so it works on any screen size.

---

### What does `termux-build init` do?

`termux-build init` auto-detects a GitHub repository and generates a complete `build.sh`. It handles metadata, build method detection, dependency scanning, SHA256 computation, and optional test builds.

---

### What does `tasctl doctor` check?

CPU architecture compatibility, Python and pip availability, Textual installation, curl availability, TAS install status, wrapper script integrity, and the presence of the `packages/` directory.

---

### Is any data sent to a server?

No. TAS is offline-first with zero telemetry. The only outbound connections are downloads of source code from URLs listed in `build.sh`, which you can inspect.

---

### Where are packages installed?

In the standard Termux prefix:

```
/data/data/com.termux/files/usr/
```

---

## Contributing

### How do I report a bug?

Open a [GitHub Issue](https://github.com/djunekz/termux-app-store/issues) using the Bug Report template.

---

### How do I request a new feature?

Open a [GitHub Issue](https://github.com/djunekz/termux-app-store/issues) using the Feature Request template.

---

### Can I become a maintainer?

Active contributions through PRs, reviews, and issue participation are the path to maintainer status. Contact @djunekz if interested.

---

## See Also

- [Troubleshooting](Troubleshooting)
- [Contributing Guide](Contributing-Guide)
- [Installation](Installation)
