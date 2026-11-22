# Build System

What `build-package.sh` does when you install from source or test a recipe locally.

```bash
./build-package.sh <package-name>
```

It reads `packages/<package>/build.sh`, builds the package into a `.deb` and installs it. Working files go in `build/<package>/` and the finished file in `output/<package>_<version>_<arch>.deb`.

---

## The stages

| # | Stage | What happens |
|---|---|---|
| 1 | **Load recipe** | `build.sh` is read. HOMEPAGE, DESCRIPTION, LICENSE and VERSION are required |
| 2 | **Check environment** | CPU architecture, tools |
| 3 | **Dependencies** | Each name in `TERMUX_PKG_DEPENDS` is installed with `pkg` |
| 4 | **Download** | `SRCURL` is fetched |
| 5 | **Verify** | The download's SHA256 must equal `TERMUX_PKG_SHA256` (a mismatch stops the build; `SKIP` only warns) |
| 6 | **Extract** | The source goes into the work folder (`$TERMUX_PKG_SRCDIR`) |
| 7 | **Hooks** | `termux_step_pre_configure`, `termux_step_make`, `termux_step_make_install` run if defined |
| 8 | **Package** | Control metadata is written and `dpkg-deb` builds the `.deb` |
| 9 | **Install** | `dpkg -i` installs it and the package is put on hold |

## Build modes

The script picks how to install depending on what the source contains:

1. **Prebuilt `.deb`** in the source, with an optional custom install function
2. **Custom `termux_step_make_install`**, the usual case
3. **Node.js** projects (`package.json`), installed with npm
4. **Auto-detect**: a single executable or an entry script (with its interpreter from the shebang)

Write your own `termux_step_make_install` whenever you can. It is explicit and always works the same way.

## Output

```text
build/<package>/        <- temporary files
output/<package>_<version>_<arch>.deb
```

## When it fails

- It prints the last lines of the failing step.
- Missing modules after install? Run `tas doctor --modules`.
- Bad recipe? Run `tas doctor --pkg <package>` or `python3 build-tester.py <package>`.

## Where `build-package.sh` is used

| Use | By |
|---|---|
| Fallback when no verified `.deb` exists | `tas install` |
| `tas fix-install <package>` | You |
| Local testing | Contributors |

Related: [Build Script Reference](Build-Script-Reference) · [Binary Release](Binary-Release) · [Package Management](Package-Management)
