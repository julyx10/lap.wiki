# Backup, Storage & Troubleshooting

This page explains where Lap stores its catalog data, how to back up and restore your libraries safely, how to migrate or clean your thumbnail cache, and how to resolve common platform issues.

---

## Where Lap Stores Data (What to Back Up)

Lap stores its application data under the bundle identifier `com.julyx10.lap`:

| Platform | App Data Directory (Critical) | Default Thumbnail Cache (Regenerable) |
|---|---|---|
| **macOS** | `~/Library/Application Support/com.julyx10.lap/` | `~/Library/Caches/com.julyx10.lap/` |
| **Windows** | `%LOCALAPPDATA%\com.julyx10.lap\` | `%LOCALAPPDATA%\com.julyx10.lap\cache\` |
| **Linux** | `~/.local/share/com.julyx10.lap/` *(or `$XDG_DATA_HOME/com.julyx10.lap/`)* | `~/.cache/com.julyx10.lap/` |

### 1. Critical Files (Include in Your Backups)

For a complete backup of your Lap library data and organization, keep the following files and directories:

1. **`app-config.json`** — Library list, custom Smart Albums, per-library UI state, and storage location settings.
2. **`libraries/*.db`** — The SQLite catalog database for each library (albums, tags, ratings, culling flags, collections, faces/people, and indexed metadata).
   - *Custom DB folder:* If you moved database storage via **Settings → Advanced → Library data maintenance**, back up `*.db` from that custom folder instead.

For example, a default installation may contain:

```text
com.julyx10.lap/
├── app-config.json
└── libraries/
    ├── default.db
    └── ...
```

To use an external backup tool, include `app-config.json` and the entire library database directory. Completely quit Lap before copying these files. If any SQLite `-wal` or `-shm` companion files are present, keep them alongside their corresponding database files.

Keep regular backups on a separate storage device, especially after making significant changes to your libraries.

### 2. Optional or Regenerable Data

- **Thumbnail cache** (default cache directory or your custom `lap-thumbnail-cache` folder) — automatically regenerated.
- **Downloaded AI models** (`models/multilingual/`) — can be re-downloaded from **Settings → Search**.
- **WebView cache** — can be regenerated. The WebView's persistent storage may also contain general application preferences, so include it in your user-profile backup if you want to preserve those preferences.
- **Log files** (`logs/`, if present) — useful for troubleshooting, but unnecessary for restoring a library.

> **Reminder:** Your original photos, videos, and `.xmp` sidecars remain in your own folders on disk and should continue to be backed up separately as usual.

---

## Built-in Backup & Restore (`.zip`)

The safest and easiest way to back up your libraries—even while Lap is running—is under **Settings → Advanced → Library data maintenance** (which also displays your total library database size):

### Backup Libraries
1. Click **Backup…**.
2. Select the libraries you want to include (all libraries are checked by default, with an **Estimated size** preview).
3. Save the archive (default filename: `Lap-backup-YYYY-MM-DD.zip`) to a safe location. It contains `backup-info.json`, `app-config.json`, and consistent snapshots of each selected library `.db`.

The database snapshots preserve your catalog metadata, ratings, favorites, tags, collections, faces and indexed search data. Back up your original media files and XMP sidecars separately. The separate thumbnail cache is optional and can be regenerated.

### Restore from Backup
1. Install the same or a newer version of Lap.
2. Open **Settings → Advanced → Library data maintenance**, click **Restore…**, and click **Select backup file** to choose a `.zip` backup.
3. Inspect the listed libraries and check the ones you want to restore.
4. Restore creates new libraries and preserves your existing ones. If a library name already exists, the restored copy is automatically renamed (**Already exists → will be renamed**).

The built-in restore imports the selected library databases with default library state. Although the ZIP contains a copy of `app-config.json`, the restore operation does not apply that configuration automatically. Custom Smart Album definitions, per-library view settings and general application preferences may need to be configured again.

### Restore from a Manual Backup

To recover your original library configuration and databases together:

1. Install the same or a newer version of Lap, then completely quit the application.
2. Keep a separate copy of any existing Lap data before restoring your backup.
3. Restore `app-config.json` and the backed-up library database directory to their original locations. If you used a custom database location, make sure it is available at the path recorded in the configuration.
4. Restore your original photos, videos and sidecar files, then launch Lap and check your libraries.

If your photo folders have moved or their drive letters have changed, use [Relink](Albums-Scanning-and-Relinking#relinking-moved-albums) to update the album locations while preserving their organization and metadata.

For more information about preserving supported metadata with your original files, see [Metadata & XMP Sidecars](Metadata-and-XMP-Sidecars). XMP sidecars provide an additional layer of protection, while the library databases and configuration preserve Lap-specific organization.

---

## Database & Thumbnail Cache Maintenance (`Settings → Advanced`)

### Thumbnail Cache (shows total cache size)

- **Change cache location** (**Change…** / **Reset default location**):
  - Migrates thumbnails for all libraries into a `lap-thumbnail-cache` folder at the chosen destination, with live progress and a **Cancel** button (cancelling rolls back cleanly).
  - If the previous cache drive is unavailable, Lap offers **Continue and regenerate** so you can switch to a new drive and rebuild thumbnails cleanly.
- **Change thumbnail resolution**: Choose `Low (256 px)`, `Standard (512 px)`, or `High (1024 px)`.
- **Clean unused cache** (**Clean**): Scans all libraries and removes orphaned thumbnail files no longer referenced by any library (skipping very recent files to avoid race conditions) and reports freed space.

### Library Data Maintenance (shows total DB size)

- **Change data location** (**Change…** / **Reset default location**): Moves all library `.db` files to a custom local folder. *(Wait until any active album scan or face indexing finishes before moving database storage.)*

---

## Troubleshooting & FAQ

### Videos won't play or show black frames on Linux
Install the system GStreamer codecs (required for both `.deb` and AppImage):
```bash
sudo apt install gstreamer1.0-libav gstreamer1.0-plugins-good
```

### External app (e.g., darktable / GIMP) fails to launch from Linux AppImage
Upgrade to **v0.4.2+**, which sanitizes AppImage-specific library environment variables before launching external apps.

### Cloud-only files (iCloud Drive, OneDrive, Dropbox)
Lap detects cloud-only placeholders and guards preview/dedup operations so browsing or scanning duplicates does not trigger unwanted downloads. Download originals locally when you need to edit, export, or verify exact hashes.

### Album shows "Offline" after moving a folder or changing drive letter
Do not delete and re-add the album (which would lose catalog metadata). Open **Edit album → Relink…** and point it to the new folder location—see [Albums, Scanning & Relinking](Albums-Scanning-and-Relinking#relinking-moved-albums).

### Map View tiles are blank
- Map tiles require an active internet connection.
- If you are in mainland China and global OpenStreetMap tiles are blocked, switch **Settings → Advanced → Map → Map provider** to **China (Tianditu)** and enter your Tianditu API token.
