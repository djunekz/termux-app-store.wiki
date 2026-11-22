# Privacy Policy

Short version: **no account, no tracking, no telemetry.** Official text: [PRIVACY.md](https://github.com/djunekz/termux-app-store/blob/master/PRIVACY.md).

## What the app does on the network

Only when you run a command that needs it:

- Fetch the package index and test mirrors
- Download `.deb` files and checksums
- Download source code and dependencies during source builds
- Reach public repositories named in build scripts

Nothing is sent to the project's maintainers.

## What is stored on your device

In `~/.cache/termux-app-store` and the install folder:

- The cached package index
- Downloaded `.deb` files
- Activity history, settings and size or speed caches
- Build logs and temporary files

Delete them any time (`tas cache clear`, or remove the folder). See [Files and Cache](Files-and-Cache).

## Reporting an issue from the app

**Report an issue** (`F5`) only opens a web page in your browser, pre-filled with app, Python, Textual, Termux and Android versions, CPU architecture and recent log lines. The app sends nothing itself. Read and edit the text, and remove tokens or private paths before you submit.

## Not collected

Names, emails, phone numbers, location, contacts, device identifiers, analytics or advertising data.

## Third parties

Downloads come from GitHub, GitHub Pages and CDNs (Cloudflare, jsDelivr), and from upstream sources named in recipes. Their own privacy policies apply to those connections.

Related: [Security Policy](Security-Policy) · [Files and Cache](Files-and-Cache)
