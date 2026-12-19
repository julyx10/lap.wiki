# Metadata & XMP Sidecars

Lap reads embedded **EXIF**, **IPTC**, **XMP**, and manufacturer **MakerNotes** metadata, lets you edit organizational and capture metadata in place (single or batch), and provides full non-destructive **XMP sidecar** sync starting in **v0.4.2**.

---

## File Info Inspector (`I`)

Press `I` or click the **Info** button in the toolbar to open the right-hand **Information** panel:

- **Preview** & **Histogram** (each can be toggled independently)
- **File**: Name, size, dimensions, format, color profile/space, bit depth, path
- **Organization**: Favorite, Rating, Culling flag, inline Tags (with remove and click-to-filter), Collections, and People
- **Capture**: Camera, lens, exposure time, aperture, focal length, ISO, flash, white balance, capture date
- **Camera settings** *(MakerNotes)*: Manufacturer-specific camera settings for **9 brands**:
  - **Fujifilm** (including Film Simulation & D-Range Priority), **Canon**, **Nikon**, **Sony**, **Panasonic**, **Leica**, **Olympus / OM System**, **Pentax**, and **Ricoh**
- **Other Details**: Title, Headline, Description, Creator, Copyright, Software, Credit
- **Map**: Mini-map preview with GPS coordinates and IPTC location fields

You can customize which fields are displayed (and hide empty fields) from the File Info field settings menu.

---

## Editing Metadata (`M`)

Press `M` or choose **Edit metadata** (works on a single item or a multi-selection):

- **Text & Credits**: Description / Comments, Title, Headline, Creator, Copyright
- **Capture Date**: Edit or clear the taken date using the date/time picker (single or batch)
- **GPS Coordinates**: Edit, clear, or drag a pin on the interactive map preview
- **IPTC Core Location**: Sublocation, City, State, Country, Country Code
- **Default values**: Configure **Default creator** and **Default copyright** in **Settings → Metadata → Default values** to pre-fill authorship fields quickly.

All edits are stored immediately in Lap's catalog and never modify your original image/video binaries.

---

## How Lap Handles XMP Sidecars (v0.4.2+)

Lap uses **non-destructive XMP sidecar files** to exchange organizational metadata with external photo apps (such as **Lightroom Classic**, **darktable**, **digiKam**, and **Photo Mechanic**) while leaving your original photos and videos untouched.

### 1. Metadata Settings (`Settings → Metadata`)

Two independent toggles control XMP synchronization:

- **From EXIF, IPTC and XMP** *(Default: On)* — Imports supported metadata from embedded sources and XMP sidecars during album scans and **Refresh File Info** (`⇧⌘R` / `Ctrl+Shift+R`).
- **Automatically save to XMP** *(Default: Off)* — Automatically queues your metadata edits in Lap and writes them to XMP sidecars in the background. Enabling this applies only to new edits going forward (it does not bulk-write your entire existing library).

Even if both toggles are turned off, **manual XMP actions** and **file operations** (rename, move, copy, delete) still handle existing sidecars normally.

### 2. Sidecar Naming & Ownership

Lap recognizes both standard sidecar naming conventions in the same folder:

- **File-specific sidecar** *(preferred)*: `photo.RAF.xmp`, `photo.JPG.xmp`, `photo.MOV.xmp`
- **Stem-only sidecar**: `photo.xmp`

When creating a new sidecar, Lap writes a file-specific `<filename>.xmp` so files sharing the same base name (such as RAW + JPEG pairs) stay independent. If a stem-only `photo.xmp` is shared by multiple media files, saving edits for one file automatically forks a dedicated `<filename>.xmp` while preserving the original `photo.xmp` for the remaining files.

### 3. Supported XMP Fields

Lap reads and writes the following organizational fields while **preserving unknown third-party tags, color labels, and develop/edit history untouched**:

- **Organization**: Rating (`0–5`), Pick / Reject flag, Favorite, Flat & Hierarchical Tags (`dc:subject` / `lr:hierarchicalSubject`)
- **Text & Credits**: Description / Comments, Title, Headline, Creator, Copyright
- **Capture & Location**: Taken Date, GPS (latitude, longitude, altitude), and IPTC location fields (Sublocation, City, State, Country, Country Code)

