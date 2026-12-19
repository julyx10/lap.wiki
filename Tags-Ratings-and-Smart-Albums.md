# Tags, Ratings & Smart Albums

Lap combines hierarchical tags, star ratings, favorites, culling flags, virtual collections, and rule-based Smart Albums so you can organize large photo libraries from any angle.

---

## Hierarchical Tags

Open the **Tags** tab in the left sidebar to manage your keyword hierarchy.

### Creating & Organizing Tags

- **New tag** / **New child tag**: Build nested hierarchies (for example, `Travel → Europe → Italy → Dolomites`). Tag names cannot contain `,`, `;`, or `|`.
- **Rename**: Inline rename updates the tag across all assigned photos.
- **Drag-and-drop reparenting**: Drag any tag onto another tag to nest it, or drop it onto **Root level** to move it to the top level. Lap prevents moving a tag into its own subtree.
- **Remove**: Deletes the tag and its subtags from the catalog (**your photos are always kept**).

### Assigning Tags to Photos

- **Keyboard shortcut (`T`)**: Opens the **Edit tags** dialog for the selected photo(s), with search, full hierarchy tree, a **Recent** tab for recently used tags, and a **Show selected tags only** filter.
- **Drag-and-drop**: Drag selected photos onto a tag in the sidebar to assign them.
- **File Info panel (`I`)**: Displays all assigned tags inline with one-click removal (`×`) and click-to-filter navigation.

### Multi-Tag Filtering (AND / OR)

Click **Multi-select** in the Tags panel header to combine multiple tags:
- Check multiple tags (use `Shift+Click` to select a range of visible tags).
- Toggle between **AND** (*Match all selected tags*) and **OR** (*Match any selected tag*).
- You can also batch-delete selected tags via **Remove selected tags**.
- Click **Exit multi-select** or press `Esc` to return to single-tag browsing.

---

## Ratings, Favorites & Collections

- **Ratings**: Assign `1`–`5` stars (`0` clears the rating; click the active star again to clear). Hold `Shift` (`⇧0`–`⇧5`) to rate and advance to the next item.
- **Favorites**: Press `F` to toggle Favorite (`⇧F` to favorite and advance).
- **Collections**: Virtual groupings stored in the collapsible **Collections** tray at the bottom of the left sidebar (up to **100** per library).
  - Press `B` (**Edit collections**) or drag photos onto a collection in the tray.
  - Right-click a collection to **Rename**, **Reorder**, **Empty Collection**, or **Remove** (never deletes files on disk).

---

## Smart Albums

Open the **Smart albums** tab in the left sidebar and click **New smart album** to build dynamic, auto-updating views.

- Add up to **20 rules** per Smart Album.
- Choose **Match: All rules** (AND) or **Match: Any rule** (OR).
- Drag to **Reorder**, search, edit, or **Remove** smart albums anytime.

### All Supported Smart Album Rule Fields & Operators

| Category | Field | Available Operators |
|---|---|---|
| **Location in Library** | `Album` | `=`, `≠` |
| | `Collection` | `=`, `≠`, `empty`, `not empty` |
| | `Folder name` | `contains`, `does not contain` |
| | `File name` | `contains`, `does not contain` |
| **Media & Format** | `File type` (`Images`, `RAW`, `Video`) | `=`, `≠` |
| | `Media subtype` (`Live & Motion Photos`, `RAW Pair`) | `=`, `≠` |
| | `Extension` | `=`, `≠` |
| | `Orientation` (`Landscape`, `Portrait`, `Square`) | `=` |
| **Dimensions & Size** | `Size` (MB), `Width`, `Height`, `Duration` | `=`, `≠`, `>`, `≥`, `<`, `≤`, `between`, `empty`, `not empty` |
| **Dates** | `Taken date`, `Created date`, `Modified date` | `in` (`This week`, `This month`, `This year`), `on`, `before`, `after`, `between`, `in last` (*N days/months/years*), `older than` (*N days/months/years*) |
| **Organization** | `Rating` (`0–5`) | `=`, `≠`, `>`, `≥`, `<`, `≤`, `between`, `empty`, `not empty` |
| | `Favorite` (`Yes` / `No`) | `=` |
| | `Culling` (`Unreviewed`, `Picks`, `Rejected`) | `=`, `≠` |
| | `Tag` | `has`, `not has`, `empty`, `not empty` |
| | `Person` | `has`, `not has`, `empty`, `not empty` |
| **Camera & Location** | `Camera`, `Lens`, `Location` | `=`, `≠`, `empty`, `not empty` |
| | `GPS` (`Yes` / `No`) | `=` |

### Practical Examples

- **Path-based Smart Album**: `Folder name` `contains` `2025/Japan` AND `Rating` `≥` `4`
- **All Live & Motion Photos**: `Media subtype` `=` `Live & Motion Photos`
- **Unreviewed RAWs from this year**: `File type` `=` `RAW` AND `Culling` `=` `Unreviewed` AND `Taken date` `in` `This year`
- **Untagged favorites missing GPS**: `Favorite` `=` `Yes` AND `Tag` `empty` AND `GPS` `=` `No`
