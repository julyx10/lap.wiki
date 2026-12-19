# AI Search, Faces & Deduplication

All AI features in Lap run **100% locally** on your machine using ONNX Runtime—no cloud APIs, no subscriptions, and no photos ever leave your device.

---

## AI Visual Search (CLIP)

Lap computes compact visual embeddings for your photos during album indexing, enabling natural-language search and visual similarity matching.

### Text & Visual Search (`⌘/` / `Ctrl+/`)

- Press `⌘/` (`Ctrl+/`) or click **Search** in the toolbar and type any keyword or description (e.g., *"sunset over mountains"*, *"red bicycle"*, *"dog on beach"*).
- Lap runs **Text matches** (filenames & metadata) and **Visual matches** (CLIP semantic similarity) in parallel, scoped to your active view.
- Click the search bar to access up to 20 recent scoped queries (**Search in “{scope}”**) or **Clear search history**.

### Similar-Image Search (`S`)

Select any photo and press `S` (or right-click → **Find similar images**) to find visually related photos across your library based on CLIP embedding similarity.

### Built-in AI Subjects

In the **Library** sidebar, expand **Subjects** to browse automatic CLIP-powered categories:
**Family**, **Portraits**, **Kids**, **Pets**, **Food**, **Sports**, **Landscape**, and **Night**.

### Search Models & Thresholds (`Settings → Search`)

- **Image search → Choose model**:
  - **Default (English)** — Bundled inside Lap; supports English visual queries.
  - **Multilingual** — Optional on-demand download (verified by SHA-256, stored in `<AppData>/models/multilingual/`), enabling visual search across **50+ languages**.
- **Search similarity**: Controls how strict visual keyword matching is:
  - `Strict` (0.32), `Focused` (0.29), `Standard` (0.26), or `Broad` (0.255).

---

## Face Recognition (BETA)

Face recognition is opt-in and runs entirely on-device using bundled ONNX face detection and MobileFaceNet embedding models, grouped via Chinese Whispers graph clustering.

### Enabling & Configuring

1. Open **Settings → Search → People search**.
2. Toggle **Enable face recognition** (**BETA**). The **People** icon will appear in the left sidebar.
3. Adjust **Face similarity** if needed:
   - `Very High (Strict)` (0.35), `High` (0.45), `Medium (Recommended)` (0.55), or `Low (Loose)` (0.65).

### Using the People Panel

- Open the **People** tab in the left sidebar and click **Index faces** from the header menu to detect and cluster faces (you can **Cancel** anytime and **Resume indexing** later for unprocessed photos).
- **Rename** any cluster (unnamed clusters appear as **Unnamed person**) via double-click or the context menu.
- **Remove** deletes a person record and unlinks its faces without deleting any photos.
- **Reset index** clears all face and person records in the current library so you can re-index cleanly (for example, after changing **Face similarity**).
- Sort people by **Name** or **Count**, and filter quickly with **Search people**.

---

## Duplicate Finder

Click the **Duplicates** button in the main toolbar to scan the current view (album, folder, collection, or entire library) for duplicate or near-duplicate files.

### Two Matching Modes

#### 1. Exact Duplicates (**Exact** tab)
- Uses fast **BLAKE3** content hashing to find byte-for-byte identical files.
- Cloud-only / online-only files are automatically skipped so Lap never triggers unwanted cloud downloads.
- Optional **Ignore JPEG metadata** (under **Exact settings → Matching**): Matches JPEGs with identical pixel data even when their EXIF or XMP metadata differs (groups with differing metadata show a **Metadata differs** badge).

#### 2. Similar Images (**Similar** tab)
- Click **Analyze similar images** (or **Reanalyze**) to group visually similar shots (bursts, near-duplicates, resized copies) using HNSW nearest-neighbor search over stored CLIP embeddings (excludes exact duplicates; up to 64 items per group).
- Adjust **Settings → Search → Similar images → Grouping strictness**: `Very strict` (0.97), `Strict` (0.93), `Moderate` (0.90), or `Relaxed` (0.85).
- Includes side-by-side **Compare** and inline culling flags (**Picks**, **Rejected**, **Unreviewed**) right inside each group.

### Keep Rules & Preferred Folders

In every duplicate set, Lap automatically marks one item as **KEEP** (shield icon — protected from deletion) using this priority order (you can also click **Keep** on any item to override manually):

1. **Preferred folders** *(per-library, includes subfolders; higher in the list wins)* — Add and drag-to-reorder your primary archive folders.
2. **Preferred format** *(Similar tab only)* — `Ignore`, `RAW first` *(default)*, or `JPEG / HEIC first`.
3. **Preferred size**:
   - *Similar tab*: `Ignore`, `Highest resolution` *(default)*, `Lowest resolution`, `Largest file size`, or `Smallest file size`.
   - *Exact tab* *(when Ignore JPEG metadata is enabled)*: `Ignore`, `Largest file size`, or `Smallest file size`.
4. **Preferred date**: `Created earliest`, `Created latest`, `Modified earliest` *(default)*, or `Modified latest`.

### Safe Cleanup

- Deletion respects **Settings → General → Behavior → When deleting files** (**Move to trash** vs. **Delete permanently**).
- Offline/unavailable originals cannot be selected for deletion.
- Use **Move selected to trash** / **Delete selected** on either tab, or **Move all to trash** / **Delete all** on the **Exact** tab after reviewing your **KEEP** selections.
