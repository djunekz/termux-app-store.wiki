# Accessibility

An honest status report. Termux App Store has **not** been audited against WCAG or any other accessibility standard. Official text: [ACCESSIBILITY.md](https://github.com/djunekz/termux-app-store/blob/master/ACCESSIBILITY.md).

## Two interfaces

| | CLI (`tas ...`) | TUI (`tas`) |
|---|---|---|
| Output | Plain text you can pipe, copy and search | Full-screen character grid |
| Screen readers and braille | Easier | Untested, generally hard |
| Needs | Nothing special | A reasonably large terminal window |

## What works

- **Every TUI action is also a CLI command**, so nothing requires the full-screen interface.
- CLI output is plain text.
- The TUI can be used with the keyboard (`Ctrl+R`, `Ctrl+I`, `Ctrl+X`, `F4`, `F5`, `Ctrl+P`, `Ctrl+Q`). See [TUI Guide](TUI-Guide).
- No sound. Light text on a dark background.
- Text size follows your Termux font size.
- The README exists in several languages.

## Known limitations

- The TUI has not been tested with TalkBack or other screen readers.
- One fixed dark theme. No light or high-contrast theme.
- `NO_COLOR` is not supported.
- Few keyboard shortcuts. In many terminals `Ctrl+I` is the same as `Tab`, and Android keyboards often lack `Ctrl`.
- Small touch targets on phones.
- No options for reduced motion or verbosity. The screen refreshes while installing.

## Tips

- Prefer the CLI: `tas search <name>`, `tas show <name>`, `tas install <name>`.
- Enlarge the font (long-press the terminal in Termux).
- Use the Termux extra keys row for `Ctrl`, `Tab` and arrows.

## Report a barrier

Open an [issue](https://github.com/djunekz/termux-app-store/issues/new/choose) with `accessibility` in the title, start a [discussion](https://github.com/djunekz/termux-app-store/discussions), or email gab288.gab288@passinbox.com. Tell us what you tried, your device and terminal, whether you used the CLI or TUI, any assistive technology, and what would work better. Reports are handled as bugs. Pull requests that improve accessibility are welcome.

Related: [TUI Guide](TUI-Guide) · [CLI Reference](CLI-Reference) · [Getting Help](Getting-Help)
