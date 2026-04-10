# Uninstallation

How to remove Termux App Store from your device.

---

## Method 1 — pip (if installed via pip)

```bash
pip uninstall termux-app-store
```

---

## Method 2 — tasctl (Recommended)

```bash
./tasctl uninstall
```

---

## Method 3 — Script

```bash
bash uninstall.sh
```

---

## Method 4 — Manual

```bash
rm -f $PREFIX/bin/termux-app-store
rm -rf $PREFIX/lib/.tas
sed -i '/termux-app-store/d' ~/.bashrc
sed -i '/termux-app-store/d' ~/.zshrc
```

---

## What Is and Is Not Removed

| Item | Removed? |
|---|---|
| `termux-app-store` binary | Yes |
| `$PREFIX/lib/.tas/` directory | Yes |
| Shell aliases | Yes (if using tasctl) |
| `packages/` folder (local clone) | No |
| Packages installed via TAS | No |
| Tools installed via TAS | No |

Packages and tools installed through TAS are standard Termux packages in `$PREFIX`. They are not affected by uninstalling TAS.

---

## Reinstall After Uninstall

```bash
pip install termux-app-store
```

Or via script:

```bash
curl -fsSL https://raw.githubusercontent.com/djunekz/termux-app-store/main/install.sh | bash
```

---

## See Also

- [Installation](Installation)
- [tasctl Reference](tasctl-Reference)
