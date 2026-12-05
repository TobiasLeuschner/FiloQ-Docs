# Export and backup

## Export

More → **Export**: spools, filaments or vendors as **CSV** or **JSON**, optionally including archived
spools. The file opens in the share sheet, so you can save it, send it or open it in a spreadsheet.

- With a Spoolman server, the server creates the export.
- In the library on this device, FiloQ creates it in Spoolman's column layout (filament, vendor and
  extra fields as flat columns).

## Backup

More → **Backup** → **Create backup now**.

- **Spoolman server:** the server creates a backup of its database in its backup directory (shown
  under More → Server info). Depending on the database type, a backup may not be possible.
- **Library on this device:** FiloQ writes a JSON file `filoq-backup-<date>.json` into the app's own
  storage and shows its path. To keep a copy outside the app, use **Export** as well.

With iCloud sync turned on, your library is also kept in your private iCloud.
