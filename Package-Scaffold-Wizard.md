# Package Scaffold Wizard

`pkg-scaffold.py` is an interactive helper that writes `packages/<name>/build.sh` for you. It is the easiest way to start a new package.

Run it from the root of your fork:

```bash
python3 pkg-scaffold.py                       # asks everything
python3 pkg-scaffold.py my-tool               # prefill the name
python3 pkg-scaffold.py --from https://github.com/user/repo   # prefill from GitHub
python3 pkg-scaffold.py --help
```

---

## The steps

| Step | What it asks | Notes |
|---|---|---|
| 1. Source repository | An optional GitHub URL | If given, it fetches description, homepage, license, version and source URL |
| 2. Package information | Name, description, homepage, license, maintainer, version, `SRCURL` | Version must start with a digit |
| 3. SHA256 | Computed automatically, or typed by hand | Downloads the source to hash it |
| 4. Build method | Detected from the upstream files | Press Enter to accept |
| 5. Entrypoint | Only for script-based methods | Python script, shell, Perl, Lua, PHP |
| 6. Extra dependencies | Optional | Added to `TERMUX_PKG_DEPENDS` |

At the end it shows a review. Answer the `Write build.sh?` prompt and it creates the file and makes it executable.

## Build methods

| Method | Use for | Detected from |
|---|---|---|
| Python script | A script run through a wrapper | `.py` entrypoint |
| pip | A Python package | `pyproject.toml`, `setup.py` |
| Shell script | bash or sh tools | `.sh` entrypoint |
| npm | Node.js tools | `package.json` |
| cargo | Rust | `Cargo.toml` |
| go | Go | `go.mod` |
| make | A Makefile with `install` | `Makefile` |
| cmake | CMake projects | `CMakeLists.txt` |
| ruby | Ruby gems | `.gemspec` |
| perl, lua, php | Scripts in those languages | entrypoint |
| Other / manual | Anything else | you write the install step yourself |

## After it finishes: your checklist

1. Set the maintainer to your own GitHub name with `@` (for example `@yourname`).
2. If you chose **Other / manual**, edit `termux_step_make_install()`. The generated one is a placeholder.
3. For **Python script**, make sure the entrypoint file really exists upstream, or pick a method like `pip`.
4. Run `./termux-build lint <name>` and `python3 build-tester.py <name> --deep`.

No internet? Leave the URL blank and fill in everything by hand. Fetching metadata and the SHA256 needs a connection.

Related: [How to Upload a Package](How-to-Upload-a-Package) · [Build Script Reference](Build-Script-Reference) · [Build Tester](Build-Tester)
