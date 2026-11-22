# SHA256 Verification

How Termux App Store checks what it downloads, in plain language.

## What is SHA256?

A SHA256 checksum is a fingerprint of a file, 64 hex characters long. If even one byte of the file changes, the fingerprint changes. Comparing a downloaded file's fingerprint with the expected one tells you the file is **exactly** what was expected.

## What is checked

| What | Compared with |
|---|---|
| A downloaded `.deb` | The trusted SHA256 published for your CPU (from the index and mirrors) |
| Upstream source in a source build | `TERMUX_PKG_SHA256` in the recipe |
| A recipe (`build.sh`) fetched from GitHub | `recipe_sha256` in the index |
| `build-package.sh` when it must be downloaded | A pinned checksum (the pip package already bundles it) |
| The release archive in `install.sh` | The release's published checksum |
| The APT signing key | A pinned fingerprint |

If a check fails, that item is **not used**. A bad `.deb` is rejected and the app builds from source instead; a bad recipe or script is refused.

## Check it yourself

```bash
curl -fsSL <SRCURL> | sha256sum        # compare with TERMUX_PKG_SHA256
sha256sum ~/.cache/termux-app-store/debs/<file>.deb
```

## What it does *not* do

> [!IMPORTANT]
> A checksum proves **integrity** (the file was not corrupted or swapped). It does **not** prove that the software is safe, and it is not a publisher's signature. Read a package's `build.sh`, and `./termux-build explain <pkg>` helps.

## Overrides (do not use them casually)

| Variable | Effect |
|---|---|
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_RECIPE=1` | Allow a recipe with no checksum in the index |
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_BUILD_SH=1` | Allow an unpinned `build-package.sh` download |
| `TAS_ALLOW_NO_CHECKSUM=1` | Let `install.sh` continue without a release checksum |

Only set these after reviewing the file yourself. See [Environment Variables](Environment-Variables).

## For package authors

Always set a real `TERMUX_PKG_SHA256`. `SKIP` makes the build script warn and bypass the check, and reviewers will ask you to replace it.

Related: [Security Policy](Security-Policy) · [Package Management](Package-Management)
