# Extra fields and FiloQ fields

## Extra fields

Spoolman lets you add your own fields to spools, filaments and vendors, such as "Purchase date" or
"Box number". FiloQ supports them fully, also in the library on this device.

More → **Extra fields**: one tab each for spools, filaments and vendors (and locations, on a Spoolman
that supports them).

- Types: text, integer, float, integer range, float range, date/time, boolean, choice (single or
  multiple). Numbers can have a unit.
- Create, edit and delete fields. Deleting a field removes its values from every entry, so FiloQ asks
  twice.
- The fields appear in the forms and on the detail pages, and the spool filter can filter by them.

## FiloQ fields

FiloQ stores data that Spoolman has no field for in extra fields whose keys start with `filoq_`. The
Spoolman web interface, other devices and iCloud sync see them like any other field.

| Key | Entity | Type | Used for |
|---|---|---|---|
| `filoq_min_stock` | filament | float (g) | [Minimum stock](restock.md) |
| `filoq_shop_url` | filament | text | [Shop link](restock.md) |
| `filoq_bambu_filament_id` | filament | text | [Bambu filament profile](printers.md#set-filament-on-the-printer) |
| `filoq_last_dried` | spool | datetime | [Drying log](drying.md) |
| `filoq_humidity` | spool | float (%) | [Sensors](sensors.md) |
| `filoq_temperature` | spool | float (°C) | [Sensors](sensors.md) |
| `filoq_climate_at` | spool | datetime | [Sensors](sensors.md) |
| `filoq_tag_hash` | spool | text | [Outdated tag data](nfc-tags.md#outdated-tag-data) |
| `filoq_codes` | location | text | [Location tags and QR codes](locations.md#nfc-tags-and-qr-codes-for-locations), only on a Spoolman with location extra fields |

- **On a Spoolman server** FiloQ creates them after asking you: all at once when you connect, and new
  ones once after an update. Settings → **FiloQ fields** shows which are set up.
- **In the library on this device** they are created without asking.
- FiloQ shows these fields with its own controls, so the generic extra field forms and lists don't
  show them a second time. The **Extra fields** screen still lists them, so you can rename or delete
  them.
- If a field with the same key already exists with another type, FiloQ never changes it. Rename or
  delete it under More → Extra fields to use the feature.
