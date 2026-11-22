# Package Management

How installing, upgrading and removing really work, so you know what to expect.

---

## Where packages come from

Termux App Store has an **index** (`tools/index.json`) listing every package with its version, description, license, sizes, source URL and SHA256. The app downloads it, keeps a copy in `~/.cache/termux-app-store/index.json`, and falls back to that copy offline.

Each package is described by a small recipe, `packages/<name>/build.sh`. A GitHub Actions workflow builds it into a `.deb` for each CPU and publishes it to the project's GitHub Pages site.

---

## Installing

```bash
tas install <package>
```

### Fast install (default)

1. Find the package in the index.
2. Check the cache. If the `.deb` is there and fresh (7 days), use it.
3. Otherwise pick the fastest mirror and download the `.deb` for your CPU.
4. Verify its **SHA256** against a trusted checksum. No trusted checksum means no install of that binary.
5. Install with `dpkg -i`, then put the package on `apt-mark hold`.

### Source build (fallback)

If there is no verified pre-built `.deb` for your CPU, or the download fails verification, the app falls back to `build-package.sh`, which downloads the upstream source, checks its SHA256, builds, makes a `.deb` and installs it. You can force this with `tas fix-install <package>`.

Cancelling an install (`Ctrl+X` in the TUI) stops it and does **not** fall back to a source build. A `dpkg` failure is reported, not retried.

### Dependencies

Termux packages listed in `TERMUX_PKG_DEPENDS` are installed with `pkg` first (retried up to 5 times). If one still cannot be installed, the build stops with a clear message instead of failing later.

---

## Upgrading

```bash
tas update              # refresh the index
tas list --outdated     # what is behind
tas upgrade             # upgrade everything
tas upgrade <package>   # only one
```

Because installed packages are on hold, `pkg upgrade` skips them. Always use `tas upgrade`.

---

## Removing

```bash
tas uninstall <package>
```

This removes the package with `dpkg` and releases the hold.

---

## Mirrors

| Mirror | Notes |
|---|---|
| Cloudflare | Used as one of the fast CDN options |
| GitHub Pages | The origin of published `.deb` files |
| jsDelivr | CDN mirror |

`tas mirrors` measures them and the app picks the fastest. If one is down it tries the next.

## Cache

| Item | Detail |
|---|---|
| Location | `~/.cache/termux-app-store/debs/` |
| Name | `<package>_<version>_<arch>.deb` |
| Lifetime | 7 days |
| Commands | `tas cache info`, `tas cache clear` |

A cached file is verified again before use. A cached file that cannot be installed is deleted automatically.

---

## Tips

- Slow network? Run `tas mirrors` to see which mirror is best.
- Install failing? `tas doctor --pkg <package>`, then `tas fix-install <package>`.
- Want plain `pkg install`? Use the [APT Repository](APT-Repository).

Related: [SHA256 Verification](SHA256-Verification) · [Build System](Build-System) · [Troubleshooting](Troubleshooting)
