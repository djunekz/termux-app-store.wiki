# Troubleshooting

Start with the quick diagnosis, then jump to the section that matches your problem. The detailed, step-by-step solutions live in [TROUBLESHOOTING.md](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md) in the repository.

---

## Quick Diagnosis

```bash
termux-app-store version
which -a termux-app-store
uname -m
tasctl doctor
```

| Command | What it tells you |
|---|---|
| `termux-app-store version` | Whether the app runs, and which version |
| `which -a termux-app-store` | Whether more than one copy is installed |
| `uname -m` | Your CPU architecture (`aarch64`, `armv7l` or `x86_64` are supported) |
| `tasctl doctor` | A report of common environment problems (tasctl and install.sh installs) |

From a clone of the repository, `python3 doctor.py --fix` can repair many issues automatically.

---

## Find Your Problem

| Symptom | Section |
|---|---|
| `command not found` | [Command Not Found](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#command-not-found) |
| An old version keeps running | [Wrong copy is running](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#wrong-copy-is-running-or-version-looks-old) |
| `Permission denied` | [Permission Denied](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#permission-denied) |
| Unsupported architecture | [Unsupported Architecture](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#unsupported-architecture) |
| Python or Textual errors | [Python and Textual Errors](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#python-and-textual-errors) |
| A package is not found | [Package Not Found](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#package-not-found) |
| A fast install fails | [Fast Install Fails](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#fast-install-fails) |
| Checksum errors | [Checksum Errors](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#checksum-errors) |
| A source build fails | [Source Build Fails](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#source-build-fails) |
| Signature warnings in `pkg update` | [APT Repository and Signing Key Problems](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#apt-repository-and-signing-key-problems) |
| Slow or failing downloads | [Network Issues](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#network-issues) |
| A broken or garbled interface | [UI Issues](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#ui-issues) |
| You moved or renamed the folder | [Moved Folder, Cache and Path Issues](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#moved-folder-cache-and-path-issues) |
| Nothing else works | [Clean Reinstall](https://github.com/djunekz/termux-app-store/blob/master/TROUBLESHOOTING.md#clean-reinstall) |

---

## The Three Most Common Fixes

| Problem | Try |
|---|---|
| A fast install fails | `termux-app-store fix-install <package>` |
| A cached file looks bad, or a checksum fails | `termux-app-store cache clear`, then `termux-app-store update` |
| A mirror is slow | `termux-app-store mirrors` |

---

## Reporting a Bug

Open an [issue](https://github.com/djunekz/termux-app-store/issues) and include:

- The output of `termux-app-store version` and `uname -m`
- How you installed (pip, tasctl or install.sh)
- The exact command and the full error message

> [!IMPORTANT]
> Report security problems privately. See [Security Policy](Security-Policy).

---

Related: [FAQ](FAQ) · [Installation](Installation) · [Package Management](Package-Management)
