# Binary Release

How pre-built packages (`.deb` files) get from a recipe to your phone.

---

## The short story

1. A recipe is merged into `packages/<name>/build.sh`.
2. A GitHub Actions workflow builds a `.deb` for every supported CPU and writes SHA256 checksums.
3. The files are published to the project's **GitHub Pages** site (the `gh-pages` branch) in an APT-style layout.
4. `tas install` downloads from there (or from a CDN mirror) and verifies the checksum.

## Supported CPUs

`aarch64`, `arm`, `x86_64`, `i686` in the repository. Most phones are `aarch64`. Check with `uname -m`.

## What the workflow does

The **Build Package .deb Files** workflow runs when a `build.sh` changes on `master`, weekly, and on demand.

| Step | Detail |
|---|---|
| Lint and test | Ruff, mypy and the test suite must pass first |
| Detect | Works out which packages changed or need rebuilding |
| Cache check | Reuses a cached binary when the recipe and version are unchanged |
| Repack | If upstream ships a prebuilt `.deb`, it is repackaged (no Docker needed) |
| Build | Otherwise built inside `termux-docker` (aarch64, via QEMU) |
| Repackage | The result is repackaged for the other architectures |
| Checksums | SHA256 for each `.deb` |
| Publish | Files go into `pool/` on `gh-pages` and the package indexes are regenerated |

A separate **Build Termux Repository** workflow builds the `termux-app-store` app itself as a `.deb` for all four architectures and writes the signed `Release` metadata.

## Layout on the mirror

```text
dists/termux/main/binary-<arch>/Packages
pool/main/<package>_<version>_<arch>.deb
```

APT clients use this with the signed repository. See [APT Repository](APT-Repository).

## What `tas install` checks

It obtains the expected checksum from the published data, downloads the `.deb`, and refuses to install on a mismatch. If no trusted binary exists, it builds from source. Details: [SHA256 Verification](SHA256-Verification).

> [!IMPORTANT]
> Binaries are built by the project's automation from the recipes. Please read the [Binary Disclaimer](https://github.com/djunekz/termux-app-store/blob/master/BINARY_DISCLAIMER.md) and the recipe of any package you install.

Related: [CI and Automation](CI-and-Automation) · [Build System](Build-System)
