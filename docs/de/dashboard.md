# Dashboard

Das Dashboard zeigt deinen Bestand auf einen Blick. Nach unten ziehen aktualisiert.

## Kennzahlen

| Kennzahl | Bedeutung |
|---|---|
| **Aktive Spulen** | Spulen, die nicht archiviert sind |
| **Restgewicht gesamt** | Restliches Filament aller aktiven Spulen |
| **Lagerwert** | Restgewicht × Preis pro Gramm, aufsummiert |

## Übersicht

Gruppen nach **Lagerort**, **Material** oder **Hersteller**, jeweils mit Anzahl der Spulen und
Restgewicht. Tipp auf eine Gruppe, um ihre Spulen zu sehen.

## Listen

| Bereich | Erscheint, wenn | Inhalt |
|---|---|---|
| **Drucke zu buchen** | ein [Drucker](drucker.md) ein Druckende gemeldet hat | Drucke mit Vorschaubild; antippen zum Buchen |
| **Fast leer** | immer | Die leersten Spulen unter der Schwelle (Standard 100 g, siehe [Einstellungen](einstellungen.md)) |
| **Zuletzt benutzt** | immer | Zuletzt benutzte Spulen |
| **Trocknen empfohlen** | eine Spule fällig ist | Siehe [Trocknungsprotokoll](trocknung.md) |
| **Nachkaufen** | ein Filament einen Mindestbestand hat | Filamente darunter, siehe [Mindestbestand](nachkauf.md) |
| **Feuchtigkeit zu hoch** | ein [Sensor](sensoren.md) über seinem Grenzwert liegt | Lagerorte und Spulen über dem Grenzwert |

Mit einem Spoolman-Server zeigt ein Banner, wenn eine neue Spoolman-Version für deinen Server
verfügbar ist.
