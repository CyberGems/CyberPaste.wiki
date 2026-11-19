**English** · [Español](Backup-es)

# Backup

A CyberPaste backup is a single JSON file with clips, folders, images, settings and local progress. There is no separate "export settings" or "reset to defaults" button: the backup includes your settings, and importing a backup replaces the current state. Everything is in **Settings → Backup & Data → Backup & Restore**.

## Export backup

1. Go to Settings → Backup & Data → Backup & Restore
2. Click **Export backup**

The file contains clips, folders, images, settings and local progress. The format is standard JSON and can be processed by other tools.

## Import backup

1. Go to Settings → Backup & Data → Backup & Restore
2. Click **Import backup** and confirm

The app asks for confirmation and then reloads with the restored data. Older backups without a progress snapshot remain importable and do not erase existing local progress.

## Automatic backups

Automatic backups are on by default and run once a day while CyberPaste is open, in the background:

| Setting | Options / Default |
|---|---|
| **Automatic backup** | On by default |
| **Backup folder** | The `Backups` folder inside the CyberPaste data folder by default, or any folder you choose |
| **Backups to keep** | 1, 2, 3 (default), 5, 10 or 20; older copies are removed only after a new one is saved successfully |
| **Back up now** | Creates a copy without waiting for the daily run |

Copies are named `CyberPaste Backup YYYY-MM-DD_HH-MM-SS.json`.

## Progress and achievements

Backups include the progress snapshot:

- The original profile date
- Lifetime progress totals
- Daily activity summaries
- Unlocked achievements and their unlock dates

Progress is stored separately from clipboard rows, so deleting clips, pruning history or changing the history limit does not erase achievements. See [Achievements & Progress](Achievements-and-Progress) for the milestones themselves.

## Single clips

To save one item instead of the whole library, use **Save As** from a clip's context menu or from its content window. It supports images, text, HTML, RTF and URLs, stays local and does not modify the original clip.

## Related

- [Settings](Settings) — data storage, clear history and the rest of the tab
- [Privacy & Security](Privacy-and-Security) — what the backup stores and how to delete data
- [Achievements & Progress](Achievements-and-Progress) — local statistics and milestones
