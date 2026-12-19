**English** · [Español](Notifications-es)

# Notifications

CyberPaste uses smart HUD toast notifications to keep you informed about clipboard events without interrupting your workflow.

---

## Notification Types

### Clipboard Notifications
| Event | Content |
|---|---|
| **Clip captured** | Per-type title (Text/Code/Image/URL/File copied) plus the clip preview |
| **Duplicate detected** | "Already in history" style notice, with its own sound |
| **Cut detected** | Cut indicator for Ctrl+X / Shift+Delete captures |
| **Action confirmations** | Pin/unpin, moved to folder, moved to top/bottom, etc. (gated by **Show action messages**) |
| **Success / Error / Info** | Generic results for app actions |

### System Notifications
| Event | Content |
|---|---|
| **Update available** | Opens the shared floating update notice in Full or COMPACT. |
| **Welcome** | Shown at startup |
| **Errors** | Non-intrusive notices when an action fails |

---

## Update Notices

Update notices are shared in-app panels, not HUD toasts.

Update checks are on by default. Turn off **Settings → General → Other → Update notifications** to skip startup checks, or choose **About → Check Now** to check manually.
An available update opens the same floating notice in **Full** and **COMPACT**, also accessible from the title-bar update indicator.
The notice supports downloading, background download, cancellation, skipping a version, and **Restart to update**.
In-app updates are unavailable in portable and app-store editions.

---

## Toast Appearance

### HUD Style
Toasts appear as compact cards:
- Corner or edge positioning (configurable)
- Auto-dismiss after the configured duration
- **Progress bar** counting down the remaining time
- Smooth animations

### Toast Position
| Position |
|---|
| **Top-left** · **Top-right** · **Bottom-left** · **Bottom-center** *(default)* · **Bottom-right** |

### Toast Settings
| Setting | Description |
|---|---|
| **Enabled** | Master toast toggle |
| **Position** | Screen placement (5 options, default bottom-center) |
| **Duration** | How long toasts stay visible (default 3000 ms) |
| **Duplicate toast** | Show duplicate detection notices |
| **Monitor** | Target monitor for toasts |
| **Click action** | What happens when you click a toast |
| **Show action messages** | Confirmation toasts for actions |

### Quiet Hours

Enable **Quiet hours** in Settings → Notifications and choose a start and end time. During the configured window, non-critical notifications and their associated sounds are suppressed. Critical alerts continue to appear.

Quiet hours cover capture, duplicate, copy, welcome, and other routine feedback sounds. They do not disable clipboard capture or delete notifications from history.

### Pause Notifications from the Tray

Choose **Pause Notifications** in the tray menu to silence notifications temporarily without changing your settings:

| Duration | Behavior |
|---|---|
| **For 1, 6, 12 or 24 hours** | Notifications resume automatically at the chosen time. 24 hours is marked as suggested |
| **Until I turn them back on** | Stays paused until you resume them |

While the pause is active, the tray shows an amber **Resume Notifications** item with the resume time (or "Paused until you turn them back on"), and one click ends the pause. Settings → Notifications mirrors the state in a banner with a **Resume now** button. The pause is saved with your settings and survives restarts, and timed pauses expire on their own with no cleanup step.

All routine toasts are suppressed, including capture, duplicate and startup sounds; error alerts still appear. Clipboard capture continues, so clips keep going into your history. This pause is independent of **Quiet hours**, which follows a daily schedule.

---

## Toast Click Actions

Configure what happens when you click a toast:
| Action | Description |
|---|---|
| **None** | Click does nothing |
| **Close** | Dismiss the toast (default) |
| **Open** | Open the main clipboard window |
| **System viewer** | Open the clip in the system viewer (e.g. image) |
| **Toggle pin** | Pin/unpin the captured clip |

---

## Sound Configuration

### Built-in Sounds
Three bundled WAV sounds, played through the Windows MCI engine:
- **Capture** — played when a clip is stored
- **Duplicate** — played when a duplicate is detected
- **Activation / startup** — played at launch

No external files are needed; if a sound file is missing, playback is silently skipped.

### Custom Sounds
You can point the capture and startup sounds at your own files:
1. Go to Settings → General → Sounds
2. Set a custom sound path for the capture or startup sound
3. Toggle each sound event independently (capture sound, startup sound)

### Supported Formats
**WAV** and **MP3** (via Windows MCI). Volume follows the system volume.

---

## Notification Privacy

Toasts show the same **clip preview** as the clipboard cards: there is no "hide content" mode. If a source application is sensitive, add it to the **Ignored Applications** list (Settings → Security) so nothing from it is captured or notified at all.
