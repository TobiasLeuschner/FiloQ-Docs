# Sensoren: Luftfeuchtigkeit und Temperatur

FiloQ kann Luftfeuchtigkeit und Temperatur aus Home Assistant oder einem beliebigen HTTP-Endpunkt
(Node-RED, ESPHome, …) lesen und die Werte an deinen Spulen speichern. Einstellungen → **Sensoren**.

## Was FiloQ speichert

Drei FiloQ-Felder an **Spulen** (auf einem Spoolman-Server nach deiner Bestätigung angelegt):

| Schlüssel | Typ | Einheit |
|---|---|---|
| `filoq_humidity` | Kommazahl | % |
| `filoq_temperature` | Kommazahl | °C |
| `filoq_climate_at` | Datum/Zeit | Zeitpunkt der Messung |

Ein Sensor, der einem **Lagerort** zugeordnet ist, schreibt in jede aktive (nicht archivierte) Spule
dort. Der Name des Lagerorts muss genau passen (Groß-/Kleinschreibung zählt). Ein Sensor an einer
**einzelnen Spule**, etwa in ihrer eigenen Trockenbox, hat je Wert Vorrang vor ihrem Lagerort:
Feuchtigkeit aus der Trockenbox, Temperatur weiter aus dem Raum.

Werte werden nur geschrieben, wenn sie sich ändern (Feuchtigkeit um mindestens 1 %, Temperatur um
0,5 °C) oder der letzte Schreibvorgang 6 Stunden her ist. So bleiben Schreibvorgänge, Live-Updates und
iCloud-Einträge selten.

## Wo du die Werte siehst

- **Lagerorte** zeigen die aktuellen Werte.
- Die **Spulendetails** zeigen die gespeicherten Werte unter „Lagerklima“, auch wenn eine
  Home-Assistant-Automation sie geschrieben hat.
- Das **Dashboard** listet Orte über dem Feuchtigkeits-Grenzwert.
- Optionale **Mitteilung**, wenn die Feuchtigkeit zu hoch ist (standardmäßig aus).

**Feuchtigkeits-Grenzwert:** ein allgemeiner Grenzwert (Standard 40 %) unter Einstellungen →
Sensoren, und optional ein eigener je Zuordnung.

## Wann FiloQ liest

- **App offen:** jede Minute, und beim Herunterziehen im Dashboard.
- **App geschlossen** („Im Hintergrund aktualisieren“, standardmäßig an): Das Betriebssystem
  entscheidet. Android führt die Aufgabe höchstens etwa alle 15 Minuten aus (seltener mit
  Energiesparmodus), iOS ein paar Mal am Tag, je nachdem, wie du die App nutzt. Nicht erreichbare
  Sensoren (etwa Home Assistant nur zu Hause) werden still übersprungen.
- Funktioniert mit einem Spoolman-Server und mit der Bibliothek auf diesem Gerät. Nicht im Demo-Modus.
- Bibliothek auf diesem Gerät mit iCloud-Sync: Die Sensor-Einrichtung (Quellen, Zuordnungen,
  Grenzwert) wird mit deinen anderen Geräten geteilt. Home-Assistant-Tokens und HTTP-Header bleiben auf
  jedem Gerät: Gib den Token einmal pro Gerät ein (die Quelle zeigt einen Hinweis, bis du es tust). Mit
  einem Spoolman-Server bleibt die Einrichtung auf jedem Gerät für sich.

