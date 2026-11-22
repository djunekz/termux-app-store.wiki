# How to Upload a Package

Add your tool to the store in ten steps. You need a GitHub account and a tool whose source code is public.

> [!TIP]
> Never contributed before? That is fine. Use the [Package Scaffold Wizard](Package-Scaffold-Wizard) to write `build.sh` by answering questions, then run the checks in step 6.

---

## Before you start

Your tool must:

- have **public source code** and a clear **open-source license**
- be **legal to distribute**
- run in Termux
- not be malware, a backdoor, or a tool whose stated purpose is harming others

Packages described as credential brute-forcing, denial of service, backdoor generation or tracking people without a stated defensive purpose are not accepted. See [Contributing Guide](Contributing-Guide).

---

## 1. Fork the repository

Open <https://github.com/djunekz/termux-app-store>, click **Fork** and keep the name `termux-app-store`.

## 2. Clone your fork

```bash
git clone --depth 1 --single-branch --branch master https://github.com/YOUR_USERNAME/termux-app-store.git
cd termux-app-store
```

## 3. Create a branch

```bash
git checkout -b my-tool
```

## 4. Create the package folder

```text
packages/my-tool/
        └── build.sh
```

If you use the wizard in step 5, it creates the folder for you.

## 5. Write `build.sh`

Pick one:

| Way | Command |
|---|---|
| **Wizard** (recommended) | `python3 pkg-scaffold.py my-tool` |
| Wizard with GitHub prefill | `python3 pkg-scaffold.py --from https://github.com/user/repo` |
| Generated skeleton | `./termux-build create my-tool` |
| Copy the template | `cp template/build.sh packages/my-tool/build.sh` |

The seven required fields:

```bash
TERMUX_PKG_HOMEPAGE=https://github.com/user/my-tool
TERMUX_PKG_DESCRIPTION="One clear sentence about what it does"
TERMUX_PKG_LICENSE="MIT"
TERMUX_PKG_MAINTAINER="@your-github-name"
TERMUX_PKG_VERSION=1.0.0
TERMUX_PKG_SRCURL=https://github.com/user/my-tool/archive/refs/tags/v${TERMUX_PKG_VERSION}.tar.gz
TERMUX_PKG_SHA256=<64 hex characters>
```

Get the checksum with:

```bash
curl -fsSL <SRCURL> | sha256sum
```

Then add dependencies and an install function if needed. Full details and copy-paste recipes: [Build Script Reference](Build-Script-Reference).

## 6. Check your work

```bash
./termux-build lint my-tool
./termux-build doctor
./termux-build check-pr my-tool
python3 build-tester.py my-tool --deep
```

Fix every error before moving on. See [termux-build Tool](termux-build-Tool) and [Build Tester](Build-Tester).

## 7. Test the install

If you can, build it for real on your device:

```bash
./build-package.sh my-tool
```

See [Build System](Build-System).

## 8. Commit and push

```bash
git add packages/my-tool
git commit -m "New package: my-tool"
git push origin my-tool
```

## 9. Open a pull request

On GitHub click **Compare & pull request**. The template asks for the tool name, directory, description, category, source URL and license, and has a short checklist. Say what the tool does, where the source is and how you tested it.

An automatic checker (PR Package Checker) validates changed packages and posts a report on your PR. See [CI and Automation](CI-and-Automation).

## 10. Respond to review

A maintainer may ask for changes. Edit, commit and push again. The PR updates by itself.

---

## What happens after it is merged

The index is rebuilt, the package is built as a `.deb` for each CPU and published to the mirrors and the APT repository. See [Binary Release](Binary-Release). When a new upstream version appears, an automation job can propose the update for you. See [CI and Automation](CI-and-Automation).

## Important

- `termux-build lint`, `doctor`, `check-pr` and `explain` only read and report. `create`, `init` and `create-index` write files.
- Do not upload binaries built on your machine. Only `build.sh` goes in the PR.
- The source must be the official upstream.

Related: [Package Structure](Package-Structure) · [Contributing Guide](Contributing-Guide)
