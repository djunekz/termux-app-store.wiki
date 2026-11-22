# Contributing Guide

You can help by adding packages, fixing bugs, improving tools or writing documentation. Official text: [CONTRIBUTING.md](https://github.com/djunekz/termux-app-store/blob/master/CONTRIBUTING.md).

## Ways to contribute

| I want to... | Start here |
|---|---|
| Add a package | [How to Upload a Package](How-to-Upload-a-Package) |
| Fix or improve a `build.sh` | [Build Script Reference](Build-Script-Reference) |
| Change code, CI or tools | [Development Guide](Development-Guide) |
| Improve docs | Edit this wiki or the repo docs |
| Report a bug or idea | [Getting Help](Getting-Help) |

## Principles

1. **Automation first:** if it can be validated, validate it.
2. **Reproducible:** builds must be deterministic.
3. **Transparent:** no hidden logic or obfuscation.
4. **Community first:** no breaking changes without discussion.

## Package rules

- Public source, open-source license, legal to distribute
- Define the required metadata ([Package Structure](Package-Structure))
- Do not download unverified prebuilt binaries
- No hard-coded paths outside `$PREFIX`
- No malware, backdoors or hidden behavior
- Tools described as credential brute-forcing, denial of service, backdoor generation or tracking people without a stated defensive purpose are not accepted

Run `./termux-build lint <pkg>` and `./termux-build check-pr <pkg>` before you push. CI rejects failing PRs.

## Commit messages

```text
<type>: <short description>
```

Types: `pkg`, `fix`, `ci`, `docs`, `refactor`, `chore`. Examples: `pkg: add ripgrep`, `fix: validate TERMUX_PKG_VERSION format`.

## Pull requests

- CI passes locally, no unrelated changes, docs updated, clean history
- Use a descriptive title (`pkg: add <name>`)
- Breaking changes need an issue first, a clear mark in the PR and migration notes
- New features and bug fixes need tests

## Security

Do not submit malicious code. Report vulnerabilities privately ([Security Policy](Security-Policy)).

By contributing, you agree your work is licensed under the repository's license (MIT).

Related: [Code of Conduct](Code-of-Conduct) · [Governance](Governance)
