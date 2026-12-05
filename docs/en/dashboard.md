# Dashboard

The dashboard shows your inventory at a glance. Pull down to refresh.

## Figures

| Figure | Meaning |
|---|---|
| **Active spools** | Spools that are not archived |
| **Total remaining** | Remaining filament of all active spools |
| **Inventory value** | Remaining weight × price per gram, summed up |

## Overview

Groups by **location**, **material** or **vendor**, each with the number of spools and the remaining
weight. Tap a group to see its spools.

## Lists

| Section | Shown when | Content |
|---|---|---|
| **Prints to book** | a [printer](printers.md) reported an ended print | Prints with preview picture; tap to book |
| **Almost empty** | always | The emptiest spools below the threshold (default 100 g, see [Settings](settings.md)) |
| **Recently used** | always | Spools used last |
| **Drying recommended** | a spool is due | See [Drying log](drying.md) |
| **Reorder** | a filament has a minimum stock | Filaments below it, see [Minimum stock](restock.md) |
| **Humidity too high** | a [sensor](sensors.md) is above its limit | Locations and spools above the humidity limit |

With a Spoolman server, a banner says when a new Spoolman version is available for your server.
