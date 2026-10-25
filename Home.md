# Termux App Store Wiki

**Termux App Store** is a TUI and CLI package manager for [Termux](https://github.com/termux/termux-app) on Android. Browse community tools, install pre-built `.deb` packages that are checked against a SHA256 checksum, or build them from source with a `build.sh` recipe. No root, no account, no telemetry.

> [!NOTE]
> This wiki applies to **v0.9.1 and later**. Termux App Store is an independent project and is not affiliated with the official Termux project.

---

## Start Here

| I want to... | Go to |
|---|---|
| Install the app | [Installation](Installation) |
| Try it in a few minutes | [Quick Start](Quick-Start) |
| Look up a command | [CLI Reference](CLI-Reference) |
| Install, update or remove packages | [Package Management](Package-Management) |
| Add my own tool to the store | [How to Upload a Package](How-to-Upload-a-Package) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Understand how downloads are verified | [SHA256 Verification](SHA256-Verification) |

---

## Install in Three Lines

```bash
pkg install python
pip install termux-app-store
termux-app-store
```

`tas` is a shorthand for `termux-app-store`. Other install methods are described in [Installation](Installation).

---

## How an Install Works

```text
termux-app-store install <package>
        |
        v
  cached .deb?  --yes-->  verify SHA256  -->  dpkg -i
        | no
        v
  download from the fastest mirror
  (Cloudflare CDN, GitHub Pages, jsDelivr)
        |
        v
  verify SHA256 for your CPU architecture  -->  cache for 7 days  -->  dpkg -i
```

If no verified binary exists for your package and architecture, or you ask for it with `fix-install`, the package is built from source using its `build.sh`. See [Package Management](Package-Management).

---

## All Pages

### Getting Started

| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, three install methods, file locations |
| [Quick Start](Quick-Start) | First steps in five minutes |
| [Uninstallation](Uninstallation) | Remove the app, the APT repository and the cache |

### Using It

| Page | What it covers |
|---|---|
| [TUI Guide](TUI-Guide) | The interactive interface |
| [CLI Reference](CLI-Reference) | Every command, alias and environment variable |
| [Package Management](Package-Management) | Install, upgrade, uninstall, cache and mirrors |

### Packages and Contributing

| Page | What it covers |
|---|---|
| [Package Structure](Package-Structure) | What every package must contain |
| [How to Upload a Package](How-to-Upload-a-Package) | Submit your tool |
| [Build Script Reference](Build-Script-Reference) | `build.sh` variables |
| [termux-build Tool](termux-build-Tool) | Create, lint and review packages |

### Under the Hood

| Page | What it covers |
|---|---|
| [Architecture Overview](Architecture-Overview) | Components, data flow and CI |
| [Build System](Build-System) | How `build-package.sh` works |
| [Binary Release](Binary-Release) | How pre-built packages are produced |
| [tasctl Reference](tasctl-Reference) | The installation controller |

### Security and Privacy

| Page | What it covers |
|---|---|
| [Security Policy](Security-Policy) | Reporting, signing key and trust model |
| [SHA256 Verification](SHA256-Verification) | What is checked, and what is not |
| [Privacy Policy](Privacy-Policy) | What the project collects (nothing) |

### Community

| Page | What it covers |
|---|---|
| [Contributing Guide](Contributing-Guide) | How to contribute |
| [Code of Conduct](Code-of-Conduct) | Community standards |
| [Governance](Governance) | How decisions are made |
| [FAQ](FAQ) | Common questions |
| [Troubleshooting](Troubleshooting) | Fix common problems |
| [Changelog](Changelog) | Version history |

---

## Principles

- **Local first.** Installs run on your device, under your control.
- **Transparent.** Every package is a readable `build.sh` recipe.
- **Verified.** Downloads are refused without a trusted SHA256 checksum.
- **Private.** No account, no tracking, no telemetry.

> [!IMPORTANT]
> SHA256 detects corrupted or mismatched files. It is an integrity check, not a publisher signature, and it does not prove that a tool is safe. Read a package's `build.sh` before you install it.

---

[Repository](https://github.com/djunekz/termux-app-store) · [Releases](https://github.com/djunekz/termux-app-store/releases) · [Issues](https://github.com/djunekz/termux-app-store/issues) · [Discussions](https://github.com/djunekz/termux-app-store/discussions) · [Sponsor](https://saweria.co/redHh)

Maintained by [@djunekz](https://github.com/djunekz) · MIT License
