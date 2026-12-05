# Formate und Integration

Technische Details für alle, die FiloQ mit anderen Werkzeugen verbinden wollen.

## QR-Codes und Barcodes

| Inhalt | Bedeutung |
|---|---|
| `WEB+SPOOLMAN:S-<id>` | Spule (Spoolman-Etikettenformat, Groß-/Kleinschreibung egal) |
| `WEB+SPOOLMAN:F-<id>` | Filament |
| `http(s)://…/spool/show/<id>` | Spule (Spoolman-Web-URL) |
| `http(s)://…/filament/show/<id>` | Filament |
| `FILOQ:L-<URL-kodierter Name>` | Lagerort, zum Beispiel `FILOQ:L-Regal%20A` |
| 8, 12, 13 oder 14 Ziffern | EAN/UPC/GTIN, verglichen mit der Artikelnummer des Filaments |

## Aufbau der NFC-Tags

FiloQ schreibt eine NDEF-Nachricht mit bis zu drei Einträgen, in dieser Reihenfolge:

1. **URI-Eintrag** `https://filoq.de/t/<UID>?v=1`. `<UID>` ist die eigene ID des Tags in Hex. Das ist
   ein Universal Link / App Link, weil iOS beim Lesen im Hintergrund eigene URL-Schemata ignoriert und
   nur den ersten URI-Eintrag nutzt.
2. **MIME-Eintrag `application/json`** im [OpenSpool-Format](https://openspool.io/rfid.html): Material,
   Farbe, Marke, minimale und maximale Düsentemperatur. Nur wenn das Filament alles davon hat.
3. **Android Application Record** `dev.leuschner.filoq`.

- **NTAG213** bekommt nur die Einträge 1 und 3 (zu klein für das JSON). Lagerort-Tags bekommen nur den
  Link.
- Die **UID ist der Schlüssel**, wie in Spoolmans Tag-Tabelle. FiloQ schreibt keine Spulen-ID und
  keinen Server. So übersteht ein Tag einen Serverumzug, funktioniert auf allen iCloud-Geräten und
  bleibt gültig, wenn sich IDs ändern.
- Tags werden beschrieben, zurückgelesen und erst dann verknüpft. Sie werden nie gesperrt.
- Ohne installiertes FiloQ öffnet der Link eine Seite auf filoq.de.
- Neuere FiloQ-Versionen können Parameter ergänzen. Der Pfad `/t/<UID>` bleibt gleich, Tags einer
  neueren Version öffnen sich also auch in einer älteren.

Mit einem Spoolman-Server liegen die Tag-Verknüpfungen in Spoolmans eigener Tag-Tabelle (ab Spoolman
0.27), andere Spoolman-Clients sehen sie also auch.

## App-Links

| Link | Öffnet |
|---|---|
| `https://filoq.de/t/<UID>` | Sucht den Tag in allen Instanzen |
| `filoq://t/<UID>` | Dasselbe, für Kurzbefehle und Automationen |

## FiloQ-Felder

Die Zusatzfelder, die FiloQ nutzt, stehen unter
[Zusatzfelder und FiloQ-Felder](zusatzfelder.md#filoq-felder).

Die Werte folgen Spoolmans Regeln für Zusatzfelder: Jeder Wert ist ein JSON-kodierter String. Eine
Zahl ist `"44.4"`, ein Text oder Datum ein String in Anführungszeichen wie
`"\"2026-12-05T10:00:00Z\""`.

## Spoolman-API

FiloQ nutzt nur Spoolmans öffentliche REST-API (`/api/v1`) und den Websocket. Es braucht kein Plugin
und keine Änderung am Server. Referenz ist Spoolman 0.27. Bei älteren Versionen erkennt FiloQ, ob
globale Suche (`/search`), Zusammenfassungen (`/spool/group`) und NFC-Tags (`/tag/*`) verfügbar sind.

## Bambu-Lab-Drucker

Siehe [Drucker → Technische Details](drucker.md#technische-details).
