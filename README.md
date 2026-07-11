# OnTask — Landing Page

The marketing + download page for **OnTask**, a focus browser that keeps you on one task.

- **Live site:** https://0sha-dow0.github.io/ontask-webpage/
- **App source:** https://github.com/0sha-dow0/Kavanam
- **Downloads:** the macOS builds are published as assets on the [latest release](https://github.com/0sha-dow0/ontask-webpage/releases/latest).

## What's here

- `index.html` — the full landing page (self-contained: fonts, styles, and the live curation demo are all inline).
- `.nojekyll` — tells GitHub Pages to serve files as-is (no Jekyll processing).

## Downloads

The Mac builds are ~200 MB each, which is over GitHub's 100 MB per-file limit for
repositories, so they are distributed as **GitHub Release** assets rather than
committed here. The download buttons on the site link to:

- `ontask-v1.35.6-mac-arm64.zip` — Apple Silicon (M1/M2/M3)
- `ontask-v1.35.6-mac-x86.zip` — Intel

## First launch on macOS

The app is ad-hoc signed but not notarized, so on first launch macOS will warn
that it can't verify the developer:

1. Unzip and drag **OnTask** to **Applications**.
2. Double-click it, then click **Done** on the warning.
3. Open **System Settings → Privacy & Security**, scroll down, click **Open Anyway**.

Or from the terminal: `xattr -dr com.apple.quarantine /Applications/OnTask.app`

## Credits

OnTask is built on the open-source [Min](https://minbrowser.org) browser and is
licensed under Apache-2.0.
