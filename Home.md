# Termux App Store Wiki

**Termux App Store** is a package manager for [Termux](https://github.com/termux/termux-app) on Android. It has a full-screen interface (TUI) and normal commands (CLI). You can browse community tools, install them in seconds from pre-built `.deb` files, or build them from source. No root, no account, no telemetry.

> [!NOTE]
> This wiki matches **v0.12.6** and the changes after it. Termux App Store is an independent project and is not affiliated with the official Termux project.

---

## New here? Start with these three pages

| I want to... | Go to |
|---|---|
| Install the app | [Installation](Installation) |
| Install my first package in five minutes | [Quick Start](Quick-Start) |
| Understand the words used in this wiki | [Glossary](Glossary) |

## Install in three lines

```bash
pkg install python
pip install termux-app-store
tas
```

`tas` is a short name for `termux-app-store`. Run it with no arguments to open the interface, or with a command such as `tas list`.

---

## Find what you need

| I want to... | Go to |
|---|---|
| Use the interactive interface | [TUI Guide](TUI-Guide) |
| Look up a command | [CLI Reference](CLI-Reference) |
| Install, upgrade or remove packages | [Package Management](Package-Management) |
| See which packages exist | [Package Catalog](Package-Catalog) |
| Check my setup or repair a broken package | [Doctor Guide](Doctor-Guide) |
| Fix an error | [Troubleshooting](Troubleshooting) |
| Add my own tool to the store | [How to Upload a Package](How-to-Upload-a-Package) |
| Know how downloads are verified | [SHA256 Verification](SHA256-Verification) |
| Ask for help | [Getting Help](Getting-Help) |

---

## How an install works

```text
tas install <package>
      |
      v
 cached .deb?  --yes-->  verify SHA256  -->  dpkg -i
      | no
      v
 pick the fastest mirror (Cloudflare, GitHub Pages, jsDelivr)
      |
      v
 download .deb  -->  verify SHA256 for your CPU  -->  cache 7 days  -->  dpkg -i
      |
      v
 no verified binary?  -->  build from source with the package's build.sh
```

Details: [Package Management](Package-Management).

---

## All pages

### Getting started
| Page | What it covers |
|---|---|
| [Installation](Installation) | Requirements, three install methods, where files go |
| [Quick Start](Quick-Start) | First steps |
| [Glossary](Glossary) | Plain-language explanations of terms |
| [Uninstallation](Uninstallation) | Remove the app, the APT repository and the cache |

### Using the app
| Page | What it covers |
|---|---|
| [TUI Guide](TUI-Guide) | Buttons, keys, dialogs, history, shortcuts |
| [CLI Reference](CLI-Reference) | Every command and alias |
| [Package Management](Package-Management) | Install, upgrade, remove, mirrors, cache |
| [Package Catalog](Package-Catalog) | The packages available today |
| [Doctor Guide](Doctor-Guide) | `tas doctor` checks and fixes |
| [Guidebook](Guidebook) | The built-in `tas guide` manual |
| [APT Repository](APT-Repository) | Install packages with plain `pkg install` |
| [Environment Variables](Environment-Variables) | Every setting you can override |
| [Files and Cache](Files-and-Cache) | What is stored where |
| [Accessibility](Accessibility) | What works, what does not, tips |

### Contributing a package
| Page | What it covers |
|---|---|
| [How to Upload a Package](How-to-Upload-a-Package) | The full pull request walkthrough |
| [Package Scaffold Wizard](Package-Scaffold-Wizard) | `pkg-scaffold.py`, write `build.sh` by answering questions |
| [Package Structure](Package-Structure) | Folder layout and naming rules |
| [Build Script Reference](Build-Script-Reference) | Every `build.sh` variable and hook, with recipes |
| [termux-build Tool](termux-build-Tool) | Create, lint and review packages |
| [Build Tester](Build-Tester) | `build-tester.py` dry-run checks |

### How it works inside
| Page | What it covers |
|---|---|
| [Architecture Overview](Architecture-Overview) | Components and data flow |
| [Build System](Build-System) | What `build-package.sh` does |
| [Binary Release](Binary-Release) | How pre-built packages are made and published |
| [CI and Automation](CI-and-Automation) | GitHub Actions workflows |
| [tasctl Reference](tasctl-Reference) | The installation controller |
| [Development Guide](Development-Guide) | Set up, test, lint, release |

### Security and privacy
| Page | What it covers |
|---|---|
| [Security Policy](Security-Policy) | Reporting, signing key, trust model |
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
| [Getting Help](Getting-Help) | Where to ask, what to include |
| [Changelog](Changelog) | Version history |

---

## Principles

- **Local first.** Installs run on your device, under your control.
- **Transparent.** Every package is a readable `build.sh` recipe.
- **Verified.** Downloads are refused without a trusted SHA256 checksum.
- **Private.** No account, no tracking, no telemetry.

> [!IMPORTANT]
> SHA256 detects corrupted or mismatched files. It is an integrity check, not a publisher signature, and it does not prove a tool is safe. Read a package's `build.sh` before you install it.

[Repository](https://github.com/djunekz/termux-app-store) · [Releases](https://github.com/djunekz/termux-app-store/releases) · [Issues](https://github.com/djunekz/termux-app-store/issues) · [Discussions](https://github.com/djunekz/termux-app-store/discussions) · [Sponsor](https://saweria.co/redHh)

Maintained by [@djunekz](https://github.com/djunekz) · MIT License
