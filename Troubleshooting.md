# Troubleshooting

Solutions to common problems when using Termux App Store.

---

## Installation Issues

### `command not found: termux-app-store`

The binary is not in PATH.

```bash
# Check if the binary exists
ls $PREFIX/bin/termux-app-store

# If missing, reinstall
pip install termux-app-store
# or
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash

# Reload PATH
hash -r
```

---

### `curl: command not found`

```bash
apt-get install curl
```

---

### `python: command not found`

```bash
apt-get install python
```

---

### Error during `pip install`

```bash
pip install --upgrade pip
pip install textual --break-system-packages
```

---

## Package Install Issues

### `SHA256 mismatch — aborting`

The downloaded file is corrupted or the hash in `build.sh` is wrong.

```bash
curl -L <TERMUX_PKG_SRCURL> -o source.tar.gz
sha256sum source.tar.gz
# Compare with the value in build.sh
# If different, report as a GitHub issue
```

---

### `apt does not have a stable CLI interface`

This warning is harmless — the install continues normally. It occurs when `apt` is called from a script. The fix is to use `apt-get` instead, which `build-package.sh` already does.

---

### `E: Unable to locate package <name>`

```bash
apt-get update
apt-get install <package-name>
```

If the package still cannot be found, it may not exist in the Termux repository. The package will be marked `UNSUPPORTED` in TAS.

---

### `Permission denied`

```bash
chmod +x $PREFIX/bin/termux-app-store
chmod +x build-package.sh
```

---

### `ModuleNotFoundError: No module named 'libs.xxx'`

A Python package uses local subdirectories as modules but is missing `__init__.py` files. The build engine now handles this automatically by scanning all subdirectories and creating empty `__init__.py` files where needed.

If you encounter this in a manually installed package:

```bash
find /data/data/com.termux/files/usr/lib/<package> -type d | while read d; do
    ls "$d"/*.py &>/dev/null && touch "$d/__init__.py"
done
```

---

### `KeyError: 'Settings'` or similar config errors

Some tools require running their own installer to generate configuration files. The build engine detects `install_Termux.sh`, `install.sh`, and similar scripts and runs them after copying files.

If you installed a package manually and encounter this, try running the installer script from the package directory:

```bash
cd /data/data/com.termux/files/usr/lib/<package>
bash install_Termux.sh 2>/dev/null || bash install.sh 2>/dev/null
```

---

## TUI Issues

### TUI does not display or shows a blank screen

Cause 1 — Textual not installed:
```bash
pip install textual
```

Cause 2 — Terminal too small. Increase font size or reduce zoom in Termux.

Cause 3 — Incompatible terminal. Use the CLI as an alternative:
```bash
termux-app-store list
```

---

### Strange characters or missing colors

```bash
export TERM=xterm-256color
echo 'export TERM=xterm-256color' >> ~/.bashrc
```

---

### Touch screen not responsive

- Use the latest Termux from F-Droid
- Try slower swipe gestures
- Use the CLI as an alternative

---

## Package List Issues

### `packages/ folder not found`

```bash
find $HOME -name "packages" -type d 2>/dev/null | grep termux-app-store
# Then reinstall if needed
pip install termux-app-store
```

---

### Package list is empty

```bash
termux-app-store update
curl -I https://github.com
```

---

## termux-build Issues

### `./termux-build: Permission denied`

```bash
chmod +x termux-build
```

---

### `lint` fails because SRCURL is unreachable

If you are offline, check the URL manually when you have a connection. If the URL is wrong, fix `TERMUX_PKG_SRCURL` in `build.sh`.

---

## Clean Reinstall

If nothing else works:

```bash
pip uninstall termux-app-store
# or
./tasctl uninstall

rm -rf $HOME/termux-app-store
rm -f $PREFIX/bin/termux-app-store

pip install termux-app-store
```

---

## Reporting a Bug

Before opening an issue:

1. Run `tasctl doctor` and copy the output
2. Open [GitHub Issues](https://github.com/djunekz/termux-app-store/issues)
3. Use the **Bug Report** template
4. Include: TAS version (`termux-app-store version`), Termux info (`termux-info`), architecture (`uname -m`), full error message, and steps to reproduce

---

## See Also

- [FAQ](FAQ)
- [Installation](Installation)
- [GitHub Issues](https://github.com/djunekz/termux-app-store/issues)
