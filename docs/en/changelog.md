# Changelog

## 1.0.3 – unreleased

### FiloQ fields in Spoolman
- Connecting a Spoolman server creates all of FiloQ's custom fields right away (min. stock, shop link,
  last dried, climate, NFC tag data, Bambu filament profile) instead of asking per feature
- When an update needs new fields, FiloQ asks once at the next start (per server) whether to create
  them, naming each one. Skipped fields are still offered when the feature is first used

### Loading spools and storage locations
- Scan a spool → "Load onto printer" (before: "Put into AMS tray"). Without an AMS there is no tray
  to choose, and the next one-filament print is booked on that spool
- A loaded spool gets the printer as its location. When it comes out again, FiloQ asks where it
  goes; nothing is filled in by itself
- Assign NFC tags and QR codes to locations (Locations → ⋮), or show FiloQ's QR code to print. Scan
  them when FiloQ asks for the location and under "Move"; on the Scan tab they open the location with
  its spools
- Booking an older print no longer replaces a spool loaded since
- Prepared for extra fields on locations (proposed for Spoolman in Donkie/Spoolman#1345): on a
  Spoolman that has them, More → Extra fields gets a "Locations" tab and Locations → ⋮ → "Extra
  fields" edits a location's values. Detected automatically (`/field/location`); invisible on
  Spoolman 0.27
- On such a Spoolman, NFC tag UIDs and QR codes of locations are stored on the location in the new
  FiloQ field "NFC tags and QR codes" (`filoq_codes`, one code per line), so all devices and the web
  UI share them. Codes kept on the device so far are moved there once; the list on the device stays
  as offline cache. The field is offered once at the next start

### Sensors (humidity and temperature)
- Settings → Sensors: read humidity and temperature from Home Assistant (REST API, long-lived
  token, entity picker) or any HTTP/JSON endpoint such as Node-RED or ESPHome (JSON path, optional
  header, °F conversion)
- Assign a sensor to a location (applies to every active spool stored there) or to a single spool
  (takes precedence, per value)
- Values are stored on the spools in the new FiloQ fields "Humidity", "Temperature" and "Climate
  measured" (`filoq_humidity`, `filoq_temperature`, `filoq_climate_at`), so the Spoolman web UI
  and other devices see them; created only after confirmation on a server. Written only on a real
  change (1 % / 0.5 °C) or after 6 hours
- Updated every minute while FiloQ is open and in the background (Android about every 15 minutes
  at most, iOS when the system allows), with a Spoolman server and with the library on this device
- Locations show the current values, the spool detail shows the stored ones (also when written by
  a Home Assistant automation), the dashboard lists places above the humidity limit (general limit
  40 %, own limit per assignment)
- Optional notification when the humidity is too high (off by default)
- Guide with Node-RED flow and Home Assistant automation: `docs/sensors.md`

### Printers (Bambu Lab)
- More → Printers: add a Bambu Lab printer in your network with its access code
  (X1, P1, A1 series; read only, no LAN-only or developer mode needed). FiloQ searches the network
  for printers (their announcements and the printer port), or enter the IP address yourself
- When a print finished or was cancelled, FiloQ offers to book the filament it used: notification,
  dashboard section "Prints to book" and the booking screen of the print import
- Amounts per filament from the print file on the printer; for a cancelled print counted up to the
  layer it reached. P1/A1 need an SD card for that, otherwise the amounts are entered
- Remembers which spool was in which AMS tray (Bambu spools by their RFID tag) and suggests it
  next time; a booked or dismissed print is never offered again (with iCloud on all devices)
- Checked every 2 minutes while FiloQ is open and in the background task; prints that ended while
  FiloQ was not looking are still offered. Guide: `docs/printers.md`
- Notifications only for ends FiloQ has seen on the printer (no notification at the estimated time);
  with the app closed they can come late, at the latest when you open FiloQ
- Booking a print: each slot shows "Spool for this slot" with a "Change spool" button; without a
  match a prominent "Assign spool" button; tapping the slot's colour also picks the spool
- Print preview: prints to book and the booking show the slicer's picture of the plate (from the
  3MF or the thumbnail in the G-code), tap to enlarge – easier to tell prints apart than by file name
- Printers and the print history say plainly that FiloQ works in the local network only (no Bambu
  Cloud) and lists only prints it noticed
