# Mitteilungen

Einstellungen → **Mitteilungen** zeigt alle Mitteilungen, die FiloQ senden kann, an einem Ort.

| Mitteilung | Standard | |
|---|---|---|
| Filament unter Mindestbestand | an | [Mindestbestand](nachkauf.md) |
| Spule fast leer | aus | mit ihrer Schwelle |
| Trocknen fällig | aus | mit den Intervallen, siehe [Trocknungsprotokoll](trocknung.md) |
| Feuchtigkeit zu hoch | aus | braucht einen [Sensor](sensoren.md) |
| Druck fertig / abgebrochen | je Drucker | siehe [Drucker](drucker.md) |

Blockiert das System FiloQs Mitteilungen, zeigt der Bildschirm eine Warnung mit dem Knopf
**Erlauben**.

## So funktioniert es

- FiloQ prüft deinen Spoolman-Server oder die Bibliothek auf diesem Gerät **im Hintergrund** ein paar
  Mal am Tag (iOS-Hintergrundaktualisierung, Android WorkManager). Das System entscheidet, wann.
  Änderungen werden also nicht sofort gemeldet.
- Änderungen von anderswo zählen auch: aus der Spoolman-Weboberfläche am PC oder von deinen anderen
  Geräten über iCloud (sobald sie angekommen sind).
- Jeder Zustand wird einmal gemeldet, und erst wieder, wenn er zwischendurch behoben war.
- Druck-Mitteilungen kommen, sobald FiloQ das Ende am Drucker gesehen hat. Bei geschlossener App kann
  das spät sein, spätestens wenn du FiloQ öffnest.
- Alle Mitteilungen sind lokal. Es gibt keinen Push-Dienst und keinen zusätzlichen Server.
- Auf dem iPhone kommt nichts an, wenn du FiloQ weggewischt hast oder der Stromsparmodus an ist.
- Nicht im Demo-Modus.
