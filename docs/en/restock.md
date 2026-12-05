# Minimum stock and shopping list

Set a minimum stock for the filaments you always want to have, and FiloQ tells you when to reorder.

## Set up

Filament form or details: **Minimum stock** (in grams) and **Shop link**. The filament details show
the current stock, and **Open shop** opens the link.

Both values are stored in FiloQ fields (`filoq_min_stock`, `filoq_shop_url`), so the Spoolman web
interface, your other devices and iCloud sync share them. On a Spoolman server FiloQ creates the
fields only after asking you (Settings → **FiloQ fields**, or the filament details).

**Stock** = the remaining weight of all spools of the filament that are not archived. A filament
without spools counts as 0 g.

## Shopping list

Every filament below its minimum stock, largest shortfall first, with "… missing" and "… of …".
**Share list** sends it as text, for example to a messenger or a notes app.

The dashboard shows a **Reorder** section as soon as a filament has a minimum stock. A
[notification](notifications.md) tells you when a filament drops below it.
