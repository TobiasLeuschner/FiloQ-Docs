# Trocknungsprotokoll

Viele Filamente ziehen Feuchtigkeit und drucken nach dem Trocknen besser. FiloQ hält fest, wann eine
Spule getrocknet wurde, und erinnert dich, wenn es wieder so weit ist.

## Trocknung eintragen

Spulendetails → **Trocknung**:

- **Jetzt getrocknet** trägt heute ein.
- **Datum wählen** korrigiert das Datum.

Das Datum liegt im FiloQ-Feld `filoq_last_dried` an der Spule, sodass die Spoolman-Weboberfläche und
deine anderen Geräte es sehen.

## Erinnerung

Einstellungen → **Trocknungserinnerung**: ein Intervall in Wochen je Material. 0 bedeutet aus.

Standard: nur für feuchtigkeitsempfindliche Materialien an.

| Material | Standard |
|---|---|
| PA | alle 4 Wochen |
| PVA | alle 4 Wochen |
| PETG | alle 8 Wochen |
| TPU | alle 8 Wochen |
| PC | alle 8 Wochen |
| PLA, ABS, ASA | aus |

Jeder Wert lässt sich ändern, und die Erinnerung lässt sich ausschalten. FiloQ schlägt keine
Temperaturen oder Zeiten vor: Richte dich nach dem Filamenthersteller.

**Wann ist eine Spule fällig?** Letzte Trocknung (oder, falls nie getrocknet, erste Nutzung) +
Intervall. Es zählen nur aktive Spulen, die nicht leer sind.

**Welches Material zählt?** Der Materialname, ohne Groß-/Kleinschreibung und Bindestriche, plus
Varianten mit Zahlen: „PA“ deckt auch PA6, PA12 und PA-CF ab; „PETG“ deckt PETG-CF ab. „Nylon“ und
„PAHT“ zählen als PA. „PCTG“ ist kein PC.

Fällige Spulen erscheinen im Dashboard unter **Trocknen empfohlen** und, falls eingeschaltet, als
[Mitteilung](mitteilungen.md). Mit der Bibliothek auf diesem Gerät und iCloud gelten die Intervalle
auf all deinen Geräten.
