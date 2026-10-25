# Security Policy

A summary of how Termux App Store handles security. The authoritative text is [SECURITY.md](https://github.com/djunekz/termux-app-store/blob/master/SECURITY.md) in the repository.

---

## Reporting a Vulnerability

> [!IMPORTANT]
> Do **not** report security issues in public GitHub issues.

| Channel | How |
|---|---|
| Preferred | [Private GitHub Security Advisory](https://github.com/djunekz/termux-app-store/security/advisories/new) |
| Alternative | gab288.gab288@passinbox.com |

Please include a description, the affected component, steps to reproduce, the potential impact and a suggested fix if you have one.

---

## Supported Versions

Security fixes apply to the `master` branch and the latest stable release. Older versions may not receive fixes.

---

## APT Repository Signing Key

The APT repository at `https://djunekz.github.io/termux-app-store` is signed. `InRelease` and `Release.gpg` are produced by CI, and clients verify them with `signed-by`.

| | |
|---|---|
| Owner | djunekz |
| Type | RSA 4096 |
| Primary key ID | `05D70CDBB6D80295` |
| Fingerprint | `D391 34A1 7771 7A5B EBEE AE71 05D7 0CDB B6D8 0295` |

For copy and paste:

```text
D39134A177717A5BEBEEAE7105D70CDBB6D80295
```

The fingerprint is pinned in `install-repo.py`, `tasctl` and `doctor.py`. The installers accept only a single primary key with exactly this fingerprint, so a replaced key file on the download host is rejected. Never use `[trusted=yes]`. A new key is introduced only through a reviewed commit that updates the pinned fingerprint and this table.

---

## What the Project Does

- Requires a trusted SHA256 checksum before any binary is installed ([SHA256 Verification](SHA256-Verification)).
- Checks package recipes against `recipe_sha256` in the index.
- Validates package names, versions and architectures before using them in paths and URLs.
- Runs CodeQL, linting, type checks and tests in CI.
- Uses minimal workflow permissions and passes untrusted values through `env:`.
- Verifies that an installation comes from the official repository.
- Removed packages from the catalog whose stated purpose was offensive only, such as credential brute-forcing, DDoS tools, backdoor generation and tracking.

## What It Does Not Do

- It does not sign individual packages. SHA256 is an integrity check, not a publisher signature.
- It does not guarantee that a community tool is safe. Packages come from the community and are reviewed in pull requests.

---

## Trust Model

Trust is built through transparent contributions, reviewable changes, automated validation and consistent community behavior. As a user:

1. Read the `build.sh` of a package before installing it.
2. Prefer packages with a clear upstream project and license.
3. Keep the app updated with `termux-app-store update`.
4. Report anything suspicious through the private channels above.

---

Related: [SHA256 Verification](SHA256-Verification) · [Privacy Policy](Privacy-Policy) · [Contributing Guide](Contributing-Guide)
