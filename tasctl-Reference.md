# tasctl Reference

`tasctl` is a small bash controller that installs, updates and removes **Termux App Store itself**. (To manage packages, use [`termux-app-store`](CLI-Reference).)

You get it with Method 2 or 3 in [Installation](Installation). Method 1 (pip) does not install it.

```text
tasctl <command> [options]
```

## Commands

| Command | What it does |
|---|---|
| `install` | Install the app from source into `$PREFIX/lib/.tas` |
| `update` | Update to the latest version (in pip mode it runs the pip upgrade) |
| `uninstall` | Remove the app |
| `install-repo` | Add the signed APT repository, then run `pkg update` (`--no-update` skips that) |
| `uninstall-repo` | Remove the repository, then run `pkg update` |
| `doctor` | Diagnose your environment (architecture, Python, pip and more) |
| `self-update` | Replace `tasctl` itself with the latest version |
| `help` | Show usage |

## Safety: official source only

Before any command except `help`, `tasctl` asks the GitHub API whether the repository is really `djunekz/termux-app-store`. If not, it **stops** and shows a warning with the official install command. This protects you from renamed or modified copies.

## How `install` works

1. Verifies the official source.
2. Installs `git`, `python` and `textual` if missing.
3. Makes a shallow clone in `$PREFIX/lib/.tas` (an old install is moved to `.tas.bak.<timestamp>`).
4. Adds the APT repository (key checked against a pinned fingerprint).
5. Creates the launchers and links `tasctl` into `$PREFIX/bin`.

## Examples

```bash
tasctl install
tasctl update
tasctl doctor
tasctl self-update
tasctl uninstall
```

Related: [Installation](Installation) · [APT Repository](APT-Repository) · [Doctor Guide](Doctor-Guide)
