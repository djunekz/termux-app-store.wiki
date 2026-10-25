# Installation

How to install, update and locate **Termux App Store** on Termux. Applies to v0.9.1 and later.

---

## Requirements

| Requirement | Details |
|---|---|
| Termux on Android | Latest version recommended |
| Network | Needed to refresh the package index and download packages |
| Python | 3.10 or newer (`pkg install python`) |
| Textual | 8.0.0 or newer (installed automatically) |
| CPU architecture | `aarch64` (recommended), `armv7l` or `x86_64` |

Check your architecture with `uname -m`. No root access is needed.

---

## Choose a Method

| Method | Best for | You get |
|---|---|---|
| **1. pip** | Most users | The `termux-app-store` and `tas` commands from PyPI |
| **2. tasctl** | Low-memory devices, or if you also want the APT repository | A shallow clone in `$PREFIX/lib/.tas`, the signed APT repository, the `tasctl` command |
| **3. install.sh** | Installing an official release archive | The latest release, checksum-verified, plus `tasctl` |

> [!WARNING]
> Use only one method at a time. Mixing methods can leave two copies of `termux-app-store` on your system. See [Troubleshooting](Troubleshooting).

---

## Method 1: pip (Recommended)

```bash
pkg install python
pip install termux-app-store
```

If pip stops with an "externally-managed-environment" message, add the flag the project's own installers use:

```bash
pip install termux-app-store --break-system-packages
```

---

## Method 2: tasctl

Good when memory is limited, because it does not download the full repository history.

```bash
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/master/tasctl | bash -s install
```

Or from a clone:

```bash
git clone --single-branch --branch master https://github.com/djunekz/termux-app-store
cd termux-app-store
./tasctl install
```

`tasctl install` confirms that you are using the official source, installs `git`, `python` and `textual` if they are missing, makes a shallow clone in `$PREFIX/lib/.tas`, adds the signed APT repository, creates the launcher and links `tasctl` into `$PREFIX/bin`. An existing installation is moved to a backup folder named `.tas.bak.<timestamp>`.

---

## Method 3: install.sh

```bash
git clone --single-branch --branch master https://github.com/djunekz/termux-app-store
cd termux-app-store
bash install.sh
```

`install.sh` does not use the cloned files. It downloads the latest official release archive, verifies its SHA256 checksum, extracts it to `$PREFIX/lib/.tas`, creates the launcher and links `tasctl`. It stops if the source cannot be confirmed as `djunekz/termux-app-store`, and it refuses to continue on a checksum mismatch.

---

## After Installing

```bash
termux-app-store version
termux-app-store update
termux-app-store list
```

Next steps: [Quick Start](Quick-Start) and [CLI Reference](CLI-Reference).

---

## Optional: Signed APT Repository

You can also install packages with plain `pkg install`. `tasctl install` adds the repository for you. For other installs:

```bash
tasctl install-repo
```

The repository entry always uses `signed-by`, never `trusted=yes`:

```text
deb [signed-by=$PREFIX/etc/apt/keyrings/termux-app-store.gpg] https://djunekz.github.io/termux-app-store termux main
```

The installer accepts only a signing key with this exact fingerprint and adds nothing if the key does not match:

```text
D39134A177717A5BEBEEAE7105D70CDBB6D80295
```

See [Security Policy](Security-Policy). To remove the repository, run `tasctl uninstall-repo`.

---

## Update

Use the command that matches how you installed:

| Installed with | Update the app |
|---|---|
| pip | `pip install --upgrade termux-app-store`, or `termux-app-store update` |
| tasctl or install.sh | `tasctl update` |

Then upgrade your installed packages:

```bash
termux-app-store upgrade
```

---

## What Is Installed Where

| Item | Location |
|---|---|
| Launcher command | `$PREFIX/bin/termux-app-store` |
| Shorthand (pip) | `$PREFIX/bin/tas` |
| Controller | `$PREFIX/bin/tasctl` (tasctl and install.sh installs) |
| Installation folder | `$PREFIX/lib/.tas/` (tasctl and install.sh installs) |
| Downloaded `.deb` cache | `~/.cache/termux-app-store/debs/` |
| Index and mirror cache | `~/.cache/termux-app-store/` |
| APT repository entry (optional) | `$PREFIX/etc/apt/sources.list.d/tas.list` |
| APT signing key (optional) | `$PREFIX/etc/apt/keyrings/termux-app-store.gpg` |

---

## Running From Source (Developers)

```bash
git clone https://github.com/djunekz/termux-app-store
cd termux-app-store
pkg install python -y
pip install --upgrade textual
python termux_app_store/main.py
python termux_app_store/main.py list
```

Run the tests with:

```bash
pip install -e ".[dev]"
make test
```

Dependencies are pinned in `uv.lock`. This mode is for developers and reviewers. Normal users should use Method 1.

---

Related: [Uninstallation](Uninstallation) · [Troubleshooting](Troubleshooting) · [tasctl Reference](tasctl-Reference)
