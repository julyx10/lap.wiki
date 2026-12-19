# Viewer, Culling & Comparison

Lap is built for fast, keyboard-driven review—from instant full-screen previews to four-pane side-by-side comparison and folder-scoped culling.

---

## Quick Preview & Image Viewer

- **Quick Preview**: Select any photo or video in the grid and press `Space` (`Enter` or `Space` on Windows/Linux) to preview it immediately; press `Space` or `Esc` to close.
- **Image Viewer Window**: Double-click an item or press `⌘⏎` (`Ctrl+Enter`) to open it in a dedicated viewer window.
- **Fullscreen**: Press `⌃⌘F` (macOS) or `F11` (Windows/Linux). Manual zoom scales are preserved cleanly across fullscreen toggles and window resizes.

### Zoom, Pan & Display Controls

- **Zoom in / out**: `=` / `-`, mouse wheel (configurable in **Settings → Viewer → Display → Mouse wheel**: `Previous / Next photo (Ctrl to zoom)` or `Zoom in / out`), or `↑` / `↓` in the Image Viewer.
- **Zoom Fit / Actual Size**: Press `Z` to toggle between 100% actual size and fit-to-window.
- **Fit mode** (**Settings → Viewer → Display → Fit mode**):
  - **Fit to window** — Scales images up or down to fill the viewport.
  - **Shrink only** — Scales down large images to fit, while keeping small images at their natural 100% size.
- **Background color**: Press `⇧B` (`Shift+B`) to cycle viewer backgrounds (`Follow Theme`, `Black`, `Dark Gray`, `Medium Gray`, `Light Gray`, `White`), or set a default in **Settings → Viewer → Display → Background**.
- **Rotate view**: `R` (clockwise) and `⇧R` / `Shift+R` (counterclockwise).
- **RAW preview toggle**: Press `⌥R` (`Alt+R`) to cycle RAW preview modes (`Embedded Preview`, `Render RAW`, `Auto Brighten`) or switch between a paired RAW and JPEG/HEIC.

### Navigator & Sharpness Grid

When zoomed in, the **Navigator** mini-map helps you pan quickly across high-resolution images. Configure it in **Settings → Viewer → Navigator**:
- **Show navigator**: `Auto`, `Always show`, or `Always hide`
- **Navigator size**: `Small (160 px)`, `Medium (240 px)`, `Large (320 px)`, or `Extra Large (400 px)`
- **Navigator sharpness grid**: Highlights sharp / in-focus regions inside the navigator to help you judge critical focus rapidly during culling.

### Autofocus (AF) Area Overlay

Press `⌥A` (`Alt+A`) in the viewer to toggle the **AF area overlay**, displaying where your camera focused when taking the shot. Supported camera brands:
**Canon** (EOS & Compact), **Nikon**, **Sony**, **Fujifilm**, **Panasonic**, **Olympus / OM System** (including direct `.orf` parsing), **Pentax** (contrast-detect modes), and **Ricoh** (`RICOH GR IV`).

### Video Playback Controls

- **Pause / resume**: `Space`
- **Rewind / fast-forward**: `⇧←` / `⇧→` (`Shift+←` / `Shift+→`)
- Configure **Auto play video** and **Loop video** in **Settings → Viewer → Video**.

---

## Culling Workflow (Pick / Reject / Unreviewed)

Lap's culling flags let you separate **reviewing** from **deleting** so you can make fast decisions without interrupting your flow.

### Step 1: Flag Photos While Reviewing

Works in Grid, Filmstrip, Quick Preview, Image Viewer, and Compare views:

| Action | Key | Key + Advance to Next |
|---|---|---|
| **Pick** | `P` | `⇧P` (`Shift+P`) |
| **Reject** | `X` | `⇧X` (`Shift+X`) |
| **Unreviewed** (clear flag) | `U` | `⇧U` (`Shift+U`) |
| **Rate 1–5 stars** (`0` clears) | `0`–`5` | `⇧0`–`⇧5` (`Shift+0`–`5`) |
| **Favorite / Unfavorite** | `F` | `⇧F` (`Shift+F`) |

### Step 2: Review and Delete Rejected Files Safely

Flagging an item as **Rejected** does **not** delete it immediately. When you are ready to clean up:

**Option A — Folder-scoped cleanup (recommended):**
1. Open the folder or album you just culled.
2. Click the **Filter** icon in the toolbar and choose **Culling → Rejected**.
3. Verify the filtered list (if **Show subfolder files** is on, subfolders are included; otherwise only direct files in that folder).
4. Press `⌘A` (`Ctrl+A`) or click **Select all** in the bulk **Selection** panel to select the entire filtered set.
5. Press `⌘⌫` (`Del`) or click **Move to trash** (or **Delete** if permanent deletion is enabled) and confirm once.

**Option B — Library-wide cleanup:**
1. In the **Library** sidebar, expand **Culling** and click **Rejected** to see all rejected items across the entire library.
2. Review, select all (`⌘A` / `Ctrl+A`), and move to trash.

---

## Side-by-Side & Four-Pane Comparison

Select **2 to 4 photos** in the grid and open **Compare** (or click **Compare** inside the **Duplicates → Similar** panel):

- View up to **4 images simultaneously** with synchronized zoom and pan.
- Inspect live **histograms** for each pane to compare exposure and tonal balance.
- Press `Tab` to switch focus between panes.
- Apply **ratings** (`0`–`5`), **favorites** (`F`), **culling flags** (`P` / `X` / `U`), **tags** (`T`), and standard **file actions** directly from the compare window without returning to the grid.
