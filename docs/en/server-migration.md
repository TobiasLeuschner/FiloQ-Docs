# Moving from Spoolman

There are two ways to move from an existing Spoolman to FiloQ Spoolman.

| | Reuse the database | Migration assistant |
|---|---|---|
| Old instance | is replaced | stays as it is |
| Way back to original Spoolman | no | yes, the old instance still runs |
| Other host or database | no | yes |
| IDs, QR labels, active spool in Moonraker | stay valid | stay valid |

## Reuse the data directory or database

Point FiloQ Spoolman at the same `data` volume or the same database, for example by replacing only the
image in your `docker-compose.yml`:

```yaml
    image: ghcr.io/tobiasleuschner/filoq-spoolman:latest
```

On start, its migrations add the tables for sign-in, NFC tags and stocktakes.

> **There is no way back.** Original Spoolman will not start on that database afterwards. Make a
> backup first: copy the `data` directory, or dump the database.

After the start, create the owner account (sign-in is on by default) and give your integrations
[API keys](server-integrations.md).

## Migration assistant

The assistant copies everything from a running Spoolman into a fresh FiloQ Spoolman, over the
network. The old instance is not changed.

1. Start FiloQ Spoolman with an **empty** database and create the owner account.
2. Open Settings → **Move from another instance**. An empty library also links to it ("Coming from
   Spoolman? Migrate your data").
3. Enter the **address of the old instance**, as this server reaches it, for example
   `http://192.168.1.10:7912`. Inside Docker, `localhost` is the container itself, so use the host's
   IP address or the service name.
4. If the old instance requires sign-in (another FiloQ Spoolman), tick **The old instance requires
   sign-in?** and enter an API key of it with at least the level *read*.
5. **Check source** shows the Spoolman version and what would be migrated.
6. **Migrate now.**

### What is copied

- Vendors, filaments and spools, archived ones too, **with their IDs**. Printed QR labels and the
  active spool in Moonraker stay valid.
- Extra fields and their values.
- Settings, such as the currency.
- From another FiloQ Spoolman also: NFC tags and extra fields on locations.

Not copied: the base URL for labels, stocktakes, the users and API keys, and the sign-in settings. Create users and
keys anew on the new instance.

### Requirements

- The new instance must have no vendors, filaments or spools yet. If something was created in the
  meantime, nothing is migrated.
- Only administrators can run the assistant.
- If the import fails, nothing is changed.

## Afterwards

- Point your integrations (Moonraker, OctoPrint, Home Assistant) at the new instance and give each of
  them an API key; see [API keys and integrations](server-integrations.md).
- In the FiloQ app, add the new instance with **Spoolman account** as the authentication; see
  [Connecting a Spoolman server](spoolman.md#filoq-spoolman-sign-in). Remove the old instance once you
  no longer need it.
