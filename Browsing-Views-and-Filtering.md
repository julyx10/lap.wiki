# Browsing, Views & Filtering

Lap provides multiple ways to explore your library—by folder, time, tags, location, camera gear, people, or AI subjects—paired with flexible layouts and toolbar filters.

---

## Left Sidebar Navigation

The icon rail on the far left switches between browsing dimensions (click the active icon to collapse the inner panel, or press `⌘B` / `Ctrl+B` to hide the entire sidebar):

1. **Library** — Quick views across the entire library:
   - **All items**
   - **On this day**
   - **Recently added**
   - **Favorites**
   - **Ratings** (`Rated`, `5 stars` → `1 star`, `Unrated`)
   - **Culling** (`Picks`, `Rejected`, `Unreviewed`)
   - **Subjects** (AI categories: `Family`, `Portraits`, `Kids`, `Pets`, `Food`, `Sports`, `Landscape`, `Night`)
   - *(Use the adjustments menu in the Library header to show or hide individual sections, including the bottom **Collections** tray.)*
2. **Albums** — Your real folder hierarchy on disk.
3. **Smart albums** — Rule-based dynamic views.
4. **Tags** — Hierarchical tag tree with single-tag and multi-tag AND/OR filtering.
5. **Calendar** — Browse by **Years**, **Months**, or **Days**.
6. **People** — Face clusters *(visible when **Enable face recognition** is turned on in Settings → Search)*.
7. **Locations** — Browse geotagged media grouped by country, region, and place name.
8. **Cameras** — Filter by **Cameras** (make/model) and **Lenses**.

At the bottom of the left panel sits the collapsible, resizable **Collections** tray.

---

## View Modes

Switch views from the right side of the main toolbar:

### Grid View (4 Styles)

- **Card view** — Thumbnails with optional primary and secondary metadata labels underneath.
- **Tile view** — Uniform grid tiles.
- **Justified view** — Row-aligned photos preserving natural aspect ratios.
- **Masonry view** — Column-packed waterfall layout.

Customize thumbnail presentation in **Settings → Browser → Thumbnails**:
- **Thumbnail scaling**: `Fit entire photo`, `Crop to fill`, `Stretch to fill`
- **Thumbnail spacing**: `Compact`, `Comfortable`, `Spacious`
- **Thumbnail corners**: `Follow theme`, `Square`
- **Thumbnail badges**: Show `File format`, `ISO`, `Shutter speed`, `Aperture`, `Focal length`, or `Exposure`
- **Card view primary / secondary label**: `Name`, `Size`, `Dimension`, `Time`, `Location`, `Camera`, `Lens`, or `Exposure`
- **Hover info tooltip**: Toggle quick metadata tooltip on hover

Use the **Thumbnail size** slider (or `=` / `-` keys) to resize thumbnails smoothly.

### Filmstrip View

Open the **Filmstrip** menu in the toolbar to place the thumbnail strip at the **Top**, **Bottom**, **Left**, or **Right** of a live preview pane—ideal for fast keyboard browsing and culling while keeping full context.

### Map View

Click the **Map** button in the toolbar to explore geotagged photos and videos on an interactive clustered map that respects your current view and filters:
- Click a cluster to zoom in or inspect the photos in that area.
- Adjust marker size in **Settings → Browser → Map view → Photo marker size** (`Small`, `Medium`, `Large`, `Extra large`).
- Configure map tiles in **Settings → Advanced → Map → Map provider** (`Global (default)` or `China (Tianditu)` with your Tianditu API token).
- *(Map tiles require an internet connection.)*

---

## Toolbar Search & Filters

### Scoped Toolbar Search (`⌘/` / `Ctrl+/`)

Click the **Search** icon or press `⌘/` (`Ctrl+/`) to search within your current view (album, folder, tag, collection, smart album, or entire library):
- Runs **Text matches** (filename and metadata) and **Visual matches** (local CLIP AI) in parallel.
- Keeps up to 20 recent queries in a scoped history popover (**Search in “{scope}”**) with a **Clear search history** option.

### Toolbar Filter Panel

Click the **Filter** icon in the toolbar to narrow down any view without leaving it:
- **File type**: `All`, `Images`, `RAW only`, `Videos`
- **Rating**: `All`, `Rated`, `Unrated`, plus 1–5 stars with `=`, `≥`, or `≤` comparison
- **Favorites**: `All`, `Favorited`, `Not favorited`
- **Culling**: `All`, `Picked`, `Rejected`, `Unreviewed`
- **Tags**: `All`, `Tagged`, `Untagged`

Active filters appear as removable chips (`×`) with a live `{count} of {total} items` summary and a **Reset filters** button.

---

## Sorting, Grouping & Temporary Views

Open the **Sort / Group** menu in the toolbar:

- **Sort by**: `Taken Date`, `Name`, `Size`, plus **More**: `Created Date`, `Modified Date`, `Dimension`, `Duration`, `Random` (and `Added` / `Similarity` where relevant), in **Ascending** or **Descending** order.
- **Group by**: `None`, `Folder`, `Day`, `Month`, `Year`, `Rating`, `Culling`, `Location`, `Camera`, `Lens`, or `File type`.

### Temporary Views & Scroll Memory

- Right-click any item and choose to explore its containing folder in a temporary view, or press `S` to **Find related photos**—click **Back** in the toolbar to return to your previous view.
- Lap remembers your **focus item and scroll position** per view across view switches and app restarts.

---

## Appearance, Themes & Status Bar

Personalize Lap under **Settings → General**:

- **Color mode**: `Light`, `Dark`, or `Follow system`.
- **Theme**: Choose from **21 light themes** and **14 dark themes**, or click **Edit theme…** to customize **Accent**, **Background**, and **Text** colors in place with live preview.
- **Font size**: `Smaller` (0.8×) through `Larger` (1.2×), or press `⌘+` / `⌘-` / `⌘0` (`Ctrl++` / `Ctrl+-` / `Ctrl+0`).
- **Status bar**: Toggle **Show status bar** and click **Customize Status Bar…** to choose which fields appear (`File name (size)`, `Dimension`, `Folder`, `Album`, `Color information`, `Taken at`, `Camera`, `Lens`, `Exposure`, `Location`).
