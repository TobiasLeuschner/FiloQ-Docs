# Scannen: QR-Codes und Barcodes

Der Tab **Scannen** öffnet die Kamera. Richte sie auf ein Spulen-Etikett (QR-Code) oder den Barcode auf
der Verpackung. Es gibt Knöpfe für die Taschenlampe, den Kamerawechsel, das Lesen eines
[NFC-Tags](nfc-tags.md) und **Code manuell eingeben**.

## Was FiloQ erkennt

| Code | Ergebnis |
|---|---|
| Spoolman-Etikett, `WEB+SPOOLMAN:S-<id>` | Öffnet Spule `<id>` |
| Spoolman-Etikett, `WEB+SPOOLMAN:F-<id>` | Öffnet Filament `<id>` |
| Spoolman-URLs `…/spool/show/<id>`, `…/filament/show/<id>` | Öffnet Spule bzw. Filament |
| FiloQ-Lagerort-QR, `FILOQ:L-<Name>` | Öffnet den [Lagerort](lagerorte.md) |
| Ein QR-Code, der einem Lagerort zugeordnet ist | Öffnet den Lagerort |
| EAN/UPC-Barcode (8, 12, 13 oder 14 Ziffern) | Findet das Filament über die Artikelnummer; gibt es keines, bietet FiloQ an, eines anzulegen |
| Jeder andere Code | Sucht Spulen und Filamente mit diesem Code oder bietet an, eine Spule damit anzulegen |

Nach einer gefundenen Spule erscheinen **Schnellaktionen**: Verbrauch buchen, Wiegen, Lagerort ändern,
Auf Drucker laden (mit eingerichtetem Drucker) und Details öffnen.

Spoolmans eigene Etiketten und FiloQs Etiketten haben dasselbe Format. Etiketten aus der
Spoolman-Weboberfläche funktionieren also in FiloQ und umgekehrt.

## In Felder scannen

Felder wie die Artikelnummer (EAN) haben einen Knopf **Code scannen**, der sie per Kamera ausfüllt.

## Berechtigungen

FiloQ nutzt die Kamera nur, solange der Scanner offen ist. Hast du den Kamerazugriff verweigert,
erlaube ihn in den Systemeinstellungen.
