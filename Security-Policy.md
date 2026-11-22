# Security Policy

Termux App Store builds and distributes software, so supply-chain integrity matters. This page summarizes the official [SECURITY.md](https://github.com/djunekz/termux-app-store/blob/master/SECURITY.md).

## Report a vulnerability

> [!WARNING]
> **Never report a security issue in a public GitHub issue.**

- **Preferred:** a private [GitHub Security Advisory](https://github.com/djunekz/termux-app-store/security/advisories/new)
- **Or email:** gab288.gab288@passinbox.com

Include a description, affected parts, steps to reproduce, impact and any idea for a fix.

| We aim to | Within |
|---|---|
| Acknowledge your report | 72 hours |
| Give an initial assessment | 7 days |
| Fix | As soon as reasonably possible |

Reports are handled privately and disclosed only after a fix. Reporters are credited unless they prefer to stay anonymous.

## Supported versions

Security fixes go to the `master` branch and the latest stable release.

## APT signing key

| | |
|---|---|
| Owner | djunekz |
| Type | RSA 4096 |
| Primary key ID | `05D70CDBB6D80295` |
| Fingerprint | `D391 34A1 7771 7A5B EBEE AE71 05D7 0CDB B6D8 0295` |

The installers accept only a key with exactly this fingerprint. Never add the repository with `[trusted=yes]`. See [APT Repository](APT-Repository).

## What is protected

- SHA256 checks on binaries, recipes and scripts ([SHA256 Verification](SHA256-Verification))
- The installers verify that the source is `djunekz/termux-app-store`
- Automated linting, CI validation and CodeQL
- A signed APT repository

## In and out of scope

| In scope | Out of scope |
|---|---|
| Malicious code in a submission | Bugs in third-party software that a package installs |
| Build script abuse | User misconfiguration |
| CI pipeline manipulation | Unsupported forks or modified environments |
| Data exfiltration | |
| SHA256 or integrity bypass | |
| Installer or updater hijacking | |

## Staying safe as a user

- Install only from the official sources
- Read a package's `build.sh` first
- Keep the app and your packages updated
- Do not set the `ALLOW_UNVERIFIED` variables unless you have reviewed the file

Related: [Privacy Policy](Privacy-Policy) · [Governance](Governance)
