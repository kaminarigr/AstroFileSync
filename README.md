# AstroFileSync

A lightweight Windows background service and tray application for safe astrophotography file synchronization.

Created by **YoruHikari** — [yoruhikari.gr](https://www.yoruhikari.gr/)

## Download

[Download the latest Windows installer](https://github.com/kaminarigr/AstroFileSync/releases/latest/download/AstroFileSyncSetup-x64.exe)

The installer is self-contained for Windows x64. The destination computer does not need the .NET SDK.

[Explore the new interface and setup guide](https://www.yoruhikari.gr/tools/astrofilesync)

## Highlights

- Monitors an astrophotography source folder and copies completed files automatically
- Stable-file detection to avoid copying files while NINA or another capture application is still writing them
- Optional SHA-256 verification after each copy
- Windows Service for continuous background operation
- Dashboard with a 60-second speed chart and color-coded live activity
- Night Vision Mode and optional AstroMotion status animation
- Freeze and copy the activity log while transfers continue
- Pause, resume and manual rescan controls
- Configurable source and destination folders
- Folder access checks, settings import/export without SMB credentials and a log viewer
- Four-step setup wizard with permission and free-space checks
- Automatic recovery after destination drive reconnection
- Two independent backup destinations with optional service-side write-speed measurement
- Restore preview with estimated space, previously removed frames and selective recovery
- Automatic space alerts and a session report that shows copied, pending and failed files per destination
- Persistent queues, private SMB shares and identity checks for reconnecting NAS folders
- SHA-256 checks before clearing a capture folder, plus browsing and recovery of retained versions
- Windows background resource priority and fewer destination checks while idle

## Installation

1. Download `AstroFileSyncSetup-x64.exe` from the latest release.
2. Run the installer as Administrator.
3. Select the source folder used by your capture application.
4. Select the destination or backup folder.
5. Review the folder checks and select **Save & start backup**.
6. Open AstroFileSync from the tray icon to view status or change settings.

Settings and logs are stored under:

```text
C:\ProgramData\AstroFileSync
```

## Verify the download

Each release includes a `.sha256` file. In PowerShell:

```powershell
Get-FileHash .\AstroFileSyncSetup-x64.exe -Algorithm SHA256
```

Compare the result with `AstroFileSyncSetup-x64.exe.sha256` from the same release.

## Current version

**5.0.1**

This update fixes the old Windows Start menu icon that could remain after upgrading from 4.x. Run Setup over your existing installation or choose **Check for updates**.

## Support

Website: [https://www.yoruhikari.gr/](https://www.yoruhikari.gr/)
