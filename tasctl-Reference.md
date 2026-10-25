# tasctl Reference

`tasctl` is the controller for Termux App Store. It installs, updates and removes the app, manages the signed APT repository, and runs diagnostics.

```bash
tasctl <command>
```

---

## Commands

| Command | Description |
|---|---|
| `install` | Install Termux App Store |
| `update` | Update to the latest version |
| `uninstall` | Remove Termux App Store |
| `install-repo` | Add the signed APT repository only |
| `uninstall-repo` | Remove the APT repository only |
| `doctor` | Diagnose the environment |
| `self-update` | Update `tasctl` itself |
| `help` | Show the built-in help |

---

## Where tasctl Comes From

`tasctl` is installed by Method 2 (`tasctl install`) and Method 3 (`install.sh`) of the [Installation](Installation) page, which link it into `$PREFIX/bin`. A pip install does not include it.

> [!WARNING]
> If you installed with pip, do not run `tasctl install` as well. That would create a second copy of the app. To add only the signed APT repository from a pip install, run:
>
> ```bash
> curl -fsSL https://djunekz.github.io/termux-app-store/install-repo.py | python
> ```

---

## What `install` Does

1. Confirms that you are using the official source.
2. Installs `git`, `python` and `textual` if missing.
3. Makes a shallow clone in `$PREFIX/lib/.tas`.
4. Adds the signed APT repository.
5. Creates the launcher and links `tasctl` into `$PREFIX/bin`.

An existing installation is moved to a backup folder named `.tas.bak.<timestamp>` before the new one is put in place.

---

## APT Repository Commands

```bash
tasctl install-repo
tasctl uninstall-repo
```

`install-repo` downloads the signing key over HTTPS, checks that it is a single OpenPGP public key with the pinned fingerprint, and writes this entry:

```text
deb [signed-by=$PREFIX/etc/apt/keyrings/termux-app-store.gpg] https://djunekz.github.io/termux-app-store termux main
```

If the key cannot be downloaded or validated, nothing is added and there is no fallback to `trusted=yes`. An old entry that uses `trusted=yes` is detected and migrated. If `pkg update` fails after the repository is added, `tasctl` warns you and exits with status 1.

Fingerprint:

```text
D39134A177717A5BEBEEAE7105D70CDBB6D80295
```

See [Security Policy](Security-Policy).

---

## Official Source Check

`tasctl` stops if it is run from a fork or a renamed copy. Only `help` is exempt. This protects you from running a modified controller that pretends to be the official one.

---

## Diagnose

```bash
tasctl doctor
```

From a clone you can also run the full diagnostic tool:

```bash
python3 doctor.py
python3 doctor.py --fix
python3 doctor.py --pkg <package>
python3 doctor.py --brief
python3 doctor.py --json
```

| Option | Effect |
|---|---|
| none | Full environment diagnosis |
| `--fix` | Diagnose and apply fixes where possible |
| `--pkg <name>` | Deep check of one package's `build.sh` |
| `--brief` | One line per check |
| `--json` | Machine-readable output for CI and scripts |

---

## Files

| Item | Location |
|---|---|
| Installation folder | `$PREFIX/lib/.tas/` |
| Install record | `$PREFIX/lib/.tas/.installed` |
| Controller | `$PREFIX/bin/tasctl` |
| APT entry | `$PREFIX/etc/apt/sources.list.d/tas.list` |
| APT key | `$PREFIX/etc/apt/keyrings/termux-app-store.gpg` |

---

Related: [Installation](Installation) · [Uninstallation](Uninstallation) · [Troubleshooting](Troubleshooting)
