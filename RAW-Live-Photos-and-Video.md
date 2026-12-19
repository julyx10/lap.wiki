# RAW, Live Photos & Video

Lap supports a broad range of camera RAW formats, modern image codecs, Apple Live Photos, Google/Android Motion Photos, and video containers across macOS, Windows, and Linux.

---

## Supported Media Formats

### Images
- **Native**: `jpg`, `jpeg`, `jfif`, `png`, `gif`, `bmp`, `tif`, `tiff`, `webp`, `avif`, `heic`, `heif`, `hif`, `jxl` (JPEG XL — tries native webview decoding with fallback)
- **Affinity documents**: `af`, `afphoto`, `afdesign`, `afpub`
- **FFmpeg-backed preview**: `psd`, `exr`, `hdr`, `rgbe`, `tga`, `dds`, `qoi`, `jp2`, `j2k`, `j2c`, `jpc`, `jpf`, `jpx`, `dpx`

### Camera RAW (via LibRaw)
- **Canon**: `cr2`, `cr3`, `crw`
- **Nikon**: `nef`, `nrw`
- **Sony**: `arw`, `srf`, `sr2`
- **Fujifilm**: `raf`
- **Panasonic**: `rw2`
- **Olympus / OM System**: `orf`
- **Pentax**: `pef`
- **Leica**: `rwl`
- **Adobe / Generic**: `dng` (including DNG with JPEG XL embedded previews)
- **Samsung**: `srw`
- **Minolta**: `mrw`
- **Hasselblad**: `3fr`
- **Leaf / Phase One**: `mos`, `iiq`
- **Kodak / Epson / Mamiya / Generic**: `dcr`, `kdc`, `erf`, `mef`, `raw`, `mdc`

### Video
`mp4`, `mov`, `mkv`, `avi`, `webm`, `m4v`, `mpg`, `mpeg`, `vob`, `flv`, `wmv`, `3gp`, `hevc`, `asf`, `mts`, `m2ts`, `mod`, `tod`, `ts`

---

## RAW + JPEG / HEIC Pairing

Configure RAW pairing in **Settings → RAW → Paired files**:

- **Group RAW Pairs**: Shows matching RAW and JPEG/HEIC files (same base filename in the same folder) as a single item in the gallery.
- **Default display for pairs** *(when grouped)*: Choose whether thumbnails and previews default to **JPEG / HEIC** or **RAW**.
- **Per-item toggle**: In the viewer, use the RAW preview badge or press `⌥R` (`Alt+R`) to switch between the paired JPEG/HEIC and RAW, or cycle RAW rendering modes.
- **File operations**: Moving, copying, renaming, and importing keep the pair together. When deleting a grouped pair, the delete confirmation dialog lets you choose **Both files**, **RAW only**, or **JPEG / HEIC only**.
- **Metadata & XMP**: When grouped, edits and XMP sync target the RAW primary without modifying the companion JPEG's sidecar. When ungrouped, each file is managed independently.

---

## RAW Preview Modes

Configure how RAW images are rendered in **Settings → RAW → RAW preview mode → Default preview source**:

1. **Embedded Preview** — Fastest; displays the camera-generated JPEG preview embedded inside the RAW file (matches your camera's in-camera color profile / film simulation).
2. **Render RAW** — Decodes the actual RAW sensor data via LibRaw.
3. **Auto Brighten** — Decodes RAW sensor data with automatic brightness/exposure normalization.

If the chosen source is unavailable for a specific file, Lap automatically falls back to the other source. Press `⌥R` (`Alt+R`) in the viewer anytime to cycle between modes.

---

## Live Photos & Motion Photos

Lap automatically detects and plays both major live-photo formats, and lets you filter all of them via a Smart Album rule (`Media subtype = Live & Motion Photos`):

- **Apple Live Photos**: Pairs the still image (`HEIC`/`JPG`) with its companion `.mov` video (and preserves `.aae` edit sidecars across import, move, copy, rename, and delete).
- **Google / Android Motion Photos**: Automatically detects embedded MP4 clips appended to JPEG files (covering Google Pixel/Camera, Samsung, Xiaomi, OPPO, OnePlus, and other Android devices).
- **Protection in Image Editor**: Overwriting a Motion Photo in the Image Editor is blocked to protect the embedded video clip; use **Save as** to export a new image instead.

---

## Video Thumbnails & HLG Tone-Mapping

- Lap generates thumbnails for all supported video formats using FFmpeg.
- **HLG HDR videos** (`arib-std-b67`, common on iPhone HDR and modern mirrorless cameras) are automatically tone-mapped to SDR (BT.709 / sRGB) when generating thumbnails so colors look natural instead of washed out.
- On Linux, install `gstreamer1.0-libav` and `gstreamer1.0-plugins-good` for broad hardware/software playback codec support.
