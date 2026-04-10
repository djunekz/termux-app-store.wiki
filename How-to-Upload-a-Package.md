# How to Upload a Package

Step-by-step guide to adding your tool to Termux App Store.

---

## Why Upload?

- Your tool becomes installable by all Termux users
- Updates require only changing `VERSION` and `SHA256` in `build.sh`
- Your tool appears in the TUI with automatic status badges
- Contributions are reviewed and improve the community ecosystem

---

## Overview

```
Fork repo -> Create package folder -> Write build.sh
     |
Validate -> Commit and push -> Open Pull Request
     |
Review -> Merge -> Package is live
```

---

## Step 1 — Fork the Repository

Visit [github.com/djunekz/termux-app-store](https://github.com/djunekz/termux-app-store) and click Fork.

```bash
git clone https://github.com/YOUR-USERNAME/termux-app-store
cd termux-app-store
```

---

## Step 2 — Create a New Branch

```bash
git checkout -b add-my-tool
```

---

## Step 3 — Create the Package Folder

```bash
mkdir -p packages/my-tool
```

Naming rules:
- All lowercase
- Use hyphens `-`, not underscores
- No spaces
- Must not start with a digit
- Must be unique in the `packages/` folder

---

## Step 4 — Generate or Write build.sh

**Option A — Auto-generate (recommended)**

```bash
./termux-build init https://github.com/user/my-tool
```

This detects everything and writes `build.sh` automatically.

**Option B — Generate template**

```bash
./termux-build create my-tool
nano packages/my-tool/build.sh
```

**Option C — Copy template manually**

```bash
cp template/build.sh packages/my-tool/build.sh
nano packages/my-tool/build.sh
```

Fill in all required fields:

```bash
TERMUX_PKG_HOMEPAGE=https://github.com/user/my-tool
TERMUX_PKG_DESCRIPTION="Short description of my tool"
TERMUX_PKG_LICENSE="MIT"
TERMUX_PKG_MAINTAINER="@your-github-username"
TERMUX_PKG_VERSION=1.0.0
TERMUX_PKG_SRCURL=https://github.com/user/my-tool/archive/refs/tags/v${TERMUX_PKG_VERSION}.tar.gz
TERMUX_PKG_SHA256=<sha256-hash>
```

---

## Step 5 — Get the SHA256

```bash
curl -L "https://github.com/user/my-tool/archive/refs/tags/v1.0.0.tar.gz" -o source.tar.gz
sha256sum source.tar.gz
```

Copy the hash into `TERMUX_PKG_SHA256`.

---

## Step 6 — Validate

All three checks must pass before submitting:

```bash
./termux-build lint packages/my-tool
./termux-build check-pr my-tool
./termux-build suggest my-tool
```

---

## Step 7 — Commit and Push

```bash
git add packages/my-tool/
git commit -m "pkg: add my-tool v1.0.0"
git push origin add-my-tool
```

---

## Step 8 — Open a Pull Request

1. Open your fork on GitHub
2. Click **Compare & pull request**
3. Title: `pkg: add my-tool v1.0.0`
4. Fill in the PR description:
   - What the tool does
   - Upstream source URL
   - How to test

---

## Step 9 — Review Process

1. CI runs `./termux-build check-pr` automatically
2. A maintainer reviews within a few days
3. Address any requested changes, then push again
4. After approval — merge — your package is live

---

## Updating a Package

When a new version is released:

```bash
git checkout -b update-my-tool-v1.1.0
nano packages/my-tool/build.sh
# Change TERMUX_PKG_VERSION and TERMUX_PKG_SHA256

./termux-build lint packages/my-tool
git add packages/my-tool/build.sh
git commit -m "pkg: my-tool v1.0.0 -> v1.1.0"
git push origin update-my-tool-v1.1.0
```

---

## What Is Not Allowed

| Prohibited | Reason |
|---|---|
| Malware or backdoors | User safety |
| Pre-compiled binaries in `packages/` | Must be source-based |
| Missing `TERMUX_PKG_SHA256` | Security |
| Hardcoded paths outside `$PREFIX` | Portability |
| Tools that violate laws | Community policy |

---

## See Also

- [Package Structure](Package-Structure)
- [Build Script Reference](Build-Script-Reference)
- [termux-build Tool](termux-build-Tool)
- [Contributing Guide](Contributing-Guide)
