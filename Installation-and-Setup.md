**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberPaste, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~50 MB |
| **Runtime** | WebView2 Evergreen Runtime (installer bootstraps it; portable needs it present) |
| **Privileges** | Standard user |

## Installation Methods

### WinGet (Coming soon)

WinGet support is planned, but `CyberGems.CyberPaste` has not yet been published in the official WinGet community source. The following command is therefore **not available yet**:

```powershell
winget install CyberGems.CyberPaste
```

Until the package is published, use the NSIS installer or portable ZIP below. This section will be updated when the official package identifier is available.

### Installer (NSIS)
1. Download the latest `*-setup.exe` installer from [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Run the installer; the setup lets you choose a **per-user** or **per-machine (Program Files)** install
3. Follow the setup wizard
4. Launch CyberPaste

> The setup wizard asks for a language at startup: English, Spanish, German, French, Italian or Portuguese (Brazil). This choice affects the installer only; the app language is set in the welcome guide or Settings. The installer also offers an unchecked **Start with Windows** option.

### Portable
1. Download the latest `CyberPaste_<version>_x64-portable.zip` from [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Extract to a writable folder
3. Run `CyberPaste.exe`

**Portable vs installed:**
- Keeps its own profile in a `data` folder beside `CyberPaste.exe`; deleting the portable folder removes that profile. The installed build keeps using `%APPDATA%\CyberPaste`
- To bring your existing history along, close CyberPaste and copy the contents of `%APPDATA%\CyberPaste` into the portable `data` folder before the first launch
- Does not register Windows autostart and does not auto-update (to update: close CyberPaste, download the next ZIP, replace the executable)
- Do not run the portable and installed builds at the same time; they share the same clipboard monitor, global shortcut and tray integration
- WebView2 must already be available on the system (it is not bundled)

> Release notes include **SHA256 checksums** so you can verify the downloaded installer or portable ZIP.

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberPaste installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build. (Checksums verify file integrity; SmartScreen is a separate reputation-based warning.)

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On the first launch with a new profile, CyberPaste opens a three-step welcome guide:

1. **Welcome**: choose the interface language, theme and accent tint
2. **View and sample clips**: choose **COMPACT** or **Full** and whether to include five sample clips in the chosen language
3. **Ready**: review the shortcut that opens CyberPaste and optionally copy a practice phrase to test capture

Use **Skip** or the close button to finish early; existing profiles skip the guide, and capture starts when the guide closes. On a replay, your history stays untouched and sample clips are not added again. To reopen the guide, use **Settings → General → Welcome guide → Show welcome guide**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | 20.19+ (CI uses 20, 22 and 24 in different workflows) |
| **Rust** | Current stable (CI uses `dtolnay/rust-toolchain@stable`) |
| **npm** | Ships with Node.js |

### Setup

```powershell
# Clone the repository
git clone https://github.com/CyberGems/CyberPaste.git
cd CyberPaste

# Install dependencies
npm install

# Run in development mode
npm run tauri dev
```

### Build for Production

```powershell
npm run tauri build
```

The built installer will be in:
```
src-tauri/target/release/bundle/nsis/CyberPaste_<version>_x64-setup.exe
```

---

## Auto-Start

CyberPaste can launch automatically when you sign in. The installer offers **Start with Windows** unchecked by default for fresh installs; updates keep your existing choice.

### Enable/Disable
- **Settings** → General → **Start with Windows**
- Or: Windows Settings → Apps → Startup → Toggle CyberPaste

### How It Works
CyberPaste and its installer write the same entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, with the quoted executable path and `--autostart`. On startup and when Settings opens, the app reconciles its saved toggle with the real registry entry. The uninstaller removes the startup entry.

> Since **v1.19.1**, the Run entry is written with a **quoted executable path**, fixing autostart when CyberPaste is installed under `C:\Program Files\...` (previously the unquoted path with spaces never launched, even with the toggle ON).

---

## Auto-Update

CyberPaste uses the Tauri updater. Tauri verifies updater-package signatures, while the distributed installer is not Authenticode code-signed.

### How It Works
Update checks are on by default. Turn off **Settings → General → Other → Update notifications** to skip startup checks, or choose **About → Check Now** to check manually.
An available update opens the same floating notice in **Full** and **COMPACT**, also accessible from the title-bar update indicator.
The notice supports downloading, background download, cancellation, skipping a version, and **Restart to update**.
In-app updates are unavailable in portable and app-store editions.

### Update Settings
| Setting | Description |
|---|---|
| **Update notifications** | Startup checks in Settings → General → Other; on by default |

### Manual Update
1. Open **About** from **Help** or the window branding → **Check Now**
2. Or: download the latest NSIS setup from [Releases](https://github.com/CyberGems/CyberPaste/releases/latest) and run it

---

## Data Location

### Default Locations
| Data | Location |
|---|---|
| **Database** | `%APPDATA%\CyberPaste\cyber_paste.db` |
| **Images** | `%APPDATA%\CyberPaste\images\` |
| **Settings** | `%APPDATA%\CyberPaste\settings.json` |
| **Logs** (release builds) | `%LOCALAPPDATA%\me.cybergems.cyberpaste\logs\` |

> ℹ️ The database, images and settings file live under `%APPDATA%\CyberPaste`, which is the app's own profile folder and the only place [`get_data_dir()`](https://github.com/CyberGems/CyberPaste/blob/main/src-tauri/src/lib.rs) resolves for profile data. Logs are the exception: they use Tauri's log directory under the app identifier `me.cybergems.cyberpaste`. In debug builds, logs go to stdout/webview instead of files.

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberPaste → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- The remembered install folder (kept in the registry to restore on reinstall)

### What Is Kept
- Database, images and settings (`%APPDATA%\CyberPaste`)

### Auto-Start Entry
- A normal uninstall removes the `CyberPaste` entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, whether **Start with Windows** was enabled or not
- Updates and update-mode uninstalls keep the entry so the user's choice survives the upgrade

> ⚠️ To remove all data, manually delete `%APPDATA%\CyberPaste` after uninstalling.
