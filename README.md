# Marea

A local-first portfolio tracker for ETFs and stocks: import your bank statement, link each holding to the exchange where you bought it, and see what you paid in, what it is worth and what you actually earned. Your data stays on your computer, optionally encrypted.

This repository hosts the installers and release notes. Installed copies of Marea check it for updates.

## Download

Open [Releases](https://github.com/Rotolino37/marea-releases/releases) and pick the file for your system:

| System | File |
|---|---|
| Windows 10 and 11 (x64) | `Marea_<version>_x64-setup.exe` |
| macOS (Apple silicon) | `Marea_<version>_aarch64.dmg` |
| Linux | `Marea_<version>_amd64.AppImage` or `.deb` |

Versions follow the release date (`2026.12.1`); betas are marked as pre-releases.

## First start

- **Windows**: the installer is not code-signed yet, so SmartScreen may show "Windows protected your PC". Choose **More info**, then **Run anyway**. It installs per user, without administrator rights.
- **macOS**: the app is not notarized yet. The first time, right click the app and choose **Open**.
- **Linux**: make the AppImage executable (`chmod +x`) and run it, or install the `.deb`.

## Updates

Marea checks this repository every few hours. On Windows it downloads and installs the new version with one click; on macOS and Linux it opens the release page. Beta versions can be turned on or off in Settings.

Marea is a personal tracking tool, not financial or tax advice. MIT License.
