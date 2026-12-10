# API-Schlüssel und Integrationen

Moonraker, OctoPrint, Home Assistant und deine eigenen Skripte können kein Passwort eintippen. Ist die
Anmeldung an, nutzen sie stattdessen einen **API-Schlüssel**.

## Schlüssel anlegen

Konto → **API-Schlüssel** → **Neuer API-Schlüssel**.

- **Name**: wofür der Schlüssel ist, zum Beispiel „Voron in der Garage“. Er erscheint in der Liste und
  im Audit-Log.
- **Berechtigungsstufe**: *Lesen*, *Bearbeiten* oder *Verwalten*, höchstens deine eigene. Für einen
  Drucker reicht *Bearbeiten*.
- **Läuft ab**: nie, oder nach einer Anzahl Tage.

Der vollständige Schlüssel (`spoolman_…`) wird **nur einmal** angezeigt. Kopier ihn sofort, später
lässt er sich nicht mehr abrufen.

Die Liste zeigt, wann jeder Schlüssel erstellt und zuletzt verwendet wurde. **Widerrufen** stoppt
einen Schlüssel sofort und lässt ihn in der Liste stehen; **Löschen** entfernt ihn.

Ein Schlüssel hat nie mehr Rechte als sein Besitzer: Senkst du die Stufe eines Benutzers, sind seine
Schlüssel auf die neue Stufe begrenzt. Wird der Benutzer deaktiviert oder gelöscht, funktionieren
seine Schlüssel nicht mehr.

> Gib jeder Integration einen eigenen Schlüssel. Dann kannst du einen widerrufen, ohne die anderen
> anzufassen, und „Zuletzt verwendet“ zeigt dir, welcher noch aktiv ist.

## Den Schlüssel mitschicken

Ein Client kann den Schlüssel auf drei Arten mitschicken:

| Art | Beispiel |
|---|---|
| Header `X-Api-Key` | `X-Api-Key: spoolman_xxxx.yyyy` |
| Bearer-Token | `Authorization: Bearer spoolman_xxxx.yyyy` |
| Passwort der Basic-Authentifizierung | `http://user:spoolman_xxxx.yyyy@192.168.1.10:7912` |

Die dritte Art ist für Integrationen, die nur eine Server-Adresse annehmen. Der Benutzername wird
ignoriert; eine Adresse nur mit dem Schlüssel (`http://spoolman_xxxx.yyyy@host:7912`) geht auch.
Verfügbar ab FiloQ Spoolman 0.29.1.

Eine Integration, die nichts davon kann, wird mit `401` abgewiesen. Für sie musst du die Anmeldung
abschalten.

## Moonraker (Klipper)

Moonrakers Abschnitt `[spoolman]` hat kein Feld für einen Schlüssel, deshalb kommt der Schlüssel in
die Adresse. Das gilt auch für Drucker mit Klipper-Firmware wie den Snapmaker U1.

1. Leg einen Schlüssel mit der Stufe **Bearbeiten** an und benenne ihn nach dem Drucker.
2. Trag ihn in `moonraker.conf` ein, in Fluidd oder Mainsail unter den Konfigurationsdateien:

   ```ini
   [spoolman]
   server: http://moonraker:spoolman_xxxx.yyyy@192.168.1.10:7912
   ```

3. Starte Moonraker neu.

Moonraker bucht dann den Verbrauch jedes Drucks auf die aktive Spule, wie beim originalen Spoolman.

> Moonraker schreibt diese Adresse samt Schlüssel in sein Log, und jeder, der Fluidd oder Mainsail
> öffnen kann, kann die Konfiguration lesen. Deshalb sollte der Schlüssel die Stufe *Bearbeiten*
> haben und nur für Moonraker sein.

## OctoPrint, Home Assistant und andere Integrationen

- Hat die Integration ein Feld für einen API-Schlüssel oder für zusätzliche Header, schick den
  Schlüssel als `X-Api-Key` oder als Bearer-Token.
- Nimmt sie nur eine Server-Adresse, kommt der Schlüssel wie oben in die Adresse.
- Eine Integration, die nur liest (ein Dashboard, ein Sensor), braucht nur die Stufe *Lesen*.

## Skripte

```bash
curl -H "X-Api-Key: spoolman_xxxx.yyyy" http://192.168.1.10:7912/api/v1/spool
```

Die API ist dieselbe wie beim originalen Spoolman; die
[API-Dokumentation](https://tobiasleuschner.github.io/FiloQ-Spoolman/) listet alle Endpunkte. Lesen
braucht *Lesen*, vorhandene Einträge ändern *Bearbeiten*, Anlegen und Löschen *Verwalten*.

Der Websocket für Live-Updates nimmt dieselben Header an.

## Prometheus

Mit `SPOOLMAN_METRICS_ENABLED=TRUE` liefert FiloQ Spoolman Metriken unter `/metrics`. Ist die
Anmeldung an, brauchen sie eins davon:

- einen API-Schlüssel mit mindestens *Lesen*, auf eine der drei Arten oben;
- den Token aus `SPOOLMAN_METRICS_TOKEN`;
- oder `SPOOLMAN_METRICS_PUBLIC=TRUE`, womit `/metrics` öffentlich ist.

```yaml
scrape_configs:
  - job_name: spoolman
    authorization:
      credentials: spoolman_xxxx.yyyy
    static_configs:
      - targets: ["192.168.1.10:7912"]
```

## Die FiloQ-App

Die App braucht keinen API-Schlüssel von dir. Wähl **Spoolman-Konto** als Authentifizierung und meld
dich einmal mit Benutzername und Passwort an; die App legt sich einen eigenen Schlüssel an und
speichert nur diesen. Siehe
[Spoolman-Server verbinden](spoolman.md#anmeldung-bei-filoq-spoolman).
