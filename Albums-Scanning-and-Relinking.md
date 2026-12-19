# Albums, Scanning & Relinking

In Lap, an **Album** is a link to a real folder on your filesystem. Lap reads your existing folder hierarchy in place without copying files into a proprietary container.

---

## Adding an Album

1. Open the **Albums** tab in the left sidebar and click **New album** (or use the Welcome screen).
2. On the **General** tab:
   - Click **Select a folder** to choose the root directory on disk.
   - Optionally customize the **Name** and **Description**.
   - **Scan immediately after adding** is checked by default. Uncheck it if you want to add a large folder root and scan subfolders lazily on demand (see [On-Demand Folder Indexing](#on-demand-folder-indexing) below).
3. Optionally switch to the **Exclusions** tab to filter what gets indexed.

> **Overlapping albums:** Lap prevents adding duplicate, parent, or child folders that overlap an existing album in the same library. If you want to manage a parent directory that already contains a sub-album, remove the inner album first or keep them separate.

---

## Album Exclusion Filters

Open **Edit album → Exclusions** (both when creating or editing an album) to control what Lap scans:

- **Exclude file types**: Exclude **Images**, **RAW**, or **Videos** individually. At least one file type must remain included.
- **Exclude small images**: Set a minimum size threshold (**Off**, **160 px**, **320 px**, or **640 px**). Images whose *width and height are both* below the threshold are skipped—useful for ignoring tiny thumbnails or icon assets.
- **Exclude folders**: Browse the lazy-loaded subfolder tree (with a **Search folders** box when more than 8 folders are visible) and check any nested folders you want Lap to skip. Excluding a folder automatically excludes all of its nested subfolders.

A live preview shows **To scan** vs. **Excluded** file counts and sizes. When you change exclusion filters on an existing album, the confirmation button changes to **Save & Update** to apply the updated rules to the catalog.

---

## Scanning & On-Demand Folder Indexing

### Full Album Scan

- Right-click an album and choose **Scan album** to scan all included folders, index new/modified files, extract EXIF/IPTC/XMP metadata, generate thumbnails, and compute AI embeddings.
- In **Edit album → General**, the **Scan Status** bar summarizes **Indexed**, **Skipped** (unsupported files such as PDFs, text files, or archives), **Failed**, and **Pending** counts alongside the **Last full scan** timestamp.
- If a scan is interrupted (for example, by closing Lap or disconnecting a drive), Lap records recovery state and can resume cleanly.

### On-Demand Folder Indexing

If you uncheck **Scan immediately after adding** when creating an album:

- Unscanned folders show a subtle dot indicator (*"Not scanned yet. Open this folder to scan it."*).
- Clicking a folder immediately scans **only that folder** on demand, letting you browse huge archives or network drives without waiting for a full upfront scan.
- You can still trigger a full **Scan album** from the album's context menu at any time.

### Folder-Level Controls

Right-click any folder in the album tree to:
- Toggle **Show subfolder files** (view only direct files in the folder, or include all nested subfolders).
- **Favorite** a folder for quick access.
- Exclude a folder from search or create/rename/move/copy/delete folders directly on disk.

---

## Offline Albums

When an external drive, SD card, or NAS containing an album is disconnected:

- The album displays an **Offline** badge in the sidebar.
- You can still browse its cached thumbnails, view metadata in **File Info**, search, and filter normally.
- Actions that require the original files on disk (**Scan album**, **Import folder…**, editing, exporting, moving, deleting, or dragging files into the album) are disabled with a clear notice until the storage device is reconnected.

---

## Relinking Moved Albums

If you move an album folder to a new drive, rename its root path, or migrate to a new computer, you do **not** need to delete and re-index the album. Use **Relink Album** to preserve all tags, ratings, culling flags, collections, faces, and metadata:

1. Open **Edit album** on the unavailable album and click **Relink…**.
2. The **Relink Album** dialog displays the **Current location** and catalog summary (`files · folders · size`).
3. Click **Choose folder…** to select the **New location**.
4. Lap compares the new folder against the catalog and reports:
   - Matched files
   - Files that differ in size
   - Missing files
   - Newly added files
5. Review the summary and confirm **Relink** to update the album path in place.
   - If `0` files match, Lap requires an explicit confirmation checkbox (*"No files match. I understand and want to relink to this location."*) to prevent accidental mis-linking.
   - Relinking is blocked if the target overlaps another album or while a scan is active.
