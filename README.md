# Maple

Maple is a lightweight, portable Windows launcher: a tabbed quick-launch panel for your portable apps, with an optional built-in system-information overlay (CPU, memory, GPU, disk, network). Pure Win32 + GDI, single portable exe, no installation, no runtime dependencies.

## Download

Grab the latest `Maple.exe` from [Releases](https://github.com/Roughmale/Maple/releases/latest).

## First run

- Put `Maple.exe` anywhere you like and double-click it.
- On first run Maple creates an empty `Maple` folder next to the exe (`data.json`, `setting.json`, `Backup`, `icons`, `App`, `log.txt`). It does **not** scan your disk or import anything automatically — your panel starts empty.
- Put your portable apps under `Maple\App\`; items dropped from there are stored with relative `/APP/...` paths so the whole folder stays portable.
- Drag & drop apps, shortcuts or folders onto the panel to add items; right-click an item for its full menu (edit, icon, hotkey, open with, and more). Right-click empty panel space and choose **Add Item...** to pick files from disk.
- Three optional icons are embedded in `Maple.exe` and placed in `Maple\icons\` on first run. Settings → Program Icon opens a file dialog in that folder, where you can pick one or browse for your own ico / png / jpg / bmp.

## Requirements

- Windows 10 / 11 (x64)
- No .NET / runtime needed

## Update

Right-click the tray icon (or the panel) → **Check for Updates**. Maple reads `update.json` from this repo, asks for confirmation, downloads the new exe, verifies its SHA256 before replacing itself and restarts. Auto-check runs at startup and every 24 hours; you can turn it off in Settings → **Auto-check updates**.

## Settings

- Title text & title colour, custom program icon (ico / png / jpg / bmp)
- Panel window and accent colours
- Per-group and per-tab text colours and fonts (with reset to default)
- Status bar text style: text colour, warning colour and font, with live preview and reset
- Tray left-click popup position: bottom-right corner or last position
- After clicking an app: close the panel automatically or keep it open
- Start with Windows: start minimized to the tray at logon (current user, tied to the exe path)
- Resizable borderless main panel (drag any edge or corner; right-click -> Lock window size freezes the size) — size and position are remembered
- Per-tab icon size (default / large / medium / small), view mode (default / list / icons) and batch actions (multi-select, copy/move, shortcut, text color, delete) via right-click on the panel or a left-hand tab
- Language: Simplified Chinese / English
- Screenshot hotkey (system-info tools), system-info visibility
- Item analysis: double-click the panel status bar (or right-click → Item Analysis) to list redirected / missing items
- WebDAV sync: always syncs items, settings and icons (data.json, setting.json, icons) automatically on startup / exit or manually. Optionally (manual **Sync Now** only) syncs app packs: every referenced program is packed and uploaded one by one (progress advances pack by pack) into `AppPacks/packs/<hash>.zip`, and extracted into `Maple\App` on other computers. A dedicated program folder is zipped as a whole; an exe dropped loose into a shared category folder (e.g. `1.硬件信息`, `0.备份`) is zipped as that single exe, so category folders are never bundled. Deduplicated per folder, and a packed folder excludes nested folders that have their own referenced exes so no file is uploaded twice. Temporary zips live only in `Maple\syncCache` and are deleted right after transfer; nothing is ever auto-deleted. Sync runs on startup, on exit, or manually via **Sync Now**, with live progress (overall percent) and transfer speed (MB/s or KB/s) shown in the panel status bar only while a sync is running; the final result stays in the WebDAV dialog / settings page. A slow sync can be stopped at any time with **Stop Sync** (in the WebDAV dialog, or the Sync/Stop button in Settings), and quitting never waits for a slow network because uploads go through a temporary `.davpart` file and are moved into place only when complete. Sync never deletes files automatically: a file missing on one side is restored or re-uploaded from the other side, and a failed remote listing aborts the App sync instead of treating files as deleted. Conflicts pick the newer file and keep backups under `Maple\Backup\sync`. The WebDAV password is encrypted with Windows DPAPI and is never uploaded with `setting.json`. **Delete Account Info** in the WebDAV dialog clears the saved server URL, username and password (and local sync state files; it also stops a running sync)

## Note

This repository is only a release channel (`README.md` + `update.json`). Source code is not published here.
