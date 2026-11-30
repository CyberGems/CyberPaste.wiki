**English** · [Español](View-Modes-es)

# View Modes

CyberPaste offers two distinct view modes to suit different workflows. Switch between them instantly with `Ctrl+M`.

---

## Full Screen Mode

Full Screen Mode presents clips in a responsive multi-column grid with rich visual cards.

### Window Behavior
- **Work-area fullscreen** — The window fills the monitor's entire work area, so taskbars docked on any edge stay visible and clickable
- **Flush presentation** — No side margins and square corners while filled; Mica/acrylic vibrancy still applies
- **Fixed size** — The grid always fills the work area; the window is not user-resizable in Full Screen mode and has no maximize button
- **Monitor selection**: On opening, Full uses the shared window-position preference in General settings. Smart (the default) prefers the active text caret, then the mouse pointer, then the active window; Cursor follows the mouse, and Caret prefers the text caret, then the active window. Switching from Compact to Full keeps the current window's monitor
- **Hide on outside click** — With *Hide when focus is lost* enabled, only clicks outside the work area (taskbar, another monitor or another app) hide the window; clicking inside the grid keeps it open

### Layout
- **Responsive grid** — Columns adjust to window width
- **Panoramic card format** — Toggle between standard cards and widescreen panoramic format
- **Zoom scaling**: `Ctrl+Wheel` or `Ctrl+↑` / `Ctrl+↓` adjusts grid scale (60%–175%). Keyboard steps change the scale by 10 percentage points; the center percentage button restores 100%
- **Marquee drag selection**: Click and drag from empty areas to multi-select cards for batch actions or bulk deletion. Only cards in the selected set are highlighted, even when the previously active clip is outside it
- **2D navigation** — Arrow keys navigate rows and columns
- **Vertical scrolling**: Clips flow through a multicolumn grid with vertical scrolling

### Full-mode Detail Panel
- **Integrated column**: Opens beside the grid and displaces it without covering the cards.
- **Toggle and selection**: Press `I` to open or close it. Marquee selection is disabled inside the panel.
- **Reactive content**: The preview and metadata follow the active clip. The title shows its slot number, and previous/next controls navigate between clips.
- **Multi-selection**: Shows the selected count and a stacked-cards icon, hides single-clip preview controls and metadata, and disables **Copy**. Pin and Delete still act on the active clip.
- **Persistent, independent zoom**: Panel visibility and text zoom are restored across sessions, with larger text by default. Image zoom is independent, centered, adjustable from 100% to 300%, and supports drag-to-pan when enlarged.
- **After deletion**: The panel stays open after clips are deleted.

### Clip Cards
Each card displays:
- **Content preview**: Text fills the available card area and fades at the bottom when clipped. Normal text wraps at word boundaries; images show a thumbnail
- **Type icon** — Visual indicator of content type
- **Source icon & app label** — Application badge the clip originated from
- **Timestamp** — When the clip was captured
- **Clip number** — Sequential capture number
- **Pin indicator** — Visual badge for pinned clips

### Hover Peek
Hover over a card to see an expanded preview without opening the clip. Toggle hover peeks with `Ctrl+E`:

- **Images** — High-res preview with metadata (dimensions, file size), scaled up to 1280×800 px fitting the natural aspect ratio
- **Text eligibility**: Opens only when the complete text does not fit the card, measured with the card's actual font, wrapping and available space
- **Complete text**: Loads the full clip on hover, rather than the abbreviated list preview. Long content uses the available clip-section height; move into the peek and use the wheel to keep reading
- **Typeface**: Plain and rich text use the same Segoe UI typeface as Compact; code keeps its monospaced font
- **Title bar**: Remains sharp and outside the peek's background blur in both Compact and Full
- **Positioning**: Text starts at the top of the clip section; images center on the card. Both stay within the viewport
- **Dismiss**: Image peeks close after a short pointer move, even inside the preview. Text stays open while moving or scrolling inside it; move away or press Escape to close
- **Reopen**: After dismissing a peek, leave its source card and reenter to show it again. Moving between the content, header and footer stays within the same visit
- **Navigation**: Changing folders, editing or clearing a search, or switching between Compact and Full closes the peek and cancels pending previews. Move the pointer again to open a new peek
- Does not open when the window appears under an unmoved cursor (since v1.19)

### Grid Settings
| Setting | Description |
|---|---|
| **Grid scale** | Zoom level (0.6× – 1.75×, step 0.1, persisted) |
| **Grid columns** | Number of columns (0 = automatic) |
| **Show scrollbar** | Display scrollbar overlay |
| **Show source icon** | Application icon on cards |
| **Show time** | Capture timestamp on cards |
| **Show type icon** | Content type icon on cards |
| **Show number** | Sequential number on cards |
| **Type filter** | Default filter chip |
| **Show HUD** | Heads-up display in the title bar |
| **Show peek** | Hover peek toggle (`Ctrl+E`) |

### HUD (Heads-Up Display)
When enabled, the title bar shows a cycling **keyboard shortcut hints** badge (`Ctrl+F`, `Enter`, `Del`, `Alt+P`, `I`, `Esc`) plus the configured **global hotkey**.

---

## Compact Mode

Compact Mode provides a high-density list for maximum clip visibility.

### Window Behavior
- **Floating panel** — Unlike Full Screen mode, Compact stays a resizable, freely positioned window (maximize with `Win+Up`), with rounded corners and configurable caret/cursor placement