- Missed prints: if a print ran while FiloQ wasn't looking and the next one already started, FiloQ
  finds it by its file on the printer and offers it as "Missed print?" (amounts of the whole file)
- Print history (Printers → clock icon, or More → Print history): the last 100 booked and dismissed
  prints with picture, printer, date, amounts and spools; with the library on this device and iCloud
  shared by all your devices, otherwise kept on the device
- Book later from the history: a dismissed (or partly booked) print has "Book now" – same amounts and
  spool suggestions as right after the print; the entry is updated, not duplicated
- Printers on all devices: with the library on this device and iCloud, a printer set up on one device
  appears on the others; the access code travels through iCloud Keychain (never in the library). A
  device without it shows "Access code missing"
- Settings → Notifications: one screen with every notification (minimum stock, almost empty with
  its threshold, drying with the intervals, humidity with a link to the sensors, the end of a print
  per printer), and a warning with an "Allow" button when the system blocks FiloQ's notifications

### Dashboard
- The three figures stay side by side on 360 dp Android phones (they were stacked as tall boxes); with
  very large text they become one compact card with a line per figure

### Android
- No iCloud on Android: the iCloud sync switch under More and the iCloud wording in the settings and
  when deleting the on-device library are no longer shown there

### Notifications without Spoolman
- Minimum stock, drying and "almost empty" notifications now also work with the library on this
  device, including changes made on your other devices (iCloud). Before, they needed a Spoolman
  server. Not in demo mode

### Same settings on all devices (iCloud)
- With the library on this device and iCloud sync, the drying intervals per material, the
  "almost empty" threshold and the sensor setup are synced between your devices, so every device
  shows the same due dryings, almost empty spools and sensor values. Home Assistant tokens and
  HTTP headers stay on each device (a source shows a hint until the token is entered there)
- Records of kinds a newer FiloQ version adds are kept instead of being deleted by this version

### NFC tags
- Write NFC tags: spool → NFC tags → "Write tag", and "Write again" per linked tag. FiloQ writes
  the tag's UID as a link (`https://filoq.de/t/<UID>`; no spool id and no server, so the tag stays valid when
  the server moves, on all your iCloud devices and when ids change), the filament in the OpenSpool
  format (material, colour, brand, nozzle temperature – for OpenSpool readers) and an Android app
  record. The tag is linked only after it was written and read back identically; tags are never
  locked
- Asks before writing a tag that belongs to another spool or filament (move it?)
- NTAG213 is too small for the OpenSpool data: FiloQ writes link and app record and says so
  (NTAG215/216 hold everything). MIFARE Classic tags (e.g. Bambu spools) and locked tags are refused
- A filament without nozzle temperature (or material, colour) gets no OpenSpool data – FiloQ names
  what is missing instead of guessing
- "Data on the tag is outdated – write it again?" on spools whose filament changed (material,
  colour, vendor, temperature) since the tag was written; stored in the new FiloQ field "Tag data"
  (`filoq_tag_hash`), created only after confirmation on a server
- Tags open FiloQ with the app closed: the iPhone reads the tag in the background and shows a
  notification, Android opens FiloQ directly. FiloQ looks the tag up like a scan; a tag of another
  instance (server, library on this device, demo) is found without switching – "Belongs to spool #X
  in '…' – switch?". A link that arrives before FiloQ is set up waits until it is
- "Scan spool" quick start: iOS 16+ in Shortcuts, Siri, Spotlight and on the Action Button, on iOS
  18 also as a Control Center control; Android as app shortcut (long press on the icon) and Quick
  Settings tile. Opens FiloQ and reads a tag right away; without NFC it opens the QR scanner
- "Put into AMS tray" after scanning a spool (with a printer set up): choose printer and tray; warns
  when material or colour don't fit; the tray's previous spool is replaced and the spool leaves its
  old tray. Bookings of that printer's prints use this spool for the tray. The printers page shows
  the spool in each tray (tap to open it)
- Optional, per printer and off by default: "Set filament on the printer". After "Put into AMS
  tray" FiloQ sends material, colour and nozzle temperature to the printer (needs the printer's
  Developer Mode: LAN-only, without Bambu Cloud and Bambu Handy; FiloQ explains it when you turn it
  on). The Bambu profile is the generic one of the material (PLA → GFL99, PETG → GFG99, …) or the one
  entered at the filament (new FiloQ field "Bambu filament profile", `filoq_bambu_filament_id`).
  FiloQ checks the printer's reports and says "Printer rejected the filament – is Developer Mode
  on?" when the tray doesn't change within 5 seconds. Otherwise FiloQ still only reads from printers
