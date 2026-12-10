# FiloQ Spoolman: the server

**FiloQ Spoolman** is a self-hosted server for your filament inventory. It is a fork of
[Spoolman](https://github.com/Donkie/Spoolman) with the look of the FiloQ app, sign-in and a few
extra features. The FiloQ app works with original Spoolman as well as with FiloQ Spoolman; you do not
need FiloQ Spoolman to use the app.

> FiloQ Spoolman is an unofficial fork. It is not affiliated with or supported by the Spoolman
> project. Report problems with it in the
> [FiloQ Spoolman repository](https://github.com/TobiasLeuschner/FiloQ-Spoolman/issues), not
> upstream.

## What is different from Spoolman

- **Sign-in, on by default.** Accounts with permission levels, API keys for printers and scripts,
  and an audit log. See [Sign-in and users](server-sign-in.md).
- **Stocktakes.** Check that every spool is where the database says, and weighs what it says. See
  [Stocktakes](server-stocktake.md).
- **Migration assistant.** Copies everything from an existing Spoolman, IDs included. See
  [Moving from Spoolman](server-migration.md).
- **Extra fields for locations**, like for spools, filaments and vendors.
- **FiloQ design** and mobile fixes in the web client. The font is self-hosted, so the web client
  makes no requests to Google Fonts.

Everything else works like upstream Spoolman: the REST API, the databases (SQLite, PostgreSQL,
MySQL/MariaDB, CockroachDB), the environment variables and the integrations. With sign-in switched on,
integrations need an API key; see [API keys and integrations](server-integrations.md).

## Should I use it?

- **Use original Spoolman** if you want the upstream project and its release cycle, and your network
  is the only protection you need.
- **Use FiloQ Spoolman** if several people use the instance, if it is reachable from outside your home
  network, or if you want stocktakes and the FiloQ look.

Switching later is possible in both directions with the migration assistant. Reusing the same
database only works one way; see [Moving from Spoolman](server-migration.md).

## Installation

### Docker Compose

FiloQ Spoolman is a drop-in replacement: it uses the same data directory, ports and environment
variables as Spoolman.

```yaml
services:
  spoolman:
    image: ghcr.io/tobiasleuschner/filoq-spoolman:latest
    restart: unless-stopped
    volumes:
      - ./data:/home/app/.local/share/spoolman
    ports:
      - "7912:8000"
    environment:
      - TZ=Europe/Berlin
```

Start it with `docker compose up -d` and open `http://<host>:7912`.

The image is built for `amd64`, `arm64` and `armv7`, so it also runs on a Raspberry Pi.

### Unraid

Search for **FiloQ Spoolman** in the Apps tab (Community Applications). The template keeps its data in
`/mnt/user/appdata/filoq-spoolman`.

### Other ways

Everything else on the
[installation page of the Spoolman wiki](https://github.com/Donkie/Spoolman/wiki/Installation)
applies, including installing without Docker and using an external database.

### First start

Sign-in is on by default. **The first person who opens a new instance creates the owner account.**
Open the web client right after the first start and create it before you make the instance reachable
for others. Details: [Sign-in and users](server-sign-in.md#first-start-the-owner-account).

## Updates

| Image tag | What you get |
|---|---|
| `latest` | The newest release. Recommended. |
| `0.29`, `0` | The newest release within this minor or major version. |
| `0.29.1` | Exactly this release. |
| `edge` | The current state of development, built from every change. Can break. |

To update with Docker Compose:

```bash
docker compose pull && docker compose up -d
```

Unraid shows an update for the container when a new release is out. The web client also says when a
newer version is available (switch this off with `SPOOLMAN_UPDATE_CHECK=FALSE`).

Database migrations run by themselves on start. Spoolman makes a backup of an SQLite database every
night (`SPOOLMAN_AUTOMATIC_BACKUP`, on by default); for other databases, back up before an update.

The release notes are on the
[releases page](https://github.com/TobiasLeuschner/FiloQ-Spoolman/releases).

## Configuration

FiloQ Spoolman understands all of
[Spoolman's environment variables](https://github.com/Donkie/Spoolman/wiki/Installation), for example
for the database, `SPOOLMAN_BASE_PATH` and `SPOOLMAN_CORS_ORIGIN`. These are new or behave
differently:

| Variable | Default | Meaning |
|---|---|---|
| `SPOOLMAN_AUTH_ENABLED` | `TRUE` | Sign-in. `FALSE` switches it off: then everyone who can reach the instance can change everything, as in upstream Spoolman. |
| `SPOOLMAN_SECRET_KEY` | generated | The instance's secret key. Generated on first start and stored as `secret.key` in the data directory, so you normally leave it unset. Also as `SPOOLMAN_SECRET_KEY_FILE`. |
| `SPOOLMAN_TRUSTED_PROXIES` | empty | IP addresses or networks (CIDR) of your reverse proxies, comma-separated. Only from these are `X-Forwarded-For` and `X-Forwarded-Proto` believed. |
| `SPOOLMAN_COOKIE_SECURE` | `AUTO` | Whether the session cookie is HTTPS-only. `AUTO` decides from the request. Set `TRUE` only if your proxy terminates HTTPS and does not send `X-Forwarded-Proto`. |
| `SPOOLMAN_ALLOWED_HOSTS` | empty | Host names the instance may be addressed by, comma-separated, `*.` for subdomains. Protects against DNS rebinding. IP addresses, single-label names and `.local` are always allowed. |
| `SPOOLMAN_METRICS_PUBLIC` | `FALSE` | With sign-in on, `/metrics` needs an API key. `TRUE` makes it public. |
| `SPOOLMAN_METRICS_TOKEN` | empty | A fixed token that also opens `/metrics`. Also as `SPOOLMAN_METRICS_TOKEN_FILE`. |
| `SPOOLMAN_LEGACY_CLIENT` | `FALSE` | `TRUE` serves the previous web client. Both talk to the same API, your data is not affected. |
| `SPOOLMAN_UPDATE_CHECK` | `TRUE` | Whether the web client checks for new releases. |

### Behind a reverse proxy

- Enter the proxy's address in `SPOOLMAN_TRUSTED_PROXIES`, for example `172.18.0.0/16` for a Docker
  network. Otherwise the audit log and the login throttling see only the proxy's address.
- If the proxy terminates HTTPS, let it send `X-Forwarded-Proto: https`.
- If the instance has a public domain, put it in `SPOOLMAN_ALLOWED_HOSTS`.
- A proxy with its own sign-in (Basic Auth, Cloudflare Access) in front of FiloQ Spoolman's sign-in
  works in the browser, but not for the FiloQ app; see
  [Connecting a Spoolman server](spoolman.md#filoq-spoolman-sign-in).

## Command line

For administration without the web client, for example when nobody can sign in:

```bash
docker exec -it <container> python -m spoolman.cli auth status
docker exec -it <container> python -m spoolman.cli user list
docker exec -it <container> python -m spoolman.cli user reset-password <name>
```

All commands: [Sign-in and users](server-sign-in.md#locked-out).
