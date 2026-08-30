# Installation & Setup

This guide covers installing CyberPaste, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Runtime** | None (Tauri bundles all dependencies) |
| **Disk space** | ~50 MB |
| **RAM** | 2 GB |

---

## Installation Methods

### winget (Recommended)

```powershell
winget install CyberGems.CyberPaste
```

### Installer
1. Download the latest `.msi` installer from [Releases](https://github.com/CyberGems/CyberPaste/releases/latest)
2. Run the installer
3. Follow the setup wizard
4. Launch CyberPaste

### Portable
1. Download the portable zip from releases
2. Extract to any folder
3. Run `CyberPaste.exe`

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | 18+ |
| **Rust** | 1.77+ |
| **pnpm** | Latest |

### Setup

```powershell
# Clone the repository
git clone https://github.com/CyberGems/CyberPaste.git
cd CyberPaste

# Install dependencies
pnpm install

# Run in development mode
pnpm tauri dev
```

### Build for Production

```powershell
pnpm tauri build
```

The built installer will be in:
```
src-tauri/target/release/bundle/nsis/
```

---

## Auto-Start

CyberPaste can launch automatically when you sign in:

### Enable/Disable
- **Settings** → General → **Start with Windows**
- Or: Windows Settings → Apps → Startup → Toggle CyberPaste

### How It Works
CyberPaste registers itself in the Windows startup via the Tauri autostart plugin.

---

## Auto-Update

### How It Works
1. CyberPaste periodically checks GitHub Releases for new versions
2. When an update is available, a toast notification appears
3. Click **Download** to get the update
4. The installer launches when download completes
5. CyberPaste restarts with the new version

### Update Settings
| Setting | Description |
|---|---|
| **Check for updates** | Enable/disable automatic checking |
| **Auto-check on startup** | Check when app launches |

### Manual Update
1. Go to Settings → General → **Check for Updates**
2. Or: Download the latest installer from releases

---

## Data Location

### Default Locations
| Data | Location |
|---|---|
| **Database** | `%APPDATA%\CyberPaste\cyber_paste.db` |
| **Settings** | `%APPDATA%\CyberPaste\settings.json` |
| **Logs** | `%APPDATA%\CyberPaste\logs\` |

### Portable Mode
In portable mode, all data is stored in the application folder.

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberPaste → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- Auto-start entry

### What Is Kept
- Database and settings (in `%APPDATA%\CyberPaste`)

> ⚠️ To remove all data, manually delete `%APPDATA%\CyberPaste` after uninstalling.
