<p align="center"><img src="assets/dropsync_logo.png" alt="DropSync" width="520"></p>

<h1 align="center">DropSync DJ Music Management System</h1>
<p align="center">Organise your DJ library: tags, BPM and key, crates, duplicates and clean-up, all on your own computer.<br>
By <b>KarmaTech</b>.</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest version</b></a></p>

---

## Download

Open the **[latest release](../../releases/latest)** and download the file for your computer:

| Computer | File |
| --- | --- |
| Windows 10 or 11 (64-bit) | `DropSync-Setup-…-windows.exe` |
| Mac with an Apple M1, M2, M3 or newer chip, macOS 14 Sonoma or newer | `DropSync-…-macos-apple-silicon.dmg` |
| Mac with an Intel processor, macOS 10.14 Mojave or newer | `DropSync-…-macos-intel.dmg` |

Not sure which Mac you have? Apple menu › About This Mac shows the chip (or processor) and macOS version.
An Apple-chip Mac on macOS 13 or older can use the Intel version (macOS runs it through Rosetta), or update macOS for free.
Macs on macOS 10.13 High Sierra or older aren't supported.

## Installing on Windows

1. Double-click the downloaded `DropSync-Setup-…-windows.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**.
   Windows shows this for new programs that don't have a paid publisher certificate yet.
3. Accept the license agreement and click **Install**. No administrator password is needed.
4. Open DropSync from the Start menu or the desktop shortcut.

To remove it: Settings › Apps › Installed apps › DropSync › Uninstall. Your library, crates, playlists and backups are kept in case you reinstall.

## Installing on a Mac

1. Double-click the downloaded `.dmg`, then drag **DropSync** onto the **Applications** folder.
2. Open DropSync. The first time, macOS says it can't check the app (it asks this once for apps from outside the App Store):
   - **macOS 15 or newer:** click **Done**, open **System Settings › Privacy & Security**, scroll down, click **Open Anyway** next to DropSync and confirm.
   - **macOS 14 or older:** right-click (or Control-click) DropSync in Applications, choose **Open**, then **Open** again.

## First start

DropSync suggests the folders where your music usually is. Tick them and press **Scan**.
DropSync only reads your music: it never moves, renames or changes a file unless you ask it to.

**Streaming tab:** DropSync can also list the TIDAL tracks that VirtualDJ, Serato and rekordbox know about, so you can sort them into crates and see which ones you already own as files. It only reads track details (title, artist, BPM, key); the streamed music stays in your DJ app and is never opened, played or copied.

## Found a problem?

When something goes wrong, DropSync shows a report window: press **Email Report**.
You can also use **Library Tools › Report a Problem**, or write to djkarma@karmaunderground.pro.

## Checking your download (optional)

Each release includes `SHA256SUMS.txt`. On Windows, `Get-FileHash <file>` in PowerShell shows a file's SHA-256; on a Mac, `shasum -a 256 <file>` in Terminal. It should match the line in `SHA256SUMS.txt`.

---

Please send people to this page rather than sharing the installer files, so they always get the newest version.
This page has the installers only; DropSync's source code isn't published.
Use of DropSync is covered by the [license agreement](LICENSE.txt).

Copyright © 2026 KarmaTech. All rights reserved.
