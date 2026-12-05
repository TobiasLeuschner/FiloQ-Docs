# NFC tags

Stick an NFC tag on a spool. Then holding your phone to it is enough to open that spool in FiloQ,
even when FiloQ is closed.

In the app: More → **NFC tags – how it works**.

## Which tags?

- **NTAG215 or NTAG216** stickers are best.
- **NTAG213** works too, but is too small for the OpenSpool data that other readers need. FiloQ
  writes the link and says so.
- The tags on **Bambu Lab spools** (MIFARE Classic) can't be written. FiloQ recognises those spools
  through the printer's RFID reader instead (see [Printers](printers.md)).
- Use tags made for metal if there is metal under the sticker.
- Locked tags can't be written. FiloQ itself never locks a tag, so you can reuse it.

## Write a tag

Spool → **NFC tags** → **+** → **Write tag**. Hold the phone to the tag until FiloQ says it is done.
When creating a new spool, you can do this in the last step of the [wizard](wizard.md).

FiloQ writes the tag, reads it back and links it to the spool only if it reads back the same. What it
writes:

1. **A link** `https://filoq.de/t/<tag ID>`. It contains only the tag's own ID, not the spool number
   or the server, so the tag stays valid when you move to another server, on all your iCloud devices,
   and when IDs change.
2. **The filament in the OpenSpool format:** material, colour, brand and nozzle temperatures, for
   OpenSpool readers. A filament without material, colour or nozzle temperature gets no OpenSpool
   data. FiloQ names what is missing instead of guessing.
3. **An Android app record**, so Android opens FiloQ directly.

Details are in the [reference](reference.md#nfc-tag-layout).

If the tag already belongs to another spool or filament, FiloQ asks whether to move it.

### Outdated tag data

If you change the filament of a spool after writing its tag (material, colour, vendor or temperature),
the spool shows **"Data on the tag is outdated – write it again?"**. **Write again** updates the tag.
For this, FiloQ keeps a fingerprint of the written data in the FiloQ field `filoq_tag_hash`.

## Link a tag without writing

Spool → **NFC tags** → **+** → **Link tag** reads only the tag's ID, or you can **Enter the UID
manually** (4, 7 or 10 bytes in hex). Such a tag opens the spool when you scan it in FiloQ, but not
when FiloQ is closed. With a Spoolman server, linked tags are stored in Spoolman and visible in the
web interface.

## Open a spool by tag

| | FiloQ closed | In FiloQ |
|---|---|---|
| **iPhone** | Wake the iPhone, hold its top edge to the tag, tap the notification (iPhone XS and newer) | Scan → **Read NFC tag** |
| **Android** | Unlock the phone (NFC on), hold its back to the tag. FiloQ opens. | Scan → **Read NFC tag** |

- A tag that belongs to **another instance** (another server, the library on this device, the demo)
  is found without switching: "This tag belongs to spool #12 in 'Workshop'. Switch there?"
- A tag that isn't linked yet: **Link to an existing spool**, **Create new spool with this tag**, or,
  if it carries OpenSpool data, **Create spool from tag data**.
- A link that arrives before FiloQ is set up waits until it is.

## "Scan spool" quick start

"Scan spool" opens FiloQ and starts reading a tag right away. Without NFC, it opens the QR scanner.

- **iPhone (iOS 16+):** Shortcuts, Siri ("Scan spool with FiloQ"), Spotlight, the Action Button
  (Settings → Action Button → Shortcut). On iOS 18 also in Control Center (+ → Add a Control →
  FiloQ).
- **Android:** long-press the FiloQ icon, or add the **Scan spool** tile to the quick settings (pull
  down twice → edit).

## Tags for locations and printers

- Locations can have NFC tags too: see [Locations](locations.md#nfc-tags-and-qr-codes-for-locations).
- With a printer set up, scan a spool → **Load onto printer**: see
  [Printers](printers.md#spools-and-ams-trays).

## Devices without NFC

iPads and some Android devices have no NFC. There, use [QR labels](labels.md) instead.