- Short in-app guide "NFC tags – how it works" (More, and the help button at a spool's NFC tags):
  which tags to buy, writing, opening a spool by tag, "Scan spool", AMS trays
- The create wizard can write the new spool's tag right away ("Create and write tag", for the first
  of several spools); reading and linking a tag stays possible
- Fixed: a print could be reported twice when the app and the background task found its end at the
  same time
- Reading a foreign OpenSpool tag: "Create spool from tag data" prefills the wizard (existing
  filaments of that brand and material, or a new filament with material, colour and temperature)

## 1.0.2 – unreleased

### Without Spoolman
- New library "On this device": use FiloQ without a Spoolman server, all features included
  (dashboard, search, scanner, NFC, SpoolmanDB, export, backup)
- iCloud sync between iPhone and iPad (iOS 17+, private iCloud database), only in local mode;
  concurrent edits are merged field by field, usage booked on two devices adds up
- The local library behaves like Spoolman 0.27, checked against a real server in an automated test:
  new spools store their initial and empty weight (editing the filament no longer changes existing
  spools; spools saved by earlier builds are updated on open), used-up spools count on the dashboard
  and at their location, exports use Spoolman's flat columns (filament, vendor, extra fields),
  invalid values are rejected the same way, empty values sort last
- Texts in local mode no longer mention a Spoolman server
- Updating with a Spoolman server connected changes nothing: the server stays active with its
  credentials, nothing is written to it, no local library or iCloud sync is started. A one-time
  note explains the new mode and where to find it (not shown to new installs or demo-only users)

### Book usage from print files
- Open a sliced G-code or 3MF file (More → "Book from print file", or "Open with" / share from
  other apps): FiloQ reads the filament usage per slot and suggests a matching spool by material
  and color, which can be changed before booking
- Supported: PrusaSlicer, SuperSlicer, OrcaSlicer, Bambu Studio, Cura (length only), Simplify3D
  and sliced Bambu/Orca `.gcode.3mf` with several plates; large files are read only at the start
  and end. Binary G-code (`.bgcode`) and unsliced 3MF projects are recognised, with manual booking
  as fallback
- "Printed: … %" reduces the amount for cancelled prints; each slot's amount can also be edited
- Also available from the library's spool tab, the scanner and a spool's menu (that spool is then
  assigned to the matching slot)
- Re-importing a file that was already booked shows a warning; if one slot fails, slots already
  booked stay booked and only the rest is retried
- Note for servers where Klipper/Moonraker or OctoPrint already report usage (double booking)
- Files are only read on the device

### Notifications
- Optional notifications when a filament drops below its minimum stock (on by default), a spool
  is due for drying or almost empty (both off by default) – also when the change was made
  elsewhere, e.g. in the Spoolman web UI on the PC
- FiloQ checks the Spoolman server in the background a few times a day (iOS Background App
  Refresh / Android WorkManager); the system decides when, so it is not instant. Each condition
  is reported once and again only after it was resolved in between
- Local notifications only: no push service, no extra server. Not available for the library on
  this device and the demo

### Labels
- Print or share labels as PDF: one spool (spool menu), several at once (library → select spools)
  or right after creating several spools in the wizard
- QR code in Spoolman's label format (`WEB+SPOOLMAN:S-…`, same as the QR dialog); choose what else
  goes on it: spool number, filament name, vendor, material, color swatch, location, lot number
- Formats: A4 sheet 70 × 37 mm, 24 per sheet (e.g. Avery Zweckform 3474), label printers 62 × 29 mm
  and 50 × 30 mm, or a custom sheet/label size (columns, rows, margins, gaps); start position for
  partly used sheets; the last choice is remembered
- Text in the PDF uses the bundled Inter font (SIL Open Font License), so umlauts and other
  scripts print correctly

### Drying log
- Spool detail: last drying date, "Dried now" and a date picker for corrections (stored in the
  extra field `filoq_last_dried`, created like the reorder fields – on a server only after you agree)
- Reminder per material as an interval in weeks (Settings → Drying reminder): on by default only
  for moisture-sensitive materials (PA 4, PVA 4, PETG 8, TPU 8, PC 8 weeks), PLA/ABS/ASA off; every
  value can be changed and the reminder switched off. FiloQ suggests no temperatures or times
