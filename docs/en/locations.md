# Storage locations

A location is where a spool is: a shelf, a dry box, a drawer, a printer. More → **Locations**.

## Basics

- A location is created when you assign it to a spool. In any location field you can type a new
  name ("Create new location …"), or use **Add location** in the list.
- **Rename** a location: all its spools move along.
- **Order:** drag to change the order. With a Spoolman server the order is shared with the web
  interface.
- **Move several spools:** **Select** in a location's spool list → **Move … spools**.
- Each location shows its spools, the remaining weight and, with [sensors](sensors.md), the current
  humidity and temperature.

## NFC tags and QR codes for locations

You can give a location an NFC tag or a QR code. Scanning it on the **Scan** tab opens the location
with its spools. You can also scan it whenever FiloQ asks for a location, for example under
**Change location** or after taking a spool out of a printer.

Locations → **⋮** on a location:

| Option | |
|---|---|
| **Assign NFC tag** | FiloQ writes its link onto the tag, so the tag also opens FiloQ when FiloQ is closed. Tags that can't be written (locked, MIFARE Classic) are assigned by their ID and work only when scanned in FiloQ. |
| **Assign existing QR code** | Any QR code, for example one already on the shelf |
| **Show QR code** | FiloQ's own QR code for this location, to print or share |
| **Remove tags and codes** | |

A code that already belongs to a spool or filament can't be assigned to a location. If you scan a
code that isn't assigned yet, FiloQ asks which location it is for.

**Where the assignments are kept:** Spoolman has no place for them in version 0.27.

- Library on this device: stored in the library and synced through iCloud.
- Spoolman server: stored on this device only. FiloQ's own QR codes work everywhere, because they
  contain the location's name.
- On a Spoolman with **location extra fields** (proposed for Spoolman), FiloQ stores them on the
  location in the FiloQ field `filoq_codes`, so all devices and the web interface share them.

## Printers as locations

A spool you [load onto a printer](printers.md#spools-and-ams-trays) gets the printer as its location,
for example "P1S · A3". When it comes out again, FiloQ asks where it goes. Nothing is filled in by
itself, and **No location** and **Decide later** are options too.

## Extra fields for locations

On a Spoolman server that supports extra fields for locations, More → Extra fields has a
**Locations** tab, and Locations → **⋮** → **Extra fields** edits a location's values. Spoolman 0.27
doesn't have this, and FiloQ hides it there.
