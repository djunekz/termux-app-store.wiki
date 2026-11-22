# Build Script Reference

Everything you can put in a package's `build.sh`, with recipes to copy.

A `build.sh` is a bash file that sets variables and, optionally, defines functions. It is **read** by `build-package.sh`, which does the actual work.

---

## Variables

### Required

| Variable | Meaning |
|---|---|
| `TERMUX_PKG_HOMEPAGE` | Project URL |
| `TERMUX_PKG_DESCRIPTION` | One-line description |
| `TERMUX_PKG_LICENSE` | License name, e.g. `MIT`, `GPL-3.0` |
| `TERMUX_PKG_MAINTAINER` | `@github-username` |
| `TERMUX_PKG_VERSION` | Starts with a digit |
| `TERMUX_PKG_SRCURL` | Download URL of the source (or release asset) |
| `TERMUX_PKG_SHA256` | SHA256 of what `SRCURL` downloads |

`build-package.sh` stops if HOMEPAGE, DESCRIPTION, LICENSE or VERSION is missing; a missing MAINTAINER is a warning. The review tools expect all seven.

### Optional

| Variable | Meaning |
|---|---|
| `TERMUX_PKG_DEPENDS` | Comma-separated Termux packages needed at runtime, e.g. `"python, curl"` |
| `TERMUX_PKG_PLATFORM_INDEPENDENT` | `true` when the package works on every CPU (scripts). Recorded in the index |
| `TERMUX_PKG_BUILD_IN_SRC` | `true` if the recipe builds inside the source folder. `tas doctor --pkg` checks it is consistent |

### Provided to your functions

| Variable | Meaning |
|---|---|
| `$TERMUX_PREFIX` | Where Termux lives (`$PREFIX`). Install files here |
| `$TERMUX_PKG_SRCDIR` | The extracted source folder |

---

## Hooks (functions you may define)

| Function | Runs | Use for |
|---|---|---|
| `termux_step_pre_configure` | Before the build | Patching files, preparing the source |
| `termux_step_make` | The build step | Compiling (for example `cargo build`, `make`) |
| `termux_step_make_install` | The install step | Copying files into `$TERMUX_PREFIX` |

If you define no install function, `build-package.sh` tries to detect what to do (an executable, a prebuilt `.deb`, or a Node.js package). Writing `termux_step_make_install` yourself is the clearest and most reliable option.

Install files with `install`, for example:

```bash
install -Dm755 "$TERMUX_PKG_SRCDIR/mytool" "$TERMUX_PREFIX/bin/mytool"
install -Dm644 "$TERMUX_PKG_SRCDIR/README.md" "$TERMUX_PREFIX/share/doc/mytool/README.md"
```

---

## Rules

- Never use `sudo` or `apt-get`
- Never hard-code `/data/data/com.termux/files/usr`; use `$TERMUX_PREFIX`
- Do not install outside `$TERMUX_PREFIX`
- Use the version variable in the URL: `v${TERMUX_PKG_VERSION}`
- `TERMUX_PKG_SHA256=SKIP` is accepted by the build script with a warning, but reviewers expect a real checksum

---

## Recipes

### Shell script

```bash
TERMUX_PKG_HOMEPAGE=https://github.com/user/mytool
TERMUX_PKG_DESCRIPTION="Does one thing well"
TERMUX_PKG_LICENSE="MIT"
TERMUX_PKG_MAINTAINER="@yourname"
TERMUX_PKG_VERSION=1.0.0
TERMUX_PKG_SRCURL=https://github.com/user/mytool/archive/refs/tags/v${TERMUX_PKG_VERSION}.tar.gz
TERMUX_PKG_SHA256=<sha256>
TERMUX_PKG_DEPENDS="bash, curl"
TERMUX_PKG_PLATFORM_INDEPENDENT=true

termux_step_make_install() {
	install -Dm755 "$TERMUX_PKG_SRCDIR/mytool.sh" "$TERMUX_PREFIX/bin/mytool"
}
```

### Python package (pip)

```bash
TERMUX_PKG_DEPENDS="python"
TERMUX_PKG_PLATFORM_INDEPENDENT=true

termux_step_make_install() {
	pip install . --prefix="$TERMUX_PREFIX" --break-system-packages
}
```

### Rust (cargo)

```bash
TERMUX_PKG_DEPENDS="rust"

termux_step_make_install() {
	cargo install --locked --path . --root "$TERMUX_PREFIX"
}
```

### Node.js (npm)

```bash
TERMUX_PKG_DEPENDS="nodejs"

termux_step_make_install() {
	npm install --prefix "$TERMUX_PREFIX" -g --install-links .
}
```

### Go

```bash
TERMUX_PKG_DEPENDS="golang"

termux_step_make_install() {
	go build -v -o "$TERMUX_PREFIX/bin/mytool" .
}
```

### Makefile

```bash
termux_step_make_install() {
	make install PREFIX="$TERMUX_PREFIX" DESTDIR=""
}
```

If the upstream `make install` uses `sudo` or writes to `/usr/local`, do not use it. Copy the built file yourself with `install -Dm755`.

> [!TIP]
> The easiest way to get a correct recipe for your language is the [Package Scaffold Wizard](Package-Scaffold-Wizard). Real examples live in `packages/` (for example `packages/tdoc/build.sh`).

Always run `./termux-build lint <name>` and `python3 build-tester.py <name>` before opening a PR.

Related: [Package Structure](Package-Structure) · [Build System](Build-System) · [How to Upload a Package](How-to-Upload-a-Package)