- Material rule: the first word of the material, case ignored; a key also matches when followed
  only by digits ("PA" covers PA6, PA12, PA-CF; "PETG" covers PETG-CF); "Nylon"/"PAHT" count as PA;
  "PCTG" is not PC
- Due = last drying (else first use) + interval; dashboard section "Drying recommended" for active,
  not empty spools (only when something is due)

### Reorder
- Minimum stock and shop link per filament (filament form and detail); the detail shows the current
  stock and opens the shop
- Shopping list with every filament below its minimum stock, largest shortfall first, shareable as
  text; dashboard section "Reorder" (only when a minimum stock is set)
- Stock = remaining weight of all non-archived spools; filaments without spools count as 0 g
- Stored as extra fields `filoq_min_stock` and `filoq_shop_url` so the Spoolman web UI, other
  devices and iCloud sync share them. On a Spoolman server FiloQ creates them only after you
  agree in a dialog that names them (Settings → FiloQ fields, or the filament detail); the library
  on this device creates them without asking. An existing field with another type is never
  overwritten. The generic extra field forms and lists don't show them a second time; the "Extra
  fields" management screen still lists them

### Offline bookings
- Usage booked while the Spoolman server is unreachable is saved on the device and sent
  automatically when the server answers again (also at app start and when returning to the app);
  booking from a print file is included
- No double bookings: when it is unclear whether a booking reached the server (no answer), FiloQ
  checks the spool before sending again; if another client changed it meanwhile, you decide
  ("Book anyway" / "Discard") instead of FiloQ guessing
- Pending bookings are shown on the spool (remaining weight "≈ … (pending)"), in the offline banner
  and under More, with a list to send now, discard or resolve conflicts
- Weighing is not queued (an absolute value would overwrite usage booked by others meanwhile)
- Only for Spoolman servers; the library on this device and the demo are never offline

### Dashboard
- Faster with large inventories: spool count and remaining weight come from the server's summary
  (Spoolman's `/spool/group`) instead of loading every spool; "Almost empty" loads only the
  emptiest spools, sorted by the server
- The inventory value loads separately and no longer delays the other figures
- Servers without `/spool/group` keep the previous behaviour

### Other
- Asks once for an App Store / Google Play rating after the fifth time the app is opened
  (cold start or return after 30 minutes in the background; not during onboarding or in demo mode)

### Fixes
- Color search with a Spoolman server showed "color" instead of "Color" as the match reason

## 1.0.0

First version.

### Connection
- Onboarding with demo mode, tolerant address input (host:port, mDNS, base path, pasted `/api/v1`),
  HTTPS-first with HTTP fallback, connection test (`/health`, `/info`) with understandable errors
- Reverse proxy authentication: Basic, Bearer, custom headers; credentials in Keychain/Keystore
- Self-signed certificates via SHA-256 fingerprint pinning (trust on first use)
- Multiple instances, switch via settings or long-press on the title; separate caches
- Feature detection for older Spoolman versions (`/search`, `/spool/group`, `/tag/*`)

### Inventory
- Dashboard: active spools, total remaining, inventory value, groups by location/material/vendor,
  almost-empty list, recently used, update banner
- Library of spools, filaments and vendors: infinite scroll, search, filters (incl. extra fields),
  sorting, swipe actions, tablet master-detail
- Spool detail: book usage (g/m, quick values, corrections), weigh with empty-weight source,
  move, duplicate, archive, delete, QR code (Spoolman label format), NFC tags
- Forms for spools (incl. several identical spools), filaments (color editor, multicolor,
  material suggestions) and vendors; server validation errors shown at the fields
- Create wizard: existing filament, SpoolmanDB, new filament or barcode; automatic vendor matching
- Global search with highlighting, color search and fallback for older servers
- Locations: order shared with the web UI, rename, multi-select move
- Extra fields: dynamic forms for all types, management with double-confirmed deletion

### Scanning & NFC
- QR labels (`WEB+SPOOLMAN:S-…`/`F-…`), show URLs, EAN/UPC lookup, manual entry, quick actions
- NFC lookup via `/tag/scan`, link/move tags (409 handling), create spools from tags

### Other
- Live updates via websocket with backoff (foreground only)
- Read-only offline cache with banner
- Server settings (currency, rounding), backup, CSV/JSON export via share sheet
- German and English, dark mode, large text, screen reader labels, color names
