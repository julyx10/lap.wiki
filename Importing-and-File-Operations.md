# Importing & File Operations

Lap works directly with your existing folders on disk, so **you never have to import photos that are already organized in an Album**. Use **Import** when bringing new media in from an external source such as an SD card, camera, or downloads folder.

---

## Importing Media

### Import Folder (Date-Organized)

Right-click an album or folder and choose **Import folder…** to copy a whole source directory into your album:

1. Select a **Source** folder (outside the destination) and a **Destination** folder inside the album.
2. Choose a **Folder layout**:
   - **By day — `YYYY/YYYY-MM-DD`**
   - **By month — `YYYY/YYYY-MM`**
   - **By year — `YYYY`**
   - **Keep folder structure**
3. Click **Import**.

**How Import handles dates, duplicates, and companions:**
- Capture dates are read from embedded EXIF/metadata (and from XMP sidecars when XMP import is enabled).
- **Duplicate skipping**: Within each destination folder, Lap compares file size and byte-for-byte content (including companion RAW+JPEG/HEIC files, Live Photo `.mov` companions, and `.xmp` / `.aae` sidecars). Identical files are skipped cleanly (**Skipped** count), while same-name files with different content are automatically renamed so nothing is overwritten.
- **Resumable**: If you click **Cancel** mid-import, you can click **Continue** to resume while skipping already-imported source paths.
- Source files are **copied**, never deleted, so your original SD card or folder stays intact.

### Import Files

Use **Import files** to pick individual files, copy them into the active album folder, and immediately add them to Lap's index. Originals remain untouched and naming collisions receive a unique filename.

---

## Renaming Files

### Single File Rename

Select a file and press `Enter` (macOS) or `F2` (Windows/Linux), or choose **Rename file** from the context menu.

### Batch Rename

Select multiple files and open **Batch Rename**:

- **Name**: Base prefix for the renamed files.
- **Start at**: Starting integer (`1` to `4294967295`).
- **Digits**: Zero-padding width (**No padding**, or `1`–`6` digits).

Lap generates `{name}_{number}` while preserving each file's original extension and displays a live **Preview** (**Current name → New name**) for the first 100 items. Companion files (paired RAW/JPEG, Live Photo `.mov`, `.xmp`, `.aae`) are automatically renamed alongside their primary file and indicated by `(+N)` in the preview.

---

## Moving & Copying Files

From the file context menu under **Move / Copy**:

- **Move in library…** (`⇧⌘M` / `Ctrl+Shift+M`) — Move selected items to another folder inside the current library.
- **Move to folder…** — Move selected items to any folder on disk.
- **Copy to folder…** — Copy selected items to any folder on disk.
- **Copy to clipboard** (`⌘C` / `Ctrl+C`) / **Paste** (`⌘V` / `Ctrl+V`) — Standard copy/paste between folders or external apps.
- **Copy file path** (`⌥⌘C` / `Ctrl+Shift+C`) — Copy the absolute file path(s) to the clipboard.
- **Reveal in Finder / Reveal in file manager** (`⌘R` / `Ctrl+R`) — Open the containing folder and highlight the file (works on macOS, Windows, and Linux including AppImage).

### Conflict Resolution

When a destination already contains a file with the same name, the **File already exists** dialog lets you choose:
- **Skip** — Leave the existing file untouched.
- **Keep both** — Save the incoming file under a unique name.
- **Replace** — Overwrite the destination file (when allowed).
- **Apply to all conflicts** — Apply the chosen action to the remaining collisions in the batch.

> **Companion & sidecar safety:** Move, copy, and rename operations keep RAW+JPEG pairs, Live Photo `.mov` files, `.aae` files, and `.xmp` sidecars synchronized. Pending XMP writes are flushed before copying or moving files out of the library.

---

## Deleting Files (Trash vs. Permanent Delete)

Configure default deletion behavior in **Settings → General → Behavior → When deleting files**:

- **Move to trash** *(default)*: Moves files to your OS Trash / Recycle Bin. Shortcut: `⌘⌫` (macOS) or `Del` (Windows/Linux).
- **Delete permanently**: Permanently removes files from disk after confirmation (*"This can't be undone."*). Shortcut: `⌘⌥⌫` (macOS) or `Shift+Del` (Windows/Linux).

### Deleting RAW+JPEG/HEIC Pairs

When **Group RAW Pairs** is enabled and you delete a paired item, the confirmation dialog provides a **RAW pair files to delete** selector so you can choose:
- **Both files**
- **RAW only**
- **JPEG / HEIC only**

If moving to the system Trash fails (for example on certain network shares), Lap reports the failure cleanly without falling back to permanent deletion.

---

## Opening in External Apps

Right-click one or more items and choose **Open in external app…** (`⇧⌘E` / `Ctrl+Shift+E` opens the default external app directly).

Choose **Manage apps…** to open the **Manage external apps** dialog:
- Separate **Images** and **Videos** tabs.
- Register up to **5 apps** per media type via **Add app**.
- Click **Set as default** to mark the primary editor launched by `⇧⌘E` / `Ctrl+Shift+E` (e.g., darktable, Lightroom, Affinity Photo, Photoshop, GIMP, VLC, IINA).

> **Note on Linux AppImage:** Lap sanitizes its bundled AppImage environment variables before launching external apps so tools like darktable or GIMP start cleanly using your system libraries.