Brauchst du die Werte dauerhaft in Spoolman, auch wenn dein Handy aus ist, lass Home Assistant sie
selbst schreiben ([siehe unten](#direkt-aus-home-assistant-schreiben)). FiloQ zeigt sie genauso an.

## Home Assistant

1. In Home Assistant: dein Profil → **Sicherheit** → **Langlebige Zugriffstoken** → einen erstellen.
2. FiloQ: Sensoren → **Quelle hinzufügen** → **Home Assistant**. Adresse, zum Beispiel
   `http://homeassistant.local:8123`, Token einfügen, **Verbindung testen**.
3. **Sensor zuordnen** → Lagerort (oder eine Spule) wählen → Feuchtigkeits- und Temperatur-Entitäten
   aus der Liste wählen (`sensor.*` mit Geräteklasse humidity/temperature).

FiloQ nutzt `GET /api/states/<Entität>`. Temperaturen in °F werden umgerechnet. `unavailable` und
`unknown` gelten als „kein Wert“. Selbstsignierte HTTPS-Zertifikate werden für Sensoren nicht
unterstützt: im lokalen Netzwerk HTTP nutzen oder ein Zertifikat, dem das System vertraut.

## Node-RED, ESPHome oder ein beliebiger HTTP-Endpunkt

Quellentyp **HTTP / JSON**. FiloQ nimmt JSON oder eine reine Zahl.

- **JSON-Pfad:** wo der Wert steht, zum Beispiel `payload.humidity` oder `sensors[0].value`. Leer
  lassen, wenn die Antwort die Zahl selbst ist.
- **Wert in °F:** rechnet den Wert um.
- **Header** (optional), zum Beispiel ein API-Schlüssel, je Quelle.

Minimaler Node-RED-Flow: Er beantwortet `GET /filoq/box` mit den zuletzt im Flow-Kontext gespeicherten
Werten. Füttere `flow.humidity` und `flow.temperature` aus deinem Sensor (MQTT in → Change-Node, …).

```json
[
  {"id": "filoq_in", "type": "http in", "name": "FiloQ box", "url": "/filoq/box", "method": "get", "wires": [["filoq_fn"]]},
  {"id": "filoq_fn", "type": "function", "name": "values", "outputs": 1,
   "func": "msg.payload = { humidity: flow.get('humidity'), temperature: flow.get('temperature') };\nreturn msg;",
   "wires": [["filoq_out"]]},
  {"id": "filoq_out", "type": "http response", "name": "", "statusCode": "", "headers": {}, "wires": []}
]
```

In FiloQ: Quelle HTTP / JSON mit der Adresse `http://nodered.local:1880`, dann für den Lagerort der
Pfad `/filoq/box` mit den JSON-Pfaden `humidity` und `temperature`. Beide Werte kommen aus einer
Anfrage.

## Direkt aus Home Assistant schreiben

Optional und unabhängig vom Handy. Spoolman 0.27 führt `extra` bei PATCH zusammen, es ändern sich also
nur diese Schlüssel. Zusatzfeld-Werte sind JSON: Zahlen als `"44.4"`, die Zeit als String in
Anführungszeichen. Leg die drei Felder einmal an (FiloQ tut das, wenn du einen Sensor zuordnest, oder
in Spoolman → Einstellungen → Zusatzfelder).

```yaml
rest_command:
  filoq_climate:
    url: "http://spoolman.local:7912/api/v1/spool/{{ spool_id }}"
    method: PATCH
    content_type: "application/json"
    payload: >
      {"extra": {
        "filoq_humidity": "{{ states('sensor.box_humidity') | float | round(1) }}",
        "filoq_temperature": "{{ states('sensor.box_temperature') | float | round(1) }}",
        "filoq_climate_at": "\"{{ utcnow().strftime('%Y-%m-%dT%H:%M:%SZ') }}\""
      }}
```

Ruf das aus einer Automation (zum Beispiel alle 30 Minuten) für jede Spulen-ID in der Box auf. Liest
FiloQ denselben Sensor, schreiben beide dieselben Werte, was nicht schadet.

## Fehler

| Meldung | Bedeutung |
|---|---|
| Nicht erreichbar | Falsche Adresse, oder nicht im selben Netzwerk |
| Zugriff verweigert | Token oder Header prüfen |
| Nicht gefunden | Entität oder Pfad prüfen |
| Keine Zahl | Sensor nicht verfügbar, oder JSON-Pfad falsch |
| Felder noch nicht angelegt | Antippen, um die FiloQ-Felder anzulegen; bis dahin werden keine Werte gespeichert |