### Layout
- **Single-column list** — Maximum clips visible at once
- **Row height & density zoom** — Configurable row height; `Ctrl+Wheel` dynamically cycles row density (Small 34px, Medium 40px, Large 48px)
- **Auto-height** — Row height adjusts to content

### Folder Navigation
Two folder navigation styles:
| Style | Description |
|---|---|
| **Sidebar** | Vertical folder list on the left |
| **Horizontal bar** | Folder tabs across the top with left/right scroll chevrons and smooth wheel scrolling |

Folder strips use smooth wheel scrolling with normalized line and page deltas, clamped at the folder boundaries. Hover effects and tooltips are suppressed until scrolling settles.

The Compact footer keeps Enter-to-paste and Esc-to-hide fixed.

- The center line slowly rotates type-to-search, folder arrows, hover peek, and density zoom shortcuts in the same muted text.
- When filters (such as type or source application) are active, the footer displays combined active filter badges alongside the filtered clip count.
- Safe folder deletion confirmation dialog prevents accidental loss.

### Clip Rows
Each row displays:
- **Content preview** — Single-line text or thumbnail
- **Type icon** — Compact content type indicator
- **Source icon** — Small application icon
- **Timestamp** — Relative time (e.g., "2m ago") in a reserved column so type and source icons stay aligned
- **Clip number** — Small sequential number

### Hover Peek

Hover over a row to see an expanded preview without opening the clip. Toggle hover peeks with `Ctrl+E`:

- **Text eligibility**: Opens only when the complete text does not fit the single-line row. The check uses the actual font and available text width, including the space left by the sidebar and row icons
- **Complete text**: Loads the full clip on hover, rather than the abbreviated list preview. Line breaks remain visible inside the peek
- **Typeface**: Plain and rich text use the same Segoe UI typeface as the rows and Full-mode text peeks; code keeps its monospaced font
- **Title bar**: Remains sharp and outside the peek's background blur in both Compact and Full
- **Reading**: Move into the text peek and use the wheel to read long content. It stays open while the pointer is inside
- **Images**: Shows a larger preview. A short pointer move closes it, even when the pointer is inside the preview
- **Dismiss**: Move away from a text peek or press Escape to close it
- **Reopen**: Leave the source row and reenter to show the same peek again. Moving between the thumbnail, text and action icons within that row does not reenable it
- **Navigation**: Changing folders, editing or clearing a search, or switching between Compact and Full closes the peek and cancels pending previews. Move the pointer again to open a new peek

### Compact Settings
| Setting | Description |
|---|---|
| **Row height** | Height of each clip row |
| **Auto-height** | Auto-adjust row to content |
| **Peek enabled** | Hover to preview full content (`Ctrl+E`) |
| **Show source icon** | Application icon on rows |
| **Show time** | Timestamp on rows |
| **Show type icon** | Type icon on rows |
| **Show number** | Sequential number on rows |
| **Show scrollbar** | Display scrollbar |
| **Sidebar collapsed** | Collapse folder sidebar |
| **Folder layout** | Sidebar or horizontal bar |

---

## Switching Between Modes

### Keyboard Shortcut
Press `Ctrl+M` to toggle between Full and Compact modes.

### Morph Transition
Switching between views animates the window resize (~200 ms ease) behind a dimmed backdrop that fades in and out:
- No background flash during transition
- The view swap happens behind the dimmed backdrop, with no spinner or other moving elements
- Preserves search query and type filter

### Mode Persistence
- Last used mode is saved in settings and restored on launch
- Each view mode retains its own settings
- Switching preserves search query and filter

---

## Type Filter Chips

Both modes support quick filtering by content type:

| Filter | Description |
|---|---|
| **All** | Show all clips |
| **Text** | Plain text clips only |
| **Code** | Code clips with syntax highlighting |
| **Images** | Image clips only |
| **Links** | URL clips only |
| **Files** | File path clips only |

Click a chip to filter. The chip shows a live count of matching clips. Since v1.19 the chip row is centered in Full Screen mode with a clear-filter control, and also hosts quick zoom controls, the detail-panel toggle, and an undo button.

---

## Navigation

### Keyboard Navigation
| Key | Action |
|---|---|
| **↑ ↓** | Navigate clips (list direction) |
| **← →** | Move between cards (Full) or switch folders (Compact) |
| **Ctrl+← / Ctrl+→** | Switch folders in both modes. In Compact, `←` / `→` alone do the same |
| **Enter** | Paste selected clip |
| **Space** | Open the selected clip's action menu |
| **I** | Toggle the detail panel |
| **PageUp / PageDown** | Scroll by page |
| **Home / End** | Jump to first / last clip |

### Search History
Recent searches open automatically below the focused field in Full and Compact.
The menu stays within the viewport, supports clear-history, keyboard navigation and outside-click dismissal, and restores search focus with Escape.
In Full, `Ctrl+H` also reveals search; in Compact, it toggles history directly.

### Mouse Navigation
- **Click**: In Full, the card header selects the clip. Click the central content area to paste, or double-click there if configured. Footer buttons keep their actions; the source-app icon still filters by app. Compact follows its configured click behavior
- **Ctrl+Click** — Multi-select toggle (bulk mode)
- **Shift+Click** — Range select (bulk mode)
- **Right-click** — Open context menu
- **Scroll wheel** — Navigate list; **Ctrl+Wheel** zooms the grid (Full Screen mode)
