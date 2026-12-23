# VORYN Releases

Downloads and updates for the **VORYN launcher**, the Windows launcher for the Doombringerz game servers. No source code in here, just the files the launcher needs.

## Download

Get `VORYN_x.x.x_x64-setup.exe` from the [latest release](https://github.com/Doombringerz/voryn-releases/releases/latest) and run it.

The installer has no code signing certificate, so Windows SmartScreen may complain about an unknown publisher. Choose **More info**, then **Run anyway**.

## Updates

VORYN looks here for a new version when it starts. It reads `latest.json`, downloads the installer named in it and checks the signature against the key built into the launcher. Wrong signature, no install.

## What is in a release

| File | What it is |
|---|---|
| `VORYN_x.x.x_x64-setup.exe` | The Windows installer, also used for updates |
| `VORYN_x.x.x_x64-setup.exe.sig` | The signature the launcher checks |
| `latest.json` | The newest version, its notes and its download address |

Older versions are listed in [CHANGELOG.md](CHANGELOG.md).

## Something broken?

Tell me through [doombringerz.com](https://www.doombringerz.com/contact).

---

(c) Doombringerz - All Rights Reserved.
