# Lagerorte

Ein Lagerort ist, wo eine Spule liegt: ein Regal, eine Trockenbox, eine Schublade, ein Drucker.
Mehr → **Lagerorte**.

## Grundlagen

- Ein Lagerort entsteht, wenn du ihn einer Spule zuweist. In jedem Lagerort-Feld kannst du einen neuen
  Namen eintippen („Neuen Lagerort … anlegen“), oder du nimmst **Lagerort hinzufügen** in der Liste.
- **Umbenennen:** Alle Spulen des Lagerorts ziehen mit.
- **Reihenfolge:** per Ziehen ändern. Mit einem Spoolman-Server gilt die Reihenfolge auch in der
  Weboberfläche.
- **Mehrere Spulen verschieben:** in der Spulenliste eines Lagerorts **Auswählen** → **… Spulen
  verschieben**.
- Jeder Lagerort zeigt seine Spulen, das Restgewicht und, mit [Sensoren](sensoren.md), die aktuelle
  Luftfeuchtigkeit und Temperatur.

## NFC-Tags und QR-Codes für Lagerorte

Du kannst einem Lagerort einen NFC-Tag oder einen QR-Code geben. Scannst du ihn im Tab **Scannen**,
öffnet sich der Lagerort mit seinen Spulen. Du kannst ihn auch scannen, wann immer FiloQ nach einem
Lagerort fragt, zum Beispiel unter **Lagerort ändern** oder nachdem eine Spule aus dem Drucker kommt.

Lagerorte → **⋮** an einem Lagerort:

| Option | |
|---|---|
| **NFC-Tag zuordnen** | FiloQ schreibt seinen Link auf den Tag, damit er FiloQ auch bei geschlossener App öffnet. Tags, die sich nicht beschreiben lassen (gesperrt, MIFARE Classic), werden über ihre ID zugeordnet und funktionieren nur beim Scannen in FiloQ. |
| **Vorhandenen QR-Code zuordnen** | Ein beliebiger QR-Code, zum Beispiel einer, der schon am Regal klebt |
| **QR-Code anzeigen** | FiloQs eigener QR-Code für diesen Lagerort, zum Drucken oder Teilen |
| **Tags und Codes entfernen** | |

Ein Code, der schon zu einer Spule oder einem Filament gehört, kann keinem Lagerort zugeordnet werden.
Scannst du einen Code, der noch nicht zugeordnet ist, fragt FiloQ, für welchen Lagerort er ist.

**Wo die Zuordnungen liegen:** Spoolman 0.27 hat dafür keinen Platz.

- Bibliothek auf diesem Gerät: in der Bibliothek, über iCloud abgeglichen.
- Spoolman-Server: nur auf diesem Gerät. FiloQs eigene QR-Codes funktionieren überall, weil sie den
  Namen des Lagerorts enthalten.
- Auf einem Spoolman mit **Zusatzfeldern für Lagerorte** (für Spoolman vorgeschlagen) speichert FiloQ
  sie am Lagerort im FiloQ-Feld `filoq_codes`, sodass alle Geräte und die Weboberfläche sie teilen.

## Drucker als Lagerort

Eine Spule, die du [auf einen Drucker lädst](drucker.md#spulen-und-ams-fächer), bekommt den Drucker
als Lagerort, zum Beispiel „P1S · A3“. Kommt sie wieder heraus, fragt FiloQ, wohin sie kommt. Nichts
wird von selbst ausgefüllt; **Ohne Lagerort** und **Später entscheiden** sind ebenfalls möglich.

## Zusatzfelder für Lagerorte

Auf einem Spoolman-Server, der Zusatzfelder für Lagerorte kennt, hat Mehr → Zusatzfelder einen Tab
**Lagerorte**, und Lagerorte → **⋮** → **Zusatzfelder** bearbeitet die Werte eines Lagerorts.
Spoolman 0.27 hat das nicht, FiloQ blendet es dort aus.
