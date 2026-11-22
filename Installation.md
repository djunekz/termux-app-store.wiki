# Installation

How to install, update and locate **Termux App Store**. Applies to v0.12.6 and later.

---

## Requirements

| Requirement | Details |
|---|---|
| Termux on Android | Latest version recommended |
| Network | Needed to refresh the package index and download packages |
| Python | 3.10 or newer (`pkg install python`) |
| Textual | 8.0.0 or newer (installed automatically by pip and the installers) |
| CPU | `aarch64` (recommended), `armv7l` or `x86_64`. The installer scripts also recognise `i686` |

Check your CPU with `uname -m`. No root is needed.

---

## Which method should I pick?

| Method | Best for | You get |
|---|---|---|
| **1. pip** | Most people | `termux-app-store` and `tas` commands from PyPI |
| **2. tasctl** | Low memory, or if you also want the APT repository | A shallow clone in `$PREFIX/lib/.tas`, the signed APT repository, the `tasctl` command |
| **3. install.sh** | An official release archive | The latest release, checksum-verified, plus `tasctl` |

> [!WARNING]
> Use **one** method. Mixing them can leave two copies of `termux-app-store` and the wrong one may run. See [Troubleshooting](Troubleshooting#wrong-copy-is-running-or-version-looks-old).

---

## Method 1: pip (recommended)

```bash
pkg install python
pip install termux-app-store
```

If pip stops with "externally-managed-environment", add the flag the project's own installers use:

```bash
pip install termux-app-store --break-system-packages
```

pip cannot run code at install time, so the signed APT repository is added **the first time you run** `termux-app-store` or `tas`. See [APT Repository](APT-Repository). To prevent this, run `export TAS_NO_AUTO_REPO=1` first.

---

## Method 2: tasctl

```bash
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/master/tasctl | bash -s install
```

Or from a clone:

```bash
git clone --depth 1 --single-branch --branch master https://github.com/djunekz/termux-app-store
cd termux-app-store
./tasctl install
```

It checks you are using the official source, installs `git`, `python` and `textual` if missing, makes a shallow clone in `$PREFIX/lib/.tas`, adds the signed APT repository, creates the launcher and links `tasctl` into `$PREFIX/bin`. An old install is moved to `.tas.bak.<timestamp>`.

---

## Method 3: install.sh

```bash
git clone --depth 1 --single-branch --branch master https://github.com/djunekz/termux-app-store
cd termux-app-store
bash install.sh
```

`install.sh` ignores the cloned files. It downloads the latest official **release archive**, verifies its SHA256, extracts it to `$PREFIX/lib/.tas`, creates the launcher, links `tasctl` and adds the APT repository (a failure there is only a warning). It stops if the source is not `djunekz/termux-app-store` or if the checksum does not match. Supported: `aarch64`, `arm` (`armv7l`, `armv8l`), `x86_64`, `i686`.

---

## After installing

```bash
termux-app-store version     # shows installed and latest version
tas update                   # refresh the package index
tas                          # open the interface
```

Next: [Quick Start](Quick-Start).

---

## Update

| Installed with | Update the app |
|---|---|
| pip | `termux-app-store update` or `pip install --upgrade termux-app-store` |
| tasctl or install.sh | `tasctl update` (in pip mode it runs the pip upgrade) |

Then upgrade your packages: `termux-app-store upgrade`. Use `termux-app-store list --outdated` to see what is behind.

---

## What is installed where

See [Files and Cache](Files-and-Cache) for the full table. In short: commands in `$PREFIX/bin`, app files in `$PREFIX/lib/.tas` (tasctl/install.sh installs), cache in `~/.cache/termux-app-store`.

---

## Run from source (developers)

```bash
git clone --depth 1 --single-branch --branch master https://github.com/djunekz/termux-app-store
cd termux-app-store
pkg install python -y
pip install --upgrade textual
python termux_app_store/main.py          # open the TUI
python termux_app_store/main.py list     # run a CLI command
```

See the [Development Guide](Development-Guide).

---

## Security notice

- Install only from `djunekz/termux-app-store` or PyPI.
- Do not download the app from third-party sources.
- Do not add the APT repository with `[trusted=yes]`.
- Read a package's `build.sh` before building it.

Related: [Uninstallation](Uninstallation) · [tasctl Reference](tasctl-Reference) · [Troubleshooting](Troubleshooting)
