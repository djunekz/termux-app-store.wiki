# Build System

How `build-package.sh` works — the core build engine of Termux App Store.

---

## Role of build-package.sh

`build-package.sh` is invoked when you run `termux-app-store install`. It handles downloading, verifying, and installing a package.

It is also used internally by the TUI and CLI.

---

## Manual Usage

```bash
./build-package.sh <package-name>
./build-package.sh mr-holmes
```

---

## Execution Flow

```
1. Load build.sh
   Read all TERMUX_PKG_* variables
        |
2. Display build info
   Package, version, arch, prefix
        |
3. Resolve and install dependencies
   For each item in TERMUX_PKG_DEPENDS:
     apt-get install -y <dep>
        |
4. Create build environment
   Set up working directories
        |
5. Download source
   curl -L TERMUX_PKG_SRCURL -> source.tar.gz
        |
6. Verify SHA256
   sha256sum source.tar.gz == TERMUX_PKG_SHA256?
   Mismatch -> abort with error
        |
7. Extract source
   tar -xf source.tar.gz
        |
8. Build and install
   Run termux_step_make_install() if defined
   Otherwise use default install behavior
        |
9. Auto-generate __init__.py
   For Python packages: creates __init__.py in
   subfolders that have .py files but no __init__.py
        |
10. Run installer script (if present)
    Detects and runs install_Termux.sh, install.sh, etc.
        |
11. Package as .deb
    Generate control file, run dpkg-deb
        |
12. Install .deb
    dpkg -i package.deb
    Hold package from pkg upgrade overwrite
        |
13. Verify installation
    Check binary is present in PATH
        |
14. Done
```

---

## Output Structure

| Path | Description |
|---|---|
| `build/<package>/` | Working directory for the build |
| `output/<package>.deb` | Generated .deb package |

---

## Why apt-get Instead of apt?

`build-package.sh` uses `apt-get` rather than `apt` because `apt` is designed for interactive use and prints a warning when called from scripts. `apt-get` is designed for non-interactive and scripted use, producing cleaner output.

---

## See Also

- [Architecture Overview](Architecture-Overview)
- [Package Structure](Package-Structure)
- [Build Script Reference](Build-Script-Reference)
