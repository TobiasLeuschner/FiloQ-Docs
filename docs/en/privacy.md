# Privacy

Short version: **FiloQ collects nothing.** There are no analytics, no tracking, no ads and no
third-party SDKs that collect data. FiloQ has no servers of its own and needs no account.

The full privacy policy (English and German) is at [filoq.de/datenschutz](https://www.filoq.de/datenschutz).

## Where your data is

| Data | Where |
|---|---|
| Spools, filaments, vendors (without Spoolman) | In the app on your device; with iCloud sync also in your **private** iCloud database |
| Spools, filaments, vendors (with Spoolman) | On your Spoolman server; a read cache on your device |
| Reverse proxy credentials, certificate pins | Encrypted in the iOS keychain / Android Keystore, only on the device |
| Printer access codes | Encrypted in the keychain / Keystore; on iOS also through iCloud Keychain (end-to-end encrypted, if it is on) |
| Home Assistant tokens, HTTP headers of sensors | Encrypted on the device, never synced |
| Print files you open | Read on the device, never uploaded; FiloQ keeps a fingerprint and the date to warn about double bookings |
| Camera images and NFC tag data | Used only while scanning, not stored (except a tag ID you link) |

## Who FiloQ talks to

Only the addresses you set up:

- your Spoolman servers
- your sensor sources (Home Assistant, Node-RED, …)
- your Bambu Lab printers in the local network. When you add a printer, FiloQ searches your local
  network; the results are only shown to you.
- Apple iCloud, if you turn on iCloud sync
- donkie.github.io (GitHub Pages), to download SpoolmanDB when you search it without a Spoolman server.
  GitHub receives your IP address, as with any web request.

FiloQ sends nothing to a printer unless you turn on "Set filament on the printer".

Contact: info@filoq.de
