# termux-build Tool

`termux-build` is the contributor's toolbox. It lives in the repository root (`./termux-build`) and helps you create, check and understand `build.sh` files.

```bash
./termux-build <command> [arguments]
```

## Commands

| Command | Short | What it does |
|---|---|---|
| `create <name>` | `-c` | Make `packages/<name>/build.sh` from the template |
| `init <repo-url>` | `-i` | Automatically create (and build) a package from a GitHub repository |
| `create-index <name>` | `-ci` | Write a small `index.json` inside the package folder |
| `lint <name \| path \| all>` | `-l` | Validate `build.sh` |
| `check-pr <name>` | `-pr` | Run the PR validation for a package |
| `doctor` | `-d` | Check your build tools |
| `suggest <name>` | `-s` | Suggest improvements |
| `explain <name>` | `-e` | Explain a package in plain words |
| `template` | `-t` | Print the `build.sh` template |
| `guide` | `-g` | Show the guide |

Which commands change files: `create`, `init` and `create-index` write files. The rest only read and report.

---

## `create`

```bash
./termux-build create my-tool
```

Name rule: lowercase letters, digits, `.`, `_`, `+`, `-`. It copies `template/build.sh` into `packages/my-tool/` for you to fill in. It will not overwrite an existing package.

## `lint`

```bash
./termux-build lint my-tool            # by name
./termux-build lint packages/my-tool   # by path
./termux-build lint all                # every package
```

It checks that the 7 required variables are present and not empty, flags `sudo` (error), and warns about `dpkg -i` and `apt install` inside the recipe. It also **downloads the source and verifies the SHA256**, so it needs internet.

## `check-pr`

```bash
./termux-build check-pr my-tool
```

Runs the same validator that the pull request checker uses, so you see problems before you push.

## `doctor`

```bash
./termux-build doctor
```

Checks you have what building needs: `pkg`, `dpkg-deb`, `curl`, `git`, a supported CPU and `$PREFIX`. Not to be confused with [`tas doctor`](Doctor-Guide).

## `suggest`

```bash
./termux-build suggest my-tool
```

Points out missing variables and descriptions or homepages that are too short.

## `explain`

```bash
./termux-build explain my-tool
```

Describes in plain words what a recipe does. Great for reviewing someone else's package before you install it.

## `init`

```bash
./termux-build init https://github.com/user/repo
```

An all-in-one helper that reads a GitHub repository, writes a package and builds it as a `.deb`.

## `template`

```bash
./termux-build template
```

Prints the skeleton `build.sh`.

---

## Typical contributor flow

```bash
./termux-build create my-tool       # or: python3 pkg-scaffold.py my-tool
nano packages/my-tool/build.sh
./termux-build lint my-tool
./termux-build suggest my-tool
./termux-build check-pr my-tool
```

Related: [Package Scaffold Wizard](Package-Scaffold-Wizard) · [Build Tester](Build-Tester) · [How to Upload a Package](How-to-Upload-a-Package)
