# Quick Start

From zero to your first installed package in about five minutes.

---

## 1. Install the App

```bash
pkg install python
pip install termux-app-store
```

Other methods are in [Installation](Installation).

## 2. Check That It Works

```bash
termux-app-store version
```

## 3. Refresh the Package Index

```bash
termux-app-store update
```

## 4. Find a Package

```bash
termux-app-store list
termux-app-store search python
termux-app-store show tdoc
```

`list` shows every package with its status. `show` prints the details of one package.

## 5. Install It

```bash
termux-app-store install tdoc
```

The default is a **fast install**: a pre-built `.deb` is downloaded from the fastest mirror, checked against its SHA256 checksum and installed with `dpkg`. You can install several packages at once:

```bash
termux-app-store install tdoc ttyper aichat
```

## 6. Keep Everything Up to Date

```bash
termux-app-store update
termux-app-store upgrade
```

## 7. Remove a Package

```bash
termux-app-store uninstall tdoc
```

---

## Prefer a Visual Interface?

Run the app without arguments, or use the shorthand:

```bash
termux-app-store
tas
```

The TUI supports both keyboard and touchscreen. See the [TUI Guide](TUI-Guide).

---

## If Something Goes Wrong

| Problem | Try |
|---|---|
| A fast install fails | `termux-app-store fix-install <package>` builds it from source |
| A download is slow | `termux-app-store mirrors` shows which mirror is fastest |
| A cached file looks bad | `termux-app-store cache clear` |
| Anything else | [Troubleshooting](Troubleshooting) |

---

Next: [CLI Reference](CLI-Reference) · [Package Management](Package-Management) · [How to Upload a Package](How-to-Upload-a-Package)
