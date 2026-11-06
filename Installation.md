# Installation

## Requirements

- Windows 10 or 11, **64-bit (x64)**. Windows ARM, 32-bit Windows, macOS and Linux builds are not provided (Linux users can [[build from source|Building-from-Source]]).
- About **330 MB** of disk space. The installer download is about 100 MB.
- No administrator rights: the install is **per user**.
- No network: Forge works offline once installed.
- To see planet/radar images and ship models, and to install scenarios, you need your own copy of **EmptyEpsilon 2024.12.08** or **2026.09.22PR**.

## Download and verify

1. Open the [**Releases**](https://github.com/supercioni/ee-forge/releases/latest) page and download `EE-FORGE-Setup-<version>-x64.exe`.
2. Optional but recommended: check the file in PowerShell.

   ```powershell
   Get-FileHash .\EE-FORGE-Setup-<version>-x64.exe -Algorithm SHA256
   ```

   The value must match the `sha256:` shown next to the file on the release page (or the line in `SHA256SUMS.txt`, when the release includes one).

## Install

1. Double-click the installer.
2. **The installer is not code-signed**, so Windows SmartScreen may say *"Windows protected your PC"*. If the hash matched, choose **More info → Run anyway**.
3. Pick the folder (default `%LOCALAPPDATA%\Programs\EE FORGE`) and confirm. Forge creates Start-menu and Desktop shortcuts and an entry in *Installed apps*.
4. Start it from the shortcut. No terminal is needed.

Silent install, for administrators: `EE-FORGE-Setup-<version>-x64.exe /S`.

## Where your data lives

| What | Where |
|---|---|
| Projects | `Documents\EE FORGE\Projects` (change it in **Settings → Change projects folder…**) |
| Settings, registered EmptyEpsilon installations, scan indexes, copied images, DMX rig, install backups, logs | `%APPDATA%\EE FORGE` |
| The program | `%LOCALAPPDATA%\Programs\EE FORGE` |

Each project is a plain folder containing a `project.json`, so you can back it up or put it under version control. If *Documents* is synced with OneDrive, your projects are synced too. That is Windows' choice, not Forge's.

## Updating

Run the newer installer over the old one. Projects and settings are kept. Rebuilding from source does **not** update an installed copy.

## Uninstalling

*Installed apps → EE FORGE → Uninstall* (or run `Uninstall EE FORGE.exe`). The program, shortcuts and registry entry are removed. `Documents\EE FORGE` and `%APPDATA%\EE FORGE` are **kept**; delete them by hand if you want everything gone.

## What is (and is not) in the installer

- Forge itself, Electron and Chromium, with their licence notices beside the program (`THIRD-PARTY-NOTICES.txt`, `LICENSE.electron.txt`, `LICENSES.chromium.html`).
- An optional **Save backup tool** folder (a PowerShell script for campaign saves; see [[Campaign Saves|Campaign-Saves]]).
- **No EmptyEpsilon images, ship models or game files.** The ship model packs are licensed in ways that forbid redistribution, and the licence of the other resources is not established. Forge reads them from your own installation instead; see [[Getting Started|Getting-Started]].

Next: **[[Getting Started|Getting-Started]]**.
