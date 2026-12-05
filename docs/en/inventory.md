# Spools, filaments and vendors

FiloQ uses Spoolman's data model:

- A **vendor** makes filaments (for example "Bambu Lab").
- A **filament** is a product: material, colour, diameter, density, net weight, price, temperatures
  (for example "PLA Basic Black").
- A **spool** is a physical spool of a filament. It has a remaining weight, a location, a lot number
  and its own price.

## Library

The **Library** tab has three lists: **Spools**, **Filaments** and **Vendors**.

- **Filter by name** at the top, and more filters for spools: material, vendor, location, extra
  fields, and "Show archived spools".
- **Sort** by name, vendor, material, remaining weight, last used, added, location or ID, ascending or
  descending. The default is set in [Settings](settings.md).
- **Swipe** a spool to change its location, archive it or duplicate it.
- **Select** several spools to print labels for them or move them together.
- On tablets the list and the details sit side by side.

## Spool details

The detail page shows the remaining weight ("… of …"), used weight, remaining and used length,
location, lot number, price, price per gram, remaining value, first and last used, and when it was
added. Below that are the filament, extra fields, [drying](drying.md), [climate](sensors.md) and
[NFC tags](nfc-tags.md).

Actions:

| Action | |
|---|---|
| **Book usage** | See below |
| **Weigh** | See below |
| **Change location** | Choose, type or scan a location ([Locations](locations.md)) |
| **Load onto printer** | Only with a [printer](printers.md) set up |
| **QR code** | Spoolman-compatible label code ([Scanning](scanning.md)) |
| **Print labels** | [Labels](labels.md) |
| **Book from print file** | [Print files](print-files.md), with this spool already assigned |
| **Duplicate** | Creates a new spool with the same data |
| **Archive / Reactivate** | Archived spools are hidden from most lists and figures |
| **Delete spool** | Cannot be undone |

### Book usage

Enter the amount in **grams** or **meters**, or use one of the quick values. FiloQ shows the remaining
weight afterwards. **Negative values** correct a previous booking.

Without a connection to the Spoolman server, the booking is queued and sent later (see
[Offline](spoolman.md#offline)).

### Weigh

Put the spool on a scale and enter the **current gross weight** (spool + filament). FiloQ subtracts
the empty spool weight and stores the net remaining weight.

The empty spool weight comes from the spool, otherwise from the filament, otherwise from the vendor.
FiloQ shows which one it used. If none is known, Spoolman would count the full gross weight as
filament, and FiloQ warns you. A spool can only be weighed if its net weight is known (on the spool
or on the filament).

## Forms

**Spool:** filament, remaining weight (empty = full spool), initial net weight (default: the
filament's), empty spool weight (default: filament or vendor), price (default: the filament's),
location, lot number, comment and extra fields. **Number of spools** creates several identical spools
at once. A new location is created when you type a name that doesn't exist yet.

**Filament:** name, vendor, material (with suggestions), colour, price for a full spool, density,
diameter, net weight, empty spool weight, extruder and bed temperature, article number (EAN; can be
scanned with the camera), comment and extra fields. When the FiloQ fields are set up, it also shows
[minimum stock and shop link](restock.md) and, if you use it, the
[Bambu filament profile](printers.md#set-filament-on-the-printer). **Fill from SpoolmanDB** takes the
data from the community database.

- **Colours:** a colour picker or a hex value. **Multicolor** filaments have several colours, arranged
  **coaxial** or **longitudinal**. FiloQ names colours in words ("dark blue") for screen readers and
  for search.

**Vendor:** name (max. 64 characters), empty spool weight, comment and extra fields. When you delete a
vendor, its filaments keep existing without a vendor.

Errors the server reports are shown at the field they belong to.

## Search

The **Search** tab searches spools, filaments and vendors at once:

- by name, material or vendor
- by ID: `#42`
- by **colour**, in words or as hex: "red", "dark blue", `#ff0000`. Similar colours count as a
  match.

Matches are highlighted, and each result says where it matched. Archived spools are left out unless
you turn on **Include archived**. On Spoolman versions without global search, FiloQ uses a simpler
search and says so.
