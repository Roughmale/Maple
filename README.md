# Maple

Maple is a lightweight, portable Windows launcher: a tabbed quick-launch panel for your portable apps, with an optional built-in system-information overlay (CPU, memory, GPU, disk, network). Pure Win32 + GDI, single portable exe, no installation, no runtime dependencies.

## Download

Grab the latest `Maple.exe` from [Releases](https://github.com/Roughmale/Maple/releases/latest).

## First run

- Put `Maple.exe` anywhere you like and double-click it. Maple starts hidden in the notification area (tray): the panel is not popped up automatically, click the tray icon to open it. The desktop info block is restored from its local cache on start so it appears immediately.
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
- Cloud backup & restore (WebDAV, manual only): no automatic sync on startup or exit. **Backup to Cloud** first checks local files and the cloud, then shows a confirmation dialog with the item/pack/icon counts, the estimated number of packs and size to upload, and the complete backups already in the cloud (before the first complete backup this shows "no complete backup yet"). On confirm, missing packs and icons are packed/uploaded one by one into `MapleBackup/packs/<blobKey>.zip` / `MapleBackup/files/<blobKey>.bin` (content-addressed, so unchanged software is reused and old versions stay for old backups) and a dated manifest `MapleBackup/snapshots/<YYYY-MM-DD_HHMMSS>.json` is uploaded last. A snapshot only counts as complete when its manifest is valid and every referenced pack/icon exists in the cloud. Category/parent folders (numbered folders, backup folders) are never zipped as a whole: loose exes in them are packed as single-file packs, dedicated program folders keep their subfolders, unreferenced folders are not uploaded, and nested pack roots are excluded from parent packs. **Restore from Cloud** lists all complete backups newest first with time, item count, pack count and size; pick any date to restore. Restoring backs up current local settings to `Maple\Backup\restore\` first, skips packs whose local content already matches the snapshot, downloads and overwrites only missing/different packs (same-name files are overwritten, extra local files are never deleted), restores icons, then applies `data.json` / `setting.json` (local WebDAV account, appRoot and window geometry are kept) and reloads immediately. Restore can be "settings only" via the checkbox. Progress and speed appear in the panel status bar only while a backup/restore is running; final results stay in the cloud status line and restore dialog. If one pack fails to pack (for example a locked file), the backup does not stop: it keeps processing the remaining packs, then lists the failed packs with the reason and asks whether to write the backup without them or cancel; packs already uploaded stay in the cloud and are reused by the next backup, and a backup written without failed packs is marked in the restore dialog. If Windows tar crashes or fails on a package, Maple retries and then falls back to its own built-in uncompressed ZIP packer (restore falls back to a matching reader), so the backup still completes. If Maple is closed, crashes or the PC shuts down during a restore, the staging files are kept and the next launch offers **Resume last restore** in the tray menu (a one-time tray balloon, no popup): packs already restored are skipped, fully downloaded packs are reused, and the partially downloaded pack resumes/restarts by itself. During a restore the backup's software list is applied to the panel first (items whose files are not downloaded yet show as unavailable) and each restored pack immediately turns its entries usable; cancelling or failing a restore puts the previous settings/data back. In the Restore from Cloud window, **Delete Selected** removes one cloud backup record after a confirmation (the manifest record only: the backup disappears from the list, uploaded packs stay in the cloud for other backups). When an item points to a PortableApps `Start.exe` next to its `PortableApps` folder, the suite is backed up without duplication as small independent packs: Start.exe, Documents, the PortableApps.com platform folder, and for every app folder its direct children (App = program files, Data = user data, launcher exe, ...) so unchanged program files and untouched apps are reused and only the changed part is re-uploaded; browser cache folders (Cache/cache2/GPUCache/...) are excluded from packs and signatures so cache churn never triggers an upload. Both operations can be stopped at any time; a failed/cancelled backup never appears as a snapshot, and a failed restore never changes `data.json` / `setting.json`. Remote data is never deleted automatically. The WebDAV password is encrypted with Windows DPAPI and is never uploaded with `setting.json`; snapshots omit `webdav` / `appRoot` / window geometry. **Delete Account Info** in the WebDAV settings dialog clears the saved URL, username and password plus local backup/legacy sync state files (it never touches cloud backups or `Maple\Backup\`). Closing the Settings window never interrupts a backup or restore (the cloud dialogs are independent); the tray menu also has **Backup to Cloud / Restore from Cloud** (with live status and Stop) and closing the restore window only hides it (the restore keeps running in the background; use its Stop button or Settings' Stop button to cancel). Note: WebDAV is required; Aliyun Drive / Quark Drive do not offer standard WebDAV and are not supported directly.

## Note

This repository is only a release channel (`README.md` + `update.json`). Source code is not published here.
