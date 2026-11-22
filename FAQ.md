# FAQ

Short answers to common questions.

## About the project

**What is Termux App Store?**
A package manager and catalog for Termux with a TUI and a CLI. It installs community tools from pre-built `.deb` files, or builds them from source.

**Is it official Termux software?**
No. It is an independent community project and is not affiliated with the Termux project.

**Do I need root?**
No. Everything runs in Termux's user space.

**Is it free?**
Yes, MIT license. You can [sponsor](https://saweria.co/redHh) the work.

**What does it collect?**
Nothing. No account, no analytics, no telemetry. See [Privacy Policy](Privacy-Policy).

## Installing the app

**Which install method is best?**
pip for most people. See [Installation](Installation).

**What do I need?**
Termux, Python 3.10+, Textual 8.0.0+ (pip installs it), and a supported CPU (`aarch64`, `armv7l`, `x86_64`).

**`pip` says "externally-managed-environment".**
Use `pip install termux-app-store --break-system-packages`.

**What is `tas`?**
A short alias for `termux-app-store`.

**It added an APT repository without asking.**
That is the automatic setup on first run. Turn it off with `TAS_NO_AUTO_REPO=1`, or remove it with `tas uninstall-repo`. See [APT Repository](APT-Repository).

## Using packages

**How do I find a package?**
`tas search <word>`, `tas list`, or the [Package Catalog](Package-Catalog).

**What is a "fast install"?**
Downloading a ready `.deb`, verifying its SHA256 and installing it with `dpkg`. If none is available, it builds from source. See [Package Management](Package-Management).

**How do I update everything?**
`tas update` then `tas upgrade`. `tas list --outdated` shows what is behind.

**Why does `pkg upgrade` not update my packages?**
They are on `apt-mark hold` on purpose. Use `tas upgrade`.

**How do I run a package after installing it?**
Type its command in Termux, or press **Open** in the TUI. **Shortcut** makes a Termux:Widget launcher.

**An install looks frozen.**
Check the log. You can cancel with the **Cancel** button or `Ctrl+X`. `dpkg` itself is never interrupted half way.

**A package installs but crashes on start.**
Run `tas doctor --modules <name> --fix`. See [Doctor Guide](Doctor-Guide).

**Can I get notified when an install ends?**
Yes. Install `termux-api` and the Termux:API app. Installs of 8 seconds or more notify you. Toggle it in the command palette.

## Safety

**Is a verified package safe?**
Verification (SHA256) shows the file is the one that was published, not that the software is harmless. Read `build.sh` or run `./termux-build explain <pkg>`. See [SHA256 Verification](SHA256-Verification).

**Why were some packages removed?**
Packages whose descriptions state credential brute-forcing, denial of service, backdoor generation or tracking people without a stated defensive use are not accepted, and earlier entries were removed for this. Use security tools only where you have permission.

**How do I report a vulnerability?**
Privately. See [Security Policy](Security-Policy).

## Contributing

**How do I add my tool?**
[How to Upload a Package](How-to-Upload-a-Package). The [Package Scaffold Wizard](Package-Scaffold-Wizard) writes the `build.sh` for you.

**Can I upload a compiled binary?**
No. Only `build.sh` goes in the pull request.

**Who decides what is accepted?**
Maintainers, following the [Governance](Governance) rules and automated checks.

## Other

**Does it work offline?**
The interface and a cached index do. Installing needs a network unless a verified `.deb` is already cached.

**Which languages are the docs in?**
The README exists in English, Indonesian, Thai, Japanese, Chinese and Vietnamese, and `tas guide --lang id` gives the manual in Indonesian.

**Still stuck?** [Troubleshooting](Troubleshooting) · [Getting Help](Getting-Help)
