# Bambu-Lab-Drucker

FiloQ merkt, wenn ein Druck auf deinem Bambu-Lab-Drucker fertig ist oder abgebrochen wurde, und schlägt
vor, das verbrauchte Filament zu buchen. Außerdem merkt es sich, welche Spule in welchem AMS-Fach
steckt. Mehr → **Drucker**.

**Nur im lokalen Netzwerk:** FiloQ spricht direkt im Netzwerk (LAN) mit dem Drucker. Bambu Cloud wird
nicht unterstützt. Unterwegs sieht FiloQ den Drucker nicht, und Drucke, die es nie gesehen hat, werden
nicht angeboten (siehe aber „Verpasste Drucke“ unten).

Unterstützt: Bambu Lab X1, X1 Carbon, X1E, P1P, P1S, A1, A1 mini und neuere Modelle mit derselben
LAN-Schnittstelle. Nicht im Demo-Modus.

## Einrichten

1. Mehr → Drucker → **Drucker hinzufügen**. FiloQ durchsucht sofort dein Netzwerk und listet die
   gefundenen Drucker (Name, Modell, IP-Adresse). Tipp auf deinen, oder gib die IP-Adresse selbst ein
   (am Drucker: Einstellungen → Netzwerk (WLAN)).
2. Den **Access-Code** eingeben (8 Zeichen, am Drucker neben der IP-Adresse) → **Verbinden und
   speichern**. FiloQ liest die Seriennummer vom Drucker und zeigt sein Modell. Ein Name ist optional.

