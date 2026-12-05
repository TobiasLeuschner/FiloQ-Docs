# Scanning: QR codes and barcodes

The **Scan** tab opens the camera. Point it at a spool label (QR code) or at the barcode on the
packaging. There are buttons for the flashlight, switching the camera, reading an
[NFC tag](nfc-tags.md) and **Enter code manually**.

## What FiloQ recognises

| Code | Result |
|---|---|
| Spoolman label QR, `WEB+SPOOLMAN:S-<id>` | Opens spool `<id>` |
| Spoolman label QR, `WEB+SPOOLMAN:F-<id>` | Opens filament `<id>` |
| Spoolman URLs `…/spool/show/<id>`, `…/filament/show/<id>` | Opens the spool or filament |
| FiloQ location QR, `FILOQ:L-<name>` | Opens the [location](locations.md) |
| A QR code assigned to a location | Opens the location |
| EAN/UPC barcode (8, 12, 13 or 14 digits) | Finds the filament by its article number; if there is none, offers to create one |
| Any other code | Searches spools and filaments with this code, or offers to create a spool with it |

After a spool is found, **quick actions** appear: book usage, weigh, change location, load onto
printer (with a printer set up) and open details.

Spoolman's own labels and FiloQ's labels use the same format, so labels printed from the Spoolman web
interface work in FiloQ and the other way round.

## Scanning into fields

Fields such as the article number (EAN) have a **Scan code** button that fills them in with the
camera.

## Permissions

FiloQ uses the camera only while the scanner is open. If camera access was denied, allow it in the
system settings.
