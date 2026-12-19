# Image Editor & Photo Collage

Lap includes a built-in **Image Editor** for quick adjustments and a **Photo Collage** tool for multi-photo layouts, export, and printing.

---

## Built-in Image Editor (`⌘E` / `Ctrl+E`)

Select any photo and press `⌘E` (`Ctrl+E`) or right-click → **Edit** to open the **Edit** window.

### General Tab

- **Transform**:
  - **Rotate left** (`-90°`), **Rotate right** (`+90°`), **Flip horizontal**, **Flip vertical**, and **Reset**.
- **Crop & Straighten**:
  - Aspect ratios: **Custom**, **1:1**, **4:3 / 3:4**, **3:2 / 2:3**, **16:10 / 10:16**, **16:9 / 9:16**, **2:1 / 1:2**.
  - **Landscape / Portrait** orientation toggle and **Zoom** (fixed crop box) toggle.
  - **Angle** slider (`-45°` to `+45°`) with a rule-of-thirds grid overlay for horizon straightening.
  - Click **Confirm** to apply or **Cancel** to discard the crop.
- **Resize**:
  - Set target **Width**, **Height** (with **Keep aspect ratio** lock), or **Percentage** (`1%`–`100%`).

### Adjust Tab

- **Live Histogram** updated in real time as you adjust.
- **Presets**: `Auto`, `Original`, `Vivid`, `Muted`, `Warm`, `Cool`, `Black & White`, `Vintage`, `Kodak`, `Toyo`, `Cinematic`, `Dramatic`, `Cyberpunk`, `Invert`, and `Custom`.
- **Compare view**: Split before/after slider to inspect changes directly against the original, plus **Reset**.
- **Manual sliders**:
  - **Brightness** (`-100` to `+100`)
  - **Contrast** (`-100` to `+100`)
  - **Saturation** (`0%` to `200%`)
  - **Hue** (`-180` to `+180`)
  - **Blur** (`0` to `20`)

### Saving & Overwrite Protection

The editor provides a split save button with **Save as** and **Overwrite**:

- **Save as** *(non-destructive)*: Export a new image in **JPEG (High)**, **JPEG (Medium)**, **JPEG (Low)**, **PNG**, or **WEBP**.
- **Overwrite** *(requires confirmation: "This action cannot be undone.")*:
  - Enabled **only** for plain `jpg`, `jpeg`, `jfif`, `png`, and `webp` files that are **not** Motion Photos, and saves atomically.
  - **Disabled** for **RAW**, **Motion Photos**, **HEIC / HEIF / AVIF / JXL / TIFF / PSD / Affinity**, and paired companion edits — protecting originals and embedded clips by requiring **Save as**.
- When editing a RAW photo, Lap uses your active RAW preview mode cleanly and exports via **Save as**.

---

## Photo Collage (`Create collage…`)

Select **2 to 100 photos** in the gallery and choose **Create collage…** from the context menu (or bulk selection panel) to open the **Collage** window.

### Layouts

Choose from **5 layout modes**:
1. **Card view** — Structured cards with configurable **Thumbnail scaling** and optional **Card view primary label** captions.
2. **Tile view** — Uniform grid tiles with configurable **Thumbnail scaling**.
3. **Justified view** — Balanced rows preserving each photo's aspect ratio.
4. **Masonry view** — Column-packed waterfall layout.
5. **Freeform** — Picture-pile canvas where you can drag to position, use the dial handle to rotate/scale, and click any photo to bring it to the front.

In structured layouts, drag photos to swap positions or click **Random collage** to shuffle.

### Page Size & Orientation

- **A4** (`3508 × 2480 px · 300 dpi`)
- **10 × 15 cm** (`1772 × 1181 px · 300 dpi`)
- **Screen 16:9** (`3840 × 2160 px`)
- **Square** (`3000 × 3000 px`)
- Switch between **Landscape** and **Portrait** orientation (for non-square pages).

### Styling, Export & Print

- **Background**: White (`#ffffff`), Cream (`#f5f0e6`), Dark (`#202020`), or any custom color.
- **Spacing**: `0`–`5%` of page width (structured layouts) or **Random rotation** (`± 0°`–`30°` in Freeform).
- **Border**: Toggle border with custom **Border color** swatches and **Border width** (`0`–`4%`).
- **Draw shadows**: Toggle soft drop shadows.
- **Print…**: Print the collage directly from your OS print dialog.
- **Save as**: Export as **JPEG (High / Medium / Low)**, **PNG**, or **WEBP** to any folder on disk.