Drucker und Handy müssen im selben Netzwerk sein. **LAN-only-Modus und Developer Mode sind nicht
nötig:** FiloQ liest nur den Status und die Druckdatei. Es sendet nichts an den Drucker, außer du
schaltest [Filament am Drucker setzen](#filament-am-drucker-setzen) ein.

### So funktioniert die Suche

- Bambu-Drucker kündigen sich alle paar Sekunden an (UDP, Ports 1990 und 2021). Die Ankündigungen
  enthalten den Namen des Druckers.
- Zusätzlich probiert FiloQ jede Adresse deines Netzwerks (/24) auf dem Drucker-Port 8883 und liest die
  Seriennummer aus dem Zertifikat. Das klappt auf jedem Handy, auch wo Ankündigungen blockiert sind,
  und findet Drucker in etwa 10 Sekunden.
- Auf iOS braucht der Empfang der Ankündigungen eine Berechtigung, die Apple pro App erteilt. Bis dahin
  findet die Netzwerksuche die Drucker, aber ohne Namen.
- Drucker in einem anderen Subnetz oder VLAN werden nicht gefunden. Gib ihre IP-Adresse ein.

## Nach einem Druck

- **App offen:** FiloQ schaut alle 2 Minuten nach den Druckern, und beim Herunterziehen zum
  Aktualisieren.
- **App geschlossen:** FiloQ prüft in der Hintergrundaufgabe (Android etwa alle 15 Minuten, iOS, wenn
  das System es zulässt). FiloQ merkt sich einen laufenden Druck, damit er angeboten wird, auch wenn
  der nächste schon läuft.
- **Keine Schätzungen:** FiloQ meldet nur ein Ende, das es am Drucker gesehen hat, nie zur geschätzten
  Zeit. Bei geschlossener App kann das spät sein, spätestens wenn du FiloQ öffnest.
- Eine Mitteilung „Druck fertig: …“ nennt die Mengen. Tipp darauf, oder auf den Eintrag unter
  **Drucke zu buchen** im Dashboard, um die Buchung zu öffnen.

### Buchen

Jeder Filament-Slot des Drucks zeigt **Spule für diesen Slot** mit **Spule ändern**. Passt keine Spule,
erscheint ein deutlicher Knopf **Spule zuordnen**. Ein Tipp auf die Farbe des Slots wählt ebenfalls
die Spule. Jede Menge lässt sich ändern, und ein Slot kann ausgelassen werden. **Nicht buchen**
verwirft den Druck.

Ein gebuchter oder verworfener Druck wird nie wieder angeboten. Mit der Bibliothek auf diesem Gerät
und iCloud-Sync gilt das auch für deine anderen Geräte.

### Woher die Mengen kommen

| Fall | Mengen |
|---|---|
| Fertig | aus der Druckdatei auf dem Drucker, je Filament-Slot, für die gedruckte Platte |
| Abgebrochen | dieselbe Datei, gezählt bis zur erreichten Schicht |
| Ende nicht gesehen | Mengen der ganzen Datei mit Hinweis; anpassen oder den Prozent-Regler nutzen |
| Datei nicht auf dem Drucker | keine Mengen: Datei wählen, manuell buchen oder verwerfen |

P1- und A1-Drucker speichern Druckdateien nur auf der **SD-Karte**. Ohne Karte kann FiloQ sie nicht
lesen, und du gibst die Mengen ein.

### Verpasste Drucke

Ein fertiger Druck bleibt am Drucker sichtbar, bis der nächste startet. Startete der nächste, bevor
FiloQ hingeschaut hat, findet FiloQ den verpassten über seine Datei: Sieht es einen neuen Druck, liest
es einmal die Dateiliste des Druckers. Dateien, die nach dem letzten bekannten Druck und vor dem
aktuellen hochgeladen wurden, werden als **„Verpasster Druck?“** mit den Mengen der ganzen Datei
angeboten. Verwirf sie, wenn sie nicht gedruckt wurden.

So nicht gefunden werden: dieselbe Datei erneut gedruckt (kein neuer Upload), Drucke von der SD-Karte
gestartet und P1/A1 ohne SD-Karte.

### Vorschau

Die Liste der zu buchenden Drucke und die Buchung zeigen ein Bild der gedruckten Platte, so wie der
Slicer es gerendert hat: aus der 3MF (Bambu Studio, OrcaSlicer) oder das im G-Code eingebettete
Vorschaubild (PrusaSlicer, OrcaSlicer, Cura mit eingeschalteten Vorschaubildern im Druckerprofil).
Tippen vergrößert es. Ohne Druckdatei (P1/A1 ohne SD-Karte) gibt es kein Bild.

### Druckverlauf

Drucker → Uhr-Symbol (oder Mehr → **Druckverlauf**) listet die letzten 100 gebuchten oder verworfenen
Drucke, auch Buchungen aus Druckdateien, die du selbst geöffnet hast: Bild, Drucker, Datum, Mengen und
die Spule, auf die jedes Filament gebucht wurde (antippen öffnet die Spule). Ältere Einträge fallen
weg.

Umentschieden? Ein verworfener Druck, oder einer, bei dem du ein Filament ausgelassen hast, hat in
seinen Details **Jetzt buchen**. Das öffnet die Buchung mit den Mengen und Spulenvorschlägen von
damals, und der Eintrag wird aktualisiert, nicht verdoppelt.

- Bibliothek auf diesem Gerät mit iCloud: Der Verlauf gilt für alle deine Geräte.
- Spoolman-Server: Der Verlauf bleibt auf dem Gerät (Spoolman hat dafür keinen Platz).

## Spulen und AMS-Fächer

- Beim Buchen wird jeder Slot dem AMS-Fach mit gleichem Material und der ähnlichsten Farbe zugeordnet.
- FiloQ merkt sich, welche Spule in diesem Fach war, und schlägt sie beim nächsten Mal vor.
  Bambu-Spulen werden in jedem Fach und an jedem Drucker an ihrem RFID-Tag erkannt.
- Die Druckerseite zeigt jedes Fach mit seiner Spule. Antippen öffnet die Spule. Zuordnungen stehen
  auf der Seite des Druckers und lassen sich dort entfernen.

### Eine Spule auf den Drucker laden

Spule scannen ([QR-Code](scannen.md) oder [NFC-Tag](nfc-tags.md)) → **Auf Drucker laden** → Drucker
(bei mehreren) und Fach wählen.

- FiloQ fragt den Drucker zuerst nach seinen Fächern, wenn seine letzte Antwort älter als 2 Minuten ist.
- Es warnt, wenn das Fach ein anderes Material meldet (tolerant: „PLA+“ gilt als PLA, „PETG-CF“ als
  PETG) oder eine deutlich andere Farbe, lässt dich aber weitermachen.
- Die bisherige Spule des Fachs wird ersetzt, und die Spule verlässt das Fach, in dem sie vorher war.
- Fächer mit einer Bambu-Spule (RFID) sind nicht wählbar: Diese Spulen erkennt der Tag.
- Eine gesetzte Zuordnung schlägt die Vermutung: Der nächste Druck aus diesem Fach wird auf diese Spule
  gebucht. Wird später ein älterer Druck gebucht, ersetzt das keine Spule, die du seitdem geladen hast.

**Ohne AMS** gibt es kein Fach zu wählen, und FiloQ warnt nur bei anderem Material. Der nächste Druck
mit einem Filament wird auf diese Spule gebucht, egal welches Filament am Drucker eingestellt ist.
Buche, bevor du die nächste Spule lädst: Vorgeschlagen wird die Spule, die beim Buchen geladen ist.

### Lagerort geladener Spulen

Eine geladene Spule bekommt den Drucker als [Lagerort](lagerorte.md) („P1S · A3“, ohne AMS nur „P1S“).
Nimmt eine andere Spule ihren Platz ein, wird die Zuordnung entfernt oder der Drucker gelöscht, fragt
FiloQ, wohin die Spule jetzt kommt. Nichts ist vorausgefüllt. Der Ort, von dem sie kam, steht zur
Wahl, ebenso „Ohne Lagerort“. Du kannst auch den QR-Code oder NFC-Tag des Lagerorts scannen. FiloQ
fragt nicht, wenn du die Spule inzwischen selbst verschoben hast.

Per RFID erkannte Bambu-Spulen behalten ihren Lagerort, weil FiloQ nicht erfährt, wann sie
herausgenommen werden.

## Filament am Drucker setzen

Optional, je Drucker, **standardmäßig aus**: Drucker → dein Drucker → **Filament am Drucker setzen**.

Ist es an und du lädst eine Spule in ein Fach, teilt FiloQ dem Drucker mit, was im Fach ist (Material,
Farbe und Düsentemperatur), wie bei der Auswahl am Drucker-Display. Bambu-Spulen (RFID) erkennt der
Drucker selbst, sie werden nicht angefasst.

- **Developer Mode nötig:** Seit der Firmware mit „Authorization Control“ nehmen Bambu-Drucker Befehle
  anderer Apps nur im Developer Mode an. Der funktioniert nur im LAN-only-Modus, ohne Bambu Cloud und
  Bambu Handy. [Anleitung von Bambu Lab](https://wiki.bambulab.com/en/knowledge-sharing/enable-developer-mode)
- **Filamentprofil:** Der Drucker braucht eine Bambu-Filamentprofil-ID. Standardmäßig nimmt FiloQ das
  generische Profil des Materials:

  | Material | Profil | Material | Profil |
  |---|---|---|---|
  | PLA | `GFL99` | PC | `GFC99` |
  | PETG | `GFG99` | PVA | `GFS99` |
  | ABS | `GFB99` | HIPS | `GFS98` |
  | ASA | `GFB98` | PLA-CF | `GFL98` |
  | TPU | `GFU99` | PETG-CF | `GFG98` |
  | PA | `GFN99` | PA-CF | `GFN98` |

  Für ein bestimmtes Profil (etwa ein Bambu-PLA-Matte-Profil) trägst du dessen ID am Filament im Feld
  **Bambu-Filamentprofil** ein (FiloQ-Feld `filoq_bambu_filament_id`). Das Feld wird angelegt, wenn du
  die Option einschaltest; auf einem Spoolman-Server fragt FiloQ vorher. Die IDs findest du in den
  Profilen von Bambu Studio.
- Ist das Material unbekannt oder fehlen Farbe oder Düsentemperatur, wird nichts gesendet, und FiloQ
  sagt, warum.
- **Geprüft:** FiloQ beobachtet die Meldungen des Druckers 5 Sekunden lang. Ändert sich das Fach nicht,
  meldet es „Drucker hat abgelehnt – ist der Developer Mode aktiv?“. Die Fach-Zuordnung in
  FiloQ bleibt so oder so.

## Drucker auf all deinen Geräten

Mit der Bibliothek auf diesem Gerät und iCloud-Sync werden Drucker wie die Spulen geteilt: Namen,
Adressen, Seriennummern und welche Spule in welchem Fach steckt. Der **Access-Code** kommt nie in die
Bibliothek. Auf iOS läuft er über den **iCloud-Schlüsselbund** (Ende-zu-Ende-verschlüsselt). Ist der
iCloud-Schlüsselbund aus, zeigt das andere Gerät den Drucker mit „Access-Code fehlt“: antippen und den
Code einmal eingeben.

Ein auf zwei Geräten hinzugefügter Drucker (gleiche Seriennummer) bleibt einmal erhalten. Entfernen
entfernt ihn überall. Mit einem Spoolman-Server wird der Drucker auf jedem Gerät eingerichtet.

## Technische Details

- Status: MQTT über TLS auf Port 8883, Benutzer `bblp`, der Access-Code als Passwort, Topic
  `device/<Seriennummer>/report` nach einer `pushall`-Anfrage.
- Druckdatei: FTP über implizites TLS auf Port 990 (`/cache/<Datei>`, SD-Karten-Wurzel oder `/model/`).
- Filament setzen: `ams_filament_setting` auf `device/<Seriennummer>/request` (der externe
  Spulenhalter ist AMS 255, Fach 254).
- Das Zertifikat des Druckers ist selbstsigniert. FiloQ akzeptiert es nur, wenn sein Common Name die
  Seriennummer des Druckers ist.
- Der Access-Code liegt verschlüsselt im Schlüsselbund (iOS) bzw. im Android Keystore.

## Fehlerbehebung

- **Nicht erreichbar:** Gleiches WLAN? Manche Gastnetze trennen Geräte voneinander. Auf iOS FiloQ den
  Zugriff aufs lokale Netzwerk erlauben (Einstellungen → Datenschutz & Sicherheit → Lokales Netzwerk).
- **Der Access-Code ist falsch:** Der Code ändert sich, wenn du die Netzwerkeinstellungen des Druckers
  zurücksetzt.
- **Keine Mengen:** P1/A1 ohne SD-Karte, oder die Datei wurde vom Drucker gelöscht.
