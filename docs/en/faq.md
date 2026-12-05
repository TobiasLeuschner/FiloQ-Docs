# FAQ and troubleshooting

## General

**Do I need Spoolman?**
No. Choose "Use without Spoolman" and FiloQ keeps everything on your device. Spoolman is useful if you
already run it, want a web interface, or connect Klipper/OctoPrint.

**Do I need an account?**
No. FiloQ has no servers of its own.

**Can I switch from the library on this device to Spoolman later?**
Both can exist side by side as instances (More → Instances), and you can switch at any time. FiloQ
doesn't copy data from one instance to another. Use [export](export-backup.md) to keep a copy of your
data.

**Does FiloQ sync on Android?**
There is no iCloud on Android. Use a Spoolman server if you want the same data on several Android
devices or on Android and iPhone.

## Spoolman connection

**"Not reachable"**
- Is the phone in the same network as the server, or is the server reachable from outside?
- Is the port right? Spoolman's default port is 7912 in its Docker examples, 8000 inside the container.
- On iOS: Settings → Privacy & Security → Local Network → allow FiloQ.

**Certificate errors**
A self-signed certificate must be trusted once by its fingerprint (see
[Connecting a Spoolman server](spoolman.md#self-signed-certificates)). If the server's certificate
changes, trust the new one.

**Some features are missing**
Your Spoolman is older than 0.27. FiloQ hides features the server doesn't support, for example NFC
tags or global search. Update Spoolman.

**"The field … already exists with a different type"**
An extra field with the same key as a FiloQ field exists, but with another type. FiloQ doesn't change
it. Rename or delete it under More → Extra fields.

## Booking

**A print was booked twice**
If Klipper/Moonraker or OctoPrint report usage to Spoolman, don't book the same print in FiloQ.

**Weighing gives wrong values**
FiloQ needs the empty spool weight (on the spool, the filament or the vendor). Without it, the whole
gross weight counts as filament.

## NFC

**The tag can't be written**
Use NTAG213, 215 or 216. MIFARE Classic (Bambu spools) and locked tags can't be written.

**Holding the iPhone to the tag does nothing**
The iPhone reads tags in the background only while its screen is on (iPhone XS and newer), and only
tags that FiloQ wrote (with the link). Hold the top edge of the iPhone to the tag and tap the
notification. Tags that are only linked open the spool when you scan them in FiloQ.

## Printers

**The printer isn't found**
Same Wi-Fi? Guest networks often isolate devices. Printers in another subnet or VLAN are not found by
the search: enter the IP address.

**No amounts after a print**
P1 and A1 printers need an SD card for the print file. Without it, enter the amounts yourself.

**"Printer rejected the filament"**
"Set filament on the printer" needs the printer's Developer Mode (LAN-only). Turn it on or turn the
option off.

## Notifications and background

**Notifications come late or not at all**
iOS and Android decide when background tasks run. On iPhone, Background App Refresh must be on, and a
FiloQ that was swiped away or Low Power Mode prevents them. On Android, battery optimization can delay
them.

## Contact

info@filoq.de
