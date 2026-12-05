# Spulen anlegen: Anlege-Assistent und SpoolmanDB

Der **+**-Knopf in der Bibliothek öffnet den Anlege-Assistenten. Er legt die Spule und bei Bedarf ihr
Filament und ihren Hersteller in einem Ablauf an.

## Schritt 1: Filament

Wähle, woher das Filament kommt:

| Quelle | |
|---|---|
| **Meine Filamente** | Ein Filament, das du schon hast |
| **SpoolmanDB** | In der Community-Datenbank suchen, zum Beispiel „PLA schwarz“, eine Marke oder eine Farbe. Alle Eigenschaften werden ausgefüllt. Schon übernommene Filamente sind markiert, damit keine Duplikate entstehen. |
| **Neues Filament** | Alles selbst eingeben |
| **Barcode scannen** | EAN/UPC auf der Verpackung scannen. Eine bekannte Artikelnummer findet das Filament; sonst wird die Nummer ins neue Filament übernommen. |

[SpoolmanDB](https://github.com/Donkie/SpoolmanDB) ist eine öffentliche, von der Community gepflegte
Filament-Datenbank. Mit einem Spoolman-Server nutzt FiloQ dessen Kopie. Ohne Server lädt FiloQ sie
von donkie.github.io.

## Schritt 2: Hersteller

FiloQ ordnet den Hersteller automatisch zu: Es nimmt einen vorhandenen Hersteller gleichen Namens
oder legt einen neuen an. **Anderen Hersteller verwenden** ändert die Wahl.

## Schritt 3: Spule

Restgewicht, Lagerort, Preis, Chargennummer und die **Anzahl Spulen**: Mehrere gleiche Spulen werden
auf einmal angelegt.

## Schritt 4: NFC-Tag (optional)

- **Anlegen und Tag beschreiben:** legt die Spule an und beschreibt gleich einen
  [NFC-Tag](nfc-tags.md) für sie. Bei mehreren Spulen bekommt nur die erste den Tag.
- **Tag nur lesen und verknüpfen:** verknüpft einen vorhandenen Tag, ohne ihn zu beschreiben.
- **Überspringen**

Nach dem Anlegen mehrerer Spulen bietet FiloQ an, [Etiketten zu drucken](etiketten.md).

## Spulen aus einem fremden Tag

Scannst du einen NFC-Tag, den FiloQ nicht kennt, und trägt er OpenSpool-Daten (Material, Farbe, Marke,
Temperatur), öffnet **Spule aus Tag-Daten anlegen** den Assistenten vorausgefüllt. Er bietet deine
vorhandenen Filamente dieser Marke und dieses Materials an, oder ein neues Filament mit den Daten des
Tags.
