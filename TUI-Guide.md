# TUI Guide

Full guide to using the Termux App Store terminal user interface.

---

## Opening the TUI

```bash
termux-app-store
```

---

## Layout

The TUI has two main panels:

- **Left panel** — scrollable package list with status badges
- **Right panel** — details for the selected package

A search bar at the top filters the list in real time.

---

## Keyboard Navigation

### General

| Key | Function |
|---|---|
| Up / Down | Navigate the package list |
| j / k | Navigate (vim style) |
| Enter | Select / confirm |
| Esc | Go back / cancel |
| q | Quit the TUI |
| ? | Show help |

### Package Actions

| Key | Function |
|---|---|
| i | Install the selected package |
| u | Update the selected package |
| r | Remove / uninstall the package |
| o | Open the package homepage |
| Enter | View package details |

### Search and Filter

| Key | Function |
|---|---|
| / | Enter search mode |
| Esc | Exit search mode |
| Tab | Switch focus between panels |

### Display

| Key | Function |
|---|---|
| F5 or r | Refresh the package list |
| f | Filter by status badge |
| s | Sort by name, version, or status |

---

## Touch Screen Support

The TUI supports touchscreen input:

| Gesture | Function |
|---|---|
| Tap on a package | Select and view details |
| Double tap | Install or update |
| Swipe up / down | Scroll the package list |
| Tap action buttons | Install, update, or remove |

---

## Package Status Badges

| Badge | Meaning |
|---|---|
| `NEW` | Recently added, under 7 days |
| `UPDATE` | A newer version is available |
| `INSTALLED` | Installed and up to date |
| `UNSUPPORTED` | A required dependency is missing from Termux |

---

## Package Detail Panel

The right panel shows:

- Name, version, installed version
- License, maintainer, homepage
- Description
- Dependencies
- Estimated size

---

## Search Mode

Press `/` to activate search. The list filters in real time as you type, matching both name and description.

---

## Live Install Log

During install or update, the TUI streams the build log live with a progress indicator. Only one install can run at a time to prevent conflicts.

---

## Exiting

```
q        — Quit cleanly
Ctrl+C   — Force quit
Esc      — Go back to previous state
```

---

## See Also

- [CLI Reference](CLI-Reference)
- [Package Management](Package-Management)
