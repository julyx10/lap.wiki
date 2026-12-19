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

Only two items inside the App Data directory are critical to restore your entire Lap setup:

1. **`app-config.json`** — Library list, custom Smart Albums, per-library UI state, and storage location settings.
2. **`libraries/*.db`** — The SQLite catalog database for each library (albums, tags, ratings, culling flags, collections, faces/people, and indexed metadata).
   - *Custom DB folder:* If you moved database storage via **Settings → Advanced → Library data maintenance**, back up `*.db` from that custom folder instead.
   - *SQLite tip:* If backing up manually, close Lap first (or include any `-wal` / `-shm` companion files alongside each `.db` file) so the snapshot is consistent.

### 2. Safe to Exclude (Regenerable)

- **Thumbnail cache** (default cache directory or your custom `lap-thumbnail-cache` folder) — automatically regenerated.
- **Downloaded AI models** (`models/multilingual/`) — can be re-downloaded from **Settings → Search**.
- **WebView runtime cache** — holds general UI preferences only, not catalog data.

> **Reminder:** Your original photos, videos, and `.xmp` sidecars remain in your own folders on disk and should continue to be backed up separately as usual.

---

## Built-in Backup & Restore (`.zip`)

The safest and easiest way to back up your libraries—even while Lap is running—is under **Settings → Advanced → Library data maintenance** (which also displays your total library database size):

### Backup Libraries
1. Click **Backup…**.
2. Select the libraries you want to include (all libraries are checked by default, with an **Estimated size** preview).
3. Save the archive (default filename: `Lap-backup-YYYY-MM-DD.zip`), which contains `backup-info.json`, `app-config.json`, and consistent snapshots of each selected library `.db`.

### Restore from Backup
1. Click **Restore…** and click **Select backup file** to choose a `.zip` backup.
2. Inspect the listed libraries and check the ones you want to restore.
3. Restore is **non-destructive**: existing libraries are never overwritten; if a library name already exists, the restored copy is automatically renamed (**Already exists → will be renamed**).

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
