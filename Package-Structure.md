# Package Structure

The required and recommended structure for every package in Termux App Store.

---

## Minimum Required Structure

Every package must have at least one file:

```
packages/
└── package-name/
    └── build.sh          (required)
```

---

## Recommended Full Structure

```
packages/
└── package-name/
    ├── build.sh           (required)
    ├── build.patch        (optional — source code patch)
    └── README.md          (optional — package documentation)
```

---

## build.sh — Required Variables

```bash
TERMUX_PKG_HOMEPAGE=""        # Homepage URL or repository
TERMUX_PKG_DESCRIPTION=""     # Short description (max 80 characters)
TERMUX_PKG_LICENSE=""         # License: MIT, GPL-3.0, Apache-2.0, etc.
TERMUX_PKG_MAINTAINER=""      # Format: @github-username
TERMUX_PKG_VERSION=""         # Version: must start with a digit
TERMUX_PKG_SRCURL=""          # Download URL for the source archive
TERMUX_PKG_SHA256=""          # SHA256 hash of the source file
```

---

## build.sh — Optional Variables

```bash
TERMUX_PKG_DEPENDS=""         # Runtime dependencies, e.g. "python, curl"
TERMUX_PKG_BUILD_DEPENDS=""   # Build-only dependencies
TERMUX_PKG_RECOMMENDS=""      # Optional dependencies
TERMUX_PKG_CONFLICTS=""       # Conflicting packages
TERMUX_PKG_REPLACES=""        # Packages this replaces
TERMUX_PKG_BUILD_IN_SRC=true  # Build inside the source directory
TERMUX_PKG_SRCDIR=""          # Extracted directory name (if non-standard)
TERMUX_PKG_SHA256="SKIP"      # Disable SHA256 check (not recommended)
```

---

## Package Naming Rules

| Rule | Correct | Incorrect |
|---|---|---|
| All lowercase | `my-tool` | `MyTool` |
| Hyphens, not underscores | `my-tool` | `my_tool` |
| No spaces | `mytool` | `my tool` |
| Must not start with a digit | `tool1` | `1tool` |
| Unique in `packages/` folder | — | — |

---

## Generating a Template

Instead of writing `build.sh` from scratch, use one of:

```bash
# Auto-generate from a GitHub repo (recommended)
./termux-build init https://github.com/user/repo

# Create an empty template
./termux-build create my-package

# Copy the template manually
cp template/build.sh packages/my-package/build.sh
```

---

## Validating a Package

Always validate before submitting a PR:

```bash
./termux-build lint packages/my-package
./termux-build check-pr my-package
```

---

## Complete Example

```bash
TERMUX_PKG_HOMEPAGE=https://github.com/djunekz/baxter
TERMUX_PKG_DESCRIPTION="Automation tool for Termux power users"
TERMUX_PKG_LICENSE="MIT"
TERMUX_PKG_MAINTAINER="@djunekz"
TERMUX_PKG_VERSION=1.2.4
TERMUX_PKG_SRCURL=https://github.com/djunekz/baxter/archive/refs/tags/v${TERMUX_PKG_VERSION}.tar.gz
TERMUX_PKG_SHA256=a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2
TERMUX_PKG_DEPENDS="python, curl"
```

---

## See Also

- [Build Script Reference](Build-Script-Reference)
- [termux-build Tool](termux-build-Tool)
- [How to Upload a Package](How-to-Upload-a-Package)
