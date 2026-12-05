# Adding spools: the create wizard and SpoolmanDB

The **+** button in the library opens the create wizard. It creates the spool, and if needed its
filament and vendor, in one flow.

## Step 1: Filament

Choose where the filament comes from:

| Source | |
|---|---|
| **My filaments** | A filament you already have |
| **SpoolmanDB** | Search the community database, for example "PLA black", a brand or a colour. All properties are filled in. Filaments you already imported are marked, so you don't create duplicates. |
| **New filament** | Enter everything yourself |
| **Scan barcode** | Scan the EAN/UPC on the packaging. A known article number finds the filament; otherwise the number is filled into the new filament. |

[SpoolmanDB](https://github.com/Donkie/SpoolmanDB) is a public, community-maintained database of
filaments. With a Spoolman server, FiloQ uses the server's copy. Without one, FiloQ downloads it from
donkie.github.io.

## Step 2: Vendor

FiloQ matches the vendor automatically: it uses an existing vendor with the same name, or creates a
new one. **Use another vendor** changes the choice.

## Step 3: Spool

Remaining weight, location, price, lot number and the **number of spools**: several identical spools
are created at once.

## Step 4: NFC tag (optional)

- **Create and write tag:** creates the spool and writes an [NFC tag](nfc-tags.md) for it right away.
  With several spools, only the first one gets the tag.
- **Only read and link a tag:** links an existing tag without writing it.
- **Skip**

After creating several spools, FiloQ offers to [print labels](labels.md) for them.

## Spools from a foreign tag

When you scan an NFC tag that FiloQ doesn't know and the tag carries OpenSpool data (material, colour,
brand, temperature), **Create spool from tag data** opens the wizard prefilled. It offers your
existing filaments of that brand and material, or a new filament with the tag's data.
