# APT Repository

Termux App Store publishes a **signed APT repository**. Once it is added, you can install its packages with Termux's normal tools:

```bash
pkg install <package>
```

---

## How it is added

| Method | When |
|---|---|
| Automatic | The first time you run `termux-app-store` or `tas` |
| With tasctl | During `tasctl install` |
| With install.sh | During `bash install.sh` (a failure is only a warning) |
| Manually | `tas install-repo` |

It writes two files under `$PREFIX/etc/apt/`:

| File | Content |
|---|---|
| `sources.list.d/tas.list` | `deb [signed-by=…/termux-app-store.gpg] https://djunekz.github.io/termux-app-store termux main` |
| `keyrings/termux-app-store.gpg` | The project's public signing key |

APT verifies packages with that key, so the repository is **not** added with `[trusted=yes]`. After it is added, run `pkg update` to activate it.

> [!WARNING]
> Never add the repository with `[trusted=yes]`. That turns off signature checking.

## Remove it

```bash
tas uninstall-repo
```

This removes `tas.list` and the key, and writes an opt-out marker (`$PREFIX/etc/apt/.tas-no-auto-repo`) so the app will not add it again by itself. Run `pkg update` afterwards. Run `tas install-repo` to opt back in; that removes the marker.

## Turn off the automatic setup

```bash
export TAS_NO_AUTO_REPO=1
```

Put it in `~/.bashrc` to make it permanent.

## Key fingerprint

Before it is installed, the downloaded key must match a pinned fingerprint, otherwise it is rejected:

```text
D39134A177717A5BEBEEAE7105D70CDBB6D80295
```

Developers can override it with `TAS_KEY_FPR` (see [Environment Variables](Environment-Variables)). If the download fails, the app waits 6 hours before trying again automatically.

## Which should I use: `pkg install` or `tas install`?

| | `pkg install` | `tas install` |
|---|---|---|
| Signature check | APT signature | SHA256 of the `.deb` |
| Works for | Packages in the repository | Every package in the index, with source-build fallback |
| Upgrades | `pkg upgrade` | `tas upgrade` (packages are held) |

Pick one way per package so upgrades stay predictable.

Related: [Security Policy](Security-Policy) · [Installation](Installation)
