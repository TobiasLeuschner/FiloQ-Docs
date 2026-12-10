# Inventur

Eine Inventur prüft, ob die Spulen, die die Datenbank führt, dort liegen, wo sie sagt, und so viel
wiegen, wie sie sagt. Sie umfasst einige Lagerorte oder alle. Sie liegt auf dem Server, du kannst sie
also unterbrechen, auf einem anderen Gerät fortsetzen und später nachschlagen. **Bis du sie
abschließt, wird keine Spule geändert.**

Weboberfläche → **Inventur**. Ansehen braucht die Stufe *Lesen*, Zählen und Abschließen *Bearbeiten*,
eine Inventur aus dem Verlauf löschen *Verwalten*.

## Lagerorte und Erinnerungen

Die Liste **Lagerorte** zeigt jeden Lagerort mit der Zahl seiner Spulen, wann er zuletzt gezählt
wurde und wann die nächste Inventur fällig ist.

- **Erinnerungen und Standardwerte → Inventur alle … Tage**: das Intervall für alle Lagerorte. 0
  heißt keine Erinnerung.
- Das **Intervall** pro Lagerort überschreibt es, zum Beispiel alle 30 Tage für das Regal, das du am
  meisten nutzt.
- Ist ein Lagerort fällig, zeigt das Dashboard einen Hinweis mit Link zur Inventur.
- **Gewichtstoleranz** (Standard 20 g): wie weit eine gewogene Spule abweichen darf, bevor sie als
  Abweichung gilt.

## Starten

**Neue Inventur** → Lagerorte wählen (oder **Alle Lagerorte**), optional einen Kommentar wie
„Quartalsinventur“ und eine Gewichtstoleranz → **Inventur starten**.

Die Inventur hält für jede Spule den erwarteten Lagerort, das Restgewicht und den Wert fest. Der
Bericht bleibt richtig, auch wenn Spulen danach geändert oder gelöscht werden.

Zum Zählen auf Papier gibt **Zählliste drucken** eine Liste pro Lagerort mit Platz für Zustand und
Notizen.

## Zählen

Wähl unter **Ich bin bei**, wo du gerade zählst. Dann erfasse jede Spule, die du findest:

- **Spulen-ID**, **QR-Code** oder die **UID ihres NFC-Tags** ins Feld tippen oder scannen. Ein
  USB-Barcodescanner funktioniert dort auch;
- **QR-Codes scannen** mit der Kamera;
- **NFC mit diesem Handy lesen** (wo der Browser es kann), oder den Tag an einen gekoppelten NFC-Leser
  halten;
- oder in der Liste bei einer Spule auf **Gefunden** klicken.

Für jede Spule kannst du festhalten:

- **Bruttogewicht**: die Spule auf der Waage, Leerspule inklusive. FiloQ Spoolman zieht das Gewicht
  der Leerspule ab. Mit **Beim Zählen wiegen** steht das Gewichtsfeld nach jeder Spule bereit.
- **Neu**: gefunden und noch originalverpackt. Zählt als voll, wiegen nicht nötig.
- **Zustand**: OK, neu (ungeöffnet), feucht, muss getrocknet werden, beschädigt, verheddert.
- **Notiz**.

**Rückgängig** nimmt eine Zählung zurück.

Eine Spule, die an diesem Lagerort nicht erwartet wird, wird trotzdem gezählt: als **falscher
Lagerort**, wenn die Datenbank sie woanders führt, als **hier nicht erwartet**, wenn sie archiviert ist
oder keinen Lagerort hat.

Die Filter (**Alle**, **Nicht gezählt**, **Gefunden**, **Abweichungen**) und die Zusammenfassung oben
zeigen, was noch fehlt.

## Abschließen

**Inventur abschließen.** Spulen, die nicht gezählt wurden, gelten als **fehlend**. Dann werden die
Korrekturen übernommen, pro Spule, wo du eine gewählt hast, sonst wie hier eingestellt:

| Option | Standard | Macht |
|---|---|---|
| **Fehlende Spulen** | So lassen | So lassen, archivieren oder Lagerort leeren. |
| **Woanders gefundene Spulen umbuchen** | an | Setzt ihren Lagerort auf den Fundort und stellt archivierte Spulen, die aufgetaucht sind, wieder her. |
| **Abweichende Gewichte übernehmen** | an | Speichert bei Spulen außerhalb der Toleranz das gewogene Gewicht als Restmenge. |

Jeder Eintrag zeigt danach, was geändert wurde. Eine abgeschlossene Inventur lässt sich nicht mehr
ändern.

**Inventur abbrechen** verwirft sie, ohne eine Spule zu ändern; sie bleibt als abgebrochen im Verlauf.

## Bericht

Jede Inventur hat einen Bericht: erwartete und gefundene Spulen, fehlende, falsche Lagerorte,
Gewichtsabweichungen sowie erwartete und gefundene Filamentmenge und Wert.

- **CSV herunterladen**: eine Zeile pro Spule, für eine Tabellenkalkulation.
- **Bericht drucken / PDF**: ein Drucklayout, das dein Browser als PDF speichern kann.

## Bekannte Grenzen

- Benennst du einen Lagerort um, wandert sein Inventurverlauf nicht mit zum neuen Namen.
- Die vorherige Weboberfläche (`SPOOLMAN_LEGACY_CLIENT=TRUE`) hat keine Inventur.
