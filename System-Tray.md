**English** · [Español](System-Tray-es)

# System Tray

CyberPaste is a tray-resident clipboard manager. The tray icon opens its own popup menu, in the app theme and language (English, Spanish, German, French, Italian and Portuguese).

---

## Main Card

| Item | Action |
|---|---|
| **Header** | CyberPaste logo, name and version. Clicking it opens **About**. A pulsing green dot appears beside the version when an update is available. |
| **Show / Hide** | Shows or hides the CyberPaste window. The global hotkey is shown next to it (`Ctrl+Shift+V` by default). |
| **Pause Monitoring / Resume Monitoring** | Stops or restarts clipboard capture. The row turns amber while monitoring is paused. |
| **Pause Notifications** | Opens the pause flyout described below. |
| **Resume Notifications** | Replaces the previous row while a pause is active, shows the resume time, and ends the pause in one click. |
| **Lock now / Unlock...** | Only appears when the app lock is enabled. **Lock now** locks the app immediately; once locked the row becomes **Unlock...** and brings the locked window forward so you can enter the PIN. |
| **Settings...** | Opens CyberPaste settings. |
| **Help** | Opens the help flyout. |
| **More from CyberGems** | Opens the suite flyout. Hidden when app recommendations are turned off. |
| **Exit** | Quits CyberPaste. |

### Pause Notifications flyout

| Item | Result |
|---|---|
| **For 1 hour** | Silences routine notifications for 60 minutes. |
| **For 6 hours** | Silences routine notifications for 6 hours. |
| **For 12 hours** | Silences routine notifications for 12 hours. |
| **For 24 hours** (Suggested) | Silences routine notifications for a day. |
| **Until I turn them back on** | Indefinite pause, ended manually from the tray or from Settings → Notifications. |

Routine notification toasts stay silent until the pause ends, while clipboard capture keeps running. The pause only affects notifications, not what CyberPaste records.

---

## Help

| Item | Action |
|---|---|
| **Pin icon to taskbar...** | Opens the animated tray pin tip with a shortcut to the Windows taskbar-icon settings. |
| **Online Documentation** | Opens the CyberPaste wiki. |
| **Frequently Asked Questions** | Opens the wiki FAQ. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About...** | Opens About CyberPaste. |
| **Check for Update...** | Looks for a new release on demand. |

Tray tooltips are capped at 63 characters and use an ellipsis when truncated. The pin-tip checkbox follows the app theme and starts checked, so dismissing the tip is the last time it appears.

---

## More from CyberGems

The flyout header is a CyberGems brand link to the website, followed by one row per recommended app and a **View all at cybergems.org** entry.

---

## Behaviour Notes

- The menu is a separate window: it closes when it loses focus, when you click outside it, or with `Esc`.
- **Branding hover**: In the Main Card and More from CyberGems headers, the brand and icon light up together. Both brand icons share the same subtle zoom effect.
- The portable and installed builds share the same clipboard monitor, global shortcut and tray integration, so never run both at once.
- If clips are not being captured, check that CyberPaste is still running in the tray before looking at the ignored-apps list. See [FAQ](FAQ) and [Notifications](Notifications).
