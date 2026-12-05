# Export und Backup

## Export

Mehr → **Export**: Spulen, Filamente oder Hersteller als **CSV** oder **JSON**, auf Wunsch mit
archivierten Spulen. Die Datei öffnet sich im Teilen-Menü: speichern, verschicken oder in einer
Tabellenkalkulation öffnen.

- Mit einem Spoolman-Server erstellt der Server den Export.
- In der Bibliothek auf diesem Gerät erstellt ihn FiloQ im Spaltenaufbau von Spoolman (Filament,
  Hersteller und Zusatzfelder als flache Spalten).

## Backup

Mehr → **Backup** → **Jetzt Backup erstellen**.

- **Spoolman-Server:** Der Server sichert seine Datenbank in sein Backup-Verzeichnis (zu sehen unter
  Mehr → Server-Info). Je nach Datenbanktyp ist kein Backup möglich.
- **Bibliothek auf diesem Gerät:** FiloQ schreibt eine JSON-Datei `filoq-backup-<Datum>.json` in den
  eigenen Speicher der App und zeigt ihren Pfad. Für eine Kopie außerhalb der App nutze zusätzlich
  **Export**.

Mit eingeschaltetem iCloud-Sync liegt deine Bibliothek außerdem in deiner privaten iCloud.
