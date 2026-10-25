# SHA256 Verification

What Termux App Store checks before it installs something, where the checksums come from, and what a checksum does **not** prove.

---

## The Short Version

| A SHA256 match shows | A SHA256 match does not show |
|---|---|
| The file was not corrupted in transit | Who published the file |
| The file is the one the index describes | That the software is safe or free of malware |
| A cache or mirror did not serve a different file | That the upstream project is trustworthy |

SHA256 is an **integrity check**, not a publisher signature. Read [BINARY_DISCLAIMER.md](https://github.com/djunekz/termux-app-store/blob/master/BINARY_DISCLAIMER.md) for the full statement.

---

## What Is Verified

| Item | Checksum source | Rule |
|---|---|---|
| Pre-built `.deb` (download) | `sha256_by_arch` in the index, for your CPU architecture | Must match |
| Pre-built `.deb` (cache) | Same checksum, checked again before every install | A cached file with no checksum is rejected |
| Missing `sha256_by_arch` | The `.deb.sha256` file on the `gh-pages` branch, fetched from GitHub raw | A source separate from the CDN mirrors that serve the `.deb` |
| Package recipe (`build.sh`) | `recipe_sha256` in the index | Downloaded only if it matches |
| Source tarball | `TERMUX_PKG_SHA256` in `build.sh` | Checked during a source build |
| Release archive (`install.sh`) | Release checksum | A mismatch stops the install |
| APT repository | `InRelease` and `Release.gpg`, signed with a pinned key | See [Security Policy](Security-Policy) |

If no trusted checksum can be found, the download is **refused** and nothing is installed. The index itself is validated against a schema before it is cached.

---

## Check a Cached File Yourself

```bash
sha256sum ~/.cache/termux-app-store/debs/*.deb
```

Compare the result with the value shown for your architecture in the package index.

## Check the APT Signing Key

```bash
pkg install gnupg
gpg --show-keys --with-fingerprint $PREFIX/etc/apt/keyrings/termux-app-store.gpg
```

The fingerprint must be exactly:

```text
D391 34A1 7771 7A5B EBEE  AE71 05D7 0CDB B6D8 0295
```

---

## Opt-Out Switches

These variables disable protections and exist for testing and recovery:

| Variable | Effect |
|---|---|
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_RECIPE=1` | Accept a recipe that has no checksum in the index |
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_BUILD_SH=1` | Accept a downloaded `build-package.sh` without a pin |

A downloaded `build-package.sh` is refused unless `TERMUX_APP_STORE_BUILD_SH_SHA256` is set. After a pip install this rarely matters, because the script ships inside the package.

> [!CAUTION]
> Leave the opt-out variables unset for normal use.

---

## A Mismatch Appeared

A checksum error usually means a stale cache, an interrupted download or a mirror that is behind. Try:

```bash
termux-app-store cache clear
termux-app-store update
termux-app-store install <package>
```

If it keeps failing, see [Troubleshooting](Troubleshooting), and report it privately if you suspect tampering (see [Security Policy](Security-Policy)).

---

Related: [Package Management](Package-Management) · [Architecture Overview](Architecture-Overview)
