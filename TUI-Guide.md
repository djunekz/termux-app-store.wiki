# TUI Guide

The full-screen interface of Termux App Store. Open it with:

```bash
tas              # or: termux-app-store
```

It runs in your terminal using [Textual](https://textual.textualize.io/), so you can use **touch or keyboard**.

---

## The screen

```text
+-------------------------------------------------------------+
| Update banner (only when something is outdated)  [Upgrade all]
+--------------------------+----------------------------------+
| Search package...        |  Package name, version, status   |
|--------------------------|  Description, license, size ...  |
| > aichat       INSTALLED |                                  |
|   tdoc         UPDATE    |  Log output                      |
|   ttyper       NOT INST. |  [progress bar]                  |
|   ...                    |  [ Install ] [ Uninstall ]       |
+--------------------------+----------------------------------+
| status bar                                                  |
+-------------------------------------------------------------+
```

**Left:** a search box and the package list. **Right:** details of the selected package, a log area, a progress bar and action buttons.

### Status labels

| Label | Meaning |
|---|---|
| `NOT INSTALLED` | The package is not on your device |
| `INSTALLED` | Installed and up to date |
| `UPDATE` | A newer version is in the index |

---

## Buttons

The first button changes with the package state:

| State | Button | What it does |
|---|---|---|
| Not installed | **Install** | Installs the package (fast install, source build as fallback) |
| Update available | **Update** | Installs the newer version |
| Installed | **Open** | Opens a small dialog to run the tool (see below) |
| Installed | **Uninstall** | Asks for confirmation, then removes it |
| Busy installing | **Cancel** | Stops the running install |

### The Open dialog

Choosing **Open** shows the package's commands. If there is more than one, pick it from a list. You can type optional arguments, then:

| Button | Action |
|---|---|
| **Run** | Runs the command now |
| **Shortcut** | Creates a launcher script in `~/.shortcuts` so [Termux:Widget](https://github.com/termux/termux-widget) can start the tool from your home screen. `$TERMUX_SHORTCUTS_DIR` overrides the folder. Add the Termux:Widget widget to see it |
| **Cancel** (or `Esc`) | Close the dialog |

### The update banner

When at least one installed package is outdated, a banner appears at the top with **Upgrade all**. It upgrades every outdated package in one go (same as `tas upgrade`).

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Ctrl+I` | Install, open or update the selected package (depends on its state) |
| `Ctrl+X` | Cancel the running install |
| `Ctrl+R` | Refresh the package list |
| `F4` | Activity history |
| `F5` | Report an issue |
| `Ctrl+P` | Command palette |
| `Ctrl+Q` | Quit |
| `Esc` | Close the current dialog |

> [!TIP]
> On a phone without a hardware keyboard, use the touch buttons or the extra-keys row in Termux. Everything the keys do is also in the command palette.

---

## Command palette

Press `Ctrl+P` and start typing. Available commands:

| Command | What it does |
|---|---|
| Install / Open / Update selected package | Same as `Ctrl+I` |
| Cancel install | Same as `Ctrl+X` |
| Show installed packages | Filter to what you have |
| Update all packages | Same as **Upgrade all** |
| Refresh packages | Re-download the index |
| Check mirrors | Test mirror speed |
| Cache info / Clear cache | See or empty the `.deb` cache |
| Activity history | Past installs, upgrades, removals |
| Toggle notifications | Turn finished-install notifications on or off |
| Report an issue | Open the issue helper |
| Contact Support | Contact options |
| Open homepage | Open the selected package's homepage |
| Clear log | Empty the log area |
| About | Version and project info |
| Quit | Exit |

---

## Activity history (`F4`)

A list of your recent actions (install, update, uninstall) with results. It is stored only on your device in `~/.cache/termux-app-store/history.json`. See [Privacy Policy](Privacy-Policy).

## Report an issue (`F5`)

Opens a helper that prepares a report with your app version, Termux and Python versions, CPU and recent log output, then offers **Open GitHub Issues**. Nothing is sent without you opening the link and submitting it yourself. Please review the text first.

## Notifications

Installs that take **8 seconds or longer** can show an Android notification (and vibrate) when they finish. This needs the Termux:API app plus `pkg install termux-api`. Toggle it in the palette (**Toggle notifications**). Settings are saved in `~/.cache/termux-app-store/settings.json`.

---

## Tips

- Type in the search box to filter by name or description.
- The log area shows exactly what the installer is doing. If an install fails, read it, or press `F5` to report it.
- If the screen looks broken, resize the terminal or run `tas doctor`.
- Prefer a screen reader or plain text? Use the [CLI](CLI-Reference). See [Accessibility](Accessibility).

Related: [CLI Reference](CLI-Reference) · [Package Management](Package-Management) · [Troubleshooting](Troubleshooting)
