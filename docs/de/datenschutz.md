# Datenschutz

Kurz: **FiloQ erhebt nichts.** Keine Analyse, kein Tracking, keine Werbung und keine
Drittanbieter-SDKs, die Daten sammeln. FiloQ hat keine eigenen Server und braucht kein Konto.

Die vollständige Datenschutzerklärung (Deutsch und Englisch) steht unter
[filoq.de/datenschutz](https://www.filoq.de/datenschutz).

## Wo deine Daten liegen

| Daten | Wo |
|---|---|
| Spulen, Filamente, Hersteller (ohne Spoolman) | In der App auf deinem Gerät; mit iCloud-Sync auch in deiner **privaten** iCloud-Datenbank |
| Spulen, Filamente, Hersteller (mit Spoolman) | Auf deinem Spoolman-Server; ein Lese-Cache auf deinem Gerät |
| Zugangsdaten für Reverse Proxys, Zertifikats-Pins | Verschlüsselt im iOS-Schlüsselbund / Android Keystore, nur auf dem Gerät |
| Access-Codes der Drucker | Verschlüsselt im Schlüsselbund / Keystore; auf iOS auch über den iCloud-Schlüsselbund (Ende-zu-Ende-verschlüsselt, wenn er an ist) |
| Home-Assistant-Tokens, HTTP-Header der Sensoren | Verschlüsselt auf dem Gerät, nie abgeglichen |
| Druckdateien, die du öffnest | Auf dem Gerät gelesen, nie hochgeladen; FiloQ merkt sich einen Fingerabdruck und das Datum, um vor Doppelbuchungen zu warnen |
| Kamerabilder und NFC-Tag-Daten | Nur während des Scans genutzt, nicht gespeichert (außer einer Tag-ID, die du verknüpfst) |

## Mit wem FiloQ spricht

Nur mit den Adressen, die du einrichtest:

- deinen Spoolman-Servern
- deinen Sensor-Quellen (Home Assistant, Node-RED, …)
- deinen Bambu-Lab-Druckern im lokalen Netzwerk. Beim Hinzufügen eines Druckers durchsucht FiloQ dein
  lokales Netzwerk; die Ergebnisse siehst nur du.
- Apple iCloud, wenn du den iCloud-Sync einschaltest
- donkie.github.io (GitHub Pages), um SpoolmanDB zu laden, wenn du sie ohne Spoolman-Server
  durchsuchst. GitHub erhält dabei deine IP-Adresse, wie bei jedem Webzugriff.

An einen Drucker sendet FiloQ nichts, außer du schaltest „Filament am Drucker setzen“ ein.

Kontakt: info@filoq.de
