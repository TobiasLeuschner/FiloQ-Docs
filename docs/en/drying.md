# Drying log

Many filaments absorb moisture and print better after drying. FiloQ records when a spool was dried and
reminds you when it is due again.

## Record a drying

Spool details → **Drying**:

- **Dried now** records today.
- **Choose date** corrects the date.

The date is stored in the FiloQ field `filoq_last_dried` on the spool, so the Spoolman web interface
and your other devices see it.

## Reminder

Settings → **Drying reminder**: an interval in weeks for each material. 0 means off.

Defaults: on only for moisture-sensitive materials.

| Material | Default |
|---|---|
| PA | every 4 weeks |
| PVA | every 4 weeks |
| PETG | every 8 weeks |
| TPU | every 8 weeks |
| PC | every 8 weeks |
| PLA, ABS, ASA | off |

Every value can be changed, and the reminder can be switched off. FiloQ suggests no temperatures or
times: follow the filament maker's instructions.

**When is a spool due?** Last drying (or, if never dried, first use) + interval. Only active spools
that are not empty count.

**Which material counts?** The material name, ignoring case and dashes, plus number variants: "PA"
also covers PA6, PA12 and PA-CF; "PETG" covers PETG-CF. "Nylon" and "PAHT" count as PA. "PCTG" is not
PC.

Due spools appear on the dashboard under **Drying recommended** and, if turned on, as a
[notification](notifications.md). With the library on this device and iCloud, the intervals are
the same on all your devices.
