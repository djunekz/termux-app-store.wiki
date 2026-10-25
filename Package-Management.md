# Package Management

How to find, install, upgrade and remove packages, and how Termux App Store decides between a binary and a source build.

---

## Package Status

The list and the TUI label every package:

| Badge | Meaning |
|---|---|
| **NEW** | Added in the last 7 days |
| **UPDATE** | A newer version is available |
| **INSTALLED** | The installed version is up to date |
| **UNSUPPORTED** | A dependency is not available in Termux |

---

## Find Packages

```bash
termux-app-store list
termux-app-store search <query>
termux-app-store show <package>
```

---

## Install

```bash
termux-app-store install <package>
termux-app-store install pkg1 pkg2 pkg3
```

Packages are installed one after another and a summary is printed at the end.

### Fast Install (Default)

1. The local cache is checked first. A cached `.deb` is verified again before every install.
2. If it is not cached, the `.deb` is downloaded from the fastest reachable mirror.
3. The SHA256 for your CPU architecture must match.
4. The file is cached for 7 days and installed with `dpkg`. If `dpkg` reports missing dependencies, `apt-get install -f` runs and the install is retried.

If no trusted checksum is available, the binary is **refused** and nothing is installed.

### Source Build

```bash
termux-app-store fix-install <package>
```

Builds the package from its `build.sh` with `build-package.sh`, which ships inside the pip package, so no extra download is needed. A missing recipe is downloaded only if it matches the `recipe_sha256` in the index.

| Situation | Use |
|---|---|
| Normal install | `install` |
| No verified binary for your architecture | `fix-install` |
| You want to build and review it yourself | `fix-install` |

---

## Update and Upgrade

```bash
termux-app-store update
termux-app-store upgrade
termux-app-store upgrade <package>
```

`update` refreshes the index and checks the app core. `upgrade` installs newer versions of installed packages.

---

## Uninstall

```bash
termux-app-store uninstall <package>
termux-app-store uninstall pkg1 pkg2
```

Installed packages are normal Termux (`dpkg`) packages, so `pkg uninstall <package>` also works.

---

## Mirrors

Binaries are served from a pool of mirrors, tried fastest first:

| Mirror | Address |
|---|---|
| Cloudflare CDN | `termux-app-store.pages.dev` |
| GitHub Pages | `djunekz.github.io/termux-app-store` |
| jsDelivr | `cdn.jsdelivr.net/gh/djunekz/termux-app-store@gh-pages` |

```bash
termux-app-store mirrors
```

Raw GitHub is not a `.deb` mirror.

---

## Cache

Downloaded packages are cached for 7 days in `~/.cache/termux-app-store/debs/`.

```bash
termux-app-store cache info
termux-app-store cache clear
```

Clear the cache when a cached file seems wrong or you need disk space.

---

## Before You Install

> [!IMPORTANT]
> A SHA256 match proves the file is the one the index describes, not that the tool is safe. Check what a package does with `termux-app-store show <package>` and read its `build.sh` in the repository. See [SHA256 Verification](SHA256-Verification).

---

Related: [CLI Reference](CLI-Reference) · [Package Structure](Package-Structure) · [Troubleshooting](Troubleshooting)
