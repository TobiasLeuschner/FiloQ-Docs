# API keys and integrations

Moonraker, OctoPrint, Home Assistant and your own scripts cannot type a password. With sign-in on,
they use an **API key** instead.

## Creating a key

Account → **API keys** → **New API key**.

- **Name**: what the key is for, for example "Voron in the garage". It shows up in the list and in the
  audit log.
- **Permission level**: *read*, *edit* or *manage*, at most your own. For a printer, *edit* is enough.
- **Expires**: never, or after a number of days.

The complete key (`spoolman_…`) is shown **only once**. Copy it right away; it cannot be retrieved
again.

The list shows when each key was created and last used. **Revoke** stops a key at once and keeps it in
the list; **Delete** removes it.

A key never has more rights than its owner: if you lower a user's level, their keys are limited to the
new level. If the user is disabled or deleted, their keys stop working.

> Give every integration a key of its own. Then you can revoke one without touching the others, and
> "last used" tells you which one is still active.

## Presenting the key

A client can send the key in three ways:

| Way | Example |
|---|---|
| Header `X-Api-Key` | `X-Api-Key: spoolman_xxxx.yyyy` |
| Bearer token | `Authorization: Bearer spoolman_xxxx.yyyy` |
| Password of basic authentication | `http://user:spoolman_xxxx.yyyy@192.168.1.10:7912` |

The third way is for integrations that take nothing but a server URL. The user name is ignored; a URL
with only the key in it (`http://spoolman_xxxx.yyyy@host:7912`) works too. Available from FiloQ
Spoolman 0.29.1.

An integration that can do none of these will be refused with `401`. For that one, switch sign-in off.

## Moonraker (Klipper)

Moonraker's `[spoolman]` section has no field for a key, so the key goes into the URL. This also
applies to printers with Klipper firmware such as the Snapmaker U1.

1. Create a key with the level **edit**, named after the printer.
2. Put it into `moonraker.conf`, in Fluidd or Mainsail under the configuration files:

   ```ini
   [spoolman]
   server: http://moonraker:spoolman_xxxx.yyyy@192.168.1.10:7912
   ```

3. Restart Moonraker.

Moonraker then books the filament each print uses on the active spool, as with upstream Spoolman.

> Moonraker writes this URL, key included, to its log, and anyone who can open Fluidd or Mainsail can
> read the configuration. That is why the key should have the level *edit* and be Moonraker's own.

## OctoPrint, Home Assistant and other integrations

- If the integration has a field for an API key or for extra headers, send the key as `X-Api-Key` or
  as a bearer token.
- If it takes only a server URL, put the key into the URL as above.
- An integration that only reads (a dashboard, a sensor) needs only the level *read*.

## Scripts

```bash
curl -H "X-Api-Key: spoolman_xxxx.yyyy" http://192.168.1.10:7912/api/v1/spool
```

The API is the same as upstream Spoolman's; the
[API documentation](https://tobiasleuschner.github.io/FiloQ-Spoolman/) lists every endpoint. Reading
needs *read*, changing existing records *edit*, creating and deleting *manage*.

The websocket for live updates accepts the same headers.

## Prometheus

With `SPOOLMAN_METRICS_ENABLED=TRUE`, FiloQ Spoolman serves metrics at `/metrics`. With sign-in on,
these need one of the following:

- an API key with at least *read*, in any of the three ways above;
- the token from `SPOOLMAN_METRICS_TOKEN`;
- or `SPOOLMAN_METRICS_PUBLIC=TRUE`, which makes `/metrics` public.

```yaml
scrape_configs:
  - job_name: spoolman
    authorization:
      credentials: spoolman_xxxx.yyyy
    static_configs:
      - targets: ["192.168.1.10:7912"]
```

## The FiloQ app

The app needs no API key from you. Choose **Spoolman account** as the authentication and sign in with
your username and password once; the app creates its own key and keeps only that. See
[Connecting a Spoolman server](spoolman.md#filoq-spoolman-sign-in).
