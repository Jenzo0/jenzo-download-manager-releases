# Jenzo Download Manager

Official distribution channel for **JDM** and **JTM** on Windows, macOS and Linux. This repository contains release information and compiled packages only.

[Browse published versions](https://github.com/Jenzo0/jenzo-download-manager-releases/releases)

<!-- jdm-release:start -->
## v1.1.3 is in testing

No v1.1.3 installer or automatic update is available yet. Only use files attached to a published release. If the list is empty, keep your current installation.

This version is being tested for repeated Download File windows and links that work only as a single transfer. If a site still requires browser verification, check your browser’s Downloads list before trying again.
<!-- jdm-release:end -->

## Choose a download

| System | Recommended package | Other options |
| --- | --- | --- |
| Windows 10 or 11, x64 | Setup EXE | MSI for managed installations or Portable ZIP |
| macOS, Apple Silicon | aarch64 DMG | |
| macOS, Intel | x64 DMG | |
| Linux, x86-64 | AppImage | DEB or RPM |

Browser extensions are distributed as separate Chromium and Firefox ZIP files. Use the installer assets under **Releases**. GitHub’s automatically generated repository archives contain this page only.

## Updates

Moving from v1.1.0 or another build that uses the old update feed? Download the first published installer from this channel, keep the same installation type and use your existing data directory.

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
