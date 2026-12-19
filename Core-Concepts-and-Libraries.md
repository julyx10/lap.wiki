# Core Concepts & Libraries

Understanding how Lap separates **physical storage on disk** from **virtual organization in its catalog** will help you structure your workflow cleanly.

---

## How Lap Organizes Your Media

| Concept | Backed by Disk? | Description |
|---|---|---|
| **Library** | Independent SQLite database (`.db`) | A completely isolated catalog with its own albums, tags, ratings, culling flags, collections, smart albums, and people. |
| **Album** | Yes — a root folder on disk | Points Lap to an existing folder on your computer, external drive, or network share. Lap mirrors its real subfolder tree. |
| **Folder** | Yes — a subfolder inside an Album | Directly reflects subdirectories on disk. Creating, renaming, moving, or deleting folders in Lap updates the real filesystem. |
| **Collection** | No (virtual) | A manual, ordered shortlist of items gathered from any album or folder without duplicating or moving files on disk. |
| **Smart Album** | No (dynamic query) | A saved rule set (e.g., *5-star RAWs taken in the last 30 days*) that updates automatically as your library changes. |
| **Tag** | Catalog + optional XMP sidecar | Hierarchical keywords (e.g., `Travel → Japan → Kyoto`) that can be assigned to any photo or video. |

---

## Libraries vs. Albums vs. Collections

- Use **Albums** to connect your real folder roots (e.g., `~/Pictures/2025`, `/Volumes/Archive/Photos`).
- Use **Collections** (collapsible tray at the bottom of the left sidebar, shortcut `B`) for temporary or cross-folder groupings such as *"Print Selection"*, *"Client Delivery"*, or *"Yearbook Candidates"*. Removing an item from a Collection—or deleting a Collection—never touches the files on disk. Each library supports up to **100 collections**.
- Use **Smart Albums** when you want a live, rule-based view across your library.
- Use **multiple Libraries** when you want strict separation between completely unrelated photo sets (for example, *Personal* vs. *Client Work*, or a *Test* library).

---

## Multi-Library Management

Lap supports up to **10 libraries**. Each library stores its catalog in its own SQLite database file (`<library_id>.db`) and keeps its own sidebar state, albums, tags, collections, smart albums, preferred dedup folders, and people index.

### Switching & Managing Libraries

1. Click the **Library switcher dropdown** at the top of the left sidebar to see all visible libraries with their item counts, and click any library to switch.
2. Select **Manage libraries…** to open the **Manage Libraries** dialog:
   - **New library**: Creates a new empty library.
   - **Switch to**: Activates the selected library.
   - **Drag to reorder**: Reorder libraries in the dropdown.
   - **Rename**: Change the display name of a library.
   - **Hide / Show**: Hide a library from the quick switcher without deleting its database.
   - **Remove**: Permanently deletes the library's SQLite database. **Your original photos and videos on disk are never deleted.**

> **Note:** The **Default** library (`Default Library`) cannot be hidden or removed.

### Background Work Isolation

When you switch libraries, Lap isolates background operations (album scans, imports, duplicate scans, AI embedding generation, face indexing, and metadata writes) so background work from one library never writes into or overwrites the state of another library.

---

## Next Steps

- Learn how to add folders and control scanning in [Albums, Scanning & Relinking](Albums-Scanning-and-Relinking).
- Learn how to back up or move your library databases in [Backup, Storage & Troubleshooting](Backup-Storage-and-Troubleshooting).
