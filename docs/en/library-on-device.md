# Library on this device and iCloud sync

Without a Spoolman server, FiloQ keeps your spools, filaments and vendors in a library on the device.
All features work the same way as with Spoolman: dashboard, search, scanning, NFC, SpoolmanDB,
labels, printers, sensors, export and backup.

## Set up

- **New install:** on the welcome screen choose **Use without Spoolman**.
- **Already connected to Spoolman:** More → Instances → **Add library on this device**. Your Spoolman
  connection stays as it is. Nothing is copied or overwritten, and you can switch back and forth at
  any time.

## iCloud sync (iPhone and iPad)

Turn it on under More → **iCloud sync**. It needs iOS 17 or later and an iCloud account signed in
in the Settings app.

- The library is stored in the **private** CloudKit database of your own iCloud account. Nobody else,
  including the developer, can read it.
- Edits made on two devices at the same time are merged **field by field**. Usage booked on two
  devices adds up.
- Sync works offline and catches up when the device is online again. **Sync now** starts it by hand.
- **Turning sync off** keeps your data on this device and in iCloud. Turning it back on merges both
  again.

Besides spools, filaments and vendors, iCloud also syncs:

- the drying intervals, the "almost empty" threshold and the sensor setup
- printers (without the access code; it travels through iCloud Keychain), tray links, the print
  history and which prints were already booked
- the NFC tags and QR codes of storage locations

Home Assistant tokens and HTTP headers of sensors are **not** synced. Enter them once on each device.

Android has no iCloud. There the library stays on the device: use [export and backup](export-backup.md)
to move it.

## How the library behaves

The library on the device behaves like Spoolman 0.27, so a later move to Spoolman (or back) holds no
surprises:

- New spools store their initial and empty weight. Editing the filament later does not change
  existing spools.
- Invalid values are rejected the same way Spoolman rejects them.
- Exports use Spoolman's column layout.

## Delete the library

More → Instances → the library → **Delete instance**. This deletes all spools, filaments and vendors
stored on this device. Data that is already in iCloud stays there and on your other devices.
