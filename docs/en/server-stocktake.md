# Stocktakes

A stocktake checks that the spools the database lists are where it says, and weigh what it says. It
covers some locations or all of them. It lives on the server, so you can pause it, continue it on
another device and look back on it later. **No spool is changed until you finish it.**

Web client → **Stocktake**. Looking at stocktakes needs the level *read*; counting and finishing need
*edit*; deleting one from the history needs *manage*.

## Locations and reminders

The **Locations** list shows each location with its number of spools, when it was last counted and
when the next stocktake is due.

- **Reminders and defaults → Stocktake every … days**: the interval for all locations. 0 means no
  reminder.
- **Interval** per location overrides it, for example every 30 days for the shelf you use most.
- When a location is due, the dashboard shows a banner with a link to the stocktake.
- **Weight tolerance** (20 g by default): how far a weighed spool may be off before it counts as a
  deviation.

## Starting

**New stocktake** → choose the locations (or **All locations**), optionally a comment such as
"Quarterly check" and a weight tolerance → **Start stocktake**.

The stocktake takes a snapshot of the expected location, remaining weight and value of every spool.
The report stays correct even if spools are changed or deleted afterwards.

To count on paper, **Print checklist** gives a list per location with space for condition and notes.

## Counting

Choose under **I am at** where you are counting. Then record each spool you find:

- type or scan its **spool ID**, its **QR code** or the **UID of its NFC tag** into the field. A USB
  barcode scanner works there too;
- **Scan QR codes** with the camera;
- **Read NFC with this phone** (where the browser supports it), or tap the tag on a paired NFC reader;
- or click **Found** next to a spool in the list.

For every spool you can record:

- **Gross weight**: the spool on the scale, empty spool included. FiloQ Spoolman subtracts the empty
  spool weight. With **Weigh while counting**, the weight field is ready after each spool.
- **New**: found and still sealed. Counts as full, no weighing needed.
- **Condition**: OK, new (sealed), damp, needs drying, damaged, tangled.
- **Note**.

**Undo** takes a count back.

A spool that is not expected at this location is still counted: as **wrong location** if the database
has it elsewhere, as **not expected here** if it is archived or has no location.

The filters (**All**, **Not counted**, **Found**, **Deviations**) and the summary at the top show
what is left.

## Finishing

**Finish stocktake.** Spools that were not counted become **missing**. Then the corrections are
applied, per spool where you chose one, otherwise as set here:

| Option | Default | Does |
|---|---|---|
| **Missing spools** | Leave as is | Leave as is, archive, or clear their location. |
| **Move spools found elsewhere** | on | Sets their location to where they were found, and unarchives archived spools that turned up. |
| **Store weights that differ** | on | For spools weighed outside the tolerance, stores the measured weight as the remaining filament. |

Each item then shows what was changed. A finished stocktake can no longer be changed.

**Cancel stocktake** abandons it without changing any spool; it stays in the history as cancelled.

## Report

Every stocktake has a report: expected and found spools, missing ones, wrong locations, weight
deviations, and the expected and found amount of filament and value.

- **Download CSV**: one row per spool, for a spreadsheet.
- **Print report / PDF**: a print layout, which your browser can save as PDF.

## Known limits

- Renaming a location does not carry its stocktake history over to the new name.
- The previous web client (`SPOOLMAN_LEGACY_CLIENT=TRUE`) has no stocktake view.
