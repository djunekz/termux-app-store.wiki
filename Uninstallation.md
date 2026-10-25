# Uninstallation

How to remove Termux App Store. Use the section that matches how you installed it.

---

## 1. Remove Packages You Installed (Optional)

Packages installed through the store are normal Termux packages and stay on your device when the app is removed. Remove the ones you no longer want first:

```bash
termux-app-store list
termux-app-store uninstall <package>
```

You can also use `pkg uninstall <package>` at any time.

## 2. Remove the App

### Installed with pip

```bash
pip uninstall termux-app-store
```

### Installed with tasctl or install.sh

```bash
tasctl uninstall
```

## 3. Remove the APT Repository (If You Added It)

```bash
tasctl uninstall-repo
```

This removes `tas.list` and the signing key. If `tasctl` is already gone, delete these files by hand:

```bash
rm -f $PREFIX/etc/apt/sources.list.d/tas.list
rm -f $PREFIX/etc/apt/keyrings/termux-app-store.gpg
pkg update
```

## 4. Remove the Cache (Optional)

```bash
rm -rf ~/.cache/termux-app-store
```

---

## Check That It Is Gone

```bash
which termux-app-store
```

No output means the command is removed. If a path is still printed, a second copy remains from another install method. See [Troubleshooting](Troubleshooting).

---

Related: [Installation](Installation) · [tasctl Reference](tasctl-Reference)
