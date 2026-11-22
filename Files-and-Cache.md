# Files and Cache

What Termux App Store stores on your device, and where.

## Cache folder

`~/.cache/termux-app-store/` (or under `$XDG_CACHE_HOME` if you set it)

| Item | Purpose | Lifetime |
|---|---|---|
| `debs/` | Downloaded `.deb` files, named `<pkg>_<version>_<arch>.deb` | 7 days |
| `index.json` | Cached package index (offline fallback) | about 1 hour |
| `best-mirror.json` | The fastest mirror found | 24 hours |
| `path.json` | Remembered app location | until it changes |
| `history.json` | Activity history shown with `F4` | until you delete it |
| `settings.json` | TUI settings such as notifications | until you delete it |

Clear parts of it with `tas cache clear`. Delete everything with `rm -rf ~/.cache/termux-app-store`. Nothing in it is needed to keep your installed packages working.

## App files

| Install method | Location |
|---|---|
| pip | Python `site-packages` (`pip show -f termux-app-store`), commands in `$PREFIX/bin` |
| tasctl or install.sh | `$PREFIX/lib/.tas` plus launchers in `$PREFIX/bin` |
| Old tasctl install | `$PREFIX/lib/.tas.bak.<timestamp>` |

Commands: `termux-app-store`, `tas`, and with tasctl/install.sh also `tasctl`.

## APT repository files

| File | Content |
|---|---|
| `$PREFIX/etc/apt/sources.list.d/tas.list` | The repository entry |
| `$PREFIX/etc/apt/keyrings/termux-app-store.gpg` | The signing key |
| `$PREFIX/etc/apt/.tas-no-auto-repo` | Opt-out marker (after `uninstall-repo`) |
| `$PREFIX/etc/apt/.tas-repo-retry` | Retry timer after a failed automatic setup |

## Shortcuts

`~/.shortcuts/` (or `$TERMUX_SHORTCUTS_DIR`) holds launcher scripts created by the **Shortcut** button.

## Source builds

In a repository checkout: `build/<package>/` (temporary) and `output/<package>_<version>_<arch>.deb`.

Everything stays on your device. See [Privacy Policy](Privacy-Policy).

Related: [Package Management](Package-Management) · [Uninstallation](Uninstallation)
