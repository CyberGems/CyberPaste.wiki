**English** · [Español](Settings-es)

# Settings

CyberPaste is configured through an organized multi-tab Settings window: **General**, **Clipboard**, **Notifications**, **COMPACT Mode**, **Full Screen Mode**, **Security**, **Folders**, **AI**, **Backup & Data**, and **Achievements & Progress**. Changes are saved automatically, and the search box at the top finds settings across every tab.

---

## General

### Appearance
| Setting | Description |
|---|---|
| **Language** | Auto (system), Deutsch, English, Español, Français, Italiano, Português (Brasil) |
| **Theme** | 3 themes: CyberPaste, Gray, and Light. System follows Windows (CyberPaste when dark, Light when light) as a fourth option, not a fourth look. Pixel-aligned theme preview cards paint the active accent and offer direct selection |
| **Accent tint** | Ten tints (Cyan, Blue, Violet, Pink, Rose, Red, Coral, Amber, Green and Silver) recolor the CyberPaste, Gray and Light themes; System follows CyberPaste or Light, and Silver turns Gray monochrome |
| **Rounded Corners** | Window corner rounding |
| **Start with Windows** | Auto-launch at sign-in |
| **Title Bar Animations** | Animated title bar effects |
| **Hide when focus is lost** | Hide the window after a click outside it. Pinning the window keeps it open |
| **Window position** | Shared by both views: Smart (default), Cursor or Caret. Positions COMPACT and chooses the display for Full |

### Sounds
| Setting | Description |
|---|---|
| **Clipboard Sound** | Play a sound when a clip is captured (toggle + custom WAV/MP3 path) |
| **Startup Sound** | Play a sound at launch (toggle + custom path) |

### Shortcuts
| Setting | Description |
|---|---|
| **Toggle window** | Main hotkey (default: Ctrl+Shift+V) |
| **View mode toggle** | Switch Full/COMPACT (default: Ctrl+M) |

Window and title-bar shortcuts.

| Shortcut | Action |
|---|---|
| **F1** | Open About |
| **Ctrl+E** | Toggle hover peek |
| **Ctrl+R** | Reset window size |
| **Alt+M** | Open the More menu |
| **Alt+F4** | Exit CyberPaste |
| **Win+Up** | Maximize the window (Windows gesture) |
| **Win+Down** | Restore or minimize the window (Windows gesture) |
| **Ctrl+L** | Toggle COMPACT layout |
| **Ctrl+← / Ctrl+→** | Switch folders in Full and COMPACT |
| **← / →** | Switch folders in COMPACT |
| **Ctrl+H** | Reveal search and toggle history in Full; toggle history in COMPACT |

### Text Fields
Right-click any editable field to open CyberPaste's themed context menu. It offers Undo, Redo, Cut, Copy, Paste, Select all and Delete, each with its icon and its label in every shipped language. Actions are disabled when they cannot be applied, and every action applies only to the field that opened the menu.

### Other
| Setting | Description |
|---|---|
| **Keep CyberPaste visible in the tray** | Guidance for pinning the tray icon in Windows Settings |
| **Show CyberGems app recommendations** | Show or hide app recommendations |

**Update notifications:** startup checks and shared update notices; on by default. Manual checks are in **About → Check Now**.

---

## Clipboard

### Limits & Storage
| Setting | Description |
|---|---|
| **History Limit** | Maximum clips to retain (slider 50 to 1000, step 50, default 300) |
| **Auto-delete history** | Prunes unpinned clips older than the chosen period (1 day to 1 year); disabled by default. Pinned clips and folders are never deleted |
| **Text clip limit** | Maximum text size captured: 1, 5 (default), 10, 25, 50 or 100 MB |
| **Image clip limit** | Maximum image size captured: 10, 25 (default), 50 or 100 MB |
| **Storage quota** | Maximum SQLite disk storage allocated for clipboard history: 1, 2, 5, 10 (default), 25, 50 or 100 GB |

### Behavior & Pasting
| Setting | Description |
|---|---|
| **Pause monitoring** | Temporarily halts capturing new clipboard events |
| **Single click paste** | Paste clip immediately with a single click (on by default) |
| **Auto-paste** | Paste the clip after selecting it (on by default) |
| **Auto-inject paste** | Simulates Ctrl+V after pasting (for apps where simulated paste is needed) |
| **Type to search** | Start searching immediately upon typing |
| **Reset view on paste** | Enabled by default. Return to the configured view and folder after pasting, and clear search before reopening the window |
| **Image editor path** | Custom executable for external image inspection |
| **Preserve rich formatting when copying and pasting** | Keeps the RTF/HTML side channel for rich targets; turning it off always pastes plain text |

