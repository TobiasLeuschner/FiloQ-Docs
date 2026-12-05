# Notifications

Settings → **Notifications** lists every notification FiloQ can show, in one place.

| Notification | Default | |
|---|---|---|
| Filament below minimum stock | on | [Minimum stock](restock.md) |
| Spool almost empty | off | with its threshold |
| Drying due | off | with the intervals, see [Drying log](drying.md) |
| Humidity too high | off | needs a [sensor](sensors.md) |
| Print finished / cancelled | per printer | see [Printers](printers.md) |

If the system blocks FiloQ's notifications, the screen shows a warning with an **Allow** button.

## How it works

- FiloQ checks your Spoolman server or the library on this device **in the background** a few times a
  day (iOS Background App Refresh, Android WorkManager). The system decides when, so changes are not
  reported instantly.
- Changes made elsewhere count too: in the Spoolman web interface on the PC, or on your other devices
  through iCloud (as soon as they have arrived).
- Each condition is reported once, and again only after it was resolved in between.
- Print notifications arrive once FiloQ has seen the end on the printer. With FiloQ closed that can be
  late, at the latest when you open it.
- All notifications are local. There is no push service and no extra server.
- Nothing arrives on an iPhone if you closed FiloQ by swiping it away or in Low Power Mode.
- Not available in demo mode.
