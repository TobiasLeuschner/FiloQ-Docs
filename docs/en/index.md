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

1. [Getting started](getting-started.md): install, choose a mode, demo mode
2. [Library on this device and iCloud sync](library-on-device.md)
3. [Connecting a Spoolman server](spoolman.md): address, sign-in, reverse proxy, certificates,
   several servers, offline use

**Everyday use**

4. [Dashboard](dashboard.md)
5. [Spools, filaments and vendors](inventory.md): library, booking usage, weighing, forms,
   search
6. [Adding spools: the create wizard and SpoolmanDB](wizard.md)
7. [Storage locations](locations.md)
8. [Scanning: QR codes and barcodes](scanning.md)
9. [Printing labels](labels.md)
10. [NFC tags](nfc-tags.md)

**Printing**

11. [Bambu Lab printers](printers.md): book finished and cancelled prints, load spools into AMS
    trays
12. [Booking from print files](print-files.md): G-code and 3MF

**Care and stock**

13. [Drying log](drying.md)
14. [Minimum stock and shopping list](restock.md)
15. [Sensors: humidity and temperature](sensors.md): Home Assistant and Node-RED
16. [Notifications](notifications.md)

**Settings and data**

17. [Settings](settings.md)
18. [Extra fields and FiloQ fields](extra-fields.md)
19. [Export and backup](export-backup.md)

**FiloQ Spoolman (server)**

20. [FiloQ Spoolman: the server](server.md): what is different, installation, updates, configuration
21. [Sign-in and users](server-sign-in.md): owner account, permission levels, audit log, locked out
22. [API keys and integrations](server-integrations.md): Moonraker, OctoPrint, Home Assistant,
    scripts, Prometheus
23. [Stocktakes](server-stocktake.md)
24. [Moving from Spoolman](server-migration.md): reuse the database or use the migration assistant

**Reference**

25. [Formats and integration](reference.md): QR formats, NFC tag layout, links, FiloQ fields
26. [Privacy](privacy.md)
27. [FAQ and troubleshooting](faq.md)
28. [Changelog](changelog.md)

## Requirements

| | |
|---|---|
| iOS / iPadOS | 15 or later (iCloud sync: 17 or later) |
| Android | 8.0 (API 26) or later |
| Spoolman (optional) | 0.27.x recommended; older versions work, features they lack are hidden. Or [FiloQ Spoolman](server.md) |
| Bambu Lab printers (optional) | X1, X1 Carbon, X1E, P1P, P1S, A1, A1 mini, in the same local network |
| NFC (optional) | iPhone XS or later for tags that open FiloQ while it is closed; Android with NFC |

Languages: English and German.
