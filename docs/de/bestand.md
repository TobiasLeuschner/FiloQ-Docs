# Spulen, Filamente und Hersteller

FiloQ nutzt das Datenmodell von Spoolman:

- Ein **Hersteller** stellt Filamente her (zum Beispiel „Bambu Lab“).
- Ein **Filament** ist ein Produkt: Material, Farbe, Durchmesser, Dichte, Nettogewicht, Preis,
  Temperaturen (zum Beispiel „PLA Basic Schwarz“).
- Eine **Spule** ist eine physische Spule eines Filaments. Sie hat ein Restgewicht, einen Lagerort,
  eine Chargennummer und einen eigenen Preis.

## Bibliothek

Der Tab **Bibliothek** hat drei Listen: **Spulen**, **Filamente** und **Hersteller**.

- **Nach Name filtern** oben, und weitere Filter für Spulen: Material, Hersteller, Lagerort,
  Zusatzfelder und „Archivierte Spulen anzeigen“.
- **Sortieren** nach Name, Hersteller, Material, Restgewicht, zuletzt benutzt, hinzugefügt, Lagerort
  oder ID, auf- oder absteigend. Den Standard legst du in den [Einstellungen](einstellungen.md) fest.
- **Wischen** auf einer Spule ändert den Lagerort, archiviert oder dupliziert sie.
- **Auswählen** mehrerer Spulen, um Etiketten für sie zu drucken oder sie zusammen zu verschieben.
- Auf Tablets stehen Liste und Details nebeneinander.

## Spulendetails

Die Detailseite zeigt das Restgewicht („… von …“), verbrauchtes Gewicht, restliche und verbrauchte
Länge, Lagerort, Chargennummer, Preis, Preis pro Gramm, Restwert, erste und letzte Nutzung und wann
die Spule angelegt wurde. Darunter folgen das Filament, Zusatzfelder, [Trocknung](trocknung.md),
[Lagerklima](sensoren.md) und [NFC-Tags](nfc-tags.md).

Aktionen:

| Aktion | |
|---|---|
| **Verbrauch buchen** | Siehe unten |
| **Wiegen** | Siehe unten |
| **Lagerort ändern** | Lagerort wählen, eintippen oder scannen ([Lagerorte](lagerorte.md)) |
| **Auf Drucker laden** | Nur mit eingerichtetem [Drucker](drucker.md) |
| **QR-Code** | Spoolman-kompatibler Etiketten-Code ([Scannen](scannen.md)) |
| **Etiketten drucken** | [Etiketten](etiketten.md) |
| **Aus Druckdatei buchen** | [Druckdateien](druckdateien.md), mit dieser Spule schon zugeordnet |
| **Duplizieren** | Legt eine neue Spule mit denselben Daten an |
| **Archivieren / Reaktivieren** | Archivierte Spulen sind in den meisten Listen und Kennzahlen ausgeblendet |
| **Spule löschen** | Lässt sich nicht rückgängig machen |

### Verbrauch buchen

Gib die Menge in **Gramm** oder **Metern** ein oder nimm einen der Schnellwerte. FiloQ zeigt das
Restgewicht danach. **Negative Werte** korrigieren eine frühere Buchung.

Ohne Verbindung zum Spoolman-Server wird die Buchung gespeichert und später gesendet (siehe
[Offline](spoolman.md#offline)).

### Wiegen

Leg die Spule auf eine Waage und gib das **aktuelle Bruttogewicht** (Spule + Filament) ein. FiloQ
zieht das Leergewicht der Spule ab und speichert das Netto-Restgewicht.

Das Leergewicht kommt von der Spule, sonst vom Filament, sonst vom Hersteller. FiloQ zeigt, welches
es verwendet hat. Ist keines bekannt, würde Spoolman das ganze Bruttogewicht als Filament zählen, und
FiloQ warnt dich. Wiegen geht nur, wenn das Nettogewicht bekannt ist (an der Spule oder am Filament).

## Formulare

**Spule:** Filament, Restgewicht (leer = volle Spule), Anfangs-Nettogewicht (Standard: das des
Filaments), Leergewicht (Standard: Filament oder Hersteller), Preis (Standard: der des Filaments),
Lagerort, Chargennummer, Kommentar und Zusatzfelder. **Anzahl Spulen** legt mehrere gleiche Spulen
auf einmal an. Tippst du einen Lagerort ein, den es noch nicht gibt, wird er angelegt.

**Filament:** Name, Hersteller, Material (mit Vorschlägen), Farbe, Preis einer vollen Spule, Dichte,
Durchmesser, Nettogewicht, Leergewicht, Düsen- und Betttemperatur, Artikelnummer (EAN; per Kamera
scannbar), Kommentar und Zusatzfelder. Sind die FiloQ-Felder eingerichtet, zeigt es außerdem
[Mindestbestand und Kauflink](nachkauf.md) und, falls du es nutzt, das
[Bambu-Filamentprofil](drucker.md#filament-am-drucker-setzen). **Aus SpoolmanDB übernehmen** holt
die Daten aus der Community-Datenbank.

- **Farben:** Farbwähler oder Hex-Wert. **Mehrfarbige** Filamente haben mehrere Farben, **koaxial**
  oder **längs** angeordnet. FiloQ benennt Farben in Worten („dunkelblau“), für Screenreader und für
  die Suche.

**Hersteller:** Name (max. 64 Zeichen), Leergewicht, Kommentar und Zusatzfelder. Löschst du einen
Hersteller, bleiben seine Filamente ohne Hersteller erhalten.

Fehler, die der Server meldet, erscheinen direkt am betroffenen Feld.

## Suche

Der Tab **Suche** durchsucht Spulen, Filamente und Hersteller zugleich:

- nach Name, Material oder Hersteller
- nach ID: `#42`
- nach **Farbe**, in Worten oder als Hex-Wert: „rot“, „dunkelblau“, `#ff0000`. Ähnliche Farben zählen
  als Treffer.

Treffer werden hervorgehoben, und jedes Ergebnis zeigt, wo es gefunden wurde. Archivierte Spulen
fehlen, außer du schaltest **Archivierte einbeziehen** ein. Auf Spoolman-Versionen ohne globale
Suche nutzt FiloQ eine einfachere Suche und sagt das.
