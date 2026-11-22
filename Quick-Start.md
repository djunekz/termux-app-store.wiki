# Quick Start

From zero to your first installed package in about five minutes.

---

## 1. Install the app

```bash
pkg install python
pip install termux-app-store
```

Other methods: [Installation](Installation).

## 2. Check it works

```bash
termux-app-store version
```

## 3. Refresh the package index

```bash
tas update
```

(`tas` is the short name for `termux-app-store`.)

## 4. Find a package

```bash
tas list                 # everything, with status
tas search python        # by name or description
tas show tdoc            # details of one package
```

The status column shows `not installed`, `up-to-date` or `update available`. Browse all packages in the [Package Catalog](Package-Catalog).

## 5. Install it

```bash
tas install tdoc
tas install tdoc ttyper aichat     # several at once
```

By default this is a **fast install**: a pre-built `.deb` is downloaded from the fastest mirror, checked against its SHA256 and installed with `dpkg`. If no verified binary exists, it builds from source instead.

## 6. Keep things up to date

```bash
tas update               # refresh index, check what is outdated
tas list --outdated      # only packages with a newer version
tas upgrade              # upgrade all of them
```

## 7. Remove a package

```bash
tas uninstall tdoc
```

---

## Prefer a visual interface?

```bash
tas
```

Tap or press **Install** on a package. When it is installed the same button says **Open** and runs the tool for you. See the [TUI Guide](TUI-Guide).

---

## Something went wrong?

| Problem | Try |
|---|---|
| Fast install fails | `tas fix-install <package>` builds from source |
| Slow download | `tas mirrors` shows which mirror is fastest |
| A cached file looks bad | `tas cache clear` |
| Not sure what is wrong | `tas doctor` ([Doctor Guide](Doctor-Guide)) |
| Anything else | [Troubleshooting](Troubleshooting) |

---

Next: [CLI Reference](CLI-Reference) · [Package Management](Package-Management) · [How to Upload a Package](How-to-Upload-a-Package)
