# Glossary

Plain-language meanings of words used in this wiki.

| Term | Meaning |
|---|---|
| **Termux** | A terminal app for Android that gives you a Linux-like command line |
| **Package** | A tool you can install, such as `tdoc` or `aichat` |
| **Termux App Store (TAS)** | This project: a store and package manager for Termux tools |
| **`tas`** | Short name for the `termux-app-store` command |
| **TUI** | Text user interface: a full-screen, menu-like app in the terminal |
| **CLI** | Command-line interface: typing commands such as `tas install tdoc` |
| **Index** (`index.json`) | The catalog listing every package, version and checksum |
| **Recipe** / **`build.sh`** | A small bash file that describes a package: where its source is and how to install it |
| **`.deb`** | A ready-to-install package file used by Termux's `dpkg` and `apt` |
| **Pre-built / fast install** | Downloading a ready `.deb` instead of compiling |
| **Source build** | Downloading the source code and building the `.deb` on your device |
| **Mirror** | A server with a copy of the files. The app picks the fastest |
| **CDN** | A network of servers that serves files quickly (Cloudflare, jsDelivr) |
| **SHA256** | A fingerprint of a file. A different file gives a different fingerprint |
| **Checksum** | The fingerprint value used to verify a file |
| **APT repository** | A signed online source that `pkg install` can use |
| **Signing key / fingerprint** | The proof that the repository's files come from the project |
| **`dpkg`** | The low-level tool that installs `.deb` files |
| **Hold** (`apt-mark hold`) | A mark that stops `pkg upgrade` from replacing a package. Use `tas upgrade` instead |
| **Architecture (CPU)** | The kind of processor: `aarch64`, `arm`, `x86_64`, `i686`. Check with `uname -m` |
| **`$PREFIX`** | Where Termux keeps its programs |
| **Dependency** | Another package that a package needs to work |
| **CI** | Automatic checks and builds that run on GitHub |
| **PR (pull request)** | A proposal to add or change something in the repository |
| **Fork** | Your own copy of a repository on GitHub |
| **Shortcut** | A launcher script so Termux:Widget can start a tool from your home screen |
| **Doctor** | The built-in diagnosis and repair command (`tas doctor`) |
| **Maintainer** | The GitHub username in a recipe that is responsible for it |

Next: [Quick Start](Quick-Start) · [FAQ](FAQ)
