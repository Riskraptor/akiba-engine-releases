# Akiba Engine

Akiba Engine runs Akiba Risk on one computer: IFRS 9 expected credit loss, SASRA prudential ratios, check-off
arrears, credit scores and stress tests for Kenyan SACCOs. Everything it needs is in the installer, so there is
nothing else to download or install.

This repository holds only the installers. Download the newest from
[Releases](https://github.com/Riskraptor/akiba-engine-releases/releases/latest).

You need a **licence key** from Akiba Risk (it looks like `AKE-XXXXX-XXXXX-XXXXX-XXXXX`). Akiba Engine asks for it
the first time it opens, and the computer needs the internet that first time.

## Which file

| Computer | File |
| --- | --- |
| Windows 10 or 11 | `Akiba-Engine_<version>_x64-setup.exe` |
| macOS 11 or later, Apple silicon | `Akiba-Engine_<version>_aarch64.dmg` |
| Ubuntu 24.04 or later, Debian 12 or later | `Akiba-Engine_<version>_amd64.deb` |
| Fedora 37 or later, RHEL 10 | `Akiba-Engine-<version>-1.x86_64.rpm` |

There is no version for Intel Macs, or for Linux without dpkg or rpm.

The computer needs at least 2 GB of free disk space (10 GB is comfortable), 8 GB of memory is comfortable, and ports
7380, 7381 and 7382 must be free.

## Check the download

Each release has a file `SHA256SUMS`. Before installing, check that the file you downloaded has the checksum on its
line there:

* Windows, in PowerShell: `Get-FileHash .\Akiba-Engine_<version>_x64-setup.exe` (the same letters, in capitals).
* macOS, in Terminal: `shasum -a 256 Akiba-Engine_<version>_aarch64.dmg`
* Linux, with SHA256SUMS in the same folder: `sha256sum --check --ignore-missing SHA256SUMS`

If they differ, do not install it: download it again.

## Install

* **Windows:** run the .exe. It installs for your account only, so it does not ask for an administrator. The first
  time, Windows shows "Windows protected your PC": choose **More info**, then **Run anyway**.
* **macOS:** open the .dmg and drag Akiba Engine to Applications. The first time, macOS says it cannot check the app:
  open **System Settings > Privacy & Security**, scroll to the message about Akiba Engine and choose **Open Anyway**.
* **Ubuntu or Debian:** `sudo apt install ./Akiba-Engine_<version>_amd64.deb`
* **Fedora or RHEL:** `sudo dnf install ./Akiba-Engine-<version>-1.x86_64.rpm`
* **Linux with GNOME** (Fedora, Debian): tray icons need the "AppIndicator and KStatusNotifierItem Support"
  extension. Ubuntu has it already. Without it Akiba Engine still runs: open it again from the applications menu
  and its panel appears.

The installers are not signed with a company certificate yet, which is why Windows and macOS ask the first time.

Then open Akiba Engine, enter the licence key and choose **Set up Akiba Risk on this computer**.

## Updating

When a newer Akiba Engine is out, its panel says so, with a link to download it. Make a backup first, then install the new
installer over the old one. Your data, keys, licence and settings are kept.
