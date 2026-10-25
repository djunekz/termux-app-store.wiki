# CLI Reference

Every command of `termux-app-store`. The shorthand `tas` works the same way.

```bash
termux-app-store <command> [arguments]
```

Run the command without arguments to open the [TUI](TUI-Guide).

---

## Package Commands

| Command | Aliases | Description |
|---|---|---|
| `list` | `-l`, `-L` | List all packages with their status |
| `search <query>` | `find`, `-f`, `-s` | Search by name or description |
| `show <package>` | | Show the details of a package |
| `install <package...>` | `i`, `-i` | Fast install of one or more packages (pre-built `.deb`) |
| `fix-install <package>` | `--fix-install`, `-fi` | Force a source build with `build-package.sh` |
| `uninstall <package...>` | `un`, `remove` | Uninstall one or more packages |

## Update Commands

| Command | Description |
|---|---|
| `update` | Update the app core and check for package updates |
| `upgrade` | Upgrade every installed package that has a newer version |
| `upgrade <package>` | Upgrade one package |

## Mirrors and Cache

| Command | Aliases | Description |
|---|---|---|
| `mirrors` | `-m` | Test the speed of all download mirrors |
| `cache info` | `-c` | Show the local `.deb` cache |
| `cache clear` | | Delete cached `.deb` files |

## Information

| Command | Aliases | Description |
|---|---|---|
| `version` | `-v` | Show the installed version |
| `help` | `-h`, `--help` | Show the built-in help |

---

## Examples

```bash
termux-app-store search python
termux-app-store install neovim
termux-app-store install tdoc ttyper aichat
termux-app-store uninstall tdoc ttyper
termux-app-store fix-install neovim
termux-app-store upgrade
termux-app-store mirrors
termux-app-store cache info
```

---

## Fast Install and Source Build

| | `install` | `fix-install` |
|---|---|---|
| Method | Download a pre-built `.deb` | Build from `build.sh` |
| Speed | Fast | Slower, depends on the package |
| Verification | SHA256 for your architecture, required | SHA256 of the source, recipe checked against the index |
| Use when | Normal use | No binary exists for your architecture, or you want full control |

If a fast install fails, the command tells you to use `fix-install`.

> [!WARNING]
> `termux-app-store update` removes local package folders that are not in the official index. Keep your own work-in-progress packages in a separate folder or branch.

---

## Environment Variables

Optional overrides. Defaults are listed in `.env.example` in the repository.

| Variable | Purpose |
|---|---|
| `TERMUX_APP_STORE_HOME` | Installation folder (set by the launcher) |
| `TERMUX_APP_STORE_GITHUB_REPO` | Source repository, default `djunekz/termux-app-store` |
| `TERMUX_APP_STORE_INDEX_BRANCH` | Branch used for the index, default `master` |
| `TERMUX_APP_STORE_INDEX_URL` | Use a custom index URL |
| `TERMUX_APP_STORE_BUILD_SH_SHA256` | Pin the SHA256 of a downloaded `build-package.sh` |
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_BUILD_SH` | Set to `1` to accept a downloaded `build-package.sh` without a pin |
| `TERMUX_APP_STORE_ALLOW_UNVERIFIED_RECIPE` | Set to `1` to accept a recipe without an index checksum |

> [!CAUTION]
> The two `ALLOW_UNVERIFIED` variables turn off protections on purpose. Leave them unset unless you are testing and understand the risk.

---

Related: [Package Management](Package-Management) · [SHA256 Verification](SHA256-Verification) · [tasctl Reference](tasctl-Reference)
