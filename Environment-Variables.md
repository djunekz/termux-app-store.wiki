# Environment Variables

Settings you can override. Most people never need any of them.

```bash
export NAME=value        # current session
# add the same line to ~/.bashrc to keep it
```

## For everyone

| Variable | Effect |
|---|---|
| `TAS_NO_AUTO_REPO=1` | Do not add the APT repository automatically on first run. See [APT Repository](APT-Repository) |
| `XDG_CACHE_HOME` | Move the cache folder to `$XDG_CACHE_HOME/termux-app-store` |
| `TERMUX_SHORTCUTS_DIR` | Folder where the **Shortcut** button writes launchers (default `~/.shortcuts`) |
| `TERMUX_APP_STORE_HOME` | Point the app at a source checkout (a folder containing `packages/`) |

## Developers

| Variable | Effect |
|---|---|
| `TERMUX_APP_STORE_MODE` | Force package mode: `local` (read `packages/` on disk) or `remote` (use the index). By default it is detected |
| `TAS_KEY_FPR` | Override the pinned APT key fingerprint (for testing a different key) |
| `TERMUX_APP_STORE_BUILD_SH_SHA256` | Pin the SHA256 of a downloaded `build-package.sh` |
| `PREFIX` | Termux prefix (normally `/data/data/com.termux/files/usr`) |

`.env.example` in the repository lists more (`TERMUX_APP_STORE_GITHUB_REPO`, `TERMUX_APP_STORE_INDEX_BRANCH`, `TERMUX_APP_STORE_INDEX_URL`). Copy it to `.env` when you need to change them.

## Safety overrides: avoid

| Variable | Effect |
|---|---|
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_RECIPE=1` | Allow a recipe with no checksum in the index |
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_BUILD_SH=1` | Allow an unpinned `build-package.sh` download |
| `TAS_ALLOW_NO_CHECKSUM=1` | Let `install.sh` proceed without a release checksum |

These turn off protections. Use them only after reading the file yourself. They are not supported configurations. See [SHA256 Verification](SHA256-Verification).

Related: [Files and Cache](Files-and-Cache) · [Troubleshooting](Troubleshooting)
