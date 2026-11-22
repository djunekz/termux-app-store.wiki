# Troubleshooting

Find your problem in the table, then jump to the fix.

> [!TIP]
> First, run `tas doctor`. It finds and explains most problems. Add `--fix` to repair what it can. See [Doctor Guide](Doctor-Guide).

| Problem | Section |
|---|---|
| `command not found` | [Command not found](#command-not-found) |
| Version looks old after updating | [Wrong copy is running](#wrong-copy-is-running-or-version-looks-old) |
| `Permission denied` | [Permission denied](#permission-denied) |
| `Unsupported architecture` | [Unsupported architecture](#unsupported-architecture) |
| Textual or Python errors | [Python and Textual](#python-and-textual-errors) |
| `Package not found` | [Package not found](#package-not-found) |
| Install fails or is slow | [Fast install fails](#fast-install-fails) |
| `SHA256 mismatch` | [Checksum errors](#checksum-errors) |
| Build fails | [Source build fails](#source-build-fails) |
| APT or signing key warnings | [APT repository](#apt-repository-and-signing-key-problems) |
| Downloads time out | [Network issues](#network-issues) |
| `git clone` is slow | [Git clone](#git-clone-is-slow-or-too-large) |
| Screen looks broken | [UI issues](#ui-issues) |
| Moved or stale folder | [Cache and paths](#moved-folder-cache-and-path-issues) |
| Nothing works | [Clean reinstall](#clean-reinstall) |

## Quick diagnosis

```bash
tas version            # installed version
uname -m               # CPU architecture
which termux-app-store # which copy runs
tas mirrors            # are the mirrors reachable?
tas doctor --brief     # one line per check
```

Keep things current. Many problems are fixed in newer releases:

```bash
pip install --upgrade termux-app-store
tas update
```

---

## Command not found

```text
termux-app-store: command not found
```

```bash
hash -r
termux-app-store version
ls $PREFIX/bin/termux-app-store $PREFIX/bin/tas
```

pip install: `pip show termux-app-store`, then `pip install --force-reinstall termux-app-store`. tasctl or install.sh install with a missing file: reinstall ([Clean reinstall](#clean-reinstall)). Opening a new Termux session also refreshes the path.

## Wrong copy is running or version looks old

The pip install and the tasctl/install.sh install can both put a `termux-app-store` command in `$PREFIX/bin`. The one written last runs.

```bash
which termux-app-store
pip uninstall termux-app-store   # remove the pip copy
tasctl uninstall                 # remove the tasctl copy
```

Then reinstall with **one** method.

## Permission denied

```bash
chmod +x $PREFIX/bin/termux-app-store
```

Run Termux as its normal user (not inside proot). The app never needs root.

## Unsupported architecture

Check `uname -m`. Supported: `aarch64` (recommended), `armv7l`, `x86_64`. If a pre-built `.deb` does not exist for your CPU, build from source:

```bash
tas fix-install <package>
```

## Python and Textual errors

```text
ModuleNotFoundError: No module named 'textual'
```

Needs Python 3.10+ and Textual 8.0.0+.

```bash
pkg install python -y
pip install --upgrade textual
```

The CLI works without the TUI, so `tas list` and `tas install <pkg>` still work while you fix it.

## Package not found

1. Check spelling: `tas search <part>` or `tas list`. Names use `-`, never spaces.
2. Refresh the index (it is cached about an hour): `tas update`.
3. A package added very recently may need a little time for the index to regenerate.

`packages/ not found` only happens in a source checkout with a missing `packages/` folder.

## Fast install fails

| Message | Meaning and fix |
|---|---|
| `Verified pre-built .deb not available for this package/arch` | No trusted binary. The app falls back to a source build, or run `tas fix-install <pkg>` |
| Slow or unreachable mirror | `tas mirrors`. The fastest mirror is remembered 24 hours |
| Bad cached file | It is removed automatically after 7 days or on a checksum failure. Or run `tas cache clear` |
| `dpkg install failed` | A dependency is probably missing: `apt-get install -f`, retry. Still failing: `tas fix-install <pkg>` |

## Checksum errors

```text
SHA256 mismatch - file corrupt or tampered
```

Usually a partial download, a stale mirror, or a package just rebuilt.

```bash
tas cache clear
tas update
tas install <package>
```

Still failing? Try later, or `tas fix-install <package>`. If it repeats, open a Bug Report with the package, version, CPU and full message. If you suspect tampering, report it privately ([Security Policy](Security-Policy)).

## Source build fails

Read the log. The **first** error is usually the real cause. Common causes: missing dependency, outdated `build.sh`, network interruption or HTTP 404, moved upstream source, checksum no longer matching.

- Install what the log names: `pkg install <name>`
- Check the recipe: `tas doctor --pkg <name>`
- Python or Node tool crashes on start: `tas doctor --modules <name> --fix`

| Message | Fix |
|---|---|
| `build-package.sh not found` | `pip install --upgrade termux-app-store` (the script ships inside) |
| `build-package.sh SHA256 mismatch - refusing to run it` or syntax check failed | Safety feature. Update to the latest release. Do not bypass unless you read the script |
| `Recipe refused: no checksum in the index` | `tas update`. Only set `TERMUX_APP_STORE_ALLOW_UNVERIFIED_RECIPE=1` after reading the recipe |
| `FATAL ... missing dependencies` | Slow or rate-limited Termux mirror (HTTP 429): `pkg update` and `termux-change-repo`, then retry |

## APT repository and signing key problems

Repository line: `deb [signed-by=$PREFIX/etc/apt/keyrings/termux-app-store.gpg] https://djunekz.github.io/termux-app-store termux main`

| Symptom | Fix |
|---|---|
| `NO_PUBKEY`, `not signed`, `InRelease could not be verified` | `tasctl install-repo` (or `tas install-repo`, then `pkg update`), or `tas doctor --fix` |
| An old `[trusted=yes]` entry | The doctor warns and `--fix` migrates it to `signed-by`. Never add `[trusted=yes]` |
| Key rejected | Only the pinned fingerprint `D39134A177717A5BEBEEAE7105D70CDBB6D80295` is accepted. Retry once. If rejected again, do not work around it. Report privately |
| `Repository added, but pkg update failed` | Usually a mirror or network issue. Fix it and run `pkg update` |
| Remove it | `tasctl uninstall-repo` or `tas uninstall-repo` |

See [APT Repository](APT-Repository).

## Network issues

```text
curl: (6) Could not resolve host
```

- Check connection and DNS
- `tas mirrors`
- `termux-change-repo` then `pkg update` (also helps with HTTP 429)
- Try without a VPN or proxy, or retry later

The interface works offline, and a verified cached `.deb` can be reinstalled without downloading.

## Git clone is slow or too large

The repository has a large `gh-pages` branch holding published `.deb` files. You do not need it.

```bash
git clone --depth 1 --single-branch --branch master https://github.com/djunekz/termux-app-store
```

Need history without every file? `git clone --filter=blob:none --single-branch --branch master <url>`. Later: `git fetch --unshallow`. Only want to use the app? `pip install termux-app-store`, no git needed.

Weak connection:

```bash
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999
git config --global http.version HTTP/1.1
```

An interrupted clone cannot be resumed: delete the folder and clone again.

## UI issues

Symptoms: panel does not update, Enter does nothing, freezing, broken borders. Causes: terminal too small, outdated Textual, several installs at once.

- Enlarge the window or reduce the font
- Restart Termux
- One install at a time
- `pip install --upgrade textual`
- Use the CLI. Every TUI action has a command

In many terminals `Ctrl+I` is the same key as `Tab`, so it may not work as Install. Click the button, use the command palette (`Ctrl+P`) or the CLI. See [TUI Guide](TUI-Guide) and [Accessibility](Accessibility).

## Moved folder, cache and path issues

The app finds its own location. If a source checkout still fails: `export TERMUX_APP_STORE_HOME=/path/to/termux-app-store` (it must contain `packages/`). To reset the cache: `tas cache clear` or `rm -rf ~/.cache/termux-app-store`. See [Files and Cache](Files-and-Cache).

## Clean reinstall

```bash
pip uninstall termux-app-store          # pip install
tasctl uninstall                        # tasctl / install.sh install
rm -rf ~/.cache/termux-app-store        # optional
```

Then install again ([Installation](Installation)). Always from `djunekz/termux-app-store`. The installers refuse an unconfirmed source.

## Still stuck?

[Getting Help](Getting-Help): what to include in your report.
