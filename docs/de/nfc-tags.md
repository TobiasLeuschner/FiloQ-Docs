# NFC-Tags

Kleb einen NFC-Tag auf eine Spule. Dann reicht es, das Handy daranzuhalten, um die Spule in FiloQ zu
öffnen, auch wenn FiloQ geschlossen ist.

In der App: Mehr → **NFC-Tags – so geht's**.

## Welche Tags?

- Am besten **NTAG215- oder NTAG216**-Sticker.
- **NTAG213** geht auch, ist aber zu klein für die OpenSpool-Daten, die andere Lesegeräte brauchen.
  FiloQ schreibt den Link und sagt das.
- Die Tags auf **Bambu-Lab-Spulen** (MIFARE Classic) lassen sich nicht beschreiben. FiloQ erkennt diese
  Spulen stattdessen über den RFID-Leser des Druckers (siehe [Drucker](drucker.md)).
- Nimm Tags für Metalluntergrund, wenn unter dem Sticker Metall ist.
- Gesperrte Tags lassen sich nicht beschreiben. FiloQ selbst sperrt nie einen Tag, du kannst ihn also
  wiederverwenden.

## Einen Tag beschreiben

Spule → **NFC-Tags** → **+** → **Tag beschreiben**. Halte das Handy an den Tag, bis FiloQ fertig
meldet. Beim Anlegen einer neuen Spule geht das im letzten Schritt des [Assistenten](assistent.md).

FiloQ beschreibt den Tag, liest ihn zurück und verknüpft ihn nur, wenn er gleich zurückgelesen wird.
Was draufkommt:

1. **Ein Link** `https://filoq.de/t/<Tag-ID>`. Er enthält nur die eigene ID des Tags, nicht die
   Spulennummer und nicht den Server. So bleibt der Tag gültig, wenn du den Server wechselst, auf all
   deinen iCloud-Geräten und wenn sich IDs ändern.
2. **Das Filament im OpenSpool-Format:** Material, Farbe, Marke und Düsentemperaturen, für
   OpenSpool-Lesegeräte. Ein Filament ohne Material, Farbe oder Düsentemperatur bekommt keine
   OpenSpool-Daten. FiloQ nennt, was fehlt, statt zu raten.
3. **Ein Android-App-Eintrag**, damit Android FiloQ direkt öffnet.

Details stehen in der [Referenz](referenz.md#aufbau-der-nfc-tags).

Gehört der Tag schon zu einer anderen Spule oder einem Filament, fragt FiloQ, ob er umziehen soll.

### Veraltete Tag-Daten

Änderst du nach dem Beschreiben das Filament einer Spule (Material, Farbe, Hersteller oder
Temperatur), zeigt die Spule **„Daten auf dem Tag veraltet – neu beschreiben?“**. **Neu beschreiben**
aktualisiert den Tag. Dafür speichert FiloQ einen Fingerabdruck der geschriebenen Daten im FiloQ-Feld
`filoq_tag_hash`.

## Einen Tag verknüpfen, ohne ihn zu beschreiben

Spule → **NFC-Tags** → **+** → **Tag verknüpfen** liest nur die ID des Tags, oder du nimmst
**UID manuell eingeben** (4, 7 oder 10 Byte hexadezimal). So ein Tag öffnet die Spule, wenn du ihn in
FiloQ scannst, aber nicht bei geschlossener App. Mit einem Spoolman-Server liegen verknüpfte Tags in
Spoolman und sind in der Weboberfläche sichtbar.

## Eine Spule per Tag öffnen

| | FiloQ geschlossen | In FiloQ |
|---|---|---|
| **iPhone** | iPhone aufwecken, die Oberkante an den Tag halten, auf die Mitteilung tippen (ab iPhone XS) | Scannen → **NFC-Tag lesen** |
| **Android** | Handy entsperren (NFC an), die Rückseite an den Tag halten. FiloQ öffnet sich. | Scannen → **NFC-Tag lesen** |

- Ein Tag, der zu **einer anderen Instanz** gehört (anderer Server, Bibliothek auf diesem Gerät, Demo),
  wird ohne Wechsel gefunden: „Dieser Tag gehört zu Spule #12 in ‚Werkstatt‘. Dorthin wechseln?“
- Ein Tag, der noch nicht verknüpft ist: **Mit vorhandener Spule verknüpfen**, **Neue Spule mit diesem
  Tag anlegen** oder, wenn er OpenSpool-Daten trägt, **Spule aus Tag-Daten anlegen**.
- Ein Link, der ankommt, bevor FiloQ eingerichtet ist, wartet, bis es so weit ist.

## Schnellstart „Spule scannen“

„Spule scannen“ öffnet FiloQ und liest sofort einen Tag. Ohne NFC öffnet es den QR-Scanner.

- **iPhone (ab iOS 16):** Kurzbefehle, Siri („Spule scannen mit FiloQ“), Spotlight, Aktionstaste
  (Einstellungen → Aktionstaste → Kurzbefehl). Ab iOS 18 auch im Kontrollzentrum (+ → Steuerelement
  hinzufügen → FiloQ).
- **Android:** lange auf das FiloQ-Symbol drücken, oder die Kachel **Spule scannen** zu den
  Schnelleinstellungen hinzufügen (zweimal nach unten wischen → bearbeiten).

## Tags für Lagerorte und Drucker

- Auch Lagerorte können NFC-Tags haben: siehe
  [Lagerorte](lagerorte.md#nfc-tags-und-qr-codes-für-lagerorte).
- Mit eingerichtetem Drucker: Spule scannen → **Auf Drucker laden**, siehe
  [Drucker](drucker.md#spulen-und-ams-fächer).

## Geräte ohne NFC

iPads und manche Android-Geräte haben kein NFC. Nimm dort [QR-Etiketten](etiketten.md).
