# S.W.I.F.T. Releases

Installers for the S.W.I.F.T. desktop applications. This repository holds **no source code**: only finished,
checked installers and their checksums, published as GitHub Releases, plus `latest.json`, the list of the current
version of each application.

| Application | What it is |
|---|---|
| **SWIFT Ecosystem Launcher** | One launcher that houses the S.W.I.F.T. divisions you choose (Workflows, Studio, Gaming, Academy, Portfolio), each as its own tab. It installs each division's pack (`.swdiv`) from this repository |
| **SWIFT Workflows Launcher** | The launcher for S.W.I.F.T.'s workflow applications, such as SWIFT Folio. Install this first: SWIFT Folio opens only from it |
| **SWIFT Folio** | A desktop app to read, write, convert and build documents (part of S.W.I.F.T. Developer Tools) |

SWIFT Workflows Launcher replaces **SWIFT Launcher**, whose last release, `launcher-v0.1.0`, stays here for reference
only. Other official S.W.I.F.T. launchers may be published here later, each with its own tag prefix and `latest.json` entry.

## Installing

1. Download the **SWIFT Workflows Launcher** installer for your computer from the latest release.
   - Windows (64-bit): `SWIFT-Workflows-Launcher-Setup-<version>.exe`
   - Linux (64-bit): `SWIFT-Workflows-Launcher-<version>.AppImage` (`chmod +x` it, then run it)
2. Open the Launcher, sign in, and open the apps you have from there.
3. Use **SWIFT Folio 0.1.2 or later** with SWIFT Workflows Launcher. SWIFT Folio 0.1.1 looks only for the old SWIFT
   Launcher; Folio 0.1.2 looks only for SWIFT Workflows Launcher.

The installers are not code-signed yet. On Windows, SmartScreen warns the first time: choose **More info**, then
**Run anyway**.

**Check a download** against the release's `SHA256SUMS-<app>-<version>.txt`:

```bash
sha256sum -c SHA256SUMS-workflows-launcher-<version>.txt --ignore-missing
```
```powershell
Get-FileHash .\SWIFT-Workflows-Launcher-Setup-<version>.exe -Algorithm SHA256
```

**Replacing SWIFT Launcher 0.1.0** (internal test installs only). SWIFT Workflows Launcher is a separate app and does
not remove it. Uninstall **SWIFT Launcher** from Windows Settings ▸ Apps ▸ Installed apps, and delete
`%APPDATA%\SWIFT Launcher` if it is left behind. On Linux, delete `SWIFT-Launcher-0.1.0.AppImage`. Sign in again in the
new Launcher.

## How releases are laid out

- One GitHub Release per application and version, tagged `ecosystem-launcher-v<version>`, `workflows-launcher-v<version>`,
  `folio-v<version>` or `<division>-division-v<version>` (`launcher-v0.1.0` is the retired SWIFT Launcher).
- Each release has the installers for each platform and a `SHA256SUMS-<app>-<version>.txt` (for example
  `SHA256SUMS-workflows-launcher-0.2.0.txt`).
- Only SWIFT Workflows Launcher releases are marked **Latest**, so `/releases/latest` always opens the Launcher (SWIFT
  Folio's installer sends people there when the Launcher is missing). Other apps' releases are published with "Set as
  the latest release" turned off. A release candidate is published as a **pre-release** first and is not marked Latest.
- `latest.json` (in this repository) lists the current version of each application, keyed by application id
  (`swift-workflows-launcher`, `swift-folio`), with each installer's kind, download address, SHA-256 and size in
  bytes. It changes only when a release is promoted. Installing apps from inside the Launcher is planned to read it and
  refuse a file whose SHA-256 does not match; no released app reads it yet.
- **SWIFT Ecosystem division packs** (`swift-workflows-division`, `swift-studio-division`, `swift-gaming-division`,
  `swift-academy-division`, `swift-portfolio-division`) are released the same way, tagged `<division>-division-v<version>`
  (for example `gaming-division-v0.1.0`), with the `.swdiv` file as the only attachment and "Set as the latest release"
  turned off. Their `latest.json` entries use platform `any` with kind `division`. SWIFT Ecosystem reads `latest.json`
  from `main` and installs a pack only if its size and SHA-256 match.

## Licence

The S.W.I.F.T. applications are proprietary: see [LICENSE](LICENSE). The open-source components they include
keep their own licences: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

© 2026 Streamlined Workflows & Innovation for Training L.L.C. All rights reserved.
