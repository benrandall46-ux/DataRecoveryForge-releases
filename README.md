# DataRecoveryForge: releases

Installers for **DataRecoveryForge**, a full-image backup and restore tool for Windows PCs and VMware Workstation
virtual machines. It backs up whole disks while Windows is running, stores only what changed, and restores single
files, drives or the entire PC.

This repository holds **only the installers**. The source is not published here.

## Install

Download `DataRecoveryForge-<version>-win-x64.msi` from the
[latest release](https://github.com/benrandall46-ux/DataRecoveryForge-releases/releases/latest) and run it.

- It needs 64-bit Windows and administrator rights. The .NET runtime is included.
- It is **not code-signed**, so Windows SmartScreen may warn: choose *More info → Run anyway*.
- To check a download first, compare this with the SHA-256 GitHub shows next to the file:

```powershell
Get-FileHash .\DataRecoveryForge-0.13.0-win-x64.msi -Algorithm SHA256
```

## Updating

Version 0.13.0 and later update themselves: press **Updates** at the top of the window. The app only checks when you
press it, and refuses a download whose checksum doesn't match. Jobs, settings and backups are kept.

Still in development (before version 1.0). Test a restore before you rely on any backup.
