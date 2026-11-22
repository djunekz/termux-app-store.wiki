# Uninstallation

How to remove Termux App Store, and what is left behind.

---

## Remove the app

| Installed with | Command |
|---|---|
| pip | `pip uninstall termux-app-store` |
| tasctl or install.sh | `tasctl uninstall` |
| Any (from a clone) | `bash uninstall.sh` asks for confirmation, then removes the launchers in `$PREFIX/bin`, the installation folder, the lines it added to `~/.bashrc` / `~/.zshrc` and the cache |

Manual removal:

```bash
rm -f $PREFIX/bin/termux-app-store $PREFIX/bin/tas $PREFIX/bin/tasctl
rm -rf $PREFIX/lib/.tas
rm -rf ~/.cache/termux-app-store
```

---

## Things uninstalling the app does not do

- **Packages stay installed.** Remove them first with `termux-app-store uninstall <package>` if you want them gone.
- **A pip uninstall keeps the cache and the APT repository entry.** Remove them separately (below).

## Remove the APT repository

```bash
tasctl uninstall-repo          # runs pkg update for you
termux-app-store uninstall-repo   # then run: pkg update
```

This deletes `tas.list` and the key, and creates an opt-out marker so the app does **not** add the repository again by itself. Run `pkg update` afterwards. Run `install-repo` later to undo the opt-out. See [APT Repository](APT-Repository).

## Remove the cache only

```bash
termux-app-store cache clear        # downloaded .deb files
rm -rf ~/.cache/termux-app-store    # everything (history, settings, index)
```

Related: [Installation](Installation) · [Files and Cache](Files-and-Cache)
