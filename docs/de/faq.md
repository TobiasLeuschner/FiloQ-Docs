# FAQ und Fehlerbehebung

## Allgemein

**Brauche ich Spoolman?**
Nein. Wähl „Ohne Spoolman nutzen“, und FiloQ behält alles auf deinem Gerät. Spoolman lohnt sich, wenn
du es schon betreibst, eine Weboberfläche willst oder Klipper/OctoPrint anbindest.

**Brauche ich ein Konto?**
Nein. FiloQ hat keine eigenen Server.

**Kann ich später von der Bibliothek auf diesem Gerät zu Spoolman wechseln?**
Beide können als Instanzen nebeneinander bestehen (Mehr → Instanzen), und du kannst jederzeit
wechseln. FiloQ kopiert keine Daten von einer Instanz in eine andere. Mit [Export](export-backup.md)
behältst du eine Kopie deiner Daten.

**Gleicht FiloQ auf Android ab?**
Android hat kein iCloud. Nutze einen Spoolman-Server, wenn du dieselben Daten auf mehreren
Android-Geräten oder auf Android und iPhone haben willst.

## Spoolman-Verbindung

**„Nicht erreichbar“**
- Ist das Handy im selben Netzwerk wie der Server, oder ist der Server von außen erreichbar?
- Stimmt der Port? In Spoolmans Docker-Beispielen ist es meist 7912, im Container 8000.
- Auf iOS: Einstellungen → Datenschutz & Sicherheit → Lokales Netzwerk → FiloQ erlauben.

**Zertifikatsfehler**
Einem selbstsignierten Zertifikat musst du einmal über seinen Fingerabdruck vertrauen (siehe
[Spoolman-Server verbinden](spoolman.md#selbstsignierte-zertifikate)). Ändert sich das Zertifikat
des Servers, vertrau dem neuen.

**Manche Funktionen fehlen**
Dein Spoolman ist älter als 0.27. FiloQ blendet aus, was der Server nicht kann, zum Beispiel NFC-Tags
oder die globale Suche. Aktualisiere Spoolman.

**„Das Feld … gibt es schon mit einem anderen Typ“**
Es gibt ein Zusatzfeld mit dem Schlüssel eines FiloQ-Felds, aber mit anderem Typ. FiloQ ändert es
nicht. Benenn es unter Mehr → Zusatzfelder um oder lösch es.

## Buchen

**Ein Druck wurde doppelt gebucht**
Melden Klipper/Moonraker oder OctoPrint den Verbrauch an Spoolman, buche denselben Druck nicht in
FiloQ.

**Wiegen ergibt falsche Werte**
FiloQ braucht das Leergewicht der Spule (an der Spule, am Filament oder am Hersteller). Ohne zählt das
ganze Bruttogewicht als Filament.

## NFC

**Der Tag lässt sich nicht beschreiben**
Nimm NTAG213, 215 oder 216. MIFARE Classic (Bambu-Spulen) und gesperrte Tags lassen sich nicht
beschreiben.

**Ans iPhone halten bewirkt nichts**
Das iPhone liest Tags im Hintergrund nur bei eingeschaltetem Bildschirm (ab iPhone XS), und nur Tags,
die FiloQ beschrieben hat (mit dem Link). Halte die Oberkante des iPhones an den Tag und tipp auf die
Mitteilung. Nur verknüpfte Tags öffnen die Spule, wenn du sie in FiloQ scannst.

## Drucker

**Der Drucker wird nicht gefunden**
Gleiches WLAN? Gastnetze trennen Geräte oft voneinander. Drucker in einem anderen Subnetz oder VLAN
findet die Suche nicht: Gib die IP-Adresse ein.

**Keine Mengen nach einem Druck**
P1- und A1-Drucker brauchen für die Druckdatei eine SD-Karte. Ohne sie gibst du die Mengen selbst ein.

**„Drucker hat abgelehnt“**
„Filament am Drucker setzen“ braucht den Developer Mode des Druckers (LAN-only). Schalte ihn ein oder
die Option aus.

## Mitteilungen und Hintergrund

**Mitteilungen kommen spät oder gar nicht**
iOS und Android entscheiden, wann Hintergrundaufgaben laufen. Auf dem iPhone muss die
Hintergrundaktualisierung an sein; ein weggewischtes FiloQ oder der Stromsparmodus verhindern sie. Auf
Android kann die Akku-Optimierung sie verzögern.

## Kontakt

info@filoq.de
