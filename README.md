# FiloQ documentation

FiloQ is a filament inventory for 3D printing on iPhone, iPad and Android. It works in two ways:

- **On this device**: no server and no account. Your spools live in the app, and iPhone and iPad sync
  them through your private iCloud.
- **With Spoolman**: FiloQ is a mobile client for your self-hosted
  [Spoolman](https://github.com/Donkie/Spoolman) server.

Both modes have the same features. FiloQ has no servers of its own, no tracking and no ads.

> FiloQ is an unofficial client and is not affiliated with the Spoolman project.

Website: [filoq.de](https://www.filoq.de) · Contact: info@filoq.de

## Contents

**Getting started**

1. [Getting started](docs/getting-started.md): install, choose a mode, demo mode
2. [Library on this device and iCloud sync](docs/library-on-device.md)
3. [Connecting a Spoolman server](docs/spoolman.md): address, reverse proxy, certificates, several
   servers, offline use

**Everyday use**

4. [Dashboard](docs/dashboard.md)
5. [Spools, filaments and vendors](docs/inventory.md): library, booking usage, weighing, forms,
   search
6. [Adding spools: the create wizard and SpoolmanDB](docs/wizard.md)
7. [Storage locations](docs/locations.md)
8. [Scanning: QR codes and barcodes](docs/scanning.md)
9. [Printing labels](docs/labels.md)
10. [NFC tags](docs/nfc-tags.md)

**Printing**

11. [Bambu Lab printers](docs/printers.md): book finished and cancelled prints, load spools into AMS
    trays
12. [Booking from print files](docs/print-files.md): G-code and 3MF

**Care and stock**

13. [Drying log](docs/drying.md)
14. [Minimum stock and shopping list](docs/restock.md)
15. [Sensors: humidity and temperature](docs/sensors.md): Home Assistant and Node-RED
16. [Notifications](docs/notifications.md)

**Settings and data**

17. [Settings](docs/settings.md)
18. [Extra fields and FiloQ fields](docs/extra-fields.md)
19. [Export and backup](docs/export-backup.md)

**Reference**

20. [Formats and integration](docs/reference.md): QR formats, NFC tag layout, links, FiloQ fields
21. [Privacy](docs/privacy.md)
22. [FAQ and troubleshooting](docs/faq.md)
23. [Changelog](CHANGELOG.md)

## Requirements

| | |
|---|---|
| iOS / iPadOS | 15 or later (iCloud sync: 17 or later) |
| Android | 8.0 (API 26) or later |
| Spoolman (optional) | 0.27.x recommended; older versions work, features they lack are hidden |
| Bambu Lab printers (optional) | X1, X1 Carbon, X1E, P1P, P1S, A1, A1 mini, in the same local network |
| NFC (optional) | iPhone XS or later for tags that open FiloQ while it is closed; Android with NFC |

Languages: English and German.
