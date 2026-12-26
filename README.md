# FilePorter releases

Every published version of FilePorter for macOS and Windows. This repository holds the installers only; the source code is kept elsewhere.

**[Download the latest version](https://github.com/yash-681/fileporter-releases/releases/latest)** or go to [fileporter.pages.dev](https://fileporter.pages.dev).

| File | For |
|---|---|
| `FilePorter-mac.dmg` | Mac with Apple silicon (M1 or newer), macOS 11 or later |
| `FilePorter-windows-setup.exe` | Windows 10 and 11 |
| `FilePorter-windows.msi` | Windows 10 and 11, for managed installs |
| `latest.json`, `*.app.tar.gz`, `*.sig` | Used by FilePorter itself to update. No need to download them. |

Install from the command line:

```bash
curl -fsSL https://fileporter.pages.dev/install.sh | sh
```

```powershell
irm https://fileporter.pages.dev/install.ps1 | iex
```

## For the people who work on FilePorter

Don't push code or edit releases by hand here. Versions are built in the private `fileporter-backend` repository and copied over with its `scripts/publish-release.sh`. The website's download buttons, the install commands and the update check in the app all read the **latest** release here, so deleting it or renaming its files breaks them.