---

## Notifications

| Setting | Description |
|---|---|
| **Toasts enabled** | Master toggle |
| **Show action messages** | Confirmation toasts for actions |
| **Duplicate toasts** | Duplicate detection notices |
| **Position** | 5 placements (default bottom-center) |
| **Monitor** | Primary monitor or a specific display |
| **Duration** | Short (1.5s), Normal (3s), Long (5s), Very long (8s) |
| **Click action** | None, Close, Open, System viewer, Toggle pin |
| **Test notification** | Send a sample toast |
| **Quiet hours** | Daily start/end window that suppresses routine notifications and their sounds while critical alerts remain available |

### Notification Pause (Tray)

The **Pause Notifications** item in the tray menu pauses notifications for 1, 6, 12 or 24 hours, or until you turn them back on. It is not a Settings toggle: the choice is made in the tray, saved with your settings, and survives restarts.

While the pause is active, this tab shows a banner with the resume time (or "Until you turn them back on") and a **Resume now** button. The tray menu shows the same state as an amber **Resume Notifications** item.

- Routine toasts and the capture, duplicate and startup sounds are suppressed, while error alerts still appear.
- Clipboard capture is not affected.
- **Quiet hours** remains a separate daily schedule, described in [Notifications](Notifications).

---

## COMPACT Mode

| Setting | Description |
|---|---|
| **Row height** | Height of clip rows |
| **Auto-height** | Adjust row to content |
| **Peek enabled** | Hover preview |
| **Show scrollbar / source icon / time / type icon / number** | Row detail toggles |
| **Sidebar collapsed** | Collapse the folder sidebar by default |
| **Folder layout** | Sidebar (vertical) or horizontal bar |
| **Clip Numbering** | Positional or countdown |

---

## Full Screen Mode

| Setting | Description |
|---|---|
| **Grid scale** | Zoom level (percentage, 60% – 175%) |
| **Grid columns** | Column count (auto or fixed) |
| **Show scrollbar / source icon / time / type icon / number** | Card detail toggles |
| **Show HUD** | Shortcut hints + hotkey badge in the title bar |
| **Show hover peek** | Expanded preview on card hover |
| **Type filter** | Default filter chip |

The detail panel's visibility and text zoom persist across sessions. Image zoom is independent and does not change the text zoom.

---

## Folders

Manage folders in one place: create, rename (with dedicated pencil action), delete, reorder (drag), and choose custom icons and colors. The expanded folder view accommodates up to 7 items comfortably without vertical scrolling.

---

## Security

| Setting | Description |
|---|---|
| **App lock** | Hide the clipboard window behind a PIN or password, with a recovery key and lock-on-hide. This protects the interface; it does not encrypt files on disk |
| **Excluded apps** | Applications whose clipboard content is never captured. Match by executable name or full path |

---

## AI

| Setting | Description |
|---|---|
| **Provider** | OpenAI, DeepSeek, Kimi, Gemini, Grok, Meta (Muse Spark), Custom |
| **API key** | Provider API key |
| **Model** | Model name (dropdown with the provider's models, or custom) |
| **Base URL** | Auto-filled per provider; editable for custom endpoints |
| **Prompt / Title: Summarize, Translate, Explain Code, Fix Grammar** | Custom prompt and display name per action, with reset and descriptions |

See [AI Actions](AI-Actions) for details.

---

## Backup & Data

### Data Storage
- **Database size** readout
- **Open data directory** button

### Data Management
| Action | Description |
|---|---|
| **Clear History** | Deletes all clips (with confirmation) |
| **Load sample clips** | Temporarily shows demo clips (real clips are not deleted) |

### Backup & Restore

Manual export and import, and the automatic daily backups, are documented in [Backup](Backup).

## Achievements & Progress

Progress is optional, local-only, and enabled by default. The tab displays lifetime totals, active days, the original profile date, and long-term achievements.

| Setting | Description |
|---|---|
| **Usage progress** | Enable or disable new local counters without deleting existing progress |
| **Achievement notifications** | Show or hide unlock notifications independently |
| **Reset progress** | Delete counters and unlocked achievements without deleting clips |

The original profile date is preserved when progress is reset. See [Achievements & Progress](Achievements-and-Progress) for the complete list of milestones and backup behavior.
