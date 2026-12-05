# Zusatzfelder und FiloQ-Felder

## Zusatzfelder

In Spoolman kannst du Spulen, Filamenten und Herstellern eigene Felder geben, etwa „Kaufdatum“ oder
„Boxnummer“. FiloQ unterstützt sie vollständig, auch in der Bibliothek auf diesem Gerät.

Mehr → **Zusatzfelder**: je ein Tab für Spulen, Filamente und Hersteller (und Lagerorte, auf einem
Spoolman, der das kann).

- Typen: Text, Ganzzahl, Kommazahl, Ganzzahl-Bereich, Kommazahl-Bereich, Datum/Zeit, Ja/Nein, Auswahl
  (einfach oder mehrfach). Zahlen können eine Einheit haben.
- Felder anlegen, bearbeiten und löschen. Löschen entfernt die Werte aus allen Einträgen, deshalb
  fragt FiloQ zweimal nach.
- Die Felder erscheinen in den Formularen und auf den Detailseiten, und der Spulenfilter kann nach
  ihnen filtern.

## FiloQ-Felder

Daten, für die Spoolman kein Feld hat, speichert FiloQ in Zusatzfeldern, deren Schlüssel mit `filoq_`
beginnen. Die Spoolman-Weboberfläche, andere Geräte und der iCloud-Sync sehen sie wie jedes andere
Feld.

| Schlüssel | Objekt | Typ | Wofür |
|---|---|---|---|
| `filoq_min_stock` | Filament | Kommazahl (g) | [Mindestbestand](nachkauf.md) |
| `filoq_shop_url` | Filament | Text | [Kauflink](nachkauf.md) |
| `filoq_bambu_filament_id` | Filament | Text | [Bambu-Filamentprofil](drucker.md#filament-am-drucker-setzen) |
| `filoq_last_dried` | Spule | Datum/Zeit | [Trocknungsprotokoll](trocknung.md) |
| `filoq_humidity` | Spule | Kommazahl (%) | [Sensoren](sensoren.md) |
| `filoq_temperature` | Spule | Kommazahl (°C) | [Sensoren](sensoren.md) |
| `filoq_climate_at` | Spule | Datum/Zeit | [Sensoren](sensoren.md) |
| `filoq_tag_hash` | Spule | Text | [Veraltete Tag-Daten](nfc-tags.md#veraltete-tag-daten) |
| `filoq_codes` | Lagerort | Text | [Tags und QR-Codes von Lagerorten](lagerorte.md#nfc-tags-und-qr-codes-für-lagerorte), nur auf einem Spoolman mit Zusatzfeldern für Lagerorte |

- **Auf einem Spoolman-Server** legt FiloQ sie an, nachdem es dich gefragt hat: alle auf einmal beim
  Verbinden, neue einmal nach einem Update. Einstellungen → **FiloQ-Felder** zeigt, welche
  eingerichtet sind.
- **In der Bibliothek auf diesem Gerät** werden sie ohne Nachfrage angelegt.
- FiloQ zeigt diese Felder mit eigenen Bedienelementen. Die allgemeinen Zusatzfeld-Formulare und
  -Listen zeigen sie deshalb nicht noch einmal. Der Bildschirm **Zusatzfelder** listet sie trotzdem,
  damit du sie umbenennen oder löschen kannst.
- Gibt es schon ein Feld mit demselben Schlüssel, aber anderem Typ, ändert FiloQ es nie. Benenn es
  unter Mehr → Zusatzfelder um oder lösch es, um die Funktion zu nutzen.
