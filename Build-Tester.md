# Build Tester

`build-tester.py` runs a **dry-run** of a package: it reads `build.sh` and checks it thoroughly **without building anything**. Use it before you open a pull request.

```bash
python3 build-tester.py <package>
```

## Options

| Command | What it does |
|---|---|
| `build-tester.py <package>` | Test one package |
| `build-tester.py <package> --deep` | Also verify the SHA256 by downloading, and check source dependencies |
| `build-tester.py <package> --deps` | Also check dependencies with `pkg info` |
| `build-tester.py --all` | Test every package in `packages/` |
| `build-tester.py --all --brief` | One line per package |
| `build-tester.py <package> --json` | JSON output |
| `build-tester.py --help` | Help |

## What it checks

| Group | Checks |
|---|---|
| File | `build.sh` exists, is not empty |
| Metadata | Required fields, version format, description, homepage, maintainer, license |
| Source | `SRCURL` format and reachability, `SHA256` format |
| Dependencies | `TERMUX_PKG_DEPENDS` is well-formed (`--deps`: available in Termux) |
| Safety | Forbidden patterns (such as `sudo`), correct use of `$TERMUX_PREFIX` |
| Install | An install function exists, wrapper scripts are sound |
| Runtime | Runtime dependencies the code needs |
| `--deep` | Real SHA256 of the download, dependencies found in the source |

Each finding is an error, a warning or OK. Fix all errors; warnings deserve a look.

## Examples

```bash
python3 build-tester.py tdoc
python3 build-tester.py tdoc --deep
python3 build-tester.py --all --brief
```

## Tester vs. lint vs. doctor

| Tool | Best for |
|---|---|
| `termux-build lint` | Quick validation of required fields and SHA256 |
| `build-tester.py` | A detailed dry-run report with many more checks |
| `tas doctor --pkg` | Diagnosing one recipe with fix hints |

Related: [termux-build Tool](termux-build-Tool) · [Doctor Guide](Doctor-Guide) · [How to Upload a Package](How-to-Upload-a-Package)
