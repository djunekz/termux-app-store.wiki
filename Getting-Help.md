# Getting Help

Where to ask, and how to make it easy for others to help you.

## Where to go

| I want to... | Go to |
|---|---|
| Fix a common problem | [Troubleshooting](Troubleshooting) |
| Find a quick answer | [FAQ](FAQ) |
| Ask a question | [Q&A Discussions](https://github.com/djunekz/termux-app-store/discussions/categories/q-a) |
| Report a bug | [New issue](https://github.com/djunekz/termux-app-store/issues/new/choose), Bug Report |
| Suggest a feature | New issue, Feature Request |
| Request a package | New issue, Package Request |
| Submit my own package | [How to Upload a Package](How-to-Upload-a-Package) |
| Report a security problem | Privately, see [Security Policy](Security-Policy) |
| Report an accessibility barrier | See [Accessibility](Accessibility) |

## Before you ask

1. Read [Troubleshooting](Troubleshooting) and the [FAQ](FAQ).
2. Search existing issues and discussions, including closed ones.
3. Update and try again: `pip install --upgrade termux-app-store` then `termux-app-store update`.
4. Run `tas doctor` ([Doctor Guide](Doctor-Guide)).
5. For build failures, read the log. The **first** error is usually the real cause.

## What to include

```bash
tas version
tas doctor --brief
uname -m
python --version
```

Add: what you ran, what you expected, what happened (copy the exact error), and your install method (pip, tasctl or install.sh). In the TUI, `F5` pre-fills most of this for you. Remove tokens and private paths first.

## Be kind

Maintainers are volunteers. Clear reports get faster answers. Please follow the [Code of Conduct](Code-of-Conduct).

Support the project: [Saweria](https://saweria.co/redHh) · [Star the repository](https://github.com/djunekz/termux-app-store)
