# Booking from print files

FiloQ reads the filament usage from a sliced G-code or 3MF file and books it on the matching spools.
The file is read only on your device and never uploaded.

## Open a file

- More → **Book from print file** → **Choose file**
- "Open with" or share a file to FiloQ from another app (Files, the slicer, a file manager)
- From the library's spool tab or the scanner
- From a spool's menu: that spool is then assigned to the matching slot

## Supported files

| Slicer / format | |
|---|---|
| PrusaSlicer, SuperSlicer | G-code |
| OrcaSlicer, Bambu Studio | G-code and sliced `.gcode.3mf`, also with several plates |
| Cura | G-code (length only) |
| Simplify3D | G-code |
| Binary G-code (`.bgcode`) | recognised, not readable yet: export plain G-code or book manually |
| Unsliced 3MF projects | recognised, contain no usage: book manually |

Large files are read only at the start and end, so opening them is fast.

## Book

1. With several plates, choose the plate.
2. Each slot shows its amount and **Spool for this slot**. FiloQ suggests a spool by material and
   colour; **Change spool** or **Assign spool** picks another one. Slots can be left out.
3. **Printed: … %** reduces all amounts for a cancelled print. Each amount can also be edited.
4. **Book.**

- A file that was already booked shows a warning with the date.
- If one slot fails, the slots already booked stay booked; **Book remaining** retries only the rest.
- The booking appears in the [print history](printers.md#print-history).

**Double bookings:** if Klipper/Moonraker or OctoPrint already report usage to your Spoolman server,
the print would be booked twice. FiloQ reminds you of this.
