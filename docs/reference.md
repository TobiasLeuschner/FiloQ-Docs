# Formats and integration

Technical details for people who want to integrate FiloQ with other tools.

## QR codes and barcodes

| Content | Meaning |
|---|---|
| `WEB+SPOOLMAN:S-<id>` | Spool (Spoolman label format, case-insensitive) |
| `WEB+SPOOLMAN:F-<id>` | Filament |
| `http(s)://…/spool/show/<id>` | Spool (Spoolman web URL) |
| `http(s)://…/filament/show/<id>` | Filament |
| `FILOQ:L-<url-encoded name>` | Storage location, for example `FILOQ:L-Shelf%20A` |
| 8, 12, 13 or 14 digits | EAN/UPC/GTIN, matched against the filament's article number |

## NFC tag layout

FiloQ writes an NDEF message with up to three records, in this order:

1. **URI record** `https://filoq.de/t/<UID>?v=1`. `<UID>` is the tag's own ID in hex. This is a
   universal link / App Link, because iOS background tag reading ignores custom URL schemes and uses
   only the first URI record.
2. **MIME record `application/json`** in the [OpenSpool format](https://openspool.io/rfid.html):
   material, colour, brand, minimum and maximum nozzle temperature. Only when the filament has all of
   them.
3. **Android Application Record** `dev.leuschner.filoq`.

- **NTAG213** gets records 1 and 3 only (too small for the JSON). Location tags get the link only.
- The **UID is the key**, as in Spoolman's tag table. FiloQ writes no spool ID and no server, so a tag
  survives a server move, works on all iCloud devices and stays valid when IDs change.
- Tags are written, read back and only then linked. They are never locked.
- Without FiloQ installed, the link opens a page on filoq.de.
- Newer FiloQ versions may add query parameters. The `/t/<UID>` path stays the same, so tags written
  by a newer version still open in an older one.

With a Spoolman server, tag links are stored in Spoolman's own tag table (Spoolman 0.27 or later), so
other Spoolman clients see them too.

## App links

| Link | Opens |
|---|---|
| `https://filoq.de/t/<UID>` | Looks up the tag in all instances |
| `filoq://t/<UID>` | The same, for Shortcuts and automations |

## FiloQ fields

The extra fields FiloQ uses are listed in [Extra fields and FiloQ fields](extra-fields.md#filoq-fields).

Values follow Spoolman's rules for extra fields: every value is a JSON-encoded string. A number is
`"44.4"`, a text or a date is a quoted string such as `"\"2026-12-05T10:00:00Z\""`.

## Spoolman API

FiloQ uses only Spoolman's public REST API (`/api/v1`) and its websocket, and needs no plugin or change
on the server. Spoolman 0.27 is the reference. For older versions, FiloQ detects whether global search
(`/search`), the summaries (`/spool/group`) and NFC tags (`/tag/*`) are available.

## Bambu Lab printers

See [Printers → Technical details](printers.md#technical-details).
