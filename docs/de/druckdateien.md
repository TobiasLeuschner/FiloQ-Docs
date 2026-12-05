# Aus Druckdateien buchen

FiloQ liest den Filamentverbrauch aus einer gesliceten G-Code- oder 3MF-Datei und bucht ihn auf die
passenden Spulen. Die Datei wird nur auf deinem Gerät gelesen und nie hochgeladen.

## Datei öffnen

- Mehr → **Aus Druckdatei buchen** → **Datei wählen**
- Aus einer anderen App „Öffnen mit“ oder an FiloQ teilen (Dateien, Slicer, Dateimanager)
- Aus dem Spulen-Tab der Bibliothek oder dem Scanner
- Aus dem Menü einer Spule: Diese Spule wird dann dem passenden Slot zugeordnet

## Unterstützte Dateien

| Slicer / Format | |
|---|---|
| PrusaSlicer, SuperSlicer | G-Code |
| OrcaSlicer, Bambu Studio | G-Code und gesliceter `.gcode.3mf`, auch mit mehreren Platten |
| Cura | G-Code (nur Länge) |
| Simplify3D | G-Code |
| Binärer G-Code (`.bgcode`) | erkannt, noch nicht lesbar: normalen G-Code exportieren oder manuell buchen |
| Nicht geslicete 3MF-Projekte | erkannt, enthalten keinen Verbrauch: manuell buchen |

Große Dateien werden nur am Anfang und Ende gelesen, das Öffnen geht also schnell.

## Buchen

1. Bei mehreren Platten die Platte wählen.
2. Jeder Slot zeigt seine Menge und **Spule für diesen Slot**. FiloQ schlägt eine Spule nach Material
   und Farbe vor; **Spule ändern** oder **Spule zuordnen** wählt eine andere. Slots können ausgelassen
   werden.
3. **Gedruckt: … %** verringert alle Mengen bei einem abgebrochenen Druck. Jede Menge lässt sich auch
   einzeln ändern.
4. **Buchen.**

- Eine schon gebuchte Datei zeigt eine Warnung mit dem Datum.
- Schlägt ein Slot fehl, bleiben die schon gebuchten gebucht; **Rest buchen** versucht nur den Rest
  erneut.
- Die Buchung erscheint im [Druckverlauf](drucker.md#druckverlauf).

**Doppelbuchungen:** Melden Klipper/Moonraker oder OctoPrint den Verbrauch schon an deinen
Spoolman-Server, würde der Druck doppelt gebucht. FiloQ erinnert dich daran.
