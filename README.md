# Jenzo Download Manager

Official distribution channel for **JDM** and **JTM** on Windows, macOS and Linux. This repository contains release information and compiled packages only.

[Browse published versions](https://github.com/Jenzo0/jenzo-download-manager-releases/releases)

## Choose a download

| System | Recommended package | Other options |
| --- | --- | --- |
| Windows 10 or 11, x64 | Setup EXE | MSI for managed installations or Portable ZIP |
| macOS, Apple Silicon | aarch64 DMG | |
| macOS, Intel | x64 DMG | |
| Linux, x86-64 | AppImage | DEB or RPM |

Browser extensions are available as separate Chromium and Firefox ZIP files. Use the installer assets under **Releases**. GitHub’s automatically generated repository archives contain this page only.

## Updates

If your current version checks the previous release channel, manually install the first version from this channel once. Use the same installation type and keep your existing data directory.

Windows Setup, macOS and Linux AppImage installations check for updates automatically when enabled. The app verifies the update signature before installation. Portable, MSI, DEB and RPM installations use the release page or their package manager.

## Verify a download

Compare the file digest with the entry in `SHA256SUMS.txt` for the same version. Replace the filename with the file you downloaded.

```powershell
Get-FileHash .\installer.exe -Algorithm SHA256
```

```sh
shasum -a 256 package.dmg
```

## Report a problem

[Open an issue](https://github.com/Jenzo0/jenzo-download-manager-releases/issues) with your version, operating system, installation type and reproduction steps. Remove private links, cookies, tokens and personal paths from logs and screenshots.
