# Bambu Lab printers

FiloQ notices when a print on your Bambu Lab printer has finished or was cancelled, and suggests booking
the filament it used. It also remembers which spool sits in which AMS tray. More → **Printers**.

**Local network only:** FiloQ talks to the printer directly in your network (LAN). Bambu Cloud is not
supported. Away from home FiloQ doesn't see the printer, and prints it never saw are not offered
(but see "Missed prints" below).

Supported: Bambu Lab X1, X1 Carbon, X1E, P1P, P1S, A1, A1 mini, and newer models with the same LAN
interface. Not available in demo mode.

## Set up

1. More → Printers → **Add printer**. FiloQ searches your network right away and lists the printers it
   finds (name, model, IP address). Tap yours, or enter the IP address yourself (on the printer:
   Settings → Network (WLAN)).
2. Enter the **access code** (8 characters, shown on the printer next to the IP address) →
   **Connect and save**. FiloQ reads the serial number from the printer and shows its model. A name
   is optional.

The printer and your phone must be in the same network. **LAN-only mode and Developer Mode are not
needed**: FiloQ only reads the status and the print file. It sends nothing to the printer unless you
turn on [Set filament on the printer](#set-filament-on-the-printer).

### How the search works

- Bambu printers announce themselves every few seconds (UDP, ports 1990 and 2021). The announcements
  carry the printer's name.
- In addition FiloQ tries every address of your network (/24) on the printer port 8883 and reads the
  serial number from the certificate. This works on every phone, also where announcements are
  blocked, and finds printers in about 10 seconds.
- On iOS, receiving the announcements needs a permission that Apple grants per app. Until then the
  network sweep finds the printers, but without their name.
- Printers in another subnet or VLAN are not found. Enter their IP address.

## After a print

- **App open:** FiloQ looks at the printers every 2 minutes, and on pull-to-refresh.
- **App closed:** FiloQ checks in the background task (Android about every 15 minutes, iOS when the
  system allows). FiloQ remembers a print it saw running, so it is offered even if the next print has
  already started.
- **No estimates:** FiloQ notifies only about an end it has seen on the printer, never at the
  estimated time. With the app closed that can be late, at the latest when you open FiloQ.
- A notification "Print finished: …" lists the amounts. Tap it, or the entry under **Prints to book**
  on the dashboard, to open the booking.

### Booking

Each filament slot of the print shows **Spool for this slot** with **Change spool**. If no spool
matches, a prominent **Assign spool** button appears. Tapping the slot's colour also picks the spool.
Each slot's amount can be edited, and a slot can be left out. **Don't book** dismisses the print.

A print you booked or dismissed is never offered again. With the library on this device and iCloud
sync, that applies to your other devices too.

### Where the amounts come from

| Case | Amounts |
|---|---|
| Finished | from the print file on the printer, per filament slot, for the printed plate |
| Cancelled | the same file, counted up to the layer the print reached |
| Ended unseen | full file amounts with a hint; adjust them or use the percentage slider |
| File not on the printer | no amounts: choose the file, book manually or dismiss |

P1 and A1 printers keep print files only on the **SD card**. Without one, FiloQ cannot read them and
you enter the amounts.

### Missed prints

A finished print stays visible on the printer until the next one starts. If the next one started
before FiloQ looked, FiloQ finds the missed one by its file: when it sees a new print, it reads the
printer's file list once. Files uploaded after the last print it knew and before the current one are
offered as **"Missed print?"** with the amounts of the whole file. Dismiss them if they weren't
printed.

Not found this way: the same file printed again (no new upload), prints started from the SD card, and
P1/A1 without an SD card.

### Preview

The list of prints to book and the booking screen show a picture of the printed plate, as the slicer
rendered it: from the 3MF (Bambu Studio, OrcaSlicer) or the thumbnail embedded in G-code
(PrusaSlicer, OrcaSlicer, Cura with thumbnails turned on in the printer profile). Tap it to enlarge
it. Without the print file (P1/A1 without SD card) there is no picture.

### Print history

Printers → clock icon (or More → **Print history**) lists the last 100 prints you booked or dismissed,
including bookings from print files you opened yourself: picture, printer, date, amounts and the
spool each filament was booked on (tap it to open the spool). Older entries are dropped.

Changed your mind? A dismissed print, or one where you left a filament out, has **Book now** in its
details. It opens the booking with the amounts and spool suggestions from back then, and the entry is
updated, not duplicated.

- Library on this device with iCloud: the history is shared by all your devices.
- Spoolman server: the history stays on the device (Spoolman has no place for it).

## Spools and AMS trays

- When booking, each slot is matched to the AMS tray with the same material and the closest colour.
- FiloQ remembers which spool was in that tray and suggests it next time. Bambu spools are recognised
  by their RFID tag in any tray and on any printer.
- The printers page shows each tray with its spool. Tap it to open the spool. Links are listed on the
  printer's page and can be removed there.

### Load a spool onto the printer

Scan the spool ([QR code](scanning.md) or [NFC tag](nfc-tags.md)) → **Load onto printer** → choose the
printer (if you have several) and the tray.

- FiloQ asks the printer for its trays first if its last answer is older than 2 minutes.
- It warns if the tray reports another material (tolerant: "PLA+" counts as PLA, "PETG-CF" as PETG)
  or a clearly different colour, but lets you go ahead.
- The tray's previous spool is replaced, and the spool leaves the tray it was in before.
- Trays with a Bambu spool (RFID) can't be chosen: the tag identifies those spools.
- A link you set wins over the guess: the next print from that tray is booked on that spool. Booking
  an older print later doesn't replace a spool you have loaded since.

**Without an AMS** there is no tray to choose, and FiloQ only warns about a different material. The
next one-filament print is booked on this spool, whatever filament is set on the printer. Book before
loading the next spool: the suggestion is the spool that is loaded when you book.

### Location of loaded spools

A spool you load gets the printer as its [location](locations.md) ("P1S · A3", without an AMS just
"P1S"). When another spool takes its place, the link is removed or the printer is deleted, FiloQ asks
where the spool goes now. Nothing is filled in. The place it came from is one of the choices, and so
is "No location". You can also scan the location's QR code or NFC tag. FiloQ doesn't ask if you
already moved the spool yourself.

Bambu spools recognised by RFID keep their location, because nothing tells FiloQ when they are taken
out.

## Set filament on the printer

Optional, per printer, **off by default**: Printers → your printer → **Set filament on the printer**.

When it is on and you load a spool into a tray, FiloQ tells the printer what is in the tray (material,
colour and nozzle temperature), like choosing the filament on the printer's screen. Bambu spools
(RFID) are recognised by the printer itself and are not touched.

- **Developer Mode needed:** since the firmware with "Authorization Control", Bambu printers accept
  commands from other apps only in Developer Mode. Developer Mode works only in LAN-only mode, without
  Bambu Cloud and Bambu Handy.
  [Bambu Lab's guide](https://wiki.bambulab.com/en/knowledge-sharing/enable-developer-mode)
- **Filament profile:** the printer needs a Bambu filament profile ID. By default FiloQ uses the
  generic profile of the material:

  | Material | Profile | Material | Profile |
  |---|---|---|---|
  | PLA | `GFL99` | PC | `GFC99` |
  | PETG | `GFG99` | PVA | `GFS99` |
  | ABS | `GFB99` | HIPS | `GFS98` |
  | ASA | `GFB98` | PLA-CF | `GFL98` |
  | TPU | `GFU99` | PETG-CF | `GFG98` |
  | PA | `GFN99` | PA-CF | `GFN98` |

  To use a specific profile (for example a Bambu PLA Matte profile), enter its ID at the filament in
  the field **Bambu filament profile** (FiloQ field `filoq_bambu_filament_id`). The field is created
  when you turn the option on; on a Spoolman server FiloQ asks first. You find the IDs in the Bambu
  Studio profiles.
- If the material is unknown, or the colour or nozzle temperature is missing, nothing is sent and
  FiloQ says why.
- **Checked:** FiloQ watches the printer's reports for 5 seconds. If the tray doesn't change, it says
  "Printer rejected the filament – is Developer Mode on?". The tray link in FiloQ stays either way.

## Printers on all your devices

With the library on this device and iCloud sync, printers are shared like the spools: names,
addresses, serial numbers and which spool sits in which tray. The **access code** never goes into the
library. On iOS it travels through **iCloud Keychain** (end-to-end encrypted). If iCloud Keychain is
off, the other device lists the printer with "Access code missing": tap it and enter the code once.

A printer added on two devices (same serial number) is kept once. Removing a printer removes it
everywhere. With a Spoolman server, printers are set up on each device.

## Technical details

- Status: MQTT over TLS on port 8883, user `bblp`, the access code as password, topic
  `device/<serial>/report` after a `pushall` request.
- Print file: FTP over implicit TLS on port 990 (`/cache/<file>`, the SD card root or `/model/`).
- Set filament: `ams_filament_setting` on `device/<serial>/request` (the external spool holder is
  AMS 255, tray 254).
- The printer's certificate is self-signed. FiloQ accepts it only if its common name is the printer's
  serial number.
- The access code is stored encrypted in the keychain (iOS) or the Android Keystore.

## Troubleshooting

- **Not reachable:** same Wi-Fi? Some guest networks isolate devices. On iOS, allow FiloQ access to the
  local network (Settings → Privacy & Security → Local Network).
- **The access code is wrong:** the code changes when you reset the printer's network settings.
- **No amounts:** P1/A1 without SD card, or the file was deleted from the printer.
