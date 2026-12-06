**English** · [Español](Privacy-and-Security-es)

# Privacy & Security

CyberPaste is designed with privacy as a core principle. Clipboard history, images and settings stay local. Optional update checks contact GitHub, and AI actions send selected content only after configuration and an explicit action. Destination servers can see your IP address.

---

## Local-First Architecture

### Data Storage
All clipboard data is stored locally:
- **Database:** SQLite at `%APPDATA%\CyberPaste\cyber_paste.db`
- **No cloud sync:** Clipboard history, images and settings are not synchronized to a cloud service
- **No analytics:** Zero telemetry or usage tracking
- **No account required:** No sign-up or account server

### What Stays Local
| Data | Location |
|---|---|
| Clipboard history | Local SQLite database |
| Settings | Local config file |
| AI API keys | DPAPI-protected value inside the local settings file |
| Ignored apps list | Local settings |
| Images | `%APPDATA%\CyberPaste\images` |

### What Leaves Your Machine
The following optional features use network requests:
- **AI requests:** Selected clip content and the action prompt are sent to your configured AI provider after an explicit action
- **Startup update checks:** When enabled, CyberPaste contacts the GitHub Releases update feed at startup
- **Manual update checks:** About → Check Now contacts GitHub Releases on demand
- **Release-note requests:** Viewing release notes requests them from GitHub
- **GitHub Star:** pressing Star in About, More or the tray uses your own GitHub CLI session to star the repository, or opens its page in your browser if the CLI is unavailable

Destination servers can see your IP address.

---

## Ignored Applications

### Why Ignore Applications?
Some applications handle sensitive data that shouldn't be stored in clipboard history:
- Password managers (KeePass, Bitwarden, 1Password)
- Banking applications
- Medical records software
- Any app with confidential information

### How to Ignore Applications
1. Go to **Settings → Security → Excluded apps**
2. Add the executable to the list

### Ignore Matching
CyberPaste checks both:
- **Process name** — e.g., `keepass.exe`
- **Full executable path** — e.g., `C:\Program Files\KeePass\keepass.exe`

Matching is case-insensitive.

When an ignored app is the source of a clipboard event:
- The clip is not stored
- No notification is shown
- The clipboard event is silently discarded

---

## Automatic Clipboard Noise Filtering

CyberPaste automatically discards empty clipboard-clear events, whitespace-only text and RTF payloads that contain no meaningful content.

- The check runs before a history entry is created, is always active and has no Settings toggle.
- It examines the content itself, so a valid clip is not rejected merely because Windows cannot identify its source application.
- See [Clipboard Engine](Clipboard-Engine).

---

## Data Retention

### Automatic Deletion
- **History limit** — Only the N most recent clips are kept (slider 50 – 1000, default 300)
- **Auto-delete history** (Settings → Clipboard) prunes older unpinned clips when enabled (disabled by default)

### What Is Protected from Auto-Delete
- **Pinned clips** — Never deleted automatically

### Manual Deletion
- Delete individual clips (Delete key or context menu)
- Bulk delete multiple clips
- Clear all history (Settings → Backup & Data, with confirmation; also in the title-bar menu)

---

## Database Security

### Encryption at Rest
The SQLite database is a standard, unencrypted file:
- Can be opened with any SQLite browser
- AI API keys are protected with Windows DPAPI and stored as `dpapi:` values in `%APPDATA%\me.cybergems.cyberpaste\settings.json`; legacy plaintext keys are migrated when the settings load
- For sensitive environments, consider OS-level protection (BitLocker, standard user account permissions)

---

## Export and Backup

Full backup export and import, including the local progress snapshot, are documented in [Backup](Backup). Saving a single clip with **Save As** is covered there too.

## AI Privacy

When using AI features:
- Only the selected clip content is sent (as the user message, with your prompt as the system message)
- No history or metadata is included
- Communication is direct between your machine and the AI provider
- For maximum privacy, use local Ollama models

### API Key Storage
AI provider API keys are:
- Encrypted with Windows DPAPI and stored locally in the settings file (`dpapi:` prefix)
- Never transmitted except to the provider's API
- Removable at any time (clear the field in Settings → AI)

### Privacy policy

The full per-app statement, including the list of automatic connections and how to disable them, is in [PRIVACY.md](https://github.com/CyberGems/CyberPaste/blob/main/PRIVACY.md). The suite-wide statement is at [cybergems.org/privacy](https://cybergems.org/privacy).

