# Lap User Guide

Welcome to the official **Lap** Wiki — a comprehensive user guide covering every workflow, setting, and technical detail in **Lap v0.4.2**.

**Lap** is a fast, local-first desktop photo and video manager for **macOS, Windows, and Linux**. It works directly with your existing folders on disk without requiring cloud uploads, accounts, or lock-in.

---

## Core Design Principles

1. **Folder-first, non-destructive** — Your folders on disk remain the source of truth. Lap indexes your media into a local SQLite catalog without moving, renaming, or altering your original files unless you explicitly ask it to.
2. **100% local & private** — AI visual search, face recognition, duplicate detection, RAW decoding, and metadata indexing all run locally on your machine.
3. **Open metadata interoperability** — Ratings, culling flags, favorites, hierarchical tags, descriptions, capture dates, GPS, and IPTC location fields can be synced non-destructively with standard **XMP sidecars** alongside apps like Lightroom Classic, darktable, digiKam, and Photo Mechanic.
4. **Offline-friendly** — Browse cached thumbnails and catalog metadata even when external drives or network shares are disconnected, and relink moved folders without losing your organization.

---

## Guide Contents

| Section | What You'll Learn |
|---|---|
| [Installation & Updates](Installation-and-Updates) | Installing on macOS, Windows, and Linux (DEB / AppImage), GStreamer setup, and update workflows |
| [Core Concepts & Libraries](Core-Concepts-and-Libraries) | Libraries vs. Albums vs. Folders vs. Collections vs. Smart Albums, plus multi-library management |
| [Albums, Scanning & Relinking](Albums-Scanning-and-Relinking) | Adding albums, exclusion filters, on-demand folder scanning, offline albums, and relinking moved folders |
| [Importing & File Operations](Importing-and-File-Operations) | Date-organized folder imports, duplicate skipping, single/batch rename, move/copy conflict resolution, trash vs. permanent delete, and external apps |
| [Browsing, Views & Filtering](Browsing-Views-and-Filtering) | Grid styles, Filmstrip, Map View, sidebar dimensions, toolbar search & filters, sorting, grouping, and themes |
| [Viewer, Culling & Comparison](Viewer-Culling-and-Comparison) | Quick Preview & Image Viewer, zoom modes, Navigator & sharpness grid, AF area overlay, Pick/Reject culling workflow, and 4-up Compare |
| [Tags, Ratings & Smart Albums](Tags-Ratings-and-Smart-Albums) | Hierarchical tags, multi-tag AND/OR filtering, ratings, collections, and all 24 Smart Album rule fields |
| [Metadata & XMP Sidecars](Metadata-and-XMP-Sidecars) | File Info inspector, Camera Settings MakerNotes, editing dates/GPS/IPTC, XMP sidecar sync, conflict resolution, and darktable/Lightroom interop |
| [RAW, Live Photos & Video](RAW-Live-Photos-and-Video) | Supported formats, RAW+JPEG/HEIC pairing and preview modes, Apple Live Photos, Google/Android Motion Photos, and HLG video tone-mapping |
| [AI Search, Faces & Deduplication](AI-Search-Faces-and-Deduplication) | Local CLIP text & similar-image search, optional multilingual model, Face Recognition (BETA), and Exact/Similar Duplicate Finder |
| [Image Editor & Photo Collage](Image-Editor-and-Photo-Collage) | Built-in crop/straighten/adjust editor, RAW/Motion Photo overwrite protection, and Photo Collage layouts & export |
| [Backup, Storage & Troubleshooting](Backup-Storage-and-Troubleshooting) | Critical files to back up, built-in ZIP Backup & Restore, database/cache migration, cache cleanup, and platform tips |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Complete macOS and Windows/Linux keyboard shortcut reference |

---

## Useful Links

- **Website & Interactive Demo**: [julyx10.github.io/lap](https://julyx10.github.io/lap/)
- **Releases & Downloads**: [GitHub Releases](https://github.com/julyx10/lap/releases)
- **Community Q&A & Ideas**: [GitHub Discussions](https://github.com/julyx10/lap/discussions)
- **Bug Reports & Feature Requests**: [GitHub Issues](https://github.com/julyx10/lap/issues)
