# FiloQ Spoolman: der Server

**FiloQ Spoolman** ist ein selbst gehosteter Server für deinen Filamentbestand. Er ist ein Fork von
[Spoolman](https://github.com/Donkie/Spoolman) im Look der FiloQ-App, mit Anmeldung und ein paar
zusätzlichen Funktionen. Die FiloQ-App funktioniert mit dem originalen Spoolman genauso wie mit FiloQ
Spoolman; für die App brauchst du FiloQ Spoolman nicht.

> FiloQ Spoolman ist ein inoffizieller Fork. Er steht in keiner Verbindung zum Spoolman-Projekt und
> wird dort nicht unterstützt. Melde Probleme damit im
> [FiloQ-Spoolman-Repository](https://github.com/TobiasLeuschner/FiloQ-Spoolman/issues), nicht beim
> Original.

## Was anders ist als bei Spoolman

- **Anmeldung, standardmäßig an.** Konten mit Berechtigungsstufen, API-Schlüssel für Drucker und
  Skripte und ein Audit-Log. Siehe [Anmeldung und Benutzer](server-anmeldung.md).
- **Inventur.** Prüfen, ob jede Spule dort liegt, wo die Datenbank sagt, und so viel wiegt, wie sie
  sagt. Siehe [Inventur](server-inventur.md).
- **Umzugsassistent.** Übernimmt alles aus einem vorhandenen Spoolman, samt IDs. Siehe
  [Von Spoolman umziehen](server-umzug.md).
- **Zusatzfelder für Lagerorte**, wie für Spulen, Filamente und Hersteller.
- **FiloQ-Design** und Verbesserungen für das Handy in der Weboberfläche. Die Schrift liegt auf dem
  Server selbst, die Weboberfläche stellt also keine Anfragen an Google Fonts.

Alles andere funktioniert wie im originalen Spoolman: die REST-API, die Datenbanken (SQLite,
PostgreSQL, MySQL/MariaDB, CockroachDB), die Umgebungsvariablen und die Integrationen. Ist die
Anmeldung an, brauchen Integrationen einen API-Schlüssel; siehe
[API-Schlüssel und Integrationen](server-integrationen.md).

## Lohnt sich das für mich?

- **Nimm das originale Spoolman**, wenn du beim Originalprojekt und seinen Releases bleiben willst und
  dein Netzwerk als Schutz reicht.
- **Nimm FiloQ Spoolman**, wenn mehrere Leute die Instanz nutzen, wenn sie von außerhalb deines
  Heimnetzes erreichbar ist, oder wenn du Inventuren und den FiloQ-Look willst.

Ein späterer Wechsel geht mit dem Umzugsassistenten in beide Richtungen. Dieselbe Datenbank
weiterzuverwenden geht nur in eine Richtung; siehe [Von Spoolman umziehen](server-umzug.md).

## Installation

### Docker Compose

FiloQ Spoolman ersetzt Spoolman direkt: Es nutzt dasselbe Datenverzeichnis, dieselben Ports und
dieselben Umgebungsvariablen.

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

Starte es mit `docker compose up -d` und öffne `http://<host>:7912`.

Das Image gibt es für `amd64`, `arm64` und `armv7`, es läuft also auch auf einem Raspberry Pi.

### Unraid

Such im Apps-Tab (Community Applications) nach **FiloQ Spoolman**. Das Template legt seine Daten in
`/mnt/user/appdata/filoq-spoolman` ab.

### Andere Wege

Alles andere auf der
[Installationsseite des Spoolman-Wikis](https://github.com/Donkie/Spoolman/wiki/Installation) gilt
auch hier, etwa die Installation ohne Docker oder eine externe Datenbank.

### Erster Start

Die Anmeldung ist standardmäßig an. **Wer eine neue Instanz als Erstes öffnet, legt das
Besitzerkonto an.** Öffne die Weboberfläche gleich nach dem ersten Start und leg es an, bevor die
Instanz für andere erreichbar ist. Details:
[Anmeldung und Benutzer](server-anmeldung.md#erster-start-das-besitzerkonto).

## Updates

| Image-Tag | Was du bekommst |
|---|---|
| `latest` | Das neueste Release. Empfohlen. |
| `0.29`, `0` | Das neueste Release innerhalb dieser Minor- oder Major-Version. |
| `0.29.1` | Genau dieses Release. |
| `edge` | Der aktuelle Entwicklungsstand, gebaut aus jeder Änderung. Kann kaputt sein. |

Update mit Docker Compose:

```bash
docker compose pull && docker compose up -d
```

Unraid zeigt ein Update für den Container an, sobald ein neues Release draußen ist. Auch die
Weboberfläche sagt, wenn eine neuere Version verfügbar ist (abschalten mit
`SPOOLMAN_UPDATE_CHECK=FALSE`).

Datenbankmigrationen laufen beim Start von selbst. Eine SQLite-Datenbank sichert Spoolman jede Nacht
(`SPOOLMAN_AUTOMATIC_BACKUP`, standardmäßig an); bei anderen Datenbanken mach vor einem Update ein
Backup.

Die Änderungen jedes Releases stehen auf der
[Releases-Seite](https://github.com/TobiasLeuschner/FiloQ-Spoolman/releases).

## Konfiguration

FiloQ Spoolman versteht alle
[Umgebungsvariablen von Spoolman](https://github.com/Donkie/Spoolman/wiki/Installation), etwa für die
Datenbank, `SPOOLMAN_BASE_PATH` und `SPOOLMAN_CORS_ORIGIN`. Diese sind neu oder verhalten sich anders:

| Variable | Standard | Bedeutung |
|---|---|---|
| `SPOOLMAN_AUTH_ENABLED` | `TRUE` | Anmeldung. `FALSE` schaltet sie ab: Dann kann jeder, der die Instanz erreicht, alles ändern, wie im originalen Spoolman. |
| `SPOOLMAN_SECRET_KEY` | erzeugt | Der geheime Schlüssel der Instanz. Wird beim ersten Start erzeugt und als `secret.key` im Datenverzeichnis gespeichert; normalerweise setzt du ihn nicht. Auch als `SPOOLMAN_SECRET_KEY_FILE`. |
| `SPOOLMAN_TRUSTED_PROXIES` | leer | IP-Adressen oder Netze (CIDR) deiner Reverse Proxys, durch Komma getrennt. Nur von ihnen werden `X-Forwarded-For` und `X-Forwarded-Proto` geglaubt. |
| `SPOOLMAN_COOKIE_SECURE` | `AUTO` | Ob das Sitzungs-Cookie nur über HTTPS geht. `AUTO` entscheidet anhand der Anfrage. `TRUE` nur, wenn dein Proxy HTTPS beendet und kein `X-Forwarded-Proto` mitschickt. |
| `SPOOLMAN_ALLOWED_HOSTS` | leer | Hostnamen, unter denen die Instanz erreichbar sein darf, durch Komma getrennt, `*.` für Subdomains. Schützt vor DNS-Rebinding. IP-Adressen, Namen ohne Punkt und `.local` sind immer erlaubt. |
| `SPOOLMAN_METRICS_PUBLIC` | `FALSE` | Bei aktiver Anmeldung braucht `/metrics` einen API-Schlüssel. `TRUE` macht es öffentlich. |
| `SPOOLMAN_METRICS_TOKEN` | leer | Ein fester Token, der `/metrics` ebenfalls öffnet. Auch als `SPOOLMAN_METRICS_TOKEN_FILE`. |
| `SPOOLMAN_LEGACY_CLIENT` | `FALSE` | `TRUE` liefert die vorherige Weboberfläche aus. Beide sprechen dieselbe API, deine Daten bleiben unberührt. |
| `SPOOLMAN_UPDATE_CHECK` | `TRUE` | Ob die Weboberfläche nach neuen Releases sucht. |

### Hinter einem Reverse Proxy

- Trag die Adresse des Proxys in `SPOOLMAN_TRUSTED_PROXIES` ein, zum Beispiel `172.18.0.0/16` für ein
  Docker-Netz. Sonst sehen das Audit-Log und die Bremse für Anmeldeversuche nur die Adresse des
  Proxys.
- Beendet der Proxy HTTPS, lass ihn `X-Forwarded-Proto: https` mitschicken.
- Hat die Instanz eine öffentliche Domain, trag sie in `SPOOLMAN_ALLOWED_HOSTS` ein.
- Ein Proxy mit eigener Anmeldung (Basic Auth, Cloudflare Access) vor der Anmeldung von FiloQ
  Spoolman funktioniert im Browser, aber nicht mit der FiloQ-App; siehe
  [Spoolman-Server verbinden](spoolman.md#anmeldung-bei-filoq-spoolman).

## Kommandozeile

Zur Verwaltung ohne Weboberfläche, etwa wenn sich niemand mehr anmelden kann:

```bash
docker exec -it <container> python -m spoolman.cli auth status
docker exec -it <container> python -m spoolman.cli user list
docker exec -it <container> python -m spoolman.cli user reset-password <name>
```

Alle Befehle: [Anmeldung und Benutzer](server-anmeldung.md#ausgesperrt).
