# Transwiz 1.19 Download for Windows — User Profile Migration Tool

![version](https://img.shields.io/badge/version-1.19.1099-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-2.8_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

Transwiz packages a Windows user profile into one compressed file and restores it on another machine under a new account name. The package carries the profile folder, the NTUSER.DAT hive, application data, mapped drives and printer connections; on restore the tool writes the files back, loads the hive and rewrites the profile paths for the new SID. Local and domain accounts are both handled, including a profile moved to a machine joined to a different domain. The wizard walks through source, destination and password, and the same operations run from the command line for scripted rollouts.

The archive is a standard zip file, not a proprietary container. That single decision explains most of the tool's behaviour: a large profile is split into volumes with `.z01`, `.z02` and similar suffixes, the archive can be opened by any zip utility for inspection, and the same file moves a profile between 32-bit and 64-bit Windows. On restore Transwiz unpacks the files, mounts the saved registry hive, rewrites the shell folders and file associations, and assigns the result to the account you name.

<p align="center">
  <a href="https://github.com/traquill/Transwiz/releases/tag/v1.19.1099">
    <img src="https://img.shields.io/badge/DOWNLOAD-Transwiz_1.19.1099-1B5E9B?style=for-the-badge&logo=windows&logoColor=white" alt="Download Transwiz">
  </a>
</p>

| | |
|---|---|
| **Version** | 1.19.1099 |
| **Package** | `Transwiz.msi` — 2.8 MB |
| **Architecture** | x64 / x86 |
| **Platform** | Windows 10, Windows 11, Windows Server 2016+ |
| **License** | Free for personal use |

## Works with

- Windows 11 and Windows 10 (x64, x86)
- Windows 8.1 and 7 SP1 with the legacy build
- Local and domain user accounts
- MSI deployment through GPO, SCCM or Intune
- Profiles moved between 32-bit and 64-bit installations

## SHA-256 checksum

```
511C2C0908883BC9D05295E5145B767F2633461C93A31D1CB8D765EE09CDD801  Transwiz.msi
```

```powershell
Get-FileHash .\Transwiz.msi -Algorithm SHA256
```

The values have to match exactly; a near match is a failed download.

## Install

1. Download `Transwiz.msi` and install it on both the old and the new machine.
2. On the source PC open Transwiz, choose I want to transfer data to another computer, select the profile and save the package.
3. Copy the package to the target, run Transwiz there, choose I have data to transfer and point it at the file.
4. Silent install for a rollout: `msiexec /i Transwiz.msi /qn`.

## What it does

- Packs a full user profile into one compressed file for network or USB transfer
- Restores under a different account name and rewrites the profile for the new SID
- Carries AppData, the NTUSER.DAT hive, desktop, documents and printer connections
- GUI wizard plus a command line for scripted migrations
- Leaves the source profile untouched until the restore finishes
- Converts an older profile layout to the current Windows version during restore

## Compatibility

The supported direction is one profile at a time, Windows to Windows. Profiles created on Windows 7, 8, 8.1 and 10 restore onto 10 and 11, and the wizard converts the folder layout where Windows changed it; the same archive works whether either machine is 32-bit or 64-bit. Moving a profile into a domain works, including a different domain than the source, and the wizard can rename the computer and join the domain in the same pass. Moving out of a domain into a local account is equally supported, because the profile is separated from the account that owned it.

The account model has one hard limit: Microsoft accounts and Entra ID (Azure AD) profiles are not supported. A machine signed in with a Microsoft account stores its profile under a name derived from the account, and Transwiz cannot map that identity to a new machine. The workaround is to create a local account, sign in once to build the profile, and restore into that; the Microsoft account can be linked afterwards.

What travels is the user's data and settings, not the operating system. Programs, drivers and machine-wide registry keys stay behind, so an application that stores its licence in `HKLM` must be reinstalled on the target. Additional folders outside the profile can be included in the package, and folders or file types can be excluded to keep the archive small.

## Troubleshooting

**`The profile is in use`** — the account being packaged is still logged in. Sign out of it and run Transwiz from another administrative account, not from the profile itself.

**Restore fails with access denied** — the destination account is logged in, or the tool was not started elevated. Log the account off and run the wizard as administrator.

**Package creation stops on a large profile** — the archive hit a size limit on the target file system. Save to an NTFS volume with enough free space; spanned `.z01` volumes split automatically when needed.

**Domain restore cannot contact the domain controller** — the target has no line of sight to a DC, so the account cannot be resolved. Restore into a local account first and join the domain afterwards.

**Restored desktop is empty** — the wrong profile was packed, or the destination already had a profile folder with the same name that was reused. Check the folder name under `C:\Users` before restoring.

**Files report as unreadable after restore** — the source used EFS encryption. Import the user's encryption certificate before opening them, or decrypt on the source first.

## Alternatives

- **ForensiT User Profile Wizard** — the same developer's domain-join tool, aimed at reassigning an existing profile to a new account rather than copying it.
- **USMT** — Microsoft's ScanState and LoadState pair, scriptable and free with the ADK, heavier to configure.
- **PCmover** — moves applications along with the profile, commercial.
- **Robocopy plus a registry export** — workable for a single folder, but shell folders and file associations have to be repaired by hand.

## FAQ

**Is Transwiz free?** — It is free for personal use; the publisher lists it as freeware and no longer sells a Professional edition.

**Does it move installed programs?** — No. Only the profile, its data and its user-level settings are packaged.

**Can it migrate a profile to a different domain?** — Yes, the restore can assign the data to an account in another domain, and it can join the target machine to that domain.

**Does it support Microsoft accounts?** — No. Entra ID and Microsoft account profiles are outside its scope; use a local account for the migration.

**Can the package be password protected?** — The wizard can set a password on the archive, which matters when it travels on a USB stick.

## Disclaimer

The version and package details above were recorded from the published release for offline reference. Transwiz is developed by ForensiT, and the name belongs to that company. This page is an independent index, is not connected to ForensiT, and implies no endorsement.
