# Package Structure

What a package looks like in the repository and the rules for naming it.

---

## Folder layout

```text
termux-app-store/
├── packages/
│   └── my-tool/
│       └── build.sh          <- the only required file
├── template/
│   └── build.sh              <- starter skeleton
├── tools/
│   ├── index.json            <- generated list of all packages
│   └── mirrors.json
└── build-package.sh          <- builds one package into a .deb
```

A package is **one folder with one file**: `build.sh`. It is a small bash recipe. It does not contain source code or binaries. The index (`tools/index.json`) is generated from these recipes.

> [!NOTE]
> Optional: `termux-build create-index <name>` writes a small `index.json` inside the package folder.

## Naming rules

- Lowercase letters, digits, `.`, `_`, `+`, `-` only (`^[a-z0-9._+-]+$`)
- Use the upstream tool's name where possible
- The folder name is the package name users type: `tas install my-tool`
- Do not reuse a name that already exists in `packages/`

## Required metadata

| Variable | Example |
|---|---|
| `TERMUX_PKG_HOMEPAGE` | `https://github.com/user/my-tool` |
| `TERMUX_PKG_DESCRIPTION` | `"A tool that does one thing well"` |
| `TERMUX_PKG_LICENSE` | `"MIT"` |
| `TERMUX_PKG_MAINTAINER` | `"@yourname"` |
| `TERMUX_PKG_VERSION` | `1.2.3` |
| `TERMUX_PKG_SRCURL` | `https://…/v${TERMUX_PKG_VERSION}.tar.gz` |
| `TERMUX_PKG_SHA256` | 64 hex characters |

Common optional: `TERMUX_PKG_DEPENDS`, `TERMUX_PKG_PLATFORM_INDEPENDENT`, `TERMUX_PKG_BUILD_IN_SRC`. See [Build Script Reference](Build-Script-Reference).

## What the index records

For each package, `tools/index.json` stores: name, version, maintainer, description, homepage, license, download and installed size, source URL, `sha256`, a hash of the recipe (`recipe_sha256`), `platform_independent` and dependencies.

## Rules for a good package

- One folder, one `build.sh`, no extra files
- Source from the official upstream, pinned to a version
- A real `SHA256`
- Install only into `$TERMUX_PREFIX`
- No `sudo`, no `apt-get`, no hard-coded `/data/data/...` paths
- Keep it small and readable. Reviewers read every line

Related: [How to Upload a Package](How-to-Upload-a-Package) · [termux-build Tool](termux-build-Tool)
