# Bibliothek auf diesem Gerät und iCloud-Sync

Ohne Spoolman-Server führt FiloQ deine Spulen, Filamente und Hersteller in einer Bibliothek auf dem
Gerät. Alle Funktionen arbeiten wie mit Spoolman: Dashboard, Suche, Scannen, NFC, SpoolmanDB,
Etiketten, Drucker, Sensoren, Export und Backup.

## Einrichten

- **Neue Installation:** auf dem Willkommensbildschirm **Ohne Spoolman nutzen** wählen.
- **Schon mit Spoolman verbunden:** Mehr → Instanzen → **Bibliothek auf diesem Gerät anlegen**. Deine
  Spoolman-Verbindung bleibt, wie sie ist. Nichts wird kopiert oder überschrieben, und du kannst
  jederzeit hin- und herwechseln.

## iCloud-Sync (iPhone und iPad)

Einschalten unter Mehr → **iCloud-Sync**. Nötig sind iOS 17 oder neuer und ein in der Einstellungen-App
angemeldetes iCloud-Konto.

- Die Bibliothek liegt in der **privaten** CloudKit-Datenbank deines eigenen iCloud-Kontos. Niemand
  sonst kann sie lesen, auch nicht der Entwickler.
- Gleichzeitige Änderungen auf zwei Geräten werden **feldweise** zusammengeführt. Verbrauch, der auf
  zwei Geräten gebucht wird, wird addiert.
- Der Sync funktioniert offline und gleicht ab, sobald wieder Netz da ist. **Jetzt abgleichen**
  startet ihn von Hand.
- **Ausschalten** lässt deine Daten auf diesem Gerät und in iCloud. Wieder einschalten führt beides
  erneut zusammen.

Neben Spulen, Filamenten und Herstellern gleicht iCloud auch ab:

- die Trocknungs-Intervalle, die Schwelle „Fast leer“ und die Sensor-Einrichtung
- Drucker (ohne Access-Code; der läuft über den iCloud-Schlüsselbund), Fach-Zuordnungen, den
  Druckverlauf und welche Drucke schon gebucht sind
- die NFC-Tags und QR-Codes der Lagerorte

Home-Assistant-Tokens und HTTP-Header der Sensoren werden **nicht** abgeglichen. Gib sie auf jedem
Gerät einmal ein.

Android hat kein iCloud. Dort bleibt die Bibliothek auf dem Gerät; mit [Export](export-backup.md)
behältst du eine Kopie.

## Wie sich die Bibliothek verhält

Die Bibliothek auf dem Gerät verhält sich wie Spoolman 0.27:

- Neue Spulen speichern ihr Anfangs- und Leergewicht. Spätere Änderungen am Filament ändern bestehende
  Spulen nicht.
- Ungültige Werte werden so abgelehnt, wie Spoolman sie ablehnt.
- Exporte haben Spoolmans Spaltenaufbau.

## Bibliothek löschen

Mehr → Instanzen → die Bibliothek → **Instanz löschen**. Das löscht alle Spulen, Filamente und
Hersteller auf diesem Gerät. Daten, die schon in iCloud liegen, bleiben dort und auf deinen anderen
Geräten.