Library-only relationships (such as **Collections** and **Smart Albums**) stay inside Lap's catalog and are not written to XMP.

### 4. Reading, Saving & Conflict Resolution

- **Automatic & Incremental Sync**: Album scans and **Refresh File Info** (`⇧⌘R` / `Ctrl+Shift+R`) import external XMP metadata non-destructively while protecting edits you have already made in Lap.
- **Manual Save (`Save Metadata to XMP`)**: Available from the file context menu (single or multi-select) to immediately write your current catalog metadata to XMP.
- **Manual Read (`Read Metadata from XMP`)**: Available from the file context menu when you want to explicitly overwrite Lap's catalog values with what is in the XMP sidecar (for example, after culling or tagging in darktable, Lightroom, or Photo Mechanic). Only the selected item(s) are updated in place.
- **Conflict Protection**: If an external app modifies an XMP file while Lap has pending edits, Lap refuses to silently overwrite the external file. Instead, it flags the conflict in the **Status Bar** and **Settings → Metadata**, letting you choose:
  - **Retry**
  - **Read XMP** (accept external values into Lap)
  - **Overwrite XMP** (push Lap's values to disk)

### 5. RAW+JPEG Pairs & Live Photos

- **When `Group RAW Pairs` is On**: Metadata edits, Auto Save, and manual Save/Read apply to the **RAW primary** without altering the companion JPEG's own sidecar. File operations (rename, move, copy, delete) keep the pair and their sidecars together.
- **When `Group RAW Pairs` is Off**: Each file is managed independently with its own metadata and sidecar.
- **Live Photos**: Metadata belongs to the still image, while file operations move, copy, rename, or delete the paired video and sidecars together.

### 6. File & Folder Operations

Your XMP sidecars travel with your media automatically:
- **Rename (Single & Batch)**: Sidecars are renamed alongside their media files.
- **Move & Copy (Inside or Outside Library)**: Pending XMP writes are flushed before copying or moving out of the library, and sidecars are transferred with the media—handling **Replace**, **Keep both**, and **Skip** consistently.
- **Trash / Delete**: Orphaned sidecars are trashed or deleted with their media, while shared sidecars are kept as long as another file still uses them.
- **Folder Operations**: Renaming, moving, copying, or deleting folders preserves and manages their XMP sidecars as part of the folder.

> **Note:** Actions like **Copy to clipboard**, **Copy file path**, external drag-and-drop to other apps, and **Image Editor → Save as** operate strictly on the media files and do not copy or attach XMP sidecars.

---

## Interoperability with darktable & Lightroom

### darktable

- **Develop edits & color labels**: Lap does not render darktable's RAW processing history (`darktable:history`) or display color labels. However, whenever Lap writes to an `.xmp` sidecar, all darktable edit history, color labels, and unmanaged tags are preserved intact.
- **Rejected flag (`xmp:Rating=-1`)**: Lap understands darktable's unrated rejection convention (`Rating=-1`) cleanly on import and preserves compatibility.
- **Lap → darktable**: Because darktable treats its own database as authoritative after import, enable darktable's **Preferences → Storage → "look for updated XMP files on startup"** (and choose **keep the XMP edit** when prompted) so darktable reloads ratings/tags written by Lap.
- **darktable → Lap**: For items not yet rated in Lap, **Refresh File Info** pulls in darktable's metadata automatically. If you changed an existing rating/tag in darktable and want Lap to adopt it, right-click the item(s) in Lap and choose **Read Metadata from XMP**.

### Lightroom Classic / Adobe Bridge

- Lightroom Classic and Adobe Bridge default to stem-only sidecars (`photo.xmp`). If `photo.xmp` already exists for a single file, Lap reads and updates it cleanly; if a new sidecar is created by Lap, Lap uses `photo.EXT.xmp` (which darktable and digiKam also prefer).
- Use **Read Metadata from XMP** in Lap after writing metadata from Lightroom/Bridge (`Ctrl+S` / `Cmd+S` in Lightroom), or **Save Metadata to XMP** in Lap followed by *Read Metadata from File* in Lightroom.
